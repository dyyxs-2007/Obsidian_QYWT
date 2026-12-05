# SPPlayerService

> 源码：`Spotify/Player/SPPlayerService.h` / `SPPlayerService.m`
> 阶段：阶段三 · 数据与播放心脏

## 核心笔记

### 统一总控切歌入口与懒加载分流（`startCurrentTrackWithAutoPlay:`）
- **结论**：`startCurrentTrackWithAutoPlay:` 是播放器所有“换歌/播歌/预置队列/重试”指令的**唯一收口方法**；通过 `autoPlay` 布尔值拆分出“仅上屏待机（`NO`，懒加载）”和“真正解析音频并出声（`YES`）”两段流水线。
- **代码定位**：`SPPlayerService.m:L371-L427`、`L147`、`L193`、`L204-L207`
- **要点**：
  - **公共前半段（`YES`/`NO` 都执行）**：自增 `loadTicket` 作废在途旧请求、暂停旧歌、置 `currentTrackLoadedInEngine = NO`，并广播 `playerDidChangeTrack:` 让 UI（MiniPlayer / 播放页）立刻切换封面和歌名。
  - **`autoPlay:NO`（懒加载待机）**：在此提前 `return`，仅置为 `Paused` 并更新锁屏信息，**不发网络请求、不激活音频会话、不外放**。仅用于两处：① 启动恢复队列 `prepareTracks:`；② 空队列时插队 `insertNextTrack:`。待用户真正点击 `play` 时，因检测到 `currentTrackLoadedInEngine == NO`，会自动补调 `startCurrentTrackWithAutoPlay:YES` 启动真实加载。
  - **`autoPlay:YES`（全链路播放）**：申请后台过渡保活任务 → 激活 `AVAudioSession` → 调 `SPAudioCacheManager` 解析 `AVURLAsset` → 校验 `ticket == weakSelf.loadTicket` 防快速连切串音 → 喂给 `engine` 播放 → 记历史并预加载上下首。
  - **`loadTicket` 令牌防异步竞态**：播歌底层 `resolvePlayableAssetForTrack:` 可能需要异步发网络请求拿真实音频 URL；每次切歌（含 `autoPlay:NO`）、加载中途点 `pause`（`L215`）或 `resetToEmptyState`（`L339`）均令 `loadTicket += 1`，使所有仍在途的旧回调在 `if (ticket != weakSelf.loadTicket) return;` 处自动作废，杜绝快速连切串音或“点了暂停 2 秒后又自己响起来”。
