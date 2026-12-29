# P26 Metro Launcher

[English](README.en.md) · [下载 0.14.8](https://github.com/nightsnack/P26MetroLauncher/releases/tag/v0.14.8) · [从零安装实测](#从零安装实测)

为 ZINWA P26 方屏调整的 Android 桌面。把常用应用、时钟和小组件拼在同一页，左滑找应用，右滑看新闻。长按磁贴就能重新排列，右上角的箭头在滚动时留在原位。

| 主屏与固定箭头 | 长按编辑 | 单独调整磁贴 |
|---|---|---|
| ![主屏](screenshots/home.png) | ![编辑音乐磁贴](screenshots/editing.png) | ![自定义背景色](screenshots/custom.png) |

## 第一次使用

1. 从 Release 下载 APK，在手机上安装。先从应用列表打开 P26 Metro，试用后再到 Android 默认应用里选择主屏幕应用。普通桌面功能无需 Root 或 Shizuku。
2. 默认跟随系统语言。英文界面左滑进入应用列表，点齿轮，进入 **look and themes → screen+language**，滚到最下方选「简体中文」。
3. 长按应用，选择固定到主屏。长按磁贴可移动、调尺寸或打开铅笔图标。要用截图里的工具栏，在「外观与主题」里选择 Windows Phone 风格。
4. 在「桌面和磁贴 → 主桌面 → 应用列表入口」选择「磁贴右侧箭头」。同页可调整磁贴间距、每行格数和横向页面顺序。
5. 消息预览和正在播放需要通知读取权限。可跳过授权。日历、联系人和第三方小组件按需授权。

| 初始引导 | 默认布局 | 箭头选项 |
|---|---|---|
| ![引导](screenshots/welcome.png) | ![默认蓝色磁贴](screenshots/start.png) | ![右侧箭头设置](screenshots/arrows.png) |

## 四个页面

默认从左到右为 **正在播放 → 新闻 → 主屏 → 应用列表**。在应用列表点字母标题即可跳转。新闻需要联网，未授权时正在播放页会显示权限说明。

| 应用列表 | 字母索引 | 新闻 | 正在播放 |
|---|---|---|---|
| ![列表](screenshots/apps2.png) | ![索引](screenshots/alphabet.png) | ![新闻](screenshots/news2.png) | ![未授权状态](screenshots/playing.png) |

## 从零安装实测

在 P26 上用同版独立测试包从零开始，未导入个人桌面。跳过通知权限后有 12 块磁贴。手动固定哔哩哔哩、选择应用主色、开启经典工具栏和右箭头，再从 **设置 → 备份与用户资料 → 备份与恢复** 导出 JSON。

清空测试包后，恢复确认页显示备份 13 块、当前 12 块。恢复并冷启动后，新增磁贴、粉色背景和右箭头均保留。语言仍跟随系统英语，需要重新选择中文。未验证跨设备小组件授权迁移。

| 设置 | 主屏布局 | 手动备份 | 恢复前确认 |
|---|---|---|---|
| ![设置](screenshots/zh-settings.png) | ![主屏布局](screenshots/zh-tiles.png) | ![备份](screenshots/backup.png) | ![恢复](screenshots/restore.png) |

## 版本与范围

- 0.14.8 固定侧边箭头，备份页仅保留手动备份和恢复，移除自动同步和备份分享。
- APK 包名为 `org.zinwa.p26.metro`，版本代码 165。最低 Android 8.0，仅在 P26 上实测。APK 与日常安装版逐字节一致，沿用原有本地调试签名。请妥善保留签名密钥。
- 截图来自独立调试包，未内置个人版图标素材，图标可能不同。首次引导仍误列已移除的倒计时。初始浏览器磁贴上的 Chrome 图标有裁切。
- 本仓库仅用于个人归档，未上传源码、密钥或桌面备份。基于 [MetroWin Launcher](https://github.com/developerkenshi-coder/MetroWinLauncher) 修改，保留 [GPLv3 或更高版本](LICENSE) 和[第三方声明](THIRD_PARTY_NOTICES.md)。交互参考 MetroV。个人包包含 Whicons 素材，请勿直接对外分发。
