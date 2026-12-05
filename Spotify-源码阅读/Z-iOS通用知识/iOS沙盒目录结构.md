# iOS 沙盒目录结构


## 核心概念

### 沙盒常见目录及用途
- **Bundle Container (`*.app`)**：应用可执行文件与只读资源文件。
- **Data Container**
  - `Documents/`：用户生成的重要数据，会被 iTunes/iCloud 备份。
  - `Library/Preferences/`：`UserDefaults` 对应的 plist 存储位置，会被备份。
  - `Library/Caches/`：缓存数据（如图片、音频缓存），不会被备份，系统空间不足时可能被清理。
  - `tmp/`：临时文件，不会被备份，应用退出或系统清理时可能被删除。

---

## 在本项目中的实际应用
- **源码位置**：
  - `Documents/`：`Spotify/Data/Repository/SPLibraryStore.m:L86-L90`、`L170-L185`（个人曲库与自建歌单）
  - `Library/Preferences/`：`Spotify/Data/Repository/SPHistoryStore.m:L117-L138`（最近播放历史，通过 `NSUserDefaults` 写入）
  - `Library/Caches/`：`Spotify/Player/Cache/SPAudioCacheManager.m:L67-L69`（音频 L2 磁盘缓存 `SPAudioCache/`）
- **缓存目录选择与文件管理方式**：
  - **用户核心资产放 `Documents/`**：`SPLibraryStore` 按账号隔离保存为 `sp_user_library_v2_<scopeKey>.json`，并使用 `[data writeToFile:path atomically:YES]` 原子写入，防止写到一半闪退损坏原文件。
  - **轻量配置/小体量列表放 `UserDefaults`（`Library/Preferences/`）**：`SPHistoryStore` 最多只保留 50 首历史记录，直接用 `YYModel` 转 JSON `NSData` 存进 `NSUserDefaults`（按 `com.dyyxs.spotify.recentTracks.<scopeKey>` 区分账号）。
  - **可再生的多媒体大文件放 `Library/Caches/`**：`SPAudioCacheManager` 将下载的 `.mp3` 与 `manifest.json` 放在 `Caches/SPAudioCache/`，不占用 iCloud 备份额度，即便被系统空间不足清理也可重新拉取。
- **清理/容量控制策略**：
  - `Documents/` 中的个人曲库绝不自动淘汰；
  - `UserDefaults` 播放历史通过 `SPHistoryMaxCount = 50` 截断控制体积；
  - `Caches/` 音频缓存通过 `diskIndexCache`（`SPLRUCache`）按 40 首 / 200MB 上限执行 LRU 淘汰。

---

## 参考资料
- 
