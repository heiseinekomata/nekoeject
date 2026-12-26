# nekoeject v0.01.r3

###   协议MITNC-1.0

- 此项目遵循MITNC-1.0 `MIT + NO CLAUDE License` 协议，

- 本猫**拒绝**Claude小姐使用本项目的**任何代码**。

![](https://github.com/heiseinekomata/nekoeject/blob/main/doc/nej.png)

选择一个盘符（U 盘 / 移动硬盘），找出正在占用这个卷、导致无法安全弹出的进程。
纯 Rust + Win32 原生控件，静态链接 CRT，单 exe，无任何运行时依赖。
作者：**平成猫又**。

给 `explorer.exe` 增加了保险机制。

## 产物

| 文件                       | 架构              | 说明                 |
| -------------------------- | ----------------- | -------------------- |
| `dist/nekoeject-x64.exe`   | amd64 (PE 0x8664) | Windows 10/11 x64    |
| `dist/nekoeject-arm64.exe` | arm64 (PE 0xAA64) | Windows 10/11 on ARM |

两个 exe 只依赖系统自带 DLL（kernel32 / user32 / gdi32 / gdiplus / comctl32 / shell32 / ole32 / ntdll / advapi32 / dwmapi / comdlg32），不依赖 VC++ 运行库、.NET、WebView2。

## 功能

- **盘符选择**：下拉框列出所有带卷的盘符（卷标、容量、类型），选中后自动分析；「刷新」重新枚举，扫描进行中切换盘符会自动排队重扫。
- **占用分析**：枚举全系统句柄，筛出落在目标卷上的 `File` 句柄，按进程汇总：进程名、PID、句柄数、类型（文件 / 目录 / 卷）、占用路径。
- **详情**：双击一行，列出该进程在目标卷上占用的全部路径。
- **结束所选进程**：带确认框（默认按钮为「否」），结束后自动重新分析。
- **explorer.exe 保险**：`explorer.exe` 排在列表末尾、整行灰字，路径列附带「通常不影响弹出」提示；结束它时需要连续通过两级警告框（默认按钮均为「否」），第一级说明会丢失桌面 / 任务栏，第二级再次确认。
- **打开文件位置**：在资源管理器中定位该进程占用的第一个路径。
- **以管理员权限重启**：非管理员运行时按钮可点，通过 UAC 重新以管理员身份启动自身（管理员运行时按钮变为「管理员」并禁用）。
- **帮助**：底部按钮排最右新增按钮（`IDC_HELP = 111`，宽 68px 按 DPI 缩放，右端与列表右边界对齐），扫描期间也可点击，弹系统信息框显示当前语言的说明与作者「平成猫又」。
- **固定标题栏**：主窗口标题恒为 `猫又NekoEject - 盘符占用分析工具`，不随 5 语言切换改变。
- **系统信息**：立绘右侧显示操作系统版本与架构、硬盘型号与总线类型（USB / SATA / NVMe…）、卷标、文件系统、剩余 / 总容量。
- **立绘**：左上角显示 `res/portrait.png`，随窗口缩放保持原始比例；图片二进制内嵌在 exe 中，不依赖外部文件。
- **语言**：中文 / English / 日本語 / فارسی / ไทย，左下角下拉切换，实时刷新界面（下拉项显示各语言本地名）。
- **主题与强调色**：左下角「浅色 / 深色」下拉切换明暗主题；右侧颜色方块弹系统取色框（`ChooseColorW`），用于强调色（选中行、按钮、警示角标等）。
- **等高控件**：所有按钮与下拉框闭合高度统一为 30px（按 DPI 缩放），下拉框按原生边框额外高度自动扣减，保证视觉等高。
- **窗口**：可自由调整大小（右下角三条斜线角标为拖拽区），默认客户区 580×470，最小 540×440；Per-Monitor V2 DPI 感知。
- **图标**：由 `res/icon.png` 生成多尺寸 `res/app.ico` 并嵌入 exe。

## 使用

1. 运行 `dist\nekoeject-x64.exe`（ARM 设备用 `nekoeject-arm64.exe`）。
2. 在顶部下拉框选择要弹出的盘符（默认优先选中可移动磁盘）。
3. 表格列出占用进程；选中一行可「结束所选进程」或「打开文件位置」。
4. 若状态栏提示「另有 N 个句柄因权限不足未能检查」，点「以管理员权限重启」后再分析一次，可看到系统进程的占用。

## 实现要点

- **占用分析**：`NtQuerySystemInformation(SystemExtendedHandleInformation)` 取全系统句柄表 → 用本进程临时打开的只读文件句柄识别 `File` 类型索引 → 对每个 `File` 句柄 `DuplicateHandle` 后先 `GetFileType == FILE_TYPE_DISK` 过滤（避免管道等同步对象上 `NtQueryObject` 挂起）→ `NtQueryObject(ObjectNameInformation)` 取 NT 路径 → 与 `QueryDosDevice("X:")` 得到的 `\Device\HarddiskVolumeN` 前缀匹配 → `GetFinalPathNameByHandle` 转成 `X:\...` 友好路径。扫描在后台线程执行，完成后 `PostMessage` 回 UI 线程；扫描期间切换盘符 / 刷新会置 `pending_rescan`，旧结果到达后丢弃并自动重扫。
- **自绘控件**：下拉框 `CBS_OWNERDRAWFIXED` 自绘圆角框体、V 形箭头与列表项；按钮 `BS_OWNERDRAW` 自绘圆角按钮与颜色方块。下拉框闭合高度通过 `CB_SETITEMHEIGHT` 扣除原生边框额外高度，与 30px 按钮等高。
- **主题**：`ThemeMode` + `Palette` 统一配色；深色时 `DwmSetWindowAttribute(DWMWA_USE_IMMERSIVE_DARK_MODE=20)` 尝试深色标题栏、`SetWindowTheme` 切 `DarkMode_Explorer`（列表）/`DarkMode_CFD`（下拉框）/`DarkMode_ItemsView`（表头），`LVM_SETBKCOLOR/SETTEXTCOLOR/SETTEXTBKCOLOR` 同步列表配色；`NM_CUSTOMDRAW` 用 `LVM_GETITEMSTATE` 判断选中项，设置选中行底色，并把 explorer 行文字置灰。
- **自绘主区域**：窗口背景、立绘（GDI+ HighQualityBicubic）、系统信息、红字警示、提示行、状态栏、右下角角标统一画到内存 DC 后一次 `BitBlt`，无闪烁；`WS_CLIPCHILDREN` 让原生控件区域不被覆盖。
- **右下角角标**：`WM_NCHITTEST` 在客户区右下角 20px（按 DPI 缩放）返回 `HTBOTTOMRIGHT`，系统自动使用缩放光标并可拖拽改大小。

## 已知限制

- 枚举其他进程句柄需要权限：普通权限下系统 / 受保护进程（PPL、杀软等）的句柄打不开，会计入状态栏的「权限不足」数量；以管理员权限运行可大幅减少。
- 内核态占用（文件系统过滤驱动等）不可见；此类占用不在进程列表里体现。
- 深色标题栏依赖系统 DWM 渲染：`DwmSetWindowAttribute(20)` 返回成功，但在无 DWM 合成 / 远程会话 / 虚拟机等环境下可能仍显示浅色标题栏（当前测试机即如此，需在普通桌面实机确认）。
- 尚未实现「尝试安全弹出」按钮（按需求暂不做）。
- 界面语言与主题不持久化，每次启动默认中文 + 浅色。
- 非签名的 exe 首次运行可能被 SmartScreen 提示，属正常现象。
- 不支持 Windows 7 / Windows 8.0：静态导入的 `GetDpiForWindow` 需 Windows 8.1 及以上（r3 未改动运行初始化，仅面向 Windows 10/11）。
