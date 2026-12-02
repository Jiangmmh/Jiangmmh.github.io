---
title: "OSCamp-Rust基础5: 异步编程"
date: '2026-11-24T21:59:34+08:00'
draft: true
tags: [异步编程, async, Tokio, Future, 并发]
categories: [Rust, 开源操作系统训练营]
---

上一章的绿色线程是**有栈协程**：每个任务背着一个独立栈，靠切换栈指针实现并发，切换成本高、内存开销大。`async/await` 走的是另一条路——**无栈协程**：编译器把 `async fn` 变成一个状态机，挂起时只保留一个普通结构体，不保留整个调用栈。于是一个线程上能跑几万个任务。

`05_async_programming` 目录的四个练习，从手写 `Future` 一路走到 `select!` 竞速。本文以理解为主：重点讲清"异步到底在做什么"，代码只保留最能说明问题的片段。

## 一、知识地图

| 练习 | 理解的核心 | 关键 API |
|---|---|---|
| `01_basic_future` | Future 是惰性状态机，poll 三态 + Waker | `Future::poll`、`Poll`、`wake_by_ref` |
| `02_tokio_tasks` | spawn 立即返回句柄，await 才等待 | `tokio::spawn`、`JoinHandle` |
| `03_async_channel` | channel 关闭 = 所有 sender drop 且缓冲排空 | `mpsc::channel`、`send`/`recv` |
| `04_select_timeout` | 多个 Future 竞速，胜出者返回，其余取消 | `select!`、`timeout` |

四个练习的认知链条：

```text
理解 Future 状态机 → 让执行器调度它 → 任务间用 channel 通信 → 用 select 组合与限时
```

## 二、async 的心智模型

### 1. Future 是惰性的

`async {}` 创建的只是一个"惰性"状态机——不 poll 它，里面一行代码都不会执行。这和直接调用函数有本质区别。Rust 的核心 trait 是：

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
pub enum Poll<T> { Ready(T), Pending }
```

`poll` 问 Future "好了没"：好了返回 `Ready(value)`，没好返回 `Pending`。`foo.await` 展开后就是一个循环——poll `foo`，Pending 就把当前 task 挂起，被唤醒后再 poll。

### 2. Waker：避免忙等的通知机制

如果返回 `Pending` 后执行器傻傻地反复 poll，就是忙等，浪费 CPU。`Waker` 解决这个问题：

- Future 返回 `Pending` 前，通过 `cx.waker()` 拿到 waker，注册到事件源（定时器、socket、channel）。
- 事件就绪时调用 `waker.wake()`，执行器把 task 重新放进就绪队列。
- 执行器只在被唤醒后才再次 poll。

```text
执行器 ──poll──▶ Future ──Pending──▶ 挂起
   ▲                                    │
   └──── wake 重新排队 ◀──── Waker ◀── 事件就绪
```

### 3. 执行器与"无栈"的优势

Tokio 就是执行器：维护就绪队列、poll task、处理唤醒、管理定时器和 IO 驱动。`#[tokio::test]` 做的就是建一个 runtime 来 poll 测试函数。

无栈的好处在于内存：有栈协程每个任务要预留几 KB 到几 MB 的栈，无栈协程的状态机大小由编译器精确计算，通常只有几十到几百字节。这是 async 能支撑海量并发的根本原因。

### 4. 并发不等于并行

- **并发（concurrent）**：多个任务在重叠的时间段推进，不一定同时执行。单线程交替 poll 就是并发。
- **并行（parallel）**：真正同时执行，需要多线程。

Tokio 多线程 runtime 下任务可以在不同线程并行；但即使单线程，异步 `sleep` 也能让多个任务并发推进——因为等待时线程不阻塞。

## 三、练习一：手写 Future 的理解要点

### `CountDown`：用状态推进的迷你状态机

```rust
fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<&'static str> {
    let this = self.get_mut();
    if this.count == 0 {
        Poll::Ready("liftoff!")
    } else {
        this.count -= 1;
        cx.waker().wake_by_ref();  // "请再 poll 我一次"
        Poll::Pending
    }
}
```

两个理解点：

- **`get_mut()`**：`poll` 收到 `Pin<&mut Self>`。`CountDown` 没有自引用字段，是 `Unpin` 的，所以能安全拿到 `&mut`。
- **`wake_by_ref()`**：这个 Future 没有真实事件源，只能立即自唤醒告诉执行器"再 poll 我"。`new(3)` 会被 poll 4 次——前三次 count 递减返回 Pending，第四次看到 0 返回 Ready。

### `YieldOnce`：最小状态机

一个 `bool` 字段记录是否让出过：第一次设 `true`、唤醒、返回 Pending；第二次返回 Ready。它就是 `tokio::task::yield_now()` 的最小原型——让出一次，然后完成。

> **教学边界**：这两个 Future 都立即自唤醒，等价于忙等的简化版。真实 Future 应在事件真正就绪时才 wake，否则浪费 CPU。

## 四、练习二：Tokio 任务的理解要点

### 1. spawn 立即返回，await 才等待

`tokio::spawn(async move { ... })` 把 Future 交给 runtime 后立即返回 `JoinHandle<T>`，不等待完成。`handle.await` 才等待并取出结果（返回 `Result<T, JoinError>`）。

`spawn` 要求 Future 是 `'static + Send`——因为它可能被调度到别的线程，生命周期不受调用者约束。这是 `async move` 里 `move` 不能省的原因：循环变量 `i` 必须被移进任务，否则借用活不到 `'static`。

### 2. 顺序性由收集端保证

`concurrent_squares` 要求结果按 `0..n` 顺序，但任务完成顺序不定。诀窍：**按 spawn 的顺序收集 handle，再逐个 await**。虽然任务乱序完成，但结果压入 `Vec` 的顺序由遍历 handle 的顺序决定。

这是异步编程的常用技巧——**不要试图让并发任务按顺序完成，让收集端按顺序取结果**。

### 3. 异步 sleep 为什么能并发

`tokio::time::sleep` 是异步的：注册定时器后返回 `Pending`，挂起任务，线程立刻去 poll 别的任务。5 个 100ms 的任务总耗时约 100ms，而不是 500ms。

反之，`std::thread::sleep` 会阻塞 worker 线程，导致真正的串行——这是这类练习最经典的失败原因。测试断言 `elapsed < 400ms`，就是在验证任务确实并发。

### 4. 一个致命的顺序错误

把 `await` 放进 spawn 循环里：

```rust
for i in 0..n {
    handles.push(tokio::spawn(...));
    handle.await;  // 错：spawn 一个就等一个，退化成串行
}
```

正确做法是**先收集全部 handle，再统一 await**。

## 五、练习三：异步 Channel 的理解要点

### 1. mpsc 是什么

`mpsc::channel(cap)` 返回 `(Sender<T>, Receiver<T>)`。`Sender` 可以 clone 出多个（多生产者），`Receiver` 不能 clone（单消费者）。`send`/`recv` 都是 async——缓冲区满/空时挂起而非阻塞线程。

### 2. 关闭条件是这题的命门

`recv()` 返回 `None` 当且仅当：

```text
所有 sender（含原始 tx 和每个 clone）都已 drop
       且
缓冲区已排空
```

注意"所有"包括原始 `tx`。哪怕你只 clone 了一个 sender 交给任务，原始 `tx` 还活着，channel 就永远不关，消费者的 `while let Some` 会永远等下去。**这就是 fan_in 特别强调 `drop(tx)` 的原因**，也是最常见的异步死锁。

理解 channel 的关键在于把**所有权和生命周期联系起来**：谁持有 sender，谁就握着"我还会发消息"的承诺；放下 sender 就是声明"我发完了"。

### 3. 容量与顺序

容量设成 `items.len().max(1)` 保证生产者能一次性塞入所有 item 而不阻塞；`.max(1)` 处理空输入（`channel(0)` 会 panic）。channel 是 FIFO，所以 `producer_consumer` 的结果天然等于原输入顺序。

`fan_in` 里多个生产者并发发送，到达顺序不定，测试期望按 `producer 0/1/2` 排列，所以消费者收到后必须 `sort()`。

## 六、练习四：select 与超时的理解要点

### 1. select! 的竞速与取消

`select!` 同时 poll 多个分支的 Future：谁先 `Ready`，就执行谁的分支体，返回值绑定到你写的变量上。**其余未完成的分支被 drop（取消）**，后面的代码永远不执行。

这就是 `sleep(200ms)` 输给 `sleep(10ms)` 后不会继续计时的原因。多个分支同时 Ready 时 `select!` 随机挑一个（公平性），不保证书写顺序。

### 2. 超时的本质就是赛跑

`tokio::time::timeout(d, future)` 返回 `Result<T, Elapsed>`——future 在时限内完成是 `Ok`，超时是 `Err`。用 `.ok()` 转成题目要的 `Option<T>` 即可。

它的内部就是让 future 和一个 `sleep(d)` 竞速。用 `select!` 手写等价逻辑能看清本质：

```rust
tokio::select! {
    result = future => Some(result),                    // future 赢
    _ = sleep(Duration::from_millis(timeout_ms)) => None, // 定时器赢
}
```

### 3. 取消安全（cancellation safety）

`select!` 会 drop 失败分支的 Future，中断在任意 poll 点。对 `sleep`、纯计算、立即返回的 `async {}` 都无害（无副作用、状态可丢）；但对"执行了一半的 IO"可能有问题，比如写了一半的消息。这是生产代码用 `select!` 必须想一想的边界。

### 4. 分支体里的变量

`select!` 里 `result = f1 => result` 返回的是绑定名 `result`（类型 `T`），不是 future 变量 `f1`（类型 `Future`）。这是初学者常犯的错。

## 七、工程实践补充建议

- **异步不是让代码变快，而是让等待不阻塞**：CPU 密集型任务用 async 没有收益，反而增加状态机开销。
- **`Send + 'static` 是 spawn 的硬约束**：理解它背后的"任务可能跨线程、生命周期独立"，比记住报错更有用。
- **channel 是异步系统的骨架**：生产者-消费者、fan-in/fan-out 都用得上。关channel 的时机（drop sender）需要显式设计，不能依赖运气。
- **超时几乎总是必要的**：任何可能挂起的外部操作都应设超时，用 `select!` 或 `timeout` 组合。
- **警惕取消安全**：被 `select!` 丢弃的 Future 若正在做有副作用的 IO，可能造成状态不一致。要么保证取消安全，要么用 `spawn` 让它独立于 select 运行。
- **盲目并发也可能更慢**：任务数远超 CPU 核数时调度开销上升，需要用 `Semaphore` 限制并发度。

## 结语

四个练习串成一条异步能力的构建链：

```text
Future 状态机（惰性 + poll + Waker）
        ↓  交给执行器调度
tokio::spawn（任务并发，句柄收集保证顺序）
        ↓  任务间通信
mpsc channel（有界缓冲，sender drop 决定关闭）
        ↓  组合与限时
select! / timeout（竞速、取消、超时）
```

再往上看真实异步系统——Web 服务器、数据库连接池、分布式 RPC——无非是在这些原型上增加了背压、取消安全、取消令牌、优雅关闭等工程机制。底层原理，你已经掌握了。
