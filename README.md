# LauncherFix for OPPO Pad（ColorOS 15 移植包）

> 桌面流畅度优化 LSPosed 模块 · 作者：雷光天翼

OPPO Pad（OPD2101）刷入 ColorOS 15 移植包后，桌面左右滑动只有 30–60 fps 的体感，而文件夹内滑动却是满 120 fps。本模块定位到根因并完成修复，不改动 CPU/GPU 调度与刷新率，桌面滑动稳定回到 120 fps。

## 问题现象

- 桌面左右滑动明显掉帧，桌面文件夹内滑动流畅
- CPU/GPU 占用与频率都很低，开启高性能模式无效
- 帧率显示软件仍显示 120，但实际帧完成间隔 33–42ms（约 30 fps）

## 根因

不是 GPU、CPU 调度、LCD，也不是 ColorOS 15 本身，而是另一个 LSPosed 模块 **Rinta（com.sawakawa.rinta）** 在桌面每帧热路径里同步读取配置。

- Rinta 的 DockG2CornerHook 钩住了 OplusPageIndicator.drawBackgroundIfNeeded 与 View.layout，两者都在桌面滑动/绘制链上，每次回调都会调用 ModuleConfig.load()
- 在本机 load() 永远走失败路径：content://com.sawakawa.rinta.config/config 因包可见性限制对桌面进程不可见而抛异常；回退读取 /storage/emulated/0/Android/media/com.sawakawa.rinta/module_config.cfg 因 660 权限被拒（EACCES）；两次失败后返回空 map 且不写缓存
- 于是每帧重复 binder 查询加文件异常，UI 线程被占用 10–40ms
- 桌面文件夹走 FolderPagedView，不经过 OplusWorkspace.onTouchEvent 到 OplusPageIndicator 这条链，所以文件夹内始终 120 fps
- 帧率软件读的是 VSYNC/呈现节奏，所以仍显示 120；实际帧被拖到 33–42ms 才完成

拉高频率没有意义：瓶颈是 UI 线程的同步 I/O 与异常，不是算力。atrace 显示每帧约 14ms 绘制加 17–20ms 滚动触摸处理，GPU 每帧仅 2–3ms。

## 实现方式

在 com.android.launcher / com.android.systemui 进程内 hook 宿主类 ContentResolver.query：当 authority 为 com.sawakawa.rinta.config 时直接返回一份等价的 MatrixCursor（固化安装时 Rinta 的 5 个状态栏配置键）。这样 ModuleConfig.load() 会走正常缓存路径（2s TTL），热路径退化为内存 map 查找。

Rinta 的 dock 圆角、图标标签等视觉效果保持原样，也没有修改任何调速器、刷新率或渲染管线设置。

## 实测数据（本机 1600×2560 @120Hz）

| 指标 | 修复前 | 修复后 |
| --- | --- | --- |
| 桌面滑动 janky | 74–93% | 0.53–1.17% |
| 90th 百分位 | 53–73ms | 5–7ms |
| 帧完成间隔（framestats） | 中位 33–42ms（约 30 fps） | 8.31ms（约 121 fps） |
| 单帧总耗时 | 中位 42ms | 中位 4ms |

重启后复测：1025 帧、janky 9（0.88%）、90th 5ms、121.1 fps。v1.2 另测 760 帧、3 janky（0.39%）。

## 安装

1. 安装 LauncherFix-v1.2.apk
2. 在 LSPosed 中启用模块，作用域勾选「系统桌面（com.android.launcher）」与「系统界面（com.android.systemui）」
3. 重启设备，或结束桌面进程让其重新加载

## 验证方法

- LSPosed 日志中出现 LauncherFix: served rinta config cursor 即生效
- 执行 adb shell dumpsys gfxinfo com.android.launcher，滑动几次后查看 Janky 比例

## 注意事项

- 模块固化了安装时 Rinta 的 5 个状态栏配置键；之后若在 Rinta 里改动这些状态栏开关，需要重新构建模块才能同步（其余配置项仍走 Rinta 默认值）
- 每次重新构建都会生成新的随机签名，升级安装前需先卸载旧包，并在 LSPosed 中重新启用
- 若 Rinta 更新后更改 provider authority，hook 会自然失效，但不会破坏系统
- 开机后十几秒可能存在与模块无关的启动期卡顿，待桌面稳定后再测

## 文件说明

- LauncherFix-v1.2.apk：已签名安装包，SHA-256 为 F9D5AE9551F7FF302B49CBDB908C18B6FB73D147A6DD89712DFD11A3A6CC4E70
- LauncherFix-v1.2-src.zip：完整源码、AndroidManifest 与构建说明

## 适用范围

OPPO Pad（OPD2101）ColorOS 15 移植包；其他机型或 ROM 未做验证。