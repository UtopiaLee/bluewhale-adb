# 蓝鲸 ADB 助手（BlueWhaleADB）

![蓝鲸 ADB 助手 Banner](screenshots/banner.png)

面向 **Android 7.0 – Android 16（API 24–36）** 的原创无线 ADB 调试与投屏客户端，由独立开发者 **[@UtopiaLee](https://github.com/UtopiaLee)** 使用 Kotlin + Jetpack Compose 独立开发维护，用手机直接管理车机、电视、平板与其他安卓设备。

> 📢 **创作者声明 / 入驻爱发电**：本项目已正式入驻爱发电，官方唯一爱发电主页为 **<https://ifdian.net/a/bulewhale>**。本仓库用于发布正式版 APK、更新日志与问题反馈（Issues）。

## 界面预览

| 产品概览 | scrcpy 实时投屏 | 车机/电视工具箱 |
| :---: | :---: | :---: |
| ![产品概览](screenshots/01-cover.png) | ![scrcpy 实时投屏](screenshots/03-scrcpy.png) | ![工具箱](screenshots/04-toolbox.png) |

## 下载与支持

- **产品官网与直链下载**：<https://adb.wlawla.eu.org>
- **最新版下载（GitHub Releases）**：<https://github.com/UtopiaLee/bluewhale-adb/releases/latest>
- **爱发电主页（支持作者 / 开通 Pro 专业版）**：<https://ifdian.net/a/bulewhale>
- **隐私政策**：<https://adb.wlawla.eu.org/privacy>
- **用户协议**：<https://adb.wlawla.eu.org/terms>

## 核心功能

- **无线连接与发现**：支持 `IP:端口` 直连、Android 11+ 六位配对码配对、系统 mDNS 自动发现、局域网多端口扫描及一键固定 `5555` 端口。
- **scrcpy 实时投屏**：原生 MediaCodec H.264 硬件解码与横屏全屏模式，**免费版即享不限时 720p/30fps 实时投屏与触摸控制**；专业版解锁 1080p+/原画 60 FPS 与 Android 11+ 实时音频转发。
- **设备信息与工具箱**：实时查看机型 / 系统 / 内存 / 存储 / 电池详情（温度/电压/健康度）/ 网络；支持修改 DPI 与分辨率、截屏、息屏、音量控制、高级重启（Pro）、应用一键激活（Shizuku / Scene / 冰箱 / 黑域 / 权限狗 / 安装狮，Pro）。
- **应用管理**：真实应用名与图标解析缓存、用户 / 系统应用筛选、安装 APK、停用 / 启用、清除数据、卸载及 APK 导出（Pro）。
- **文件管理**：目录浏览、上传、下载、新建文件夹、重命名、隐藏文件开关及多选批量操作（Pro）。
- **进程管理与终端**：按内存占用排序查看与结束进程；内置实时 Shell 终端与快捷命令。

## 定价与换机恢复

- **免费版 + 7 天免绑卡试用**：基础调试与 720p/30fps 不限时投屏永久免费；应用内可一键开启 **7 天免绑卡完整 Pro 试用**。
- **永久买断（早鸟 ¥19.9 / 原价 ¥28）**：一次付费永久解锁全部 Pro 功能，在爱发电支持后复制订单号或激活码，在 App 内进入「设置 → 激活码兑换 / 换机恢复」粘贴即可秒激活（支持最多 3 台设备，换手机自动顶替最早的旧设备；原年付及月付累计满 ¥18 老用户自动免费升永久）。

## 反馈与建议

遇到连接或设备兼容问题，欢迎直接在本仓库提交 [Issue](https://github.com/UtopiaLee/bluewhale-adb/issues)。
