# OC中@synchronized互斥锁机制

> 关联源码笔记：[[SPHistoryStore]]、[[SPLibraryStore]]、[[SPMusicRepository]]

## 核心概念

`@synchronized (obj) { ... }` 是 Objective-C 语言内置的**递归互斥锁（Recursive Mutex）**语法糖，用于保护临界区代码同一时刻仅允许一个线程执行，防止多线程并发读写非线程安全容器（如 `NSMutableArray`、`NSMutableDictionary`）导致数据错乱或崩溃。

- **锁的绑定机制**：以传入对象 `obj` 的内存地址作为唯一标识。底层由 Runtime 的 `objc_sync_enter(obj)` 与 `objc_sync_exit(obj)` 实现，内部通过一张全局 StripedMap（分段哈希表）将对象指针映射到对应的 `recursive_mutex_t` 锁节点。
- **自动加锁与解锁**：编译器会在作用域入口插桩 `objc_sync_enter`，并在所有退出路径（包括正常结束、提前 `return`、抛出异常 `@try/@finally`）自动插入 `objc_sync_exit`，杜绝忘记解锁导致的死锁。
- **递归可重入**：同一线程已持有 `obj` 的锁时，嵌套再次进入 `@synchronized (obj)` 会增加重入计数而直接放行，不会自我死锁。
- **关键坑点**：
  - **`@synchronized (nil)` 静默失效**：传入 `nil` 时 Runtime 直接返回，不会崩溃，但**完全没有加锁效果**。切忌把可能被重新赋值或置 `nil` 的属性作为锁对象（优先锁生命周期稳定的 `self` 或 `readonly` 容器对象）。
  - **锁粒度过大风险**：若把耗时磁盘/网络 IO 或外部回调（如发通知）包在锁内，容易阻塞其他线程甚至因回调重入不同锁引发死锁。

---

## 在本项目中的实际应用

- **源码位置**：
  - `Spotify/Data/Repository/SPHistoryStore.m:L75-L115`（锁 `self` 保护 `tracksStorage` 读写与切号校验）
  - `Spotify/Data/Repository/SPLibraryStore.m:L79-L119`、`L232-L246`（锁 `self` 保护收藏/自建歌单）
  - `Spotify/Data/Repository/SPMusicRepository.m:L89-L91`、`L105-L107`（锁字典本身 `cachedHomeSectionsByCategory`）
- **实现方式与工程选型对比**：
  - **低频业务仓库用 `@synchronized`**：`SPHistoryStore` / `SPLibraryStore` 读写频率低、代码结构简单，优先用 `@synchronized (self)` 换取最高的可读性与安全性；并且**通知广播（`postNotificationName:`）刻意放在 `@synchronized` 作用域之外执行**（如 `SPHistoryStore.m:L98-L102`），避免监听者收到通知后立刻回调读锁引发不必要的锁竞争或跨锁死锁。
  - **高频底层容器用 `os_unfair_lock`**：在 `Spotify/Core/Cache/SPLRUCache.m:L21`、`L45` 中，缓存读写属于极高频热点路径，避开了 `@synchronized` 查哈希表和异常保护的额外开销，改用苹果官方性能最高的非递归轻量锁 `os_unfair_lock`。

---

## 关键问题沉淀

- **Q: 什么时候用 `@synchronized`，什么时候换 `os_unfair_lock` / 串行 GCD 队列？**
  - **低频、图省心、可能需要递归重入** → `@synchronized (self)`；
  - **极高频内存操作、追求极致性能、不递归** → `os_unfair_lock`（如 `SPLRUCache`）；
  - **含耗时磁盘 IO、需要异步排队执行** → 专用串行 `dispatch_queue_t`（如 `SPAudioCacheManager` 的 `ioQueue`）。
