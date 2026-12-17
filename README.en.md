# <img src="assets/icons/192.png" width="72" height="72" alt=""> capoo-touchhands-revived | Capoo Touch Hands: Original Gameplay Preservation Edition

[繁體中文](README.md) · [简体中文](README.zh-CN.md) · **English**

![Android API 23+](https://img.shields.io/badge/Android-API%2023%2B-3DDC84) ![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6) [![Latest release](https://img.shields.io/github/v/release/infycat/capoo-touchhands-revived)](https://github.com/infycat/capoo-touchhands-revived/releases) [![License scope](https://img.shields.io/badge/License-see%20COPYRIGHT.md-lightgrey)](COPYRIGHT.md)

Reviving the delisted *Capoo touch / Capoo 摸摸手*: rebuilt with the complete original ActionScript 3 game logic, with a ready-to-install Android APK and a Windows x64 edition, fixing the leaderboard, score records, and name entry. The game runs offline and requests no Android permissions.

> [!IMPORTANT]
> **Disclaimer (please read before downloading)**
>
> - This project is an **unofficial** community preservation and compatibility rebuild. It has no affiliation with, endorsement by, or partnership with Carter Island Studio, and it is not an official new version.
> - The original work's name, artwork, sound effects, SWF, and its original AS3 remain the property of the original rights holders. This project does not claim ownership of the original work and grants no new license to the original materials; the repository's MIT statement applies **only** to the earlier v1.0.3 revival shim and build tooling. See [COPYRIGHT.md](COPYRIGHT.md) and [LICENSE](LICENSE) for details.
> - This edition uses a new signing key, different from both the original and v1.0.3, so Android will refuse to install it directly over an existing installation. You must uninstall the old version before installing, and **uninstalling will clear that app's local leaderboard and data**, so please check first.
> - The software is provided "as is", without any warranty. Download only from this repository's Releases and verify the SHA-256; before redistributing or creating a derivative version, confirm the original rights holders' terms. Rights holders with questions may contact us via an Issue.

## System Requirements

| Platform | Requirement | Notes |
| --- | --- | --- |
| Android | API 23 (Android 6.0) or above | Universal APK containing four ABIs — ARM64, ARMv7, x86, and x86_64 — and the AIR captive runtime; no separate AIR installation needed |
| Windows | Windows x64 | The ZIP includes the AIR runtime; extract it and run `CapooOriginal.exe`; no separate AIR installation needed |
| Network | Not required | The game runs offline, and the Android manifest requests no permissions |
| Rebuilding | Node.js 18+, AIR SDK 51.4.1.x, JDK 17, Android SDK platform 36 | See "Getting the Source and Rebuilding" |

## Quick Start

1. Download the release package for your platform (see the table below) and verify the file's integrity with `SHA256SUMS.txt`.
2. **Android**: If the original or v1.0.3 is already on the device, uninstall the old version first (this clears the local leaderboard), then install `CapooOriginal-v1.0.4-universal.apk`.
3. **Windows**: Extract the ZIP in full, then run `CapooOriginal.exe` from the extracted folder; do not move the EXE out on its own.
4. In the game there are six clapping zones, three on each side; clap the correct position in time with the rhythm to score. The Windows edition uses mouse clicks instead of touch, with the same gameplay functions.
5. After the results screen you can enter a name; the local leaderboard keeps the top five (SQLite, with data stored only on the device).

## Direct Downloads

All official builds are attached to the GitHub Release; please use the links below first:

| Platform | Download | Notes |
| --- | --- | --- |
| Android | [CapooOriginal-v1.0.4-universal.apk](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-universal.apk) | Universal APK, includes the AIR runtime |
| Windows x64 | [CapooOriginal-v1.0.4-win-x64.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginal-v1.0.4-win-x64.zip) | Extract and run CapooOriginal.exe; the ZIP includes the AIR runtime |
| Full source | [CapooOriginalSource-v1.0.4.zip](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/CapooOriginalSource-v1.0.4.zip) | Original AS3, platform adaptations, icons, build scripts, and documentation |
| Checksums | [SHA256SUMS.txt](https://github.com/infycat/capoo-touchhands-revived/releases/download/v1.0.4/SHA256SUMS.txt) | Verify the APK, Windows package, and source ZIP |

Release page: [v1.0.4 all assets and release notes](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.4)

## Why Rebuild It

*Capoo touch / Capoo 摸摸手* is an old Android mini-game released by Carter Island Studio. Historical app catalogues record the official package name as `air.capoo`, the last verifiable version as 1.0.1, and its delisting in 2018. These are third-party historical catalogue records, not a shutdown announcement from the studio: [AppBrain version history](https://www.appbrain.com/app/capoo-touch/air.capoo), [APKCombo version history](https://apkcombo.com/capoo-touch/air.capoo/).

The original was built on an old version of Adobe AIR and the Android compatibility environment of its time; as the Android system, processor architectures, and runtime policies evolved, some newer devices could no longer install or launch it. This project reorganizes the original AS3 and SWF resources and packages them with the AIR captive runtime, so the runtime is supplied with the APK or Windows package. The Android release package targets API 36 and includes ARM64, ARMv7, x86, and x86_64.

## The Relationship Between v1.0.3 and v1.0.4

v1.0.3 is the early revival edition: it kept the original game SWF and patched the leaderboard and results-entry flow through a small AS3 shim. Its source code, README, tags, and APK Release are all preserved; see the [v1.0.3 original documentation](https://github.com/infycat/capoo-touchhands-revived/blob/v1.0.3/README.md) and the [v1.0.3 APK release page](https://github.com/infycat/capoo-touchhands-revived/releases/tag/v1.0.3).

v1.0.4 is an independent new-generation edition: it rebuilds the timeline and gameplay flow from the complete original AS3 game code, rather than using the v1.0.3 shim in place of the game itself. The mobile edition uses the original six-zone TouchEvent; the Windows edition only adds a mouse-event adapter, which ultimately calls the same six gameplay handlers. The animation, level rhythm, scoring, combos, timing, results, and local leaderboard are all preserved.

## Gameplay Data Analysis

The values below are compiled directly from the release AS3 flow and describe the game's existing mechanics; they are not telemetry or player-behaviour statistics.

| Data item | Original program logic |
| --- | --- |
| Input zones | Three zones on each side, six clapping zones in total; mobile touch and Windows mouse share the same gameplay functions |
| Round timer | Starts at 100 ticks of 100 ms; a valid hit restores 1–2 ticks depending on progress |
| Combo stages | The combo stage changes at 20 and 50 hits; the internal bonus values by stage are 51, 203, and 302 |
| Background progress | Reaching 50, 100, and 200 hits advances the corresponding background state |
| Results and ranking | The leaderboard keeps the top five; SQLite's `gamed` table contains five name/score field pairs, stored locally |
| Displayed score | The results screen shows the hit count; the internal score is used separately for experience and progress calculations |

For the complete processing flow, original class mapping, and test evidence, see `docs/ARCHITECTURE.md` and `TEST-REPORT.md` inside the source ZIP.

## Installation and Identity Information

- Android application ID: `air.air.capoo`; descriptor id: `air.capoo`.
- Version: `1.0.4`, versionCode `1000004`; minimum Android API 23, target API 36.
- The APK contains four ABIs: `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`.
- The Android manifest requests no permissions; the game flow runs offline.
- The APK uses the captive runtime; the Windows ZIP includes the AIR runtime. Installing and running do not require a separate AIR installation.
- On Windows, extract the ZIP in full first, then run `CapooOriginal.exe` from the extracted folder; do not move the EXE out on its own.

### Android Signing Notes

The password for the original signing private key could not be obtained, so v1.0.4 uses a newly created long-term signing key. Certificate SHA-256:

~~~text
806e00840b245c1f6a430e6ae2aae1d064cde8b078bc2ff224f8f5173a8ba1d8
~~~

This signing key differs from both the original and v1.0.3, so Android will refuse to install it directly over an existing installation. You must uninstall the old version before installing; uninstalling on Android clears that app's local leaderboard and data. Future upgrades must continue to use this new private key. The release ZIP contains no private key or password; back up your own private key securely.

## Release Package Verification Summary

| Item | Result |
| --- | --- |
| Android APK | 41,828,516 bytes; package `air.air.capoo`; versionName `1.0.4`, versionCode `1000004` |
| Android platform | Target API 36; four ABIs; launcher icon packaged; permission count 0 |
| APK signing | apksigner verification passed; the signing fingerprint matches this edition's long-term certificate |
| Windows | 16,025,680 bytes; includes the x64 EXE, Capoo icon, and AIR runtime |
| Functional acceptance | The user confirmed testing passed; this official release was switched from the test configuration to the release label and repackaged |

For the full file SHA-256 values, see `SHA256SUMS.txt` in the Release; for build and acceptance details, see [TEST-REPORT.md](TEST-REPORT.md), and for the version summary, see [RELEASE_NOTES-v1.0.4.md](RELEASE_NOTES-v1.0.4.md).

## Game and Program Structure

~~~mermaid
flowchart LR
  A[Original AS3, 17 classes] --> B[swf-toolkit rebuild]
  C[Original capoo.swf and artwork] --> B
  B --> D[Android SWF]
  B --> E[Windows SWF]
  D --> F[AIR captive runtime]
  F --> G[Universal APK]
  E --> H[AIR Windows bundle]
  H --> I[CapooOriginal.exe + runtime]
  J[assets/icons] --> G
  J --> H
~~~

## Getting the Source and Rebuilding

The source ZIP contains the original AS3, the Android/Windows platform copies, icons, SWF rebuild scripts, AIR application descriptors, build scripts, and this document. Building requires Node.js 18+, the pinned swf-toolkit, AIR SDK 51.4.1.x, JDK 17, and Android SDK platform 36.

~~~powershell
npm ci --ignore-scripts
& '.\build\create-signing-key.ps1'
& '.\build\build-release.ps1' -AirSdk 'C:\path\to\AIRSDK_51.4.1' -Jdk 'C:\path\to\jdk-17' -AndroidSdk 'C:\path\to\Android\Sdk'
~~~

A newly created signing key cannot overwrite an existing installation. To maintain upgrade compatibility with this edition, you must keep and use the same private key; neither the private key nor the DPAPI password file is included in the public source ZIP.

## Source Scope and Rights

Original input file SHA-256: `c7cfac6dbf742d6af3222f48681b6edd091f6ec55709ef8be12cc4f3a803cab7`. This edition packages no advertising ANE and requests no network permission; the game needs no network connection.

The original work's name, artwork, sound effects, SWF, and its original AS3 remain the property of the original rights holders; this project is an unofficial preservation and compatibility rebuild and does not claim ownership of the original work. The repository's MIT statement applies, as written, only to the earlier revival shim and build tooling, and does not extend any license to the original materials. See [COPYRIGHT.md](COPYRIGHT.md) for details.

## Support and Contributing

- Before reporting an issue, please read [CONTRIBUTING.md](CONTRIBUTING.md) and use the Issue template to include your platform, version, and steps to reproduce.
- For security-related issues, follow [SECURITY.md](SECURITY.md); do not publicly post private keys or passwords.
- This project follows the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## References

- [AppBrain: Capoo touch historical versions and listing records](https://www.appbrain.com/app/capoo-touch/air.capoo)
- [APKCombo: Capoo touch version information](https://apkcombo.com/capoo-touch/air.capoo/)
- [AIR SDK: Android descriptor elements](https://airsdk.dev/docs/building/application-descriptor-files/elements/android)
- [AIR SDK: Windows installation and build requirements](https://airsdk.dev/docs/basics/install/windows)
