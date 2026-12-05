# NSPointerArray与弱引用多播观察者

> 关联源码笔记：[[SPPlayerService]]

## 核心概念

在 iOS 中实现**多播代理 / 观察者模式（1 对多通知）**时，若被观察者是长生命周期对象（如全局单例），绝不能用普通 `NSMutableArray` 保存观察者——因为标准集合对元素持有**强引用（`strong`）**，一旦页面遗漏 `removeObserver:` 就会永久内存泄漏。

Foundation 提供了三个支持弱引用（`weak`）语义的集合容器：
- **`NSPointerArray`**（弱引用版 `NSMutableArray`）：**有序**、允许重复、允许存 `NULL`；元素被 ARC 释放后自动归零为 `NULL`。
- **`NSHashTable`**（弱引用版 `NSMutableSet`）：无序、自动去重，适合不关心通知顺序的多播观察者。
- **`NSMapTable`**（弱引用版 `NSMutableDictionary`）：Key 或 Value 均可独立指定强/弱引用。

### `NSPointerArray` 核心用法
其底层接口操作的是 C 指针 `void *`，在 ARC 下存取 OC 对象需使用 `(__bridge void *)` / `(__bridge id)`（仅类型桥接，不改变引用计数）：
1. **创建**：`[NSPointerArray weakObjectsPointerArray]`
2. **添加**：`[array addPointer:(__bridge void *)obj]`（不自动去重）
3. **查找与删除**：无 `removeObject:`，需按索引遍历比较 `[array pointerAtIndex:i] == (__bridge void *)obj` 后调用 `[array removePointerAtIndex:i]`
4. **安全遍历**：优先使用 `[array allObjects]` 获取**自动过滤 `NULL` 的普通 `NSArray` 快照**，避免遍历期间回调中增删观察者引发崩溃
5. **清理空洞（必踩大坑）**：
   ```objc
   [array addPointer:NULL]; // 强制置位内部 needsCompaction = YES
   [array compact];         // 真正清除所有已释放对象留下的 NULL 空位
   ```

---

## 在本项目中的实际应用

- **源码位置**：`Spotify/Player/SPPlayerService.m:L54`、`L74-L113`
- **实现方式**：
  - `SPPlayerService` 单例内部用 `[NSPointerArray weakObjectsPointerArray]` 持有所有遵循 `<SPPlayerObserver>` 的页面（MiniPlayer、全屏播放页、歌单详情页等），保证**按注册顺序通知**且**页面销毁后自动弱引用置空、零内存泄漏**。
  - 每次 `addObserver:` / `removeObserver:` / `notify:` 均先调用 `compactObservers`（`addPointer:NULL` + `compact`）清理死指针。
  - `notify:` 广播时先用 `NSArray *snapshot = [self.observers allObjects];` 生成强引用快照再循环 `performSelector:`，防止通知回调过程中动态注册/注销观察者导致枚举变异崩溃（Mutation While Enumerating）。
- **关键注意事项**：
  - **Foundation `compact` 历史 Bug**：对象因 ARC 释放变为 `NULL` 时，系统不会将 `NSPointerArray` 内部脏标记 `needsCompaction` 设为 `YES`，直接调 `[array compact]` 会被静默跳过；必须先手动 `addPointer:NULL` 触发脏标记后再 `compact`。
  - **`count` 包含 `NULL`**：`array.count` 会把未清理的 `NULL` 算在内；要获取真实存活对象数，应先 `compact` 或读取 `array.allObjects.count`。

---

## 关键问题沉淀

- **Q: 既然 `NSPointerArray` 有 `compact` 坑且不自动去重，为什么不用 `NSHashTable`？**
  - 当业务需要**严格保证观察者的通知顺序**（先注册先收到回调）时选 `NSPointerArray`；若不关心回调顺序、只想省去手动去重和 `compact` 坑，则 `[NSHashTable weakObjectsHashTable]` 更简洁。
