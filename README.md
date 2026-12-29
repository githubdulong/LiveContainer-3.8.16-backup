# LiveContainer 3.8.16 单机版备份

个人备份用。官方 nightly 是移动标签，3.8.16（2026-12-18，commit `8db9124`）已被新版覆盖，Releases 里无此版本。

## 来源说明（provenance）

- 本包**还原自官方 2026-12-18 nightly 二合一原包**（LiveContainer+SideStore.ipa），按官方 `build_github.sh`（commit `8db9124`）逻辑逆向移除 SideStore 部分：去掉 `SideStoreSupport.framework`、SideStoreApp/LiveWidget 及 Info.plist 中 ALTAppGroups / sidestore URL scheme / Intents / Settings 开关，Info.plist、Root.plist 还原为源码原文。
- 验：`CFBundleShortVersionString=3.8.16`、`LCVersionInfo=Release (main/8db9124)`、bundle `com.kdt.livecontainer`，包内无 SideStore/LiveWidget 残留。
- **尺寸与官方单机版 exact 一致：3,073,366 字节。**
- SHA-256 本包：`7d8dae35d638572fa6270314827b555210cc3771a7308d07f6ba8dba9b027b20`
- 官方单机版 SHA-256 记录：`9bdaeed6db06cd4ab1d11e191d96b2b69cc2577fca2b66a57a4ce9b8a718f3b6`，**两者不同**，差异在 zip entry 时间戳/顺序，文件内容为官方同批归档还原。不要当官方原包 hash 核对。
- 上游：https://github.com/LiveContainer/LiveContainer （AGPL-3.0）
