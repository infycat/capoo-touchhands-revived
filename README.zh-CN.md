<h1><img src="assets/icons/192.png" width="72" height="72" align="absmiddle" alt=""> capoo-touchhands-revived</h1>

[繁體中文](README.md) · **简体中文** · [English](README.en.md)

![Android API 23+](https://img.shields.io/badge/Android-API%2023%2B-3DDC84) ![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6) [![Latest release](https://img.shields.io/github/v/release/infycat/capoo-touchhands-revived)](https://github.com/infycat/capoo-touchhands-revived/releases) [![License scope](https://img.shields.io/badge/License-see%20COPYRIGHT.md-lightgrey)](COPYRIGHT.md)

复活已下架的《Capoo touch／Capoo 摸摸手》：以完整的原版 ActionScript 3 游戏逻辑重建，提供可直接安装的 Android APK 与 Windows x64 版，修复排行榜、成绩记录与名称输入。游戏离线运行，不要求任何 Android 权限。

> [!IMPORTANT]
> **免责声明（下载前请先阅读）**
>
> - 本项目是**非官方**的社区保存与兼容性重建，与 Carter Island Studio 无隶属、背书或合作关系，不是官方新版。
> - 原作名称、美术、音效、SWF 及其原始 AS3 仍属于原权利人。本项目不主张拥有原作，也不就原作素材授予任何新授权；仓库的 MIT 声明**仅**适用于先前 v1.0.3 复活引导层及构建工具，详见 [COPYRIGHT.md](COPYRIGHT.md) 与 [LICENSE](LICENSE)。
> - 本版使用新签名，与原版及 v1.0.3 不同，Android 会拒绝直接覆盖安装。安装前必须先卸载旧版，**卸载会清除该应用的本地排行榜与数据**，请先自行确认。
> - 软件按“现状”提供，不作任何保证。只从本仓库 Releases 下载并核对 SHA-256；重新发布或制作衍生版本前，请先确认原权利人的条款。权利人如有疑问，请通过 Issue 联系。

## 系统要求

| 平台 | 要求 | 说明 |
| --- | --- | --- |
| Android | API 23（Android 6.0）或以上 | 通用 APK，含 ARM64、ARMv7、x86、x86_64 四种 ABI 与 AIR captive runtime，无需另装 AIR |
| Windows | Windows x64 | ZIP 内含 AIR runtime，解压后运行 `CapooOriginal.exe`，无需另装 AIR |
| 网络 | 不需要 | 游戏离线运行，Android manifest 未要求任何权限 |
| 重新构建 | Node.js 18+、AIR SDK 51.4.1.x、JDK 17、Android SDK platform 36 | 见“获取源码与重新构建” |

## 快速开始

1. 下载对应平台的正式包（见下表），并用 `SHA256SUMS.txt` 核对文件完整性。
2. **Android**：如设备已有原版或 v1.0.3，先卸载旧版（会清除本地排行榜），再安装 `CapooOriginal-v1.0.4-universal.apk`。
3. **Windows**：完整解压 ZIP，再从解压文件夹运行 `CapooOriginal.exe`，不要单独移出 EXE。
4. 进入游戏后，左右各三区共六个拍手区，按节奏拍中正确位置得分；Windows 版以鼠标点击代替触控，玩法函数相同。
5. 结算后可输入名称，本地排行榜保存前五名（SQLite，数据只保存在本地）。

## 直接下载

所有正式成品均附在 GitHub Release 中，请优先使用下列链接：

| 平台 | 下载资源 | 说明 |
| --- | --- | --- |
| Android | [CapooOriginal-v1.0.4-universal.apk](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-universal.apk) | 通用 APK，含 AIR runtime |
| Windows x64 | [CapooOriginal-v1.0.4-win-x64.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-win-x64.zip) | 解压后运行 CapooOriginal.exe；ZIP 内含 AIR runtime |
| 完整源码 | [CapooOriginalSource-v1.0.4.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginalSource-v1.0.4.zip) | 原始 AS3、平台适配、图标、构建脚本与文档 |
| 校验文件 | [SHA256SUMS.txt](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/SHA256SUMS.txt) | 验证 APK、Windows 软件包与源码 ZIP |

Release 页面：[v1.0.4 全部资源与发布说明](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.4)

## 为什么重建

《Capoo touch／Capoo 摸摸手》是 Carter Island Studio 推出的旧版 Android 小游戏。历史应用目录记录的官方包名为 `air.capoo`、最终可查版本为 1.0.1，并记录其于 2018 年下架。这些是第三方历史目录数据，并非工作室的停运公告：[AppBrain 版本记录](https://www.appbrain.com/app/capoo-touch/air.capoo)、[APKCombo 版本记录](https://apkcombo.com/capoo-touch/air.capoo/)。

原版建立在旧版 Adobe AIR 与当年的 Android 兼容环境之上；随着 Android 系统、处理器架构与 runtime 策略演进，部分新设备会遇到无法安装或启动的情况。本项目重新整理原始 AS3 与 SWF 资源，使用 AIR captive runtime 打包，让 runtime 随 APK 或 Windows 软件包一同提供。Android 发布包设置 target API 36，包含 ARM64、ARMv7、x86 与 x86_64。

## v1.0.3 与 v1.0.4 的关系

v1.0.3 是早期复活版：保留原游戏 SWF，通过小型 AS3 引导层修补排行榜与结算输入流程。它的源代码、README、标签及 APK Release 均予保留，请见 [v1.0.3 原始文档](https://github.com/infycat/capoo-touchhands-revived/blob/v1.0.3/README.md) 与 [v1.0.3 APK 发布页](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.3)。

v1.0.4 是独立的新一代版本：以完整的原版 AS3 游戏代码重建时间轴与玩法流程，不以 v1.0.3 引导层代替游戏本体。手机版使用原本的六区 TouchEvent；Windows 版只加入鼠标事件转接，最终仍调用相同的六个玩法处理器。动画、关卡节奏、计分、连击、计时、结算与本地排行榜均予保留。

## 玩法数据分析

以下数值直接按发布用 AS3 流程整理，描述游戏既有机制，并非遥测或玩家行为统计。

| 数据项目 | 原版程序逻辑 |
| --- | --- |
| 输入区 | 左右各三区，共六个拍手区；手机触控与 Windows 鼠标共用相同的玩法函数 |
| 回合计时 | 起始 100 个 100 ms 计时刻度；有效命中按进度补回 1–2 个刻度 |
| 连击阶段 | 命中数达 20、50 时切换连击阶段；内部分值按阶段设为 51、203、302 |
| 背景进度 | 命中数达 50、100、200 会推进对应的背景状态 |
| 结算与排名 | 排行榜保存前五名；SQLite 的 `gamed` 表包含五组名字／分数列，数据保存在本地 |
| 显示分数 | 结算显示命中数；内部 score 另供经验值与进度计算 |

完整处理流程、原始类对照与测试证据见源码 ZIP 内的 `docs/ARCHITECTURE.md` 与 `TEST-REPORT.md`。

## 安装与身份信息

- Android application ID：`air.air.capoo`；descriptor id 为 `air.capoo`。
- 版本：`1.0.4`，versionCode `1000004`；最低 Android API 23、target API 36。
- APK 包含 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 四种 ABI。
- Android manifest 未要求任何权限；游戏流程离线运行。
- APK 使用 captive runtime；Windows ZIP 内含 AIR runtime。安装及运行无需另装 AIR。
- Windows 请先完整解压 ZIP，再从解压文件夹运行 `CapooOriginal.exe`，不要单独移出 EXE。

### Android 签名注意事项

原版签名私钥密码无法取得，因此 v1.0.4 使用新建立的长期签名。证书 SHA-256：

~~~text
806e00840b245c1f6a430e6ae2aae1d064cde8b078bc2ff224f8f5173a8ba1d8
~~~

这个签名与原版及 v1.0.3 不同，Android 会拒绝直接覆盖安装。安装前必须先卸载旧版；Android 卸载会清除该应用的本地排行榜与数据。未来升级必须持续使用这把新私钥。发布 ZIP 不含私钥或密码；请安全备份自己的私钥。

## 正式包验证摘要

| 项目 | 结果 |
| --- | --- |
| Android APK | 41,828,516 bytes；package `air.air.capoo`；versionName `1.0.4`、versionCode `1000004` |
| Android 平台 | target API 36；四种 ABI；launcher icon 已打包；权限数 0 |
| APK 签名 | apksigner 验证通过；签名指纹与本版长期证书一致 |
| Windows | 16,025,680 bytes；含 x64 EXE、Capoo icon 与 AIR runtime |
| 功能验收 | 用户确认测试通过；本次正式版由测试版设置转为 release label 并重新封装 |

完整文件 SHA-256 以 Release 中的 `SHA256SUMS.txt` 为准；构建与验收细节见 [TEST-REPORT.md](TEST-REPORT.md)，版本摘要见 [RELEASE_NOTES-v1.0.4.md](RELEASE_NOTES-v1.0.4.md)。

## 游戏与程序结构

~~~mermaid
flowchart LR
  A[原版 AS3 17 个类] --> B[swf-toolkit 重建]
  C[原版 capoo.swf 与美术] --> B
  B --> D[Android SWF]
  B --> E[Windows SWF]
  D --> F[AIR captive runtime]
  F --> G[Universal APK]
  E --> H[AIR Windows bundle]
  H --> I[CapooOriginal.exe + runtime]
  J[assets/icons] --> G
  J --> H
~~~

## 获取源码与重新构建

源码 ZIP 内包含原始 AS3、Android/Windows 平台副本、图标、SWF 重建脚本、AIR application descriptors、构建脚本和本文档。构建需要 Node.js 18+、锁定版 swf-toolkit、AIR SDK 51.4.1.x、JDK 17 与 Android SDK platform 36。

~~~powershell
npm ci --ignore-scripts
& '.\build\create-signing-key.ps1'
& '.\build\build-release.ps1' -AirSdk 'C:\path\to\AIRSDK_51.4.1' -Jdk 'C:\path\to\jdk-17' -AndroidSdk 'C:\path\to\Android\Sdk'
~~~

新建立的签名不能覆盖既有安装。若需要维持本版升级兼容性，必须保留并使用同一份私钥；私钥与 DPAPI 密码文件都不在公开源码 ZIP 中。

## 源代码范围与权利

原始输入文件 SHA-256：`c7cfac6dbf742d6af3222f48681b6edd091f6ec55709ef8be12cc4f3a803cab7`。本版不打包广告 ANE、不请求网络权限，游戏不需要网络连接。

原作名称、美术、音效、SWF 及其原始 AS3 仍属于原权利人；本项目是非官方保存与兼容性重建，不主张拥有原作。仓库的 MIT 声明仅按其原文适用于先前复活引导层及构建工具，不延伸授权原作素材。详细说明见 [COPYRIGHT.md](COPYRIGHT.md)。

## 支持与贡献

- 报告问题前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并使用 Issue 模板附上平台、版本与复现步骤。
- 安全相关问题请按 [SECURITY.md](SECURITY.md) 处理，不要公开张贴私钥或密码。
- 本项目遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 参考资料

- [AppBrain：Capoo touch 历史版本与上架记录](https://www.appbrain.com/app/capoo-touch/air.capoo)
- [APKCombo：Capoo touch 版本信息](https://apkcombo.com/capoo-touch/air.capoo/)
- [AIR SDK：Android descriptor elements](https://airsdk.dev/docs/building/application-descriptor-files/elements/android)
- [AIR SDK：Windows 安装与构建要求](https://airsdk.dev/docs/basics/install/windows)
