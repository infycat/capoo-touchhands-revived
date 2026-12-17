<h1><img src="assets/icons/192.png" width="48" height="48" align="absmiddle" alt=""> capoo-touchhands-revived</h1>

**繁體中文** · [简体中文](README.zh-CN.md) · [English](README.en.md)

![Android API 23+](https://img.shields.io/badge/Android-API%2023%2B-3DDC84) ![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6) [![Latest release](https://img.shields.io/github/v/release/infycat/capoo-touchhands-revived)](https://github.com/infycat/capoo-touchhands-revived/releases) [![License scope](https://img.shields.io/badge/License-see%20COPYRIGHT.md-lightgrey)](COPYRIGHT.md)

復活已下架的《Capoo touch／Capoo 摸摸手》：以完整原版 ActionScript 3 遊戲邏輯重建，提供可直接安裝的 Android APK 與 Windows x64 版，修復排行榜、成績紀錄與名稱輸入。遊戲離線運行，不要求任何 Android 權限。

> [!IMPORTANT]
> **免責聲明（下載前請先閱讀）**
>
> - 本專案是**非官方**的社群保存與相容性重建，與 Carter Island Studio 無隸屬、背書或合作關係，不是官方新版。
> - 原作名稱、美術、音效、SWF 及其原始 AS3 仍屬原權利人。本專案不主張擁有原作，也不對原作素材授予任何新授權；倉庫的 MIT 聲明**僅**適用於先前 v1.0.3 復活引導層及建置工具，詳見 [COPYRIGHT.md](COPYRIGHT.md) 與 [LICENSE](LICENSE)。
> - 本版使用新簽章，與原版及 v1.0.3 不同，Android 會拒絕直接覆蓋安裝。安裝前必須先卸載舊版，**卸載會清除該 App 的本機排行榜與資料**，請先自行確認。
> - 軟件按「現狀」提供，不作任何保證。只從本倉庫 Releases 下載並核對 SHA-256；重新發佈或製作衍生版本前，請先確認原權利人的條款。權利人如有疑問，請透過 Issue 聯絡。

## 系統需求

| 平台 | 需求 | 說明 |
| --- | --- | --- |
| Android | API 23（Android 6.0）或以上 | 通用 APK，含 ARM64、ARMv7、x86、x86_64 四種 ABI 與 AIR captive runtime，不需另裝 AIR |
| Windows | Windows x64 | ZIP 內含 AIR runtime，解壓後執行 `CapooOriginal.exe`，不需另裝 AIR |
| 網絡 | 不需要 | 遊戲離線運行，Android manifest 未要求任何權限 |
| 重新建置 | Node.js 18+、AIR SDK 51.4.1.x、JDK 17、Android SDK platform 36 | 見「取得源碼與重新建置」 |

## 快速開始

1. 下載對應平台的正式包（見下表），並用 `SHA256SUMS.txt` 核對檔案完整性。
2. **Android**：如裝置已有原版或 v1.0.3，先卸載舊版（會清除本機排行榜），再安裝 `CapooOriginal-v1.0.4-universal.apk`。
3. **Windows**：完整解壓 ZIP，再從解壓資料夾執行 `CapooOriginal.exe`，不要單獨移出 EXE。
4. 進入遊戲後，左右各三區共六個拍手區，依節奏拍中正確位置得分；Windows 版以滑鼠點擊代替觸控，玩法函式相同。
5. 結算後可輸入名稱，本機排行榜保存前五名（SQLite，資料只保存在本機）。

## 直接下載

所有正式成品均附在 GitHub Release，請優先使用下列連結：

| 平台 | 下載資源 | 說明 |
| --- | --- | --- |
| Android | [CapooOriginal-v1.0.4-universal.apk](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-universal.apk) | 通用 APK，含 AIR runtime |
| Windows x64 | [CapooOriginal-v1.0.4-win-x64.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-win-x64.zip) | 解壓後執行 CapooOriginal.exe；ZIP 內含 AIR runtime |
| 完整源碼 | [CapooOriginalSource-v1.0.4.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginalSource-v1.0.4.zip) | 原始 AS3、平台適配、圖示、建置腳本與文件 |
| 校驗檔 | [SHA256SUMS.txt](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/SHA256SUMS.txt) | 驗證 APK、Windows 套件與源碼 ZIP |

Release 頁面：[v1.0.4 全部資源與發佈說明](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.4)

## 為什麼重建

《Capoo touch／Capoo 摸摸手》是 Carter Island Studio 推出的舊版 Android 小遊戲。歷史應用目錄記錄的官方包名為 `air.capoo`、最終可查版本為 1.0.1，並記錄 2018 年下架。這些是第三方歷史目錄資料，並非工作室的停運公告：[AppBrain 版本記錄](https://www.appbrain.com/app/capoo-touch/air.capoo)、[APKCombo 版本記錄](https://apkcombo.com/capoo-touch/air.capoo/)。

原版建立於舊版 Adobe AIR 與當年的 Android 相容環境；隨 Android 系統、處理器架構與 runtime 政策演進，部分新裝置會遇到無法安裝或啟動的情況。本專案重新整理原始 AS3 與 SWF 資源，使用 AIR captive runtime 打包，讓 runtime 隨 APK 或 Windows 套件一起提供。Android 發佈包設定 target API 36，包含 ARM64、ARMv7、x86 與 x86_64。

## v1.0.3 與 v1.0.4 的關係

v1.0.3 是早期復活版：保留原遊戲 SWF，透過小型 AS3 引導層修補排行榜與結算輸入流程。它的原始碼、README、標籤及 APK Release 均保留，請見 [v1.0.3 原始文件](https://github.com/infycat/capoo-touchhands-revived/blob/v1.0.3/README.md) 與 [v1.0.3 APK 發佈頁](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.3)。

v1.0.4 是獨立的新一代版本：以完整原版 AS3 遊戲程式碼重建時間軸與玩法流程，不以 v1.0.3 引導層代替遊戲本體。手機版使用原本六區 TouchEvent；Windows 版只加入滑鼠事件轉接，最後仍呼叫相同六個玩法處理器。動畫、關卡節奏、計分、連擊、計時、結算與本機排行榜均保留。

## 玩法資料分析

以下數值直接依發布用 AS3 流程整理，描述遊戲既有機制，並非遙測或玩家行為統計。

| 資料項目 | 原版程式邏輯 |
| --- | --- |
| 輸入區 | 左右各三區，共六個拍手區；手機觸控與 Windows 滑鼠共用相同玩法函式 |
| 回合計時 | 起始 100 個 100 ms 計時刻度；有效命中依進度補回 1–2 個刻度 |
| 連擊階段 | 命中數達 20、50 時切換連擊階段；內部加分值依階段設為 51、203、302 |
| 背景進度 | 命中數達 50、100、200 會推進對應背景狀態 |
| 結算與排名 | 排行榜保存前五名；SQLite 的 `gamed` 表包含五組名字／分數欄位，資料保存在本機 |
| 顯示分數 | 結算顯示命中數；內部 score 另供經驗值與進度計算 |

完整處理流程、原始類別對照與測試證據見源碼 ZIP 內的 `docs/ARCHITECTURE.md` 與 `TEST-REPORT.md`。

## 安裝與身分資訊

- Android application ID：`air.air.capoo`；descriptor id 為 `air.capoo`。
- 版本：`1.0.4`，versionCode `1000004`；最低 Android API 23、target API 36。
- APK 包含 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 四種 ABI。
- Android manifest 未要求任何權限；遊戲流程離線運行。
- APK 使用 captive runtime；Windows ZIP 內含 AIR runtime。安裝及執行不需要另裝 AIR。
- Windows 請先完整解壓 ZIP，再從解壓資料夾執行 `CapooOriginal.exe`，不要單獨移出 EXE。

### Android 簽章注意事項

原版簽章私鑰密碼無法取得，因此 v1.0.4 使用新建立的長期簽章。證書 SHA-256：

~~~text
806e00840b245c1f6a430e6ae2aae1d064cde8b078bc2ff224f8f5173a8ba1d8
~~~

這個簽章與原版及 v1.0.3 不同，Android 會拒絕直接覆蓋安裝。安裝前必須先卸載舊版；Android 卸載會清除該 App 的本機排行榜與資料。未來升級必須持續使用這把新私鑰。發佈 ZIP 不含私鑰或密碼；請安全備份自己的私鑰。

## 正式包驗證摘要

| 項目 | 結果 |
| --- | --- |
| Android APK | 41,828,516 bytes；package `air.air.capoo`；versionName `1.0.4`、versionCode `1000004` |
| Android 平台 | target API 36；四種 ABI；launcher icon 已打包；權限數 0 |
| APK 簽章 | apksigner 驗證通過；簽章指紋與本版長期憑證一致 |
| Windows | 16,025,680 bytes；含 x64 EXE、Capoo icon 與 AIR runtime |
| 功能驗收 | 使用者確認測試通過；本次正式版由測試版設定轉為 release label 並重新封裝 |

完整檔案 SHA-256 以 Release 中的 `SHA256SUMS.txt` 為準；建置與驗收細節見 [TEST-REPORT.md](TEST-REPORT.md)，版本摘要見 [RELEASE_NOTES-v1.0.4.md](RELEASE_NOTES-v1.0.4.md)。

## 遊戲與程式結構

~~~mermaid
flowchart LR
  A[原版 AS3 17 個類別] --> B[swf-toolkit 重建]
  C[原版 capoo.swf 與美術] --> B
  B --> D[Android SWF]
  B --> E[Windows SWF]
  D --> F[AIR captive runtime]
  F --> G[Universal APK]
  E --> H[AIR Windows bundle]
  H --> I[CapooOriginal.exe + runtime]
  J[assets/icons] --> G
  J --> H
~~~

## 取得源碼與重新建置

源碼 ZIP 內包含原始 AS3、Android/Windows 平台副本、圖示、SWF 重建腳本、AIR application descriptors、建置腳本和本文件。建置需要 Node.js 18+、鎖定版 swf-toolkit、AIR SDK 51.4.1.x、JDK 17 與 Android SDK platform 36。

~~~powershell
npm ci --ignore-scripts
& '.\build\create-signing-key.ps1'
& '.\build\build-release.ps1' -AirSdk 'C:\path\to\AIRSDK_51.4.1' -Jdk 'C:\path\to\jdk-17' -AndroidSdk 'C:\path\to\Android\Sdk'
~~~

新建立的簽章不能覆蓋既有安裝。若需要維持本版升級相容性，必須保留並使用同一份私鑰；私鑰與 DPAPI 密碼檔都不在公開源碼 ZIP 中。

## 原始碼範圍與權利

原始輸入檔 SHA-256：`c7cfac6dbf742d6af3222f48681b6edd091f6ec55709ef8be12cc4f3a803cab7`。本版不打包廣告 ANE、不請求網路權限，遊戲不需要網路連線。

原作名稱、美術、音效、SWF 及其原始 AS3 仍屬原權利人；本專案是非官方保存與相容性重建，不主張擁有原作。倉庫的 MIT 聲明僅依其原文適用於先前復活引導層及建置工具，不延伸授權原作素材。詳細說明見 [COPYRIGHT.md](COPYRIGHT.md)。

## 支援與貢獻

- 回報問題前請先閱讀 [CONTRIBUTING.md](CONTRIBUTING.md)，並使用 Issue 模板附上平台、版本與重現步驟。
- 安全相關問題請按 [SECURITY.md](SECURITY.md) 處理，不要公開張貼私鑰或密碼。
- 本專案遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 參考資料

- [AppBrain：Capoo touch 歷史版本與上架記錄](https://www.appbrain.com/app/capoo-touch/air.capoo)
- [APKCombo：Capoo touch 版本資訊](https://apkcombo.com/capoo-touch/air.capoo/)
- [AIR SDK：Android descriptor elements](https://airsdk.dev/docs/building/application-descriptor-files/elements/android)
- [AIR SDK：Windows 安裝與建置需求](https://airsdk.dev/docs/basics/install/windows)
