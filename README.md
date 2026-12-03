# My iDroid Stash
**归档自用**

``` text
使用 GitHub Action 搭配自己写的 Python 脚本来获取版本号
其中，每天 (UTC 00：00) 获取版本号的是 MT管理器、Sideloadly、爱思助手、沙漏验机、iMazing
每半个月 (每月1号和16号的 UTC 00：00) 获取版本号的是 Scene、checkra1n
```

> **由于 NB助手 官网没有写版本号，且蓝奏云反爬限制，无法进行版本号获取**

## 索引

- [My iDroid Stash](#my-idroid-stash)
  - [索引](#索引)
  - [Android](#android)
    - [性能监控/调校](#性能监控调校)
    - [应用权限/组件管理](#应用权限组件管理)
    - [应用更新/安装](#应用更新安装)
    - [终端与文件管理](#终端与文件管理)
    - [图像处理](#图像处理)
    - [文件传输](#文件传输)
    - [辅助类](#辅助类)
    - [网络代理](#网络代理)
  - [iOS](#ios)
    - [管理 iPhone](#管理-iphone)
    - [Jailbreak 越狱](#jailbreak-越狱)
    - [自签](#自签)
---

## Android

> ## 权限类

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Permission/Shizuku.png" width="24"> | Shizuku | [官网](https://shizuku.rikka.app/zh-hans/) | [GitHub Releases](https://github.com/RikkaApps/Shizuku/releases) | [![Shizuku 最新版本](https://img.shields.io/github/v/release/RikkaApps/Shizuku)](https://github.com/RikkaApps/Shizuku/releases/latest) | 无需Root，为应用提供ADB级权限的中间件 |
| <img src="icons/Android/Permission/Shizuku_thedjchi.png" width="24"> | Shizuku (FORK) | [GitHub](https://github.com/thedjchi/Shizuku) | [GitHub Releases](https://github.com/thedjchi/Shizuku/releases) | [![Shizuku (FORK) 最新版本](https://img.shields.io/github/v/release/thedjchi/Shizuku)](https://github.com/thedjchi/Shizuku/releases/latest) | Shizuku 的个人维护分支 |
| <img src="icons/Android/Permission/Dhizuku.png" width="24"> | Dhizuku | [GitHub](https://github.com/iamr0s/Dhizuku) | [GitHub Releases](https://github.com/iamr0s/Dhizuku/releases) | [![Dhizuku 最新版本](https://img.shields.io/github/v/release/iamr0s/Dhizuku)](https://github.com/iamr0s/Dhizuku/releases/latest) | 类似 Shizuku，但分享的是设备所有者权限 |
| <img src="icons/Android/Permission/Magisk.png" width="24"> | Magisk | [官网](https://magisk.me/) | [GitHub Releases](https://github.com/topjohnwu/Magisk/releases) | [![Magisk 最新版本](https://img.shields.io/github/v/release/topjohnwu/Magisk)](https://github.com/topjohnwu/Magisk/releases/latest) | 不修改系统分区的Root框架 |
| <img src="icons/Android/Permission/KernelSU.png" width="24"> | KernelSU | [官网](https://kernelsu.org/zh_CN/) | [GitHub Releases](https://github.com/tiann/KernelSU/releases) | [![KernelSU 最新版本](https://img.shields.io/github/v/release/tiann/KernelSU)](https://github.com/tiann/KernelSU/releases/latest) | 无需修补Boot镜像，内核级Root框架 |

---

> ## 工具类

### 性能监控/调校

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/Scene.png" width="24"> | Scene | [官网](https://omarea.com/#/) | [官网下载](https://omarea.com/#/platform) |[![release](https://img.shields.io/badge/release-v2026.11-blue)](https://omarea.com/#/platform)| 手机性能调控工具箱 |

---

### 应用权限/组件管理

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/Hail.png" width="24"> | 雹 (Hail) | [GitHub](https://github.com/aistra0528/Hail) | [GitHub Releases](https://github.com/aistra0528/Hail/releases) | [![雹 (Hail) 最新版本](https://img.shields.io/github/v/release/aistra0528/Hail)](https://github.com/aistra0528/Hail/releases/latest) | 配合Shizuku/Dhizuku可免Root冻结任意App |
| <img src="icons/Android/Tools/App_Manager.png" width="24"> | App Manager | [GitHub](https://github.com/MuntashirAkon/AppManager) | [GitHub Releases](https://github.com/MuntashirAkon/AppManager/releases) | [![App Manager 最新版本](https://img.shields.io/github/v/release/MuntashirAkon/AppManager)](https://github.com/MuntashirAkon/AppManager/releases/latest) | 查看/管理App所有组件和权限 |
| <img src="icons/Android/Tools/LibChecker.png" width="24"> | LibChecker | [GitHub](https://github.com/LibChecker/LibChecker) | [GitHub Releases](https://github.com/LibChecker/LibChecker/releases) | [![LibChecker 最新版本](https://img.shields.io/github/v/release/LibChecker/LibChecker)](https://github.com/LibChecker/LibChecker/releases/latest) | 解析APK，看内部组件和引用的SDK |

---

### 应用更新/安装

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/AuroraStore.png" width="24"> | Aurora Store | [官网](https://auroraoss.com/) | [官网下载](https://auroraoss.com/files) | [![AuroraStore 最新版本](https://img.shields.io/github/v/tag/whyorean/AuroraStore)](https://auroraoss.com/files) | 开源、无广告的 Google Play 第三方客户端，无需谷歌服务即可匿名下载应用 |
| <img src="icons/Android/Tools/Obtainium.png" width="24"> | Obtainium | [GitHub](https://github.com/ImranR98/Obtainium) | [GitHub Releases](https://github.com/ImranR98/Obtainium/releases) | [![Obtainium 最新版本](https://img.shields.io/github/v/release/ImranR98/Obtainium)](https://github.com/ImranR98/Obtainium/releases/latest) | 	通过添加GitHub/GitLab/Gitee等仓库地址，统一检测和下载APK更新，相当于自定义源的应用商店 |
| <img src="icons/Android/Tools/InstallerX_Revived.png" width="24"> | InstallerX Revived | [GitHub](https://github.com/wxxsfxyzm/InstallerX-Revived) | [GitHub Releases](https://github.com/wxxsfxyzm/InstallerX-Revived/releases) | [![InstallerX Revived 最新版本](https://img.shields.io/github/v/release/wxxsfxyzm/InstallerX-Revived)](https://github.com/wxxsfxyzm/InstallerX-Revived/releases/latest) | 原 `InstallerX` 的社区续作，开源安装器 |
| <img src="icons/Android/Tools/SAI.png" width="24"> | SAI | [GitHub](https://github.com/Aefyr/SAI) | [GitHub Releases](https://github.com/Aefyr/SAI/releases) | [![SAI 最新版本](https://img.shields.io/github/v/release/Aefyr/SAI)](https://github.com/Aefyr/SAI/releases/latest) | 专门安装各种分包格式的开源安装器 |

---

### 终端与文件管理

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/mt2.png" width="24"> | MT管理器 | [官网](https://mt2.cn/) | [官网下载](https://mt2.cn/download/) |[![release](https://img.shields.io/badge/release-v2.26.12-blue)](https://mt2.cn/download/)| 双窗口文件管理+直接修改APK |
| <img src="icons/Android/Tools/Termux.png" width="24"> | Termux | [官网](https://termux.dev/cn/) | [GitHub Releases](https://github.com/termux/termux-app/releases) | [![Termux 最新版本](https://img.shields.io/github/v/release/termux/termux-app)](https://github.com/termux/termux-app/releases/latest) | 开源终端模拟器+包管理器 |
| <img src="icons/Android/Tools/aShellYou.png" width="24"> | aShell You | [GitHub](https://github.com/DP-Hridayan/aShellYou) | [GitHub Releases](https://github.com/DP-Hridayan/aShellYou/releases) | [![aShell You 最新版本](https://img.shields.io/github/v/release/DP-Hridayan/aShellYou)](https://github.com/DP-Hridayan/aShellYou/releases/latest) | 手机上的ADB命令行工具 |

---

### 图像处理

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/Image_Toolbox.png" width="24"> | Image Toolbox | [GitHub](https://github.com/T8RIN/ImageToolbox) | [GitHub Releases](https://github.com/T8RIN/ImageToolbox/releases) | [![Image Toolbox 最新版本](https://img.shields.io/github/v/release/T8RIN/ImageToolbox)](https://github.com/T8RIN/ImageToolbox/releases/latest) | 开源免费无广告的全能图片处理工具 |

---

### 文件传输

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/LocalSend.png" width="24"> | LocalSend | [官网](https://localsend.org/) | [GitHub Releases](https://github.com/localsend/localsend/releases) | [![LocalSend 最新版本](https://img.shields.io/github/v/release/localsend/localsend)](https://github.com/localsend/localsend/releases/latest) | 内网多平台传输工具 |

---

### 辅助类

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <picture><source media="(prefers-color-scheme: dark)" srcset="icons/Android/Tools/GKD_W.png"><source media="(prefers-color-scheme: light)" srcset="icons/Android/Tools/GKD_B.png"><img src="icons/Android/Tools/GKD_B.png" width="24" alt="GKD"></picture> | GKD | [GitHub](https://github.com/gkd-kit/gkd) | [GitHub Releases](https://github.com/gkd-kit/gkd/releases) | [![LocalSend 最新版本](https://img.shields.io/github/v/release/gkd-kit/gkd)](https://github.com/gkd-kit/gkd/releases/latest) | 基于无障碍，高级选择器，订阅规则的自定义屏幕点击安卓应用 |

---

### 网络代理

> 共同支持的协议有 Shadowsocks (SS)、VMess、VLESS、Trojan、TUIC、WireGuard、Hysteria 2

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/Android/Tools/FlClash.png" width="24"> | FlClash | [GitHub](https://github.com/chen08209/FlClash) | [GitHub Releases](https://github.com/chen08209/FlClash/releases) | [![FlClash 最新版本](https://img.shields.io/github/v/release/chen08209/FlClash)](https://github.com/chen08209/FlClash/releases/latest) | 内置 `ClashMeta` 高性能内核 |
| <img src="icons/Android/Tools/sing-box.png" width="24"> | sing-box | [官网](https://sing-box.sagernet.org/) | [GitHub Releases](https://github.com/SagerNet/sing-box/releases) | [![sing-box 最新版本](https://img.shields.io/github/v/release/SagerNet/sing-box)](https://github.com/SagerNet/sing-box/releases/latest) | 新一代开源通用代理内核 |
| <img src="icons/Android/Tools/NekoBox.png" width="24"> | NekoBox | [GitHub](https://github.com/MatsuriDayo/NekoBoxForAndroid) | [GitHub Releases](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases) | [![NekoBox 最新版本](https://img.shields.io/github/v/release/MatsuriDayo/NekoBoxForAndroid)](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases/latest) | 基于 `sing‑box` 内核的 Android 代理客户端  ⚠*请不要在 **Google Play** 上面下载，因为开发团队内部原因导致无法管理 **Google Play** 上面的版本* |
| <img src="icons/Android/Tools/ClashMeta.png" width="24"> | Clash Meta | [GitHub](https://github.com/MetaCubeX/ClashMetaForAndroid) | [GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) | [![Clash Meta 最新版本](https://img.shields.io/github/v/release/MetaCubeX/ClashMetaForAndroid)](https://github.com/MetaCubeX/ClashMetaForAndroid/releases/latest) | 基于 `Mihomo` 内核，主推TUN虚拟网卡模式，额外支持Snell协议 |
| <img src="icons/Android/Tools/v2rayNG.png" width="24"> | v2rayNG | [GitHub](https://github.com/2dust/v2rayNG) | [GitHub Releases](https://github.com/2dust/v2rayNG/releases) | [![v2rayNG 最新版本](https://img.shields.io/github/v/release/2dust/v2rayNG)](https://github.com/2dust/v2rayNG/releases/latest) | 基于 `v2ray / Xray` 核心 |

> ### 协议对比

| 协议/功能 | FlClash | sing-box | NekoBox | Clash Meta | v2rayNG |
|-----------|:-------:|:--------:|:-------:|:----------:|:-------:|
| Hysteria 1 | ✅ | ✅ | ✅ | ✅ | ❌ |
| Snell      | ✅ | ❌ | ❌ | ✅ | ❌ |
| VLESS Reality | ❌ | ✅ | ❌ | ❌ | ❌ |

## iOS

> ## 工具类

### 管理 iPhone

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/iOS/Tools/iTunes.png" width="24"> | iTunes | [官网](https://www.apple.com.cn/itunes/) | [Microsoft Store](https://apps.microsoft.com/detail/9pb2mz1zmb1s?hl=zh-CN&gl=CN) / [普通安装包](https://www.apple.com/itunes/download/win64) | — (Microsoft Store) | 苹果设备管理软件 |
| <img src="icons/iOS/Tools/iCloud.png" width="24"> | iCloud | [官网](https://www.icloud.com/) | [Microsoft Store](https://apps.microsoft.com/detail/9pktq5699m62?hl=zh-CN&gl=CN) / [普通安装包 (2020 老版本)](https://updates.cdn-apple.com/2020/windows/001-39935-20200911-1A70AA56-F448-11EA-8CC0-99D41950005E/iCloudSetup.exe) | — (Microsoft Store) | 苹果云存储 |
| <img src="icons/iOS/Tools/i4.png" width="24"> | 爱思助手 | [官网](https://i4.cn/) | [官网下载](https://i4.cn/) |[![release](https://img.shields.io/badge/release-v9.22-blue)](https://www.i4.cn/)| 刷机/备份/装应用一站式管理 |
| <img src="icons/iOS/Tools/shalou.png" width="24"> | 沙漏验机 | [官网](https://www.shalou.net/#/home) | [官网下载](https://www.shalou.net/#/home) |[![release](https://img.shields.io/badge/release-v8.4.1-blue)](https://www.shalou.net/)| 验机/刷机/管理苹果设备 |
| <img src="icons/iOS/Tools/iMazing.png" width="24"> | iMazing | [官网](https://imazing.com/) | [官网下载](https://imazing.com/) |[![release](https://img.shields.io/badge/release-v3.6.7-blue)](https://imazing.com/)| 备份/传文件/管理iPhone的电脑软件 |

---

### Jailbreak 越狱

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/iOS/Jailbreak/Dopamine.png" width="24"> | Dopamine | [官网](https://dopamine.dhinak.net/) | [GitHub Releases](https://github.com/opa334/Dopamine/releases) | [![Dopamine 最新版本](https://img.shields.io/github/v/release/opa334/Dopamine)](https://github.com/opa334/Dopamine/releases/latest) | 开源、无根、半不完美越狱 |
| <img src="icons/iOS/Jailbreak/palera1n.png" width="24"> | palera1n | [官网](https://palera.in/) | [GitHub Releases](https://github.com/palera1n/palera1n/releases) | [![palera1n 最新版本](https://img.shields.io/github/v/release/palera1n/palera1n)](https://github.com/palera1n/palera1n/releases/latest) | checkm8硬件漏洞越狱 |
| <img src="icons/iOS/Jailbreak/unc0ver.png" width="24"> | unc0ver | [官网](https://unc0ver.dev/) | [官网下载](https://unc0ver.dev/) |![release](https://img.shields.io/badge/release-v4.3.1-blue)| 半不完美越狱，支持 Cydia，最高到 iOS 14.8 |
| <img src="icons/iOS/Jailbreak/Taurine.png" width="24"> | Taurine | [官网](https://taurine.app/) | [GitHub Releases](https://github.com/Odyssey-Team/Taurine/releases) | [![Taurine 最新版本](https://img.shields.io/github/v/release/Odyssey-Team/Taurine)](https://github.com/Odyssey-Team/Taurine/releases/latest) | Odyssey 团队开发的越狱工具 (iOS 14.0-14.8.1) |
| <img src="icons/iOS/Jailbreak/Odyssey.png" width="24"> | Odyssey | [官网](https://theodyssey.dev/) | [GitHub Releases](https://github.com/Odyssey-Team/Odyssey/releases) | [![Odyssey 最新版本](https://img.shields.io/github/v/release/Odyssey-Team/Odyssey)](https://github.com/Odyssey-Team/Odyssey/releases/latest) | CoolStar 团队开发的 iOS 13 越狱工具 |
| <img src="icons/iOS/Jailbreak/checkra1n.png" width="24"> | checkra1n | [官网](https://checkra.in/) | [官网下载](https://checkra.in) |[![beta](https://img.shields.io/badge/beta-v0.12.4-orange)](https://checkra.in/#release)| checkm8漏洞的经典越狱工具 |

<details>
<summary><strong>Jailbreak 版本说明 (使用AI总结，iOS对应版本可能有误，请对照查看)</strong></summary>

| 软件 | 最新版本 | 支持的处理器 | 支持的iOS版本 | 项目状态 | 备注 |
|-|-|-|-|-|-|
| **Dopamine** | v2.4.9 | A9–A11 (arm64) | iOS 15.0 – 15.8.6 / 16.0 – 16.6.1 | 活跃维护 | 官方 GitHub: opa334/Dopamine；v2.5 beta 已扩展至 iOS 17.0–17.3.1 |
|  |  | A12–A16, M1–M2 (arm64e) | iOS 15.0 – 16.5.1 |  |  |
| **palera1n** | v2.4 | A8 – A11 | iOS/iPadOS 15.0 – 18.7.9 (有争议，最高可能至17.4.1) | 活跃维护 | 基于 checkm8 硬件漏洞；A11 设备需禁用锁屏密码；iOS 16 以上可能需要抹掉数据；需 macOS/Linux |
| **unc0ver** | v8.0.2 | v6.0.0: A8–A13 | iOS 11.0 – 14.3 | **已停止维护** | 官方 GitHub 已归档；不同版本对芯片支持有差异 |
|  |  | v8.0.0+: **仅 A12–A13** | iOS 14.6 – 14.8 |  |  |
| **Taurine** | v1.1.7-3 | A8 – A14 | iOS/iPadOS 14.0 – 14.8.1 | **已停止维护** (归档) | Odyssey Team 开发；官方 GitHub 已归档 |
| **Odyssey** | v1.4.3 | A8 – A13 | iOS 13.0 – 13.7 | **已停止维护** (归档) | **不兼容** iOS 13.5.1 和 13.6；官方 GitHub 已归档 |
| **checkra1n** | 0.12.4 beta | A5 – A11 | 官方: iOS 12.0 – 14.8.1 | 活跃维护 | 基于 checkm8 硬件漏洞；A11 + iOS 14.0+ 需禁用锁屏密码；需 macOS/Linux |
|  |  | A9–A11 | 实验性: iOS 15 – 16 |  | 实验性支持，非官方正式版 |

</details>

---

### 自签

| 图标 | 工具 | 官方地址 | 下载链接 | 版本 | 介绍 |
|-|-|-|-|-|-|
| <img src="icons/iOS/Sign/TrollStore.png" width="24"> | TrollStore | [GitHub](https://github.com/opa334/TrollStore) | [GitHub Releases](https://github.com/opa334/TrollStore/releases) | [![TrollStore 最新版本](https://img.shields.io/github/v/release/opa334/TrollStore)](https://github.com/opa334/TrollStore/releases/latest) | opa334开发的永久签名安装器 (CoreTrust漏洞) |
| <img src="icons/iOS/Sign/AltStore.png" width="24"> | AltStore (需要 Windows / MacOS) | [官网](https://altstore.io/) | [官网下载](https://altstore.io/#Downloads) | 由于作者官网没有写版本+GitHub上也不上传包了，所以无法获取版本 | 电脑配合，7天自动续签装IPA |
| <img src="icons/iOS/Sign/Sideloadly.png" width="24"> | Sideloadly (需要 Windows / MacOS) | [官网](https://sideloadly.io/) | [官网下载](https://sideloadly.io/) |[![release](https://img.shields.io/badge/release-v0.80.0-blue)](https://sideloadly.io/)| 比AltStore更灵活，Win/Mac都能用，支持USB+WiFi |
| <img src="icons/iOS/Sign/nbtool8.png" width="24"> | NB助手 (需要 Windows / MacOS) | [官网](https://nbtool8.com/) | [官网下载](https://nbtool8.com/) | 没办法自动更新，截至2026/7/30，最新 Windows 版本是 v2.4.0.0 | 国产免费iOS IPA签名+应用管理工具，但首次需电脑 |
| <img src="icons/iOS/Sign/ios222.png" width="24"> | 牛蛙助手 (需要 Windows / MacOS) | [官网](https://ios222.com/) | [官网下载](https://ios222.com/) | 已停止更新，最新为 v1.1.2 | 和NB助手类似，首次需电脑，后续手机续签 |

---

### [↑ 回到顶部](#my-idroid-stash)