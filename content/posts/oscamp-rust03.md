---
title: "OSCamp-Rust基础3: 并发同步原语"
date: '2026-11-24T13:22:51+08:00'
draft: true
tags: [并发, 原子操作, 内存序, 自旋锁, 读写锁]
categories: [Rust, 开源操作系统训练营]
---

在操作系统内核与并发编程中，"如何让多个线程安全地共享数据"是绕不开的核心命题。Rust 标准库提供了 `Mutex`、`RwLock`、`Atomic` 等成熟工具，但在 `no_std` 的内核环境里，这些设施往往要么不可用，要么需要你自己实现。

本文围绕 oscamp 训练营 `03_os_concurrency` 目录下的五个练习，完整梳理从**原子操作**到**读写锁**的演进链路：每一个练习都在补上一个练习的短板——原子计数器解决"无锁计数"，内存序解决"多变量可见性"，自旋锁解决"锁住整块数据"，RAII Guard 解决"忘记解锁"，读写锁解决"读多写少的性能浪费"。每个练习都给出核心知识点、完整实现与工程边界说明。

## 一、知识地图：五个练习的能力递进

| 练习 | 解决的问题 | 核心机制 |
|---|---|---|
| `01_atomic_counter` | 多线程如何安全地改一个数（不用锁） | `fetch_add` / `compare_exchange` + CAS 循环 |
| `02_atomic_ordering` | 光有原子不够，还要控制可见性与顺序 | Release–Acquire 配对、`SeqCst` |
| `03_spinlock` | 很多数据不是一个数，要"锁住整块数据" | `AtomicBool` + `UnsafeCell` + 忙等 |
| `04_spinlock_guard` | 手动 `lock/unlock` 会忘、panic 时不释放 | RAII：`Deref` / `DerefMut` / `Drop` |
| `05_rwlock` | 读多写少时独占锁太浪费 | 单个 `AtomicU32` 位图 + 写者优先 |

这条链路的内在逻辑是：

```text
原子值 → 可见性 → 锁住数据 → 自动释放 → 并发策略
```

前两个练习打磨"原子操作"本身，后三个练习把它包装成 progressively 更强的数据结构。

## 二、原子计数器：CAS 与无锁计数

### 知识点 1：`fetch_add` 返回的是旧值

`fetch_add(1, Ordering::Relaxed)` 是原子读-改-写操作，返回的是 **incremented 之前**的值。这正好满足题目"returns the value before increment"的要求。

为什么这里用 `Relaxed` 就够？因为这个计数器**没有保护任何其它数据**——它本身就是全部状态，不存在"看到新计数却看到旧数据"的问题。原子性保证了 10 个线程各加 1000 次后结果必然是 10000，而不需要任何顺序约束。

### 知识点 2：CAS 是所有无锁算法的基石

`compare_exchange(expected, new, success_order, failure_order)` 的语义是：

- 若当前值等于 `expected`，原子地写入 `new`，返回 `Ok(旧值)`。
- 否则不修改，返回 `Err(实际当前值)`。

它的返回值 `Result<u64, u64>` 与题目接口完全对齐：成功返回 `Ok(expected)`，失败返回 `Err(actual)`。

**关键约束**：失败序绝不能是 `Release` 或 `AcqRel`。失败时根本没有写入，用 Release 语义是错的，标准库会 panic。合法选择是 `Acquire`、`Relaxed` 或 `SeqCst`。

### 知识点 3：CAS 循环（Compare-And-Swap loop）

`fetch_multiply` 无法用单条原子指令完成，必须用循环：

```text
读取当前值 current → 计算新值 new → CAS(current, new)
    ├─ 成功 → 返回旧值
    └─ 失败 → 有人抢先改了值，用新的 current 重试
```

注意用 `wrapping_mul` 而非 `*`：debug 模式下 `u64` 乘法溢出会 panic，而题目未规定溢出行为。

### 完整实现

```rust
use std::sync::atomic::{AtomicU64, Ordering};

pub struct AtomicCounter {
    value: AtomicU64,
}

impl AtomicCounter {
    pub const fn new(init: u64) -> Self {
        Self {
            value: AtomicU64::new(init),
        }
    }

    /// 原子加一，返回增加前的值
    pub fn increment(&self) -> u64 {
        self.value.fetch_add(1, Ordering::Relaxed)
    }

    /// 原子减一，返回减少前的值
    pub fn decrement(&self) -> u64 {
        self.value.fetch_sub(1, Ordering::Relaxed)
    }

    pub fn get(&self) -> u64 {
        self.value.load(Ordering::Relaxed)
    }

    /// CAS：成功返回 Ok(旧值)，失败返回 Err(实际当前值)
    pub fn compare_and_swap(&self, expected: u64, new_val: u64) -> Result<u64, u64> {
        self.value.compare_exchange(
            expected,
            new_val,
            Ordering::AcqRel,   // 成功：读写双向屏障
            Ordering::Acquire,  // 失败：只需读屏障
        )
    }

    /// 用 CAS 循环实现原子乘法，返回乘法前的值
    pub fn fetch_multiply(&self, multiplier: u64) -> u64 {
        loop {
            let current = self.value.load(Ordering::Relaxed);
            let new = current.wrapping_mul(multiplier);
            match self.compare_and_swap(current, new) {
                Ok(old) => return old,   // CAS 成功，old 即乘法前的值
                Err(_) => continue,      // 被抢先，重试
            }
        }
    }
}
```

## 三、内存序：Release–Acquire 配对

### 知识点 1：为什么需要 Ordering

编译器和 CPU 都会重排指令。单线程里看不出问题（结果不变），但多线程里，线程 A 的"写 data、写 ready"若被重排成"写 ready、写 data"，线程 B 就可能看到 `ready == true` 却读到旧的 data。

`Ordering` 就是程序员告诉编译器/CPU："这里的顺序不能乱动。"

### 知识点 2：五种 Ordering 的心智模型

| Ordering | 直觉 | 典型场景 |
|---|---|---|
| `Relaxed` | 只保证原子性，不约束顺序 | 独立计数器（练习一） |
| `Release` | 用于写：我之前的写入必须先于我落盘 | 发布数据（`ready = true`） |
| `Acquire` | 用于读：我之后的读写不能跑到我前面 | 消费数据（等 `ready`） |
| `AcqRel` | 读写双向屏障 | CAS 成功分支 |
| `SeqCst` | 以上全部 + 全局单一顺序 | 强一致性初始化 |

### 知识点 3：Release–Acquire 配对

单独的 Release 或 Acquire 意义有限，**配对才有意义**：

> 当线程 B 用 Acquire 读到了线程 A 用 Release 写的值，就建立 happens-before 关系——A 在 Release 之前的所有写入，对 B 在 Acquire 之后的读取全部可见。

```text
线程 A                          线程 B
data.store(42, Relaxed)
ready.store(true, Release) ──配对──▶ while !ready.load(Acquire) { spin_loop() }
                                    data.load(Relaxed)  // 必定看到 42
```

**最反直觉的一点**：`data` 本身用 `Relaxed` 就够了。可见性不是 data 自己提供的，而是靠 `ready` 上的配对传递过来的。把 data 改成 Release/Acquire 是多余的。

### 知识点 4：OnceCell 用 CAS 抢唯一初始化权

`compare_exchange(false, true, SeqCst, SeqCst)` 保证 10 个并发线程里只有一个能成功，因此 `test_once_cell_concurrent` 中恰好一个 `true`。

### 完整实现

```rust
use std::sync::atomic::{AtomicBool, AtomicU32, Ordering};

/// 用 Release-Acquire 在两个线程间安全传递数据
pub struct FlagChannel {
    data: AtomicU32,
    ready: AtomicBool,
}

impl FlagChannel {
    pub const fn new() -> Self {
        Self {
            data: AtomicU32::new(0),
            ready: AtomicBool::new(false),
        }
    }

    /// 先写数据，再以 Release 发布
    pub fn produce(&self, value: u32) {
        self.data.store(value, Ordering::Relaxed);
        self.ready.store(true, Ordering::Release);
    }

    /// 以 Acquire 等待发布，再读取数据
    pub fn consume(&self) -> u32 {
        while !self.ready.load(Ordering::Acquire) {
            core::hint::spin_loop();
        }
        self.data.load(Ordering::Relaxed)
    }

    pub fn reset(&self) {
        self.ready.store(false, Ordering::Relaxed);
        self.data.store(0, Ordering::Relaxed);
    }
}

/// 用 SeqCst 保证只初始化一次
pub struct OnceCell {
    initialized: AtomicBool,
    value: AtomicU32,
}

impl OnceCell {
    pub const fn new() -> Self {
        Self {
            initialized: AtomicBool::new(false),
            value: AtomicU32::new(0),
        }
    }

    pub fn init(&self, val: u32) -> bool {
        if self
            .initialized
            .compare_exchange(false, true, Ordering::SeqCst, Ordering::SeqCst)
            .is_ok()
        {
            self.value.store(val, Ordering::SeqCst);
            true
        } else {
            false
        }
    }

    pub fn get(&self) -> Option<u32> {
        if self.initialized.load(Ordering::SeqCst) {
            Some(self.value.load(Ordering::SeqCst))
        } else {
            None
        }
    }
}
```

> **工程边界**：上面 `init` 是先 CAS 置位、再写 value，理论上存在"看到 initialized=true 但 value 还是 0"的短暂窗口。测试之所以能过，是因为它们都在所有线程 join 之后才 `get()`。真正的 `std::sync::OnceLock` 用三态状态机（未完成/进行中/完成）消除这个窗口。

## 四、自旋锁：把 CAS 变成锁

### 知识点 1：`UnsafeCell` 是内部可变性的唯一源头

`lock(&self)` 是共享引用方法，却要返回 `&mut T`。按常规借用规则这是非法的——除非用 `UnsafeCell`。它告诉编译器："这个字段允许通过共享引用修改，由程序员自己保证不会同时有其它访问。" `self.data.get()` 返回 `*mut T`，再 `unsafe { &mut *... }` 转成可变引用。

### 知识点 2：两个 `unsafe impl` 是安全契约

```rust
unsafe impl<T: Send> Sync for SpinLock<T> {}
unsafe impl<T: Send> Send for SpinLock<T> {}
```

编译器看到 `UnsafeCell` 会拒绝认为 `SpinLock` 是 `Sync`。我们手动声明它安全，理由是：真正的数据访问被 `locked` 保护，只有抢到锁的线程才能拿到 `&mut T`。这个承诺靠不靠得住，完全取决于 `lock/unlock` 写得对不对。

### 知识点 3：锁本身就是一轮 Release–Acquire 配对

- `lock` 成功时用 `Acquire`：不仅抢锁，还保证上一个持有者 unlock 前的写入对当前线程可见。
- `unlock` 用 `Release`：把临界区里的修改"发布"给下一个抢到锁的线程。

配对的载体从练习二的 `ready` 换成了 `locked`，原理完全相同。

### 知识点 4：`spin_loop()` 是性能提示

忙等时调用 `core::hint::spin_loop()`，它提示 CPU"我在自旋，可以把流水线资源让给别的超线程"。不加也能过测试，但加了能降低功耗、减少总线争抢。

### 完整实现

```rust
use std::cell::UnsafeCell;
use std::sync::atomic::{AtomicBool, Ordering};

pub struct SpinLock<T> {
    locked: AtomicBool,
    data: UnsafeCell<T>,
}

unsafe impl<T: Send> Sync for SpinLock<T> {}
unsafe impl<T: Send> Send for SpinLock<T> {}

impl<T> SpinLock<T> {
    pub fn new(data: T) -> Self {
        Self {
            locked: AtomicBool::new(false),
            data: UnsafeCell::new(data),
        }
    }

    /// 加锁：CAS 循环直到抢到，返回临界区数据的可变引用
    pub fn lock(&self) -> &mut T {
        while self
            .locked
            .compare_exchange(false, true, Ordering::Acquire, Ordering::Relaxed)
            .is_err()
        {
            core::hint::spin_loop();
        }
        // SAFETY: CAS 成功意味着本线程独占锁
        unsafe { &mut *self.data.get() }
    }

    /// 解锁：Release 发布临界区内的修改
    pub fn unlock(&self) {
        self.locked.store(false, Ordering::Release);
    }

    /// 尝试加锁，失败立即返回 None
    pub fn try_lock(&self) -> Option<&mut T> {
        if self
            .locked
            .compare_exchange(false, true, Ordering::Acquire, Ordering::Relaxed)
            .is_ok()
        {
            Some(unsafe { &mut *self.data.get() })
        } else {
            None
        }
    }
}
```

### 这题的缺陷，以及练习五的动机

`lock()` 返回的 `&mut T` 生命周期没有和锁绑定，编译器不知道它"应该在哪儿失效"，所以：

- 忘记 `unlock()` → 锁永久不释放；
- 临界区 panic → `unlock()` 根本不执行 → 死锁。

这就是下一个练习要解决的问题。

## 五、RAII Guard：让编译器替你解锁

### 知识点 1：RAII 的本质

RAII（Resource Acquisition Is Initialization）核心思想一句话：

> 把资源的生命周期绑定到对象的生命周期——对象创建时获取资源，对象销毁时自动释放。

在 Rust 里，对象销毁的时机由所有权和作用域决定，编译器保证 `Drop::drop()` 一定被调用。锁的释放因此不再是"程序员记得调 unlock"，而是"guard 离开作用域这个语言事实"。

### 知识点 2：`Deref` / `DerefMut` 实现透明访问

`SpinGuard` 本身只存了 `&SpinLock<T>`，我们希望它用起来像 `&T` / `&mut T`：

```rust
let mut guard = lock.lock();
*guard = 42;        // 等价于 *guard.deref_mut()
guard.push(1);      // 等价于 guard.deref_mut().push(1)
```

当编译器看到 guard 本身没有的方法时，会自动插入 `.deref()` 调用。`DerefMut` 需要 `&mut self`，这就是为什么**要修改数据时 guard 必须声明为 `mut`**。

### 知识点 3：`'a` 生命周期参数防止悬垂

```rust
pub struct SpinGuard<'a, T> {
    lock: &'a SpinLock<T>,
}
```

`'a` 把 guard 的寿命和锁的借用绑在一起，编译器因此知道 guard 绝不可能活得比锁久。这是练习三的裸 `&mut T` 所没有的保证。

### 知识点 4：panic 安全及其边界

panic 触发栈展开（unwind）时，栈上所有对象的 `Drop` 依次运行，锁因此被释放。但若编译配置是 `panic = "abort"`（内核常见），panic 时直接终止、不展开栈，Drop 不会运行。教学环境默认 unwind 能体现 RAII 价值；真实内核还需额外的 panic 处理策略。

### 完整实现

```rust
use std::cell::UnsafeCell;
use std::ops::{Deref, DerefMut};
use std::sync::atomic::{AtomicBool, Ordering};

pub struct SpinLock<T> {
    locked: AtomicBool,
    data: UnsafeCell<T>,
}

unsafe impl<T: Send> Sync for SpinLock<T> {}
unsafe impl<T: Send> Send for SpinLock<T> {}

/// RAII guard：离开作用域时自动释放锁
pub struct SpinGuard<'a, T> {
    lock: &'a SpinLock<T>,
}

impl<T> SpinLock<T> {
    pub fn new(data: T) -> Self {
        Self {
            locked: AtomicBool::new(false),
            data: UnsafeCell::new(data),
        }
    }

    pub fn lock(&self) -> SpinGuard<'_, T> {
        while self
            .locked
            .compare_exchange(false, true, Ordering::Acquire, Ordering::Relaxed)
            .is_err()
        {
            core::hint::spin_loop();
        }
        SpinGuard { lock: self }
    }
}

impl<T> Deref for SpinGuard<'_, T> {
    type Target = T;

    fn deref(&self) -> &T {
        unsafe { &*self.lock.data.get() }
    }
}

impl<T> DerefMut for SpinGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        unsafe { &mut *self.lock.data.get() }
    }
}

impl<T> Drop for SpinGuard<'_, T> {
    fn drop(&mut self) {
        self.lock.locked.store(false, Ordering::Release);
    }
}
```

### 前后对比

```rust
// 练习三：三行，顺序错了就死锁
let data = l.lock();
*data += 1;
l.unlock();

// 练习四：两行，unlock 消失
let mut guard = l.lock();
*guard += 1;
```

少掉的那一行不是省略，而是被类型系统和 Drop 机制**保证**了。这是 Rust 所有权系统对系统编程最实在的贡献之一。

## 六、读写锁：写者优先的位图状态机

### 知识点 1：三种调度策略

- **读者优先**：新读者可不断插队，写者可能饿死。
- **写者优先（本题）**：一旦有写者在等，新读者必须阻塞，等该写者执行完。
- **读写公平**：FIFO 排队，谁都不饿死。

实现写者优先的关键是 bit 31 的 `WRITER_WAITING`：写者一到就把它置 1，相当于挂出"写者排队中，读者止步"的牌子。

### 知识点 2：为什么用单个 `AtomicU32`

若读者数、HOLDING、WAITING 各用一个原子变量，检查"读者数为 0 且无写者持有"时状态可能已被别人改动，产生 time-of-check to time-of-use 竞态。

塞进一个 32 位数后，一次 `load` 就拿到完整一致的状态快照，一次 CAS 就能原子地完成"检查 + 修改"。

```text
bit  0..29 : 读者计数（READER_MASK）
bit 30     : WRITER_HOLDING（写者持有）
bit 31     : WRITER_WAITING（有写者在等 → 挡住新读者）
```

### 知识点 3：两个 CAS 循环模板

- **read**：`load` → 有写者持有/等待则自旋 → 读者数溢出则自旋 → `CAS(s, s+1)`。
- **write**：先 `fetch_or(WAITING)` 挂牌 → `load` → 有读者或写者持有则自旋 → `CAS(s, HOLDING)`。

因为 HOLDING/WAITING 位已被排除，`s` 走到 CAS 时只可能是 `WRITER_WAITING` 或 `0`（上一个写者刚释放清掉了所有位）。**一个 `compare_exchange_weak(s, HOLDING)` 就覆盖两种情况**。

### 知识点 4：`Sync` 约束比 SpinLock 更严

```rust
unsafe impl<T: Send + Sync> Sync for RwLock<T> {}
```

SpinLock 只需 `T: Send`，因为它永远只交出 `&mut T`（独占）。RwLock 的多个读 guard 会**同时**交出多个 `&T`，所以 `T` 必须 `Sync`。

### 完整实现

```rust
use std::cell::UnsafeCell;
use std::ops::{Deref, DerefMut};
use std::sync::atomic::{AtomicU32, Ordering};

const READER_MASK: u32 = (1 << 30) - 1;
const WRITER_HOLDING: u32 = 1 << 30;
const WRITER_WAITING: u32 = 1 << 31;

pub struct RwLock<T> {
    state: AtomicU32,
    data: UnsafeCell<T>,
}

unsafe impl<T: Send> Send for RwLock<T> {}
unsafe impl<T: Send + Sync> Sync for RwLock<T> {}

impl<T> RwLock<T> {
    pub const fn new(data: T) -> Self {
        Self {
            state: AtomicU32::new(0),
            data: UnsafeCell::new(data),
        }
    }

    /// 获取读锁：写者持有或等待时阻塞
    pub fn read(&self) -> RwLockReadGuard<'_, T> {
        loop {
            let s = self.state.load(Ordering::Acquire);
            if s & (WRITER_HOLDING | WRITER_WAITING) != 0 {
                core::hint::spin_loop();
                continue;
            }
            // 防止加一时进位污染写者位
            if s & READER_MASK == READER_MASK {
                core::hint::spin_loop();
                continue;
            }
            if self
                .state
                .compare_exchange_weak(s, s + 1, Ordering::AcqRel, Ordering::Acquire)
                .is_ok()
            {
                return RwLockReadGuard { lock: self };
            }
            core::hint::spin_loop();
        }
    }

    /// 获取写锁：先挂牌挡读者，再等读者归零
    pub fn write(&self) -> RwLockWriteGuard<'_, T> {
        self.state.fetch_or(WRITER_WAITING, Ordering::Release);
        loop {
            let s = self.state.load(Ordering::Acquire);
            if s & READER_MASK != 0 || s & WRITER_HOLDING != 0 {
                core::hint::spin_loop();
                continue;
            }
            // 此刻 s 只可能是 WRITER_WAITING 或 0
            if self
                .state
                .compare_exchange_weak(s, WRITER_HOLDING, Ordering::AcqRel, Ordering::Acquire)
                .is_ok()
            {
                return RwLockWriteGuard { lock: self };
            }
            core::hint::spin_loop();
        }
    }
}

pub struct RwLockReadGuard<'a, T> {
    lock: &'a RwLock<T>,
}

impl<T> Deref for RwLockReadGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.lock.data.get() }
    }
}

impl<T> Drop for RwLockReadGuard<'_, T> {
    fn drop(&mut self) {
        self.lock.state.fetch_sub(1, Ordering::Release);
    }
}

pub struct RwLockWriteGuard<'a, T> {
    lock: &'a RwLock<T>,
}

impl<T> Deref for RwLockWriteGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.lock.data.get() }
    }
}

impl<T> DerefMut for RwLockWriteGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        unsafe { &mut *self.lock.data.get() }
    }
}

impl<T> Drop for RwLockWriteGuard<'_, T> {
    fn drop(&mut self) {
        self.lock
            .state
            .fetch_and(!(WRITER_HOLDING | WRITER_WAITING), Ordering::Release);
    }
}
```

注意读 guard **只有 `Deref` 没有 `DerefMut`**——这正是类型层面保证"多个读者不能修改数据"的关键。

> **工程边界**：这个实现是教学用简化版。写 guard 释放时把 WAITING 位也清了，所以在"上一个写者释放、下一个写者尚未 CAS 成功"的极短窗口里，新读者有可能插队。它不会死锁、不会破坏正确性，但严格说不是完美的写者优先。真正实现通常要用状态机或队列锁。

## 七、工程实践补充建议

把这类代码带入真实项目时，还有几个值得留意的点：

- **优先使用标准库**：生产代码中直接 `std::sync::Mutex` / `RwLock` / `OnceLock` 即可。这一系列练习的价值在于理解它们的实现原理，而不是替换它们。
- **`unsafe impl Sync` 是承诺，不是魔法**：每次手写 `unsafe impl`，都要能用一段话证明"在锁的保护下不会出现数据竞争"。证不出来就不要写。
- **忙等 vs 阻塞**：自旋锁在临界区极短、且不会休眠的场景（内核中断上下文）才合适。用户态或长临界区应优先使用会交出 CPU 的 `Mutex`，避免浪费核心。
- **内存序能用弱序就用弱序，但要有依据**：`Relaxed` 只在"没有伴随数据需要同步"时安全。拿不准时用 `SeqCst` 更稳妥，再逐步削弱并用压力测试验证。
- **注意 ABA 与溢出**：CAS 循环依赖"值没变则成功"，在指针复用场景可能出现 ABA 问题；读者计数接近上限时必须拒绝进入，否则加一会污染高位标志。
- **panic = abort 下 RAII 的局限**：内核常用 abort 策略，此时 Guard 的 `Drop` 不会因 panic 运行。设计内核锁时要考虑 panic 后的状态恢复，不能只依赖 RAII。

## 结语

这五个练习串起来，恰好是内核同步机制的一份最小缩略图：

```text
AtomicU64 的 fetch_add / CAS
        ↓  加入 Release-Acquire 配对
FlagChannel / OnceCell
        ↓  把原子标志升级为锁住数据的自旋锁
SpinLock + UnsafeCell
        ↓  用 Guard 把解锁交给作用域
SpinGuard + Drop
        ↓  用一个状态字区分读写、加入写者优先策略
RwLock 位图状态机
```

理解这条链之后，再看标准库里 `Mutex`、`RwLock`、`OnceLock` 的源码，会发现它们无非是在这些原型上增加了公平性、休眠唤醒、缓存行填充等工程优化。底层原理，你已经掌握了。
