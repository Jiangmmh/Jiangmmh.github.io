---
title: "Rust: 深入理解子进程与管道（Process & Pipes）"
date: '2026-11-23T18:43:52+08:00'
draft: false
tags: [进程, 管道]
categories: [Rust, 开源操作系统训练营]
---

在 Unix/Linux 系统中，启动外部命令并与之交换数据，本质上是操作系统内核原语与用户态封装之间的协作。Rust 标准库通过 `std::process::Command` 和 `Stdio::piped()`，将底层的 `fork()`、`execve()`、`pipe()`、`dup2()` 和 `waitpid()` 封装成了类型安全、资源自动回收的接口。

本文将围绕一套经典的 Rust 进程与管道练习（涵盖 `run_command`、`pipe_through_cat`、`get_exit_code`、`run_command_with_result` 与 `pipe_through_grep`），系统梳理背后的操作系统原理、常见陷阱，并补充生产实践中更稳健的处理方式。


## 一、核心 OS 原语与 Rust 映射

理解进程间通信（IPC）和子进程管理时，看清“Rust API 做了什么”和“内核实际发生了什么”同样重要：

1. **进程创建：`Command::new()` + `.spawn()` / `.output()` / `.status()` → `fork()` + `execve()`**
* `fork()` 复制当前进程上下文生成子进程；`execve()` 用目标可执行文件替换子进程的内存镜像（代码段、数据段、栈等）。
* 注意：`Command::new(program)` 本身只是一个**配置构建器（Builder）**，并不会立即创建进程；真正触发系统调用的是 `.spawn()`、`.output()` 或 `.status()`。


2. **管道建立与重定向：`Stdio::piped()` → `pipe()` + `dup2()`**
* 匿名管道（pipe）是内核维护的一块环形缓冲区，提供单向字节流，通常用于父子进程通信。
* `pipe()` 创建一对文件描述符（读端 `fd[0]` 与写端 `fd[1]`）；在子进程 `execve()` 之前，通过 `dup2()` 将管道端重定向到子进程的标准输入（`stdin`, fd 0）或标准输出（`stdout`, fd 1）。
* 如果不显式指定 `.stdout(Stdio::piped())`，子进程默认继承父进程的标准输出，数据会直接流向终端或父进程的 `stdout`，父进程无法在内存中捕获字节流。


3. **等待与回收：`.wait()` / `.output()` / `.status()` → `waitpid()`**
* 父进程需要通过 `waitpid()` 等待子进程结束并回收退出状态，避免产生**僵尸进程（Zombie Process）**。
* `ExitStatus::code()` 提取的是正常退出时的退出码（通常为 `0..=255`）；若进程被信号终止（如 `SIGKILL`、`SIGPIPE`），`.code()` 会返回 `None`。


4. **资源与生命周期管理：RAII 与 `drop()` → `close()`**
* 文件描述符属于稀缺内核资源。Rust 利用所有权机制在句柄被 `drop` 时关闭对应的文件描述符。
* **双向管道中最经典的死锁/阻塞点**：父进程持有子进程 `stdin` 的写端句柄。如果父进程写完数据后不及时 `drop(stdin)`，写端一直保持打开状态，子进程（如 `cat` 或 `grep`）就会一直等待更多输入而无法收到 `EOF`，从而卡死。



## 二、五个练习场景拆解与实现要点

### 1. 基础命令执行与输出捕获：`run_command`

目标：运行命令并捕获其标准输出字符串。

* **关键点**：配置 `.stdout(Stdio::piped())`，调用 `.output()` 等待子进程结束并收集 `Output { status, stdout, stderr }`，再通过 `String::from_utf8` 将 `Vec<u8>` 转为 `String`。
* **补充细节**：`.output()` 会同时收集 `stdout` 和 `stderr`（默认 `stderr` 继承父进程，除非也设为 `Stdio::piped()` 或 `Stdio::null()`）。

```rust
pub fn run_command(program: &str, args: &[&str]) -> String {
    // TODO: Use Command::new to create process
    // TODO: Set stdout to Stdio::piped()
    // TODO: Execute with .output() and get output 
    // TODO: Convert stdout to String and return 

    let output = Command::new(program)
            .args(args)
            .stdout(Stdio::piped()) 
            .output()
            .expect("failed to execute process");
    
    String::from_utf8(output.stdout)
        .expect("child process produced invalid UTF-8")
}
```


### 2. 双向管道与 EOF 信号：`pipe_through_cat`

目标：通过管道向 `cat` 写入数据，再读取它的标准输出。

* **关键点**：
1. 同时设置 `.stdin(Stdio::piped())` 和 `.stdout(Stdio::piped())`，使用 `.spawn()` 启动子进程。
2. 通过 `child.stdin.take()` 取出写端所有权，写入字节后**立刻 `drop(stdin)**` 关闭写端，向 `cat` 发送 `EOF`。
3. 读取 `child.stdout` 全部内容后调用 `child.wait()` 回收子进程。

```rust
pub fn pipe_through_cat(input: &str) -> String {
    // TODO: Create "cat" command, set stdin and stdout to piped
    // TODO: Spawn process
    // TODO: Write input to child process stdin
    // TODO: Drop stdin to close pipe (otherwise cat won't exit)
    // TODO: Read output from child process stdout

    // 通过spawn()获取子进程句柄
    let mut child = Command::new("cat")
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .spawn()
        .expect("failed to spawn cat process");

    // stdin.take() 获取子进程管道输入的句柄
    if let Some(mut stdin) = child.stdin.take() {
        stdin
            .write_all(input.as_bytes())
            .expect("failed to write to child stdin");
        drop(stdin);
    }

    // stdout.take() 获取子进程管道输出的句柄
    let mut output = String::new();
    if let Some(mut stdout) = child.stdout.take() {
        stdout
            .read_to_string(&mut output)
            .expect("failed to read from child stdout");
    }

    // 等待子进程结束
    child.wait().expect("failed to wait for child process");
    output
}
```

* **进阶提示**：当输入数据量较大、可能超过内核管道缓冲区容量时，若父进程先死等子进程退出再读 `stdout`，或子进程写满 `stdout` 缓冲区阻塞，可能发生互相等待；按“先写完并关闭 `stdin` → 再读完 `stdout` → 最后 `wait()`”的顺序能避开最常见的单向阻塞。



### 3. 退出状态码获取：`get_exit_code`

目标：通过 `sh -c {command}` 执行 shell 语句并返回退出码。

* **关键点**：使用 `.status()` 只需获取 `ExitStatus`，无需在内存中缓冲大量输出；调用 `status.code().unwrap_or(-1)` 处理被信号终止返回 `None` 的情况。
* **安全与边界补充**：在真实业务中，直接把拼接后的字符串传给 `sh -c` 存在 shell 注入风险；如果不需要 shell 语法（如管道、通配符、环境变量展开），应优先直接 `Command::new(prog).args(args)`。

```rust
pub fn get_exit_code(command: &str) -> i32 {
    // TODO: Use Command::new("sh").args(["-c", command])
    // TODO: Execute and get status
    // TODO: Return exit code
    let st = Command::new("sh")
            .args(["-c", command])
            .status()
            .expect("failed to execute shell command");

    st.code().unwrap_or(-1)
}
```


### 4. 规范的错误处理传播：`run_command_with_result`

目标：替代 `.expect()`，将进程启动失败、I/O 错误或非 UTF-8 输出统一转换为 `io::Result<String>`。

* **关键点**：
* `.output()?` 直接向上传播 `std::io::Error`（例如命令不存在时的 `NotFound`、权限不足时的 `PermissionDenied`）。
* `String::from_utf8(output.stdout)` 失败时返回 `FromUtf8Error`，通过 `.map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))` 统一归入 `io::Error`。

```rust
pub fn run_command_with_result(program: &str, args: &[&str]) -> io::Result<String> {
    // TODO: Use Command::new to create process
    // TODO: Set stdout to Stdio::piped()
    // TODO: Execute with .output() and handle Result
    // TODO: Convert stdout to String with from_utf8, mapping errors to io::Error
    let output = Command::new(program)
            .args(args)
            .stdout(Stdio::piped())
            .output()?;
    
    // 处理错误的方法
    String::from_utf8(output.stdout)
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))
}
```



### 5. 多行流式交互与过滤：`pipe_through_grep`

目标：向 `grep <pattern>` 逐行输入文本，按行读取过滤结果并拼接返回。

* **关键点**：
* 写端使用 `writeln!(stdin, "{line}")` 逐行写入，写完后 `drop(stdin)` 关闭写端，触发 `grep` 结束读循环并输出匹配结果。
* 读端用 `BufReader::new(stdout)` 配合 `.lines()` 按行迭代，再通过 `writeln!(result, "{matched}")` 重建带换行的结果字符串，最后 `c.wait()` 回收进程。


* **补充细节**：在 `grep` 的测试场景中，若没有任何行匹配，系统 `grep` 通常以退出码 `1` 结束，这在 Unix 语义中表示“未找到匹配”而非程序崩溃；`c.wait()` 仍会正常返回 `Ok(ExitStatus)`。

```rust
pub fn pipe_through_grep(pattern: &str, input: &str) -> String {
    // TODO: Create "grep" command with pattern, set stdin and stdout to piped
    // TODO: Spawn process
    // TODO: Write input lines to child stdin
    // TODO: Drop stdin to close pipe
    // TODO: Read output from child stdout line by line
    // TODO: Collect and return matching lines
    let mut c = Command::new("grep")
            .arg(pattern)
            .stdin(Stdio::piped())
            .stdout(Stdio::piped())
            .spawn()
            .expect("failed to spawn grep process");
    
    if let Some(mut stdin) = c.stdin.take() {
        for line in input.lines() {
            writeln!(stdin, "{line}").expect("failed to write line to grep stdin");
        }
        // 显式关闭写端，向 grep 发送 EOF
        drop(stdin);
    }

    let mut result = String::new();
    if let Some(stdout) = c.stdout.take() {
        let reader = BufReader::new(stdout);
        for line in reader.lines() {
            let matched = line.expect("failed to read line from grep stdout");
            let _ = writeln!(result, "{matched}");
        }
    }
    
    c.wait().expect("failed to wait for grep process");
    result
}
```

## 三、实践中的工程补充建议

在把这类管道代码带入更复杂的真实项目时，还有几个值得留意的工程细节：

* **区分 `stdout` 与 `stderr`**：外部工具报错常写往 `stderr`。排查失败原因时，建议同时捕获 `stderr` 或在错误日志中附带退出状态与 `stderr` 内容，而不是只看 `stdout`。
* **注意 `SIGPIPE`**：当子进程提前退出（例如 `grep` 遇到某些标志或提前关闭读端），父进程继续向 `stdin` 写入可能会触发 `BrokenPipe`（`io::ErrorKind::BrokenPipe`）。显式处理 `Write` 错误能避免程序意外 panic。
* **控制缓冲区与并发读写**：若未来需要同时向子进程持续写入大量数据并流式读取输出，单线程“先全写完再全读”可能受限于管道缓冲区大小，通常需要结合多线程或异步 I/O（如 `tokio::process::Command`）拆分读写。
