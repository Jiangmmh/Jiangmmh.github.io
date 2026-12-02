---
title: "OSCamp-Rust基础2: no_std"
date: '2026-11-24T15:08:06+08:00'

draft: true
tags: [no_std, 内存分配, 系统调用, 文件描述符, 操作系统]
categories: [Rust, 开源操作系统训练营]
---

Rust 的 `std` 并不是语言本身，而是构建在 `core` 之上、依赖操作系统的一层库。`core` 提供 `Option`、`Result`、迭代器、原子操作等语言级能力；`alloc` 提供 `Box`/`Vec`/`String`，但需要你自己接一个全局分配器；`std` 则在此之上叠加文件、网络、线程、`println!`、默认 panic 运行时和程序入口。

`#![no_std]` 做的事情就是去掉 `std`，只留下 `core`（以及可选的 `alloc`）。于是那些原本由操作系统替你完成的事——分配堆内存、打印字符、发起系统调用、管理打开的文件——全部暴露成你要自己写的代码。

本文围绕 oscamp 训练营 `02_no_std_dev` 目录下的五个练习，完整梳理这条从"内存操作"到"内核资源管理"的演进链路。每个练习都给出核心知识点、完整实现与工程边界说明。

## 一、知识地图：五个练习的能力递进

| 练习 | 解决的问题 | 核心机制 |
|---|---|---|
| `01_mem_primitives` | 裸机下没有 libc，怎么拷贝/填充/比较内存 | `ptr::read/write` + 手写循环 |
| `02_bump_allocator` | 怎么从一段静态内存里分配对象 | 对齐计算 + `AtomicUsize` CAS |
| `03_free_list_allocator` | bump 只进不退，怎么回收复用 | 侵入式链表 + first-fit |
| `04_syscall_wrapper` | 用户态怎么请求内核服务 | 跨架构 ABI + 内联汇编 |
| `05_fd_table` | 内核怎么管理进程打开的文件 | `Vec<Option<Arc<dyn File>>>` |

这条链路的内在逻辑是：

```text
内存原语 →  bump 分配 → 自由链表 → 系统调用 → fd 表
(操作字节)  (造出堆)    (回收堆)    (请求内核)  (管理文件对象)
```

前两个练习造出"内存能力"，后三个练习接上"内核资源管理能力"。建议按顺序学习：每个练习都建立在前一个的产物之上。

## 二、内存原语：裸机下的 memcpy / memset / memmove

### 知识点 1：`#![cfg_attr(not(test), no_std)]` 的用意

文件顶部这行代码的含义是：**生产构建是 `no_std`，但 `cargo test` 时允许 `std`**。因为 Rust 的测试框架本身依赖 `std`，这是 no_std 库做单元测试的标准写法。这样既能保证库在内核里可用，又能在用户态跑测试。

### 知识点 2：为什么用 `ptr::read/write` 而不是数组下标

`u8` 的对齐要求是 1，`Layout` 保证 `align` 是 2 的幂。但更关键的是：`ptr::read` / `ptr::write` **不会创建引用**，因此不会触碰"未初始化内存"或"别名规则"这些 UB 陷阱。而 `&src[i]` / `&mut dst[i]` 会创建引用，在裸指针场景下可能引发未定义行为。

### 知识点 3：memmove 的方向判断

`memcpy` 假设源和目标不重叠；`memmove` 必须处理重叠。当 `dst > src` 时从前向后拷贝会覆盖尚未读取的源数据，此时必须**从后往前**拷。`if dst as usize > src as usize` 的判断虽然对非重叠区域也采用了向后拷贝（略慢），但结果始终正确。

### 知识点 4：strcmp 按无符号字节比较

C 语义里字符串按 `unsigned char` 比较，所以 `(b1 as i32) - (b2 as i32)` 是对的——即使字节值大于 127，也不会被当成负数。

### 完整实现

```rust
#![cfg_attr(not(test), no_std)]
#![allow(unused_variables)]

use core::ptr;

/// 复制 n 字节，src 与 dst 不得重叠（重叠请用 my_memmove）
///
/// # Safety
/// `dst` 和 `src` 必须各自指向至少 n 字节的有效内存。
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_memcpy(dst: *mut u8, src: *const u8, n: usize) -> *mut u8 {
    let mut i = 0;
    while i < n {
        // SAFETY: 调用方保证 i < n 且指针有效；u8 对齐为 1；
        // ptr::read/write 不创建引用，避免别名与未初始化问题。
        unsafe {
            let byte = ptr::read(src.add(i));
            ptr::write(dst.add(i), byte);
        }
        i += 1;
    }
    dst
}

/// 把 dst 起始的 n 字节设为 c
///
/// # Safety
/// `dst` 必须指向至少 n 字节的有效可写内存。
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_memset(dst: *mut u8, c: u8, n: usize) -> *mut u8 {
    let mut i = 0;
    while i < n {
        unsafe { ptr::write(dst.add(i), c) }
        i += 1;
    }
    dst
}

/// 复制 n 字节，正确处理重叠区域
///
/// # Safety
/// `dst` 和 `src` 必须各自指向至少 n 字节的有效内存。
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_memmove(dst: *mut u8, src: *const u8, n: usize) -> *mut u8 {
    if dst as usize > src as usize {
        // 目标在源之后：从尾向头拷，避免覆盖尚未读取的数据
        let mut i = n;
        while i > 0 {
            i -= 1;
            unsafe {
                let byte = ptr::read(src.add(i));
                ptr::write(dst.add(i), byte);
            }
        }
    } else {
        let mut i = 0;
        while i < n {
            unsafe {
                let byte = ptr::read(src.add(i));
                ptr::write(dst.add(i), byte);
            }
            i += 1;
        }
    }
    dst
}

/// 返回以 NUL 结尾的字符串长度（不含结尾的 0）
///
/// # Safety
/// `s` 必须指向有效的以 NUL 结尾的字节串。
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_strlen(s: *const u8) -> usize {
    let mut cnt = 0;
    while unsafe { ptr::read(s.add(cnt)) } != 0 {
        cnt += 1;
    }
    cnt
}

/// 比较两个以 NUL 结尾的字符串
///
/// # Safety
/// `s1`、`s2` 必须指向有效的以 NUL 结尾的字节串。
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_strcmp(s1: *const u8, s2: *const u8) -> i32 {
    let mut i = 0;
    loop {
        let (b1, b2) = unsafe { (ptr::read(s1.add(i)), ptr::read(s2.add(i))) };
        if b1 != b2 {
            return (b1 as i32) - (b2 as i32);
        }
        if b1 == 0 {
            return 0;
        }
        i += 1;
    }
}
```

## 三、Bump 分配器：最简堆分配

### 知识点 1：对齐计算

`align_up(addr, align) = (addr + align - 1) & !(align - 1)` 这个公式依赖 `align` 是 2 的幂——`Layout::align()` 保证了这一点。用位运算而非乘法/除法，效率更高。

### 知识点 2：溢出检查不能省

`addr + align - 1` 和 `aligned + size` 都可能溢出 `usize`。生产代码里用 `checked_add`，溢出就返回 `null_mut()`（分配失败），而不是静默回绕到一个错误地址。

### 知识点 3：CAS 循环应对并发

`next` 是 `AtomicUsize`。多个线程同时分配时，先各自读 `current`、算出各自的 `alloc_end`，然后 CAS 更新。**只有一个线程的 CAS 会成功**；失败的线程拿到 `Err(actual)`，用这个新值作为 `current` 重试。这就是"无锁分配"的核心。

### 知识点 4：dealloc 是空操作

Bump allocator 的定义就是"只前进，不回收"，所以 `dealloc` 什么都不做。`reset()` 把 `next` 拨回 `heap_start`，相当于一次性释放所有内存——这是它的主要回收方式。

### 完整实现

```rust
#![cfg_attr(not(test), no_std)]

use core::alloc::{GlobalAlloc, Layout};
use core::ptr::null_mut;
use core::sync::atomic::{AtomicUsize, Ordering};

pub struct BumpAllocator {
    heap_start: usize,
    heap_end: usize,
    next: AtomicUsize,
}

impl BumpAllocator {
    /// # Safety
    /// `heap_start..heap_end` 必须是有效可读写的内存区域，
    /// 且在此分配器生命周期内不能被其他代码使用。
    pub const unsafe fn new(heap_start: usize, heap_end: usize) -> Self {
        Self {
            heap_start,
            heap_end,
            next: AtomicUsize::new(heap_start),
        }
    }

    /// 重置分配器（一次性释放所有已分配内存）
    pub fn reset(&self) {
        self.next.store(self.heap_start, Ordering::SeqCst);
    }
}

unsafe impl GlobalAlloc for BumpAllocator {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let align = layout.align();
        let size = layout.size();

        let mut current = self.next.load(Ordering::Relaxed);
        loop {
            // 1. 向上对齐到 align（Layout 保证 align 是 2 的幂）
            let remainder = current % align;
            let alloc_start = if remainder == 0 {
                current
            } else {
                match current.checked_add(align - remainder) {
                    Some(aligned) => aligned,
                    None => return null_mut(),
                }
            };

            // 2. 计算结束地址，检查溢出与越界
            let alloc_end = match alloc_start.checked_add(size) {
                Some(end) => end,
                None => return null_mut(),
            };
            if alloc_end > self.heap_end {
                return null_mut();
            }

            // 3. CAS 推进 next；失败说明被抢先，用实际值重试
            match self.next.compare_exchange_weak(
                current,
                alloc_end,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => return alloc_start as *mut u8,
                Err(actual) => current = actual,
            }
        }
    }

    unsafe fn dealloc(&self, _ptr: *mut u8, _layout: Layout) {
        // Bump allocator 不回收单个对象
    }
}
```

## 四、自由链表分配器：回收与复用

### 知识点 1：侵入式链表

`FreeBlock` 结构体直接存放在**被释放的那块内存自身的开头**：

```text
free_list → [size|next] → [size|next] → null
              ↑ 这些头信息就写在已释放块的内存里
```

这样做不需要额外的元数据数组，代价是"块至少要装得下 `FreeBlock` 头"，所以 `alloc` 里 `size` 和 `align` 都要和 `size_of::<FreeBlock>()` / `align_of::<FreeBlock>()` 取 `max`。

### 知识点 2：first-fit 与 bump 兜底

分配时先遍历链表，找第一个满足"对齐后能装下且地址对齐合适"的块，把它从链表中摘下返回；找不到再从 bump 区域按练习三的逻辑分配。`dealloc` 时把块头写到指针处，`next` 指向当前链表头，再把链表头更新为该块——头插法，O(1)。

### 知识点 3：`cfg(test)` 下的锁策略

测试环境里 `free_list` 用 `Mutex<*mut FreeBlock>` 保护，因为测试是多线程跑的；`not(test)` 下用 `UnsafeCell<*mut FreeBlock>`，因为 `no_std` 里没有 `Mutex`。两个 `free_list_head` / `set_free_list_head` 辅助方法屏蔽了差异，让 `alloc`/`dealloc` 逻辑保持统一。

### 知识点 4：这里为什么能复用同一地址

`test_dealloc_and_reuse` 断言释放后再分配拿到同一指针。原因正是头插法：刚释放的块在链表头，下次 first-fit 第一个就命中它。

### 完整实现

```rust
#![cfg_attr(not(test), no_std)]

use core::alloc::{GlobalAlloc, Layout};
use core::ptr::null_mut;
use core::sync::atomic::Ordering;

struct FreeBlock {
    size: usize,
    next: *mut FreeBlock,
}

pub struct FreeListAllocator {
    heap_start: usize,
    heap_end: usize,
    bump_next: core::sync::atomic::AtomicUsize,
    #[cfg(test)]
    free_list: std::sync::Mutex<*mut FreeBlock>,
    #[cfg(not(test))]
    free_list: core::cell::UnsafeCell<*mut FreeBlock>,
}

#[cfg(test)]
unsafe impl Send for FreeListAllocator {}
#[cfg(test)]
unsafe impl Sync for FreeListAllocator {}
#[cfg(not(test))]
unsafe impl Send for FreeListAllocator {}
#[cfg(not(test))]
unsafe impl Sync for FreeListAllocator {}

impl FreeListAllocator {
    /// # Safety
    /// `heap_start..heap_end` 必须是有效可读写的内存区域。
    pub unsafe fn new(heap_start: usize, heap_end: usize) -> Self {
        Self {
            heap_start,
            heap_end,
            bump_next: core::sync::atomic::AtomicUsize::new(heap_start),
            #[cfg(test)]
            free_list: std::sync::Mutex::new(null_mut()),
            #[cfg(not(test))]
            free_list: core::cell::UnsafeCell::new(null_mut()),
        }
    }

    #[cfg(test)]
    fn free_list_head(&self) -> *mut FreeBlock {
        *self.free_list.lock().unwrap()
    }
    #[cfg(test)]
    fn set_free_list_head(&self, head: *mut FreeBlock) {
        *self.free_list.lock().unwrap() = head;
    }
    #[cfg(not(test))]
    fn free_list_head(&self) -> *mut FreeBlock {
        unsafe { *self.free_list.get() }
    }
    #[cfg(not(test))]
    fn set_free_list_head(&self, head: *mut FreeBlock) {
        unsafe { *self.free_list.get() = head }
    }
}

unsafe impl GlobalAlloc for FreeListAllocator {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let size = layout.size().max(core::mem::size_of::<FreeBlock>());
        let align = layout.align().max(core::mem::align_of::<FreeBlock>());

        // Step 1: first-fit 遍历空闲链表
        let mut prev: *mut FreeBlock = null_mut();
        let mut curr = self.free_list_head();
        while !curr.is_null() {
            let addr = curr as usize;
            let aligned = (addr + align - 1) & !(align - 1);
            if aligned + size <= addr + (*curr).size {
                // 摘下 curr
                if prev.is_null() {
                    self.set_free_list_head((*curr).next);
                } else {
                    (*prev).next = (*curr).next;
                }
                return aligned as *mut u8;
            }
            prev = curr;
            curr = (*curr).next;
        }

        // Step 2: 链表没有合适块，从 bump 区域分配
        let mut current = self.bump_next.load(Ordering::Relaxed);
        loop {
            let aligned = (current + align - 1) & !(align - 1);
            let end = aligned + size;
            if end > self.heap_end {
                return null_mut();
            }
            match self.bump_next.compare_exchange_weak(
                current,
                end,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => return aligned as *mut u8,
                Err(actual) => current = actual,
            }
        }
    }

    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout) {
        let size = layout.size().max(core::mem::size_of::<FreeBlock>());
        let block = ptr.cast::<FreeBlock>();
        block.write(FreeBlock {
            size,
            next: self.free_list_head(),
        });
        self.set_free_list_head(block);
    }
}
```

> **工程边界**：这是一个教学用最小实现，不做块合并（coalescing）——相邻的两个空闲块不会被合并成大块，长期运行会产生碎片。真实分配器（如 `dlmalloc`）还要处理分割、合并、按大小分箱等策略。

## 五、系统调用封装：跨架构 ABI 与内联汇编

### 知识点 1：不同架构的调用约定

用户态请求内核服务要靠一条特殊指令陷入内核态，但不同架构差异很大：

| 架构 | 指令 | 调用号寄存器 | 返回寄存器 | 参数寄存器 |
|---|---|---|---|---|
| x86_64 | `syscall` | rax | rax | rdi, rsi, rdx, r10, r8, r9 |
| aarch64 | `svc #0` | x8 | x0 | x0..x5 |
| riscv64 | `ecall` | a7 | a0 | a0..a5 |

x86_64 的 `syscall` 指令还会破坏 `rcx` 和 `r11`，必须在内联汇编里告诉编译器，否则它可能把重要变量放在这两个寄存器里。

### 知识点 2：系统调用号不跨架构统一

x86_64 的 `write=1, read=0, close=3, exit=60`，而 aarch64/riscv64 共用 asm-generic 表：`write=64, read=63, close=57, exit=93`。题目第一问就是把这些事实填进 `SyscallABI` 结构体，这部分测试在任何平台上都能跑。

### 知识点 3：`inlateout` 的含义

`inlateout("rax") id as isize => ret` 表示 `rax` 既是输入（放调用号）又是输出（接返回值）。`in` 表示纯输入，`lateout` 表示"指令执行后期才被写入的输出"——正好描述被 `syscall` 破坏的 `rcx`/`r11`。

### 知识点 4：返回值语义与 `exit` 的特殊性

Linux 系统调用返回负数表示错误（`-errno`），所以 `test_sys_write_invalid_fd` 断言 `ret < 0`。`exit` 永不返回，但编译器不知道这一点，所以系统调用之后要补一个 `loop {}` 让函数满足 `-> !` 的签名。

### 完整实现

```rust
#![cfg_attr(not(test), no_std)]

/// 描述某个架构的 Linux 系统调用 ABI
pub struct SyscallABI {
    pub arch: &'static str,
    pub instruction: &'static str,
    pub id_reg: &'static str,
    pub ret_reg: &'static str,
    pub arg_regs: &'static [&'static str],
    pub clobbered: &'static [&'static str],
    pub sys_write: usize,
    pub sys_read: usize,
    pub sys_close: usize,
    pub sys_exit: usize,
}

pub fn x86_64_abi() -> SyscallABI {
    SyscallABI {
        arch: "x86_64",
        instruction: "syscall",
        id_reg: "rax",
        ret_reg: "rax",
        arg_regs: &["rdi", "rsi", "rdx", "r10", "r8", "r9"],
        clobbered: &["rcx", "r11"],
        sys_write: 1,
        sys_read: 0,
        sys_close: 3,
        sys_exit: 60,
    }
}

pub fn aarch64_abi() -> SyscallABI {
    SyscallABI {
        arch: "aarch64",
        instruction: "svc #0",
        id_reg: "x8",
        ret_reg: "x0",
        arg_regs: &["x0", "x1", "x2", "x3", "x4", "x5"],
        clobbered: &[],
        sys_write: 64,
        sys_read: 63,
        sys_close: 57,
        sys_exit: 93,
    }
}

pub fn riscv64_abi() -> SyscallABI {
    SyscallABI {
        arch: "riscv64",
        instruction: "ecall",
        id_reg: "a7",
        ret_reg: "a0",
        arg_regs: &["a0", "a1", "a2", "a3", "a4", "a5"],
        clobbered: &[],
        sys_write: 64,
        sys_read: 63,
        sys_close: 57,
        sys_exit: 93,
    }
}

// ---- 真实系统调用（条件编译，只在对应平台生效） ----

#[cfg(all(target_arch = "x86_64", target_os = "linux"))]
pub unsafe fn syscall3(id: usize, arg0: usize, arg1: usize, arg2: usize) -> isize {
    let ret: isize;
    core::arch::asm!(
        "syscall",
        inlateout("rax") id as isize => ret,
        in("rdi") arg0,
        in("rsi") arg1,
        in("rdx") arg2,
        lateout("rcx") _,
        lateout("r11") _,
        options(nostack),
    );
    ret
}

#[cfg(all(target_arch = "aarch64", target_os = "linux"))]
pub unsafe fn syscall3(id: usize, arg0: usize, arg1: usize, arg2: usize) -> isize {
    let ret: isize;
    core::arch::asm!(
        "svc #0",
        in("x8") id,
        inlateout("x0") arg0 as isize => ret,
        in("x1") arg1,
        in("x2") arg2,
        options(nostack),
    );
    ret
}

#[cfg(not(target_os = "linux"))]
pub unsafe fn syscall3(_id: usize, _arg0: usize, _arg1: usize, _arg2: usize) -> isize {
    panic!("syscall3 is only available on Linux")
}

#[cfg(target_arch = "x86_64")]
const NATIVE_SYS_WRITE: usize = 1;
#[cfg(target_arch = "x86_64")]
const NATIVE_SYS_READ: usize = 0;
#[cfg(target_arch = "x86_64")]
const NATIVE_SYS_CLOSE: usize = 3;
#[cfg(target_arch = "x86_64")]
const NATIVE_SYS_EXIT: usize = 60;

#[cfg(target_arch = "aarch64")]
const NATIVE_SYS_WRITE: usize = 64;
#[cfg(target_arch = "aarch64")]
const NATIVE_SYS_READ: usize = 63;
#[cfg(target_arch = "aarch64")]
const NATIVE_SYS_CLOSE: usize = 57;
#[cfg(target_arch = "aarch64")]
const NATIVE_SYS_EXIT: usize = 93;

#[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
const NATIVE_SYS_WRITE: usize = 0;
#[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
const NATIVE_SYS_READ: usize = 0;
#[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
const NATIVE_SYS_CLOSE: usize = 0;
#[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
const NATIVE_SYS_EXIT: usize = 0;

pub fn sys_write(fd: usize, buf: &[u8]) -> isize {
    unsafe { syscall3(NATIVE_SYS_WRITE, fd, buf.as_ptr() as usize, buf.len()) }
}

pub fn sys_read(fd: usize, buf: &mut [u8]) -> isize {
    unsafe { syscall3(NATIVE_SYS_READ, fd, buf.as_mut_ptr() as usize, buf.len()) }
}

pub fn sys_close(fd: usize) -> isize {
    unsafe { syscall3(NATIVE_SYS_CLOSE, fd, 0, 0) }
}

pub fn sys_exit(code: i32) -> ! {
    unsafe { syscall3(NATIVE_SYS_EXIT, code as usize, 0, 0) }
    loop {}
}
```

> **工程边界**：`options(nostack)` 是因为系统调用不依赖栈；但不要加 `options(nomem)`——`write` 确实要读你传入的内存缓冲区。ABI 结构体测试跨平台可跑，真实系统调用测试只在 Linux 上生效，所以在 macOS 上开发时先让 ABI 测试全绿，再上虚拟机验证真调用。

## 六、fd 表：内核文件描述符的数据结构

### 知识点 1：这题不是 no_std

注意这个文件的源码里直接 `use std::sync::Arc`，没有 `#![no_std]`。它放在这个目录里是为了练习"内核中真实存在的数据结构"，但用 `std` 让测试更容易写。`Arc` 不在 `core` 里，所以这题本质上是一个用户态实现的内核概念模型。

### 知识点 2：`Arc<dyn File>` 的双重身份

- `dyn File` 是 trait 对象：任何实现 `File` 的类型（普通文件、管道、socket）都能放进来，通过虚表动态派发。
- `Arc` 是引用计数指针：fd 表持有一份，`get()` 返回给调用方的又是一份；只有所有 `Arc` 都 drop 了，底层对象才真正释放。

`File: Send + Sync` 是因为 `Arc` 可能跨线程共享，标准库要求内部类型能安全跨线程。

### 知识点 3：`Vec<Option<T>>` 作为稀疏表

数组下标就是 fd 编号，`Some(file)` 表示占用，`None` 表示空闲。这样"找最小空闲 fd"就是 `position(Option::is_none)`，非常自然。

### 知识点 4：close 用 `None` 而不是 `remove`

如果用 `Vec::remove(fd)`，后面所有 fd 的编号都会前移，之前发给用户的 fd 全部失效。设为 `None` 才能保持编号稳定，也才能实现"最小空槽复用"。

### 完整实现

```rust
use std::sync::Arc;

/// 文件抽象：内核中的普通文件、管道、socket 都实现它
pub trait File: Send + Sync {
    fn read(&self, buf: &mut [u8]) -> isize;
    fn write(&self, buf: &[u8]) -> isize;
}

/// 文件描述符表
pub struct FdTable {
    entries: Vec<Option<Arc<dyn File>>>,
}

impl FdTable {
    pub fn new() -> Self {
        Self { entries: Vec::new() }
    }

    /// 分配 fd：优先复用最小空闲槽，否则追加到末尾
    pub fn alloc(&mut self, file: Arc<dyn File>) -> usize {
        if let Some(fd) = self.entries.iter().position(Option::is_none) {
            self.entries[fd] = Some(file);
            fd
        } else {
            let fd = self.entries.len();
            self.entries.push(Some(file));
            fd
        }
    }

    /// 获取文件对象；返回克隆的 Arc 供调用方独立持有
    pub fn get(&self, fd: usize) -> Option<Arc<dyn File>> {
        self.entries.get(fd).and_then(|slot| slot.clone())
    }

    /// 关闭 fd；fd 不存在或已关闭时返回 false
    pub fn close(&mut self, fd: usize) -> bool {
        match self.entries.get_mut(fd) {
            Some(slot) if slot.is_some() => {
                *slot = None;
                true
            }
            _ => false,
        }
    }

    /// 当前占用的 fd 数量
    pub fn count(&self) -> usize {
        self.entries.iter().filter(|slot| slot.is_some()).count()
    }
}

impl Default for FdTable {
    fn default() -> Self {
        Self::new()
    }
}
```

`test_write_through_fd` 里 `f.write(b"hello")` 能工作，是因为 `f` 是 `Arc<dyn File>`，通过 Deref 自动解引用到 `dyn File`，再动态派发到具体实现。

## 七、工程实践补充建议

- **no_std 不等于没有堆**：`alloc` crate 提供 `Box`/`Vec`/`String`，但必须自己实现 `GlobalAlloc` 并用 `#[global_allocator]` 注册。本目录的练习二、三正是这个训练。
- **`#![cfg_attr(not(test), no_std)]` 是标准写法**：让库在内核里是 no_std，在测试时借用 std 的测试框架。注意条件编译下数据结构的锁策略也要相应调整（如练习四的 Mutex/UnsafeCell）。
- **裸指针代码必须写清 `# Safety`**：`ptr::read/write`、自定义分配器、内联汇编的每一处 unsafe，都要能用一段话证明其前提成立。这既是给-reviewer 看的，也是给自己将来看的。
- **优先使用标准库**：真实项目里 `Vec`、`Box`、标准分配器远比手写版本成熟。这些练习的价值是理解底层原理，而不是替换标准库。
- **内联汇编要如实声明副作用**：漏写 clobber 寄存器会导致编译器把变量放在被破坏的寄存器里，产生极难调试的错误；多加 `nomem` 之类的选项同样危险。
- **fd 表在真实内核里更复杂**：还要处理 dup 共享偏移、文件锁、fork 时的引用继承、close-on-exec 等语义，本练习只建模了最核心的"编号到对象"映射。

## 结语

这五个练习串起来，正是一条从"字节"到"内核资源"的构建链：

```text
ptr::read/write 手写内存原语
        ↓  用 AtomicUsize + CAS 推进指针
BumpAllocator（只进不退的堆）
        ↓  挂上侵入式链表，实现回收
FreeListAllocator（可复用的堆）
        ↓  用内联汇编陷入内核
sys_write / sys_read / sys_close / sys_exit
        ↓  用状态表管理打开的文件
FdTable（Arc<dyn File> 稀疏表）
```

理解这条链之后，再看内核里的 slab 分配器、系统调用表和文件子系统，你会发现它们无非是在这些原型上增加了并发保护、碎片治理、缓存局部性和更丰富的语义。底层原理，你已经掌握了。
