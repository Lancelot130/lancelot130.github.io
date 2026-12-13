---
title: MIT xv6 Chapter 2 操作系统架构
date: 2026-12-11 15:36:08
tags:
  - xv6
  - OS
catergories: 学习
---

# MIT xv6 Chapter 2 操作系统架构

## 一、操作系统核心目标与物理资源抽象

### 1、操作系统的核心需求

操作系统必须在一个统一的计算平台上同时协调与管理多个并发运行的活动。为此，操作系统的设计必须满足以下三大基本需求：

- **多路复用 (Multiplexing)**：在有限的物理 CPU 和内存资源上透明地在多个进程之间切换，使每个进程都产生独占硬件运行的假象。
- **强隔离性 (Isolation)**：为每个程序建立硬件级保护边界。若某个进程发生崩溃或包含恶意代码，其影响将被限制在该进程内部，绝不会破坏操作系统内核或其他无关进程。
- **受控交互 (Interaction)**：隔离并非完全封闭，操作系统必须提供安全、有秩序的跨进程通信与资源共享机制（如管道 Pipe）。

### 1.2 静态库模式 (Library Approach) 的缺陷

什么是静态库模式呢，简单来说就是将**系统调用打包为函数库**，放弃操作系统内核的代理访问，直接让**应用程序通过调用该函数库与硬件资源进行交互**。

在嵌入式或单任务实时系统中，应用程序常直接与静态库链接编译，直接读写硬件设备。然而在多任务通用计算机中，这种模式存在致命缺陷：

- **合作式分时的不可靠性**：无内核介入时， CPU 资源切换完全依赖应用程序主动放弃。如果某个程序进入死循环（如 `while(1)`），整个计算机系统将立刻冻结卡死。
- **缺少硬件级保护**：应用程序可以直接读写任意物理内存地址，使得单个 Bug 或恶意写操作即可抹掉整个系统的运行状态。

因此，xv6 和现代 Unix 系统选择了**禁止应用程序直接访问敏感硬件资源**，而是通过 RISC-V 的 Supervisor 模式建立硬性边界，把物理硬件**抽象为内核服务**（如文件系统、进程调度、虚拟地址空间），以此实现**强隔离**与系统稳定性。

### 3、物理资源的抽象

为了提高通用性与开发便利，操作系统在应用与硬件之间建立代理，摒弃了为不同硬件设计专属 API 的做法；而是将磁盘、串口、管道等资源统一抽象为**无结构的字节流**，并提供**文件描述符**这一统一句柄，让应用程序能以完全一致的方式（如 **read** **/** **write**）访问各类硬件。

例如**磁盘物理块被抽象为文件系统**：应用无法直接读写磁盘扇区，只能通过 `open`、`read`、`write`、`close` 系统调用请求服务，由内核统一检查权限与管理存储布局。

---

## 二、硬件特权级与系统调用边界

隔离性仅靠软件规则难以保持，必须依赖 CPU 提供的硬件特权级约束。

### 1、RISC-V 架构下的三级运行模式

RISC-V 架构的 CPU 内置了特权级标志，支持三种运行模式：

| 特权模式     | 英文名称与缩写           | 硬件权限与核心职责                                  | 在 xv6 中的应用场景                                  |
| :----------- | :----------------------- | :-------------------------------------------------- | :--------------------------------------------------- |
| **机器模式** | Machine Mode (M-mode)    | 最高特权级，可执行所有硬件指令                      | 上电启动（`entry.S` 与 `start.c`），初始化硬件后降级 |
| **主管模式** | Supervisor Mode (S-mode) | 特权模式，允许执行写页表 `satp`、开关中断等特权指令 | 运行操作系统内核（Kernel），工作在内核空间           |
| **用户模式** | User Mode (U-mode)       | 普通模式，仅允许执行基础计算指令，禁止特权指令      | 运行应用程序（Shell、cat），工作在用户空间           |

若在用户模式下试图执行特权指令，RISC-V 硬件将直接拒绝并触发异常陷入（Trap）主管模式，进行错误处理并直接杀死进程。

### 2、系统调用与 `ecall` / `sret` 机制

运行在用户态的应用程序不能直接跳转到内核空间的 C 语言函数。为实现安全跨越，RISC-V 提供了专门的系统调用硬件指令 `ecall`，系统调用的流程如下：

1.  **发起请求**：应用在 U 模式下执行 `ecall` 指令。
2.  **特权提升与强制跳转**：CPU 硬件自动将特权级提升至 Supervisor 模式，并强制跳转至内核预先在 `stvec` 寄存器中设定的统一受控入口。
3.  **内核服务与校验**：内核在 S 模式下校验系统调用参数无误后执行服务。
4.  **降级返回**：内核完成操作后执行 `sret` 指令，CPU 硬件自动将特权级降低回 User 模式，并恢复应用继续运行。

**ecall** **（硬件级提权指令）**：`ecall` 是应用程序发起的 RISC-V 汇编指令。它的提权完全由 **CPU 硬件电路自动完成**。当硬件捕获到 `ecall` 时，会自动保存上下文、将处理器运行模式从用户态（U）提升为主管态（S），并强行跳转到预设的内核地址，也就是 `stvec` 寄存器保存的地址。

**stvec** **（受控内核入口寄存器）**：`stvec` 存的正是**进入内核态的受控基地址**（如 xv6 中的 `uservec` ，负责保存上下文）。它由内核在启动时提前写入 CPU 寄存器，作为发生 `ecall` 或中断时的唯一强制跳转目标，防止恶意程序跳过参数校验去非法执行内核的其他敏感代码。

**sret** **（硬件降权返回指令）**：`sret` 不是 C 函数，而是一条**特权汇编指令**。内核处理完请求后执行它，CPU 硬件会自动完成 `ecall` 的逆过程，也就是将运行特权级从主管态（S）降低回用户态（U），并恢复 `sepc` 中保存的程序指针，让应用程序平滑继续运行。

---

## 三、内核架构对比：宏内核 vs 微内核

操作系统设计中最重要的架构决策之一是：**哪些操作系统服务应当运行在 Supervisor 模式下？**

| 系统架构         | 宏内核 (Monolithic Kernel)                      | 微内核 (Microkernel)                               |
| :--------------- | :---------------------------------------------- | :------------------------------------------------- |
| **设计理念**     | 整个操作系统服务完全运行在 Supervisor 模式中    | 极小化 Supervisor 代码，大部分 OS 服务运行在用户态 |
| **内部模块**     | 包含进程管理、内存分配、文件系统、设备驱动等    | 仅保留进程间通信 (IPC)、基础内存管理与底层硬件控制 |
| **性能表现**     | 高效，内核模块间可直接共享内存与数据结构        | 较低，频繁跨进程消息传递 (IPC) 带来上下文切换开销  |
| **安全与稳定性** | 模块界限模糊，驱动或文件系统 Bug 可导致内核死机 | 极高，单个驱动或文件服务进程崩溃不影响系统运行     |
| **代表系统**     | **xv6**、Linux、macOS、BSD                      | L4、Minix、QNX                                     |

xv6 采用了典型的 Unix 宏内核架构。虽然 xv6 代码量极其精简，但从概念模型上看，整个 OS 服务均在内核态执行。

## 四、进程模型、Sv39 内存布局与双栈隔离

在 xv6 中，进程（Process）是强隔离的基本单位。进程为应用程序提供了两个关键假象：独立的内存空间与独占的 CPU 运行环境。

### 1、 Sv39 虚拟地址空间结构

xv6 运行在 Sv39 RISC-V 模式下，指针为 64 位，硬件使用低 39 位作为虚拟地址，xv6 实际使用其中的 38 位。最大虚拟地址由限制常量定义：

$$\text{MAXVA} = 2^{38} - 1 = \text{0x3fffffffff}$$

每个进程拥有独立的页表（`p->pagetable`），其虚拟地址空间从 0 延伸至 $\text{MAXVA}$，布局如下：

| 虚拟地址区间 / 位置                        | 内存区域 (Region)        | 空间大小 / 增长方向 | 功能描述与特点                                                 |
| :----------------------------------------- | :----------------------- | :------------------ | :------------------------------------------------------------- |
| **`MAXVA` (`0x3fffffffff`)**<br>最顶端一页 | **TRAMPOLINE (蹦床页)**  | 固定 4KB            | 映射 `trampoline.S` 汇编代码，用于用户态与内核态之间的平滑切换 |
| **`MAXVA - PGSIZE`**<br>倒数第二页         | **TRAPFRAME (Trap帧页)** | 固定 4KB            | 映射保存用户态 32 个通用寄存器快照的 `trapframe` 结构体        |
| 中间保留区域                               | **未映射区域**           | 未分配空白区        | 隔开用户动态内存与特权保留页，防止内存越界访问                 |
| 动态向上增长                               | **Heap (堆区)**          | 动态扩展（向上）    | 通过 `sbrk()` 系统调用向高地址申请和分配动态内存               |
| 堆区下方                                   | **User Stack (用户栈)**  | 固定 4KB（向下）    | 存放用户代码的局部变量与函数调用栈帧                           |
| **`0x0` 起始**                             | **User Text & Data**     | 根据程序编译确定    | 存放应用程序的机器代码指令（Text）与全局/静态变量（Data）      |

**底层（用户业务区：0 \~ Heap）**：

- **0x0 起始处**：存放编译好的 C 语言二进制指令（Text）和全局变量（Data）。
- **User Stack（用户栈）**：当调用函数、分配局部变量时，栈指针从上往下压。
- **Heap（堆）**：当你调用 `malloc`（底层调用 `sbrk`）动态申请内存时，堆区从下往上增长。

**最顶层（内核特权保留区：TRAPFRAME 与 TRAMPOLINE）**：

- **TRAPFRAME** **页**：专门用来保存用户态 32 个通用寄存器数据的内存结构体。
- **TRAMPOLINE** **页（蹦床页）**：存放 `trampoline.S` 汇编代码，负责在陷入内核时切换页表。

> **关键疑问：为什么最顶端非要放这两个页？**
> _当应用执行 `ecall` 陷入内核时，CPU 硬件**并不会自动帮你切换页表**。此时 CPU 依然在使用进程的用户页表，而用户页表中是没有内核代码映射的。 为了让 CPU 有地方执行“切换页表”的汇编代码，xv6 在每个进程的用户页表和内核页表的最顶端（`MAXVA` 处），都映射了同一页相同的 `TRAMPOLINE` 代码。CPU 先跳到这里执行蹦床汇编，安全切换到内核页表后，再正式进入内核函数！_

平时 CPU 在硬件寄存器里跑代码，`trapframe` 在内存里等待。只有在**发生 Trap（例如执行** **ecall** **系统调用、或遇到硬件中断/异常）的那一瞬间**，蹦床汇编代码才会像拍照一样，把 CPU 32 个通用寄存器当前的值集中保存进 `trapframe` 内存页里保存快照。

值得一提的是，在 **xv6** 这个教学操作系统里，设计者为了让代码尽可能简单直观，做了一个简化设计：

- **固定大小的栈**：xv6 认为普通教学程序不需要无限动态增长的栈，于是在程序加载时，直接在代码段上方给用户栈分配了固定大小的空间（只给 1 页，即 4KB）。
- **堆向上自由扩展**：既然栈的大小已经固定死了，xv6 就干脆把栈放在了低处，把**上方所有无限延伸的虚拟地址空间全部留给了堆（Heap）**。当程序调用 `sbrk()` 申请更多内存时，堆就可以毫无阻碍地一直往高地址增长。

简单来说：这是 xv6 为了把内存映射代码写得简单易懂而做的特意简化，并不是现代大型 OS 的普遍做法。

### 2、核心数据结构 `struct proc`

**xv6 中 proc 的定义如下：**

```c
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  struct proc *parent;         // Parent process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID
  int trace_mask;              // 我加的 trace 掩码

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
};
```

在操作系统内核中，一个“进程”在 C 语言层面到底是什么？**它就是一个结构体变量** **struct proc**。内核在 `kernel/proc.h` 中为每个进程维护这个结构体，其中最重要的 **3 个字段** 决定了进程的命运：

**p-&gt;pagetable** **（页表基地址指针）**：

- 记录了该进程专属的三级页表根节点的物理内存地址。
- 每当 CPU 调度器决定运行这个进程时，内核就会把 `p-&gt;pagetable` 写入 RISC-V CPU 的 `satp` 寄存器中，硬件 MMU 立刻切换到该进程的虚拟内存空间.

**p-&gt;kstack** **（内核栈虚拟地址）**：

- 记录了内核专门为该进程分配的独立内核栈的地址。

**p-&gt;state** **（进程生命周期状态）**：

- 标识进程当前的运行状态：`UNUSED`（未分配）、`SLEEPING`（休眠等待 I/O）、`RUNNABLE`（就绪待调度）、`RUNNING`（正在 CPU 上运行）、`ZOMBIE`（已退出待回收）等

### 3、双栈隔离机制 (Two Stacks per Process)

xv6 为**每一个进程**都分配了**两个完全独立的栈**：

| 栈名称                                           | 运行位置 | 使用时机                               | 谁能访问？             |
| ------------------------------------------------ | -------- | -------------------------------------- | ---------------------- |
| **用户栈 (User Stack)**                          | 用户空间 | 在 U 模式下执行用户 C 代码、函数调用时 | 应用程序与内核均可访问 |
| **内核栈 (Kernel Stack,** **p-&gt;kstack** **)** | 内核空间 | 通过 `ecall` 进入 S 模式执行内核代码时 | 仅限 S 模式内核访问    |

#### 为什么要设计两个栈？直接共用用户栈不行吗？

假设没有内核栈，内核处理系统调用时直接使用应用程序的用户栈，会导致极其严重的安全隐患：

1. **栈溢出卡死内核（Bug 破坏）**：如果用户程序写了个死递归，把用户栈给写爆了（Stack Overflow），此时执行 `ecall` 陷入内核，内核刚准备压栈保存寄存器，就会因为栈空间非法而立刻引发内核 Crash（死机）。
2. **恶意攻击（Security Attack）**：恶意的用户程序可以在执行 `ecall` 前，故意把栈指针寄存器 `sp` 改成一个未映射的非法地址，或者改成内核敏感数据的地址。如果内核直接使用 `sp`，就会被恶意程序诱导破坏内核数据。

#### 解决方案：双栈隔离

xv6 的设计是：

- 应用程序在用户态随便怎么折腾用户栈，即使把用户栈彻底破坏了，也只限于用户空间。
- 一旦通过 `ecall` 陷入内核，蹦床代码的第一件事就是**强行把栈指针** **sp** **切换为内核私有的** **p-&gt;kstack**。
- **独立的** **p-&gt;kstack** **保证了内核永远运行在绝对安全、洁净的栈环境下**，哪怕应用程序的用户栈坏掉了，内核也能安全地执行代码，并可靠地杀掉（Kill）故障进程。

## 五、[xv6 的启动](https://github.com/EarthCloud/mit-xv6/blob/master/ch2%20%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/7%20xv6%E7%9A%84%E5%90%AF%E5%8A%A8.md)

结合源码的详细讲解，摘自 Earthcloud 学长的 xv6 笔记。

<div style="max-height: 700px; overflow-y: auto; border: 1px solid #e1e4e8; border-radius: 6px; padding: 12px;">

## 10. entry.S 的启动脚本

这段汇编代码是 xv6 内核运行的第一行指令。它的核心任务非常简单：**为每个 CPU 核心（Hart）分配一个独立的启动栈，并跳转到 C 语言环境。**

在 RISC-V 刚上电时，没有任何 C 语言环境（没有栈、没有变量），代码必须从汇编开始。

---

### 1. 指令逐行拆解

代码段

```
_entry:
        # 1. 加载 stack0 的起始地址到栈指针寄存器 sp
        la sp, stack0
```

- **`la` (Load Address)**：这是一个伪指令，将 `start.c` 中定义的全局数组 `stack0` 的首地址放入 `sp` 寄存器。
- **`stack0`**：内核预留的一块内存，专门用作启动初期的临时栈。

代码段

```
        # 2. 准备每个栈的大小 (4096 字节)
        li a0, 1024*4
```

- **`li` (Load Immediate)**：将立即数 `4096`（即 4KB）存入寄存器 `a0`。

代码段

```
        # 3. 获取当前 CPU 的硬件 ID (Hart ID)
        csrr a1, mhartid
```

- **`csrr` (Read CSR)**：读取控制状态寄存器。`mhartid` 存储了当前正在运行的 CPU 核心编号（例如 0, 1, 2...）。
- xv6 默认支持多核（SMP）。每个核必须有自己的栈，否则它们会互相踩踏内存。

代码段

```
        # 4. 计算偏移量并设置 sp 指针
        addi a1, a1, 1      # a1 = hartid + 1
        mul a0, a0, a1      # a0 = 4096 * (hartid + 1)
        add sp, sp, a0      # sp = stack0 + (4096 * (hartid + 1))
```

- **逻辑**：由于栈在 RISC-V 中是**向下生长**的（向低地址生长），所以 `sp` 必须指向该核所属栈空间的**最高地址**。
- **示例**：
  - Hart 0 的 `sp` = `stack0` + 4096
  - Hart 1 的 `sp` = `stack0` + 8192

---

### 2. 跳转到 C 语言

代码段

```
        # 5. 调用 start.c 中的 start() 函数
        call start
```

- 有了栈，C 语言的函数调用（保存返回地址、局部变量等）就能正常工作了。
- `call start` 标志着内核从汇编时代正式进入 C 语言时代。

代码段

```
spin:
        j spin
```

- 如果 `start()` 函数因为某种原因返回了（正常情况下它不应该返回），CPU 会进入这个死循环（spin），防止跑飞到非法指令区。

---

### 3. 为什么需要这段代码？（透明性的起点）

正如你之前提到的**透明性**，在 `start()` 函数运行之后，内核会进一步配置页表和中断。

- **硬件屏蔽**：这段汇编直接操作物理寄存器（`sp`, `a0`, `a1`）和 CSR（`mhartid`）。
- **环境初始化**：它建立了最基础的“运行时环境”。只有这里分配好了 `sp`，后续在 C 语言里定义的局部变量才能通过偏移量 `sp + offset` 被正确访问。

## 11. start 启动函数

函数`start`执行一些仅在机器模式下允许的配置，然后切换到管理模式。RISC-V提供指令`mret`以进入管理模式，该指令最常用于将管理模式切换到机器模式的调用中返回。而`start`并非从这样的调用返回，而是执行以下操作：它在寄存器`mstatus`中将先前的运行模式改为管理模式，它通过将`main`函数的地址写入寄存器`mepc`将返回地址设为`main`，它通过向页表寄存器`satp`写入0来在管理模式下禁用虚拟地址转换，并将所有的中断和异常委托给管理模式。

在进入管理模式之前，`start`还要执行另一项任务：对时钟芯片进行编程以产生计时器中断。清理完这些“家务”后，`start`通过调用`mret`“返回”到管理模式。这将导致程序计数器（PC）的值更改为`main`(**_kernel/main.c_**:11)函数地址。

在 `entry.S` 完成了最基础的栈设置后，CPU 仍处于最高权限的 **机器模式 (Machine Mode)**。`start()` 函数的核心任务是：**完成硬件底层的初步配置，并从机器模式“降级”切换到内核通常运行的 监管者模式 (Supervisor Mode)，最终跳转到 `main()` 函数。**

以下是代码的逐段详细解析：

---

### 1. 设置特权级转换 (Privilege Mode Transition)

```c
  unsigned long x = r_mstatus();
  x &= ~MSTATUS_MPP_MASK;
  x |= MSTATUS_MPP_S;
  w_mstatus(x);
```

- **逻辑**：RISC-V 使用 `mstatus` 寄存器的 `MPP` 位来记录“执行 `mret` 指令后应该进入哪个模式”。
- **操作**：代码将 `MPP` 位设置为 `S` 模式（Supervisor）。这样当函数末尾执行 `mret` 时，硬件会自动将特权级切换到 S 模式。

---

### 2. 设置跳转目标 (Setting the Entry Point)

```c
  w_mepc((uint64)main);
```

- **逻辑**：`mepc` (Machine Exception Program Counter) 寄存器存储了执行 `mret` 后 CPU 应该跳转到的地址。
- **操作**：将 `main` 函数的地址写入 `mepc`。这意味着切换到 S 模式后，CPU 将从内核的 `main()` 函数开始执行。

---

### 3. 禁用分页与中断委托 (Disabling Paging & Delegation)

```c
  w_satp(0);
```

- **操作**：将 `satp` 寄存器置 0 意味着在启动初期**禁用虚拟内存分页**，此时 CPU 直接访问物理地址。

```c
  w_medeleg(0xffff);
  w_mideleg(0xffff);
```

- **逻辑**：默认情况下，所有异常和中断都在 M 模式处理。
- **操作**：通过“委托”寄存器，将几乎所有的异常（medeleg）和中断（mideleg）交给 S 模式处理，这样内核才能通过我们之后要写的系统调用逻辑来接管异常。

---

### 4. 开启内核中断支持

```c
  w_sie(r_sie() | SIE_SEIE | SIE_STIE | SIE_SSIE);
```

- **操作**：开启 S 模式下的外部中断（SEIE）、时钟中断（STIE）和软件中断（SSIE）。

```c
  timerinit();
```

- **操作**：调用 `timerinit` 配置 CLINT（核心本地中断器）以产生时钟中断。这是实现你之前提到的**透明分时共享**的基础。

---

### 5. 存储 CPU ID (The `tp` Register)

```c
  int id = r_mhartid();
  w_tp(id);
```

- **逻辑**：在 S 模式下直接读取 `mhartid` 可能受限。
- **操作**：趁着还在 M 模式，读取当前核心 ID 并存入 `tp` (Thread Pointer) 寄存器。 以后内核代码只需调用 `cpuid()`（读取 `tp`）就能知道当前在哪个核上运行。

---

### 6. 飞跃：执行 `mret`

```c
  asm volatile("mret");
```

- **核心动作**：这是一条特殊的汇编指令。它会同时完成两件事：
  1. 根据此前设置的 `mstatus`，将特权级从 **Machine** 切换为 **Supervisor**。
  2. 跳转到 `mepc` 指向的地址，即执行 `main()`。

---

### 💡 为什么不直接在 M 模式下跑整个内核？

这是为了**安全性（Isolation）**。 M 模式权限太高，可以直接改写硬件任何角落。 将内核运行在 S 模式，而将用户程序运行在 U 模式（User），可以利用页表和硬件限制实现多层保护。

## 12. main 入口函数

```c
void

main()

{

  if(cpuid() == 0){

    consoleinit();

    printfinit();

    printf("\n");

    printf("xv6 kernel is booting\n");

    printf("\n");

    kinit();         // physical page allocator

    kvminit();       // create kernel page table

    kvminithart();   // turn on paging

    procinit();      // process table

    trapinit();      // trap vectors

    trapinithart();  // install kernel trap vector

    plicinit();      // set up interrupt controller

    plicinithart();  // ask PLIC for device interrupts

    binit();         // buffer cache

    iinit();         // inode cache

    fileinit();      // file table

    virtio_disk_init(); // emulated hard disk

    userinit();      // first user process

    __sync_synchronize();

    started = 1;

  } else {

    while(started == 0)

      ;

    __sync_synchronize();

    printf("hart %d starting\n", cpuid());

    kvminithart();    // turn on paging

    trapinithart();   // install kernel trap vector

    plicinithart();   // ask PLIC for device interrupts

  }



  scheduler();        

}
```

xv6支持SMP，这是它与其他教学用操作系统不同的地方。通过以上代码我们可以看到，当我们以多核方式运行xv6时，从核（hart 0外的其他hart）会先自旋等待主核完成必要的初始化，再对从核进行初始化，最后调用调度器开始跑第一个用户程序。

必要说明：

---

### 1. `__sync_synchronize()`：内存屏障 (Memory Barrier)

这并不是一个普通的函数，而是一个由编译器（GCC/Clang）提供的**内置原语（Built-in）**。它告诉 CPU 和编译器：**在这里筑起一道墙。**

- **防止指令重排**：为了提高性能，现代 CPU 和编译器经常会打乱指令的执行顺序。例如，主核在初始化时：
  ```c
  kinit();    // A
  started = 1; // B
  ```
  如果没有屏障，CPU 可能认为 A 和 B 互不依赖，从而先执行 B。此时，从核看到 `started == 1` 冲了进去，但 `kinit` 还没写完，系统直接崩溃。
- **确保内存可见性**：该指令生成 RISC-V 的 `fence` 汇编指令。它强制要求当前核心将所有挂起的“写操作”刷入内存，并确保其他核心能读到最新的值。

附带编写xv6常用的内置函数：

### 🛠️ 编写操作系统必备的 GCC Built-in 总结

在 xv6 或 Linux 内核开发中，以下内置函数是出现频率最高、最不可或缺的：

#### 1. 并发与同步 (Atomic Operations)

在多核 (SMP) 环境下，这些函数确保内存操作的原子性。

- **`__sync_synchronize()`**: 产生一个全内存屏障（Full Memory Barrier），确保指令不被乱序执行。
- **`__sync_lock_test_and_set(&lock, value)`**: 原子性地将 `value` 写入 `lock` 并返回旧值。这是实现**自旋锁 (Spinlock)** 的核心。
- **`__sync_lock_release(&lock)`**: 原子性地释放锁并清零。

#### 2. 内存与指针操作 (Memory Utilities)

内核经常需要手动管理内存布局或初始化结构体。

- **`__builtin_memset(dest, c, n)`**: 虽然内核通常会自己实现 `memset`，但在某些编译器优化场景下，GCC 会自动调用这个内置版本以提高速度。
- **`__builtin_memcpy(dest, src, n)`**: 同上，用于高效的内存拷贝。
- **`__builtin_return_address(level)`**: 返回当前函数（或其调用者）的返回地址。常用于**内核堆栈回溯 (Stack Backtrace)** 和调试。

#### 3. 性能优化与分支预测 (Optimization Hints)

内核代码对执行路径的效率要求极高。

- **`__builtin_expect(exp, c)`**: 告诉编译器表达式 `exp` 的值大概率是 `c`。
  - 在内核中常用宏包装：`#define likely(x) __builtin_expect(!!(x), 1)`。
  - **作用**：帮助编译器优化流水线和分支预测，减少 CPU 指令跳转开销。
- **`__builtin_unreachable()`**: 告诉编译器代码永远不会到达此处。用于优化那些本该死循环或必定异常退出的路径。

#### 4. 类型与对齐 (Type & Alignment)

- **`__builtin_types_compatible_p(t1, t2)`**: 判断两个类型是否兼容。在编写通用的内核宏时非常有用。
- **`__builtin_offsetof(type, member)`**: 获取结构体成员的偏移量。xv6 和 Linux 内核中的 `container_of` 宏底层往往依赖它。

## 13. userinit 第一个用户程序

```c
// Set up first user process.

void

userinit(void)

{

  struct proc *p;

  p = allocproc();

  initproc = p;

  // allocate one user page and copy init's instructions

  // and data into it.

  uvminit(p->pagetable, initcode, sizeof(initcode));

  p->sz = PGSIZE;

  // prepare for the very first "return" from kernel to user.

  p->trapframe->epc = 0;      // user program counter

  p->trapframe->sp = PGSIZE;  // user stack pointer

  safestrcpy(p->name, "initcode", sizeof(p->name));

  p->cwd = namei("/");

  p->state = RUNNABLE;

  release(&p->lock);

}
```

在`main`(**_kernel/main.c_**:11)初始化几个设备和子系统后，便通过调用`userinit` (**_kernel/proc.c_**:212)创建第一个进程，第一个进程执行一个用RISC-V程序集写的小型程序：initcode.S (user/initcode.S:1)，它通过调用`exec`系统调用重新进入内核。

### 1. 代码逐行详解

```c
void userinit(void) {
  struct proc *p;

  // 1. 分配进程结构体
  p = allocproc();
  initproc = p;
```

- **`allocproc()`**：在全局进程表 `proc[NPROC]` 中找一个 `UNUSED` 状态的槽位，初始化其内核栈、进程 ID (PID) 等基础数据。
- **`initproc`**：将这个进程记录在全局变量 `initproc` 中，它是以后所有孤儿进程的“收容所”。

```c
  // 2. 初始化虚拟内存与注入 initcode
  uvminit(p->pagetable, initcode, sizeof(initcode));
  p->sz = PGSIZE;
```

- **`uvminit()`**：这是核心步骤。它为进程分配一页（4096 字节）物理内存，并将硬编码在内核里的 `initcode` 机器码拷贝进去。
- **`p->sz`**：设置进程的内存大小为一页。此时，进程的虚拟地址 `0` 处就是 `initcode` 指令的起始位置。

```c
  // 3. 伪造“中断返回”现场
  p->trapframe->epc = 0;      // 用户程序计数器
  p->trapframe->sp = PGSIZE;  // 用户栈指针
```

- **`epc = 0`**：告诉 CPU，当从内核态切换到用户态时，从虚拟地址 `0` 开始执行（即 `initcode`）。
- **`sp = PGSIZE`**：将用户栈指针指向这一页内存的顶部（栈向下生长）。

```c
  // 4. 设置基本信息与状态
  safestrcpy(p->name, "initcode", sizeof(p->name));
  p->cwd = namei("/");         // 设置根目录为当前工作目录
  p->state = RUNNABLE;         // 标记为就绪状态
  release(&p->lock);           // 释放进程锁
}
```

- **`RUNNABLE`**：一旦状态变为“就绪”，主核或其他核的 `scheduler()`（调度器）就会在下一轮循环中选中它并运行。

### 2. `userinit` 建立的进程内存布局

第一个进程的内存结构非常简单，只有一个物理页：

| **虚拟地址** | **内容**          | **说明**                         |
| ------------ | ----------------- | -------------------------------- |
| **0x0000**   | `initcode` 指令   | 包含 `exec("/init")` 的机器码    |
| **...**      | 空闲空间          | 用于 `initcode` 运行时的临时数据 |
| **0x1000**   | 栈顶 (Initial SP) | 指向 `PGSIZE` (4096)             |

### 3. 为什么这个函数很重要？

`userinit` 完成了从**内核环境**向**用户环境**的跨越。它手动配置了三件大事：

1. **物理资源**：通过 `kalloc` 分配了第一页用户内存。
2. **映射关系**：通过 `uvminit` 建立了第一张用户页表。
3. **运行环境**：通过 `trapframe` 伪造了一个看起来像是刚被中断的用户态现场。

### 4. initcode 讲解

在 `userinit` 函数中，`initcode` 是 xv6 系统启动的**“第一把火”**。它是一段极小的、直`initcode` 的本质是一个**二进制镜像**（Binary Blob）。它并不是一个普通的 C 函数，而是由 `user/initcode.S` 汇编文件编译出来的**机器指令流**。

在内核编译时，编译器将这段汇编代码转换成 RISC-V 指令，并将其直接嵌入到内核的二进制数据段中。`userinit` 的任务就是创建一个空进程，然后把这段“死数据”像灌装饮料一样灌进这个进程的虚拟内存空间。接用机器码硬编码在内核里的程序。

由于这是系统第一个进程，此时还没有 `exec` 对应的文件系统支持，所以它必须“白手起家”。它的核心任务只有一件事：**通过系统调用加载真正的 `/init` 程序**。

它的逻辑伪代码如下：

1. **准备参数**：将字符串 `"/init"` 的地址放入寄存器。
2. **触发系统调用**：执行 `exec("/init", argv)` 指令。
3. **死循环**：如果 `exec` 失败，就进入死循环。

这就是操作系统“鸡生蛋，蛋生鸡”问题的解法：

- 用户态程序需要 `exec` 系统调用才能从磁盘加载。
- 但 `exec` 必须在某个已经存在的进程中运行。
- `userinit` 配合 `initcode` 手动创造了这个“始祖进程”。一旦 `initcode` 成功执行了 `exec("/init")`，它就会被真正的 `/init` 程序覆盖，从而开启我们熟悉的 Shell 环境。

## 14. userinit.S 用户态起始程序

```
# Initial process that execs /init.

# This code runs in user space.



#include "syscall.h"



# exec(init, argv)

.globl start

start:

        la a0, init

        la a1, argv

        li a7, SYS_exec

        ecall



# for(;;) exit();

exit:

        li a7, SYS_exit

        ecall

        jal exit



# char init[] = "/init\0";

init:

  .string "/init\0"



# char *argv[] = { init, 0 };

.p2align 2

argv:

  .long init

  .long 0
```

这段汇编代码 `user/initcode.S`是 xv6 系统中**第一个在用户态（User Mode）运行的程序**。它的唯一使命是“点火”：通过调用系统调用来加载并运行真正的初始化程序 `/init`。

以下是这段代码的详细拆解：

---

### 1. 准备 `exec` 系统调用的参数

在 RISC-V 的调用约定中，函数或系统调用的参数通常通过 `a0`, `a1` 等寄存器传递。

代码段

```
# exec(init, argv)
start:
        la a0, init   # 将字符串 "/init\0" 的地址加载到 a0
        la a1, argv   # 将参数数组 argv 的地址加载到 a1
```

- **`la a0, init`**：`init` 标签指向的是字符串 `"/init\0"`。这是 `exec` 系统调用的第一个参数，即要执行的文件路径。
- **`la a1, argv`**：`argv` 标签指向一个指针数组。按照 `exec` 的要求，第二个参数必须是一个以 `NULL` 结尾的数组，其中 `argv[0]` 通常是程序名。

---

### 2. 触发系统调用 (`ecall`)

这是从用户态切换到内核态的关键时刻。

代码段

```
        li a7, SYS_exec  # 将系统调用号（SYS_exec）放入 a7
        ecall            # 触发环境调用（Environment Call）
```

- **`li a7, SYS_exec`**：内核通过 `a7` 寄存器来识别用户想要执行哪一个系统调用。
- **`ecall`**：这是一条硬件指令。执行它会引发一个异常（Trap），导致 CPU 暂停当前用户程序的运行，提升特权级到 **Supervisor Mode**，并跳转到内核预设的异常处理入口（`trampoline`）。

---

### 3. 错误处理与退出

正常情况下，`exec` 成功后会覆盖当前进程的内存，永远不会返回到这里。如果代码运行到了 `exit` 标签，说明 `exec` 失败了。

代码段

```
exit:
        li a7, SYS_exit  # 如果 exec 失败，准备调用 exit 系统调用
        ecall            # 再次触发 ecall 进入内核注销进程
        jal exit         # 如果 exit 也失败了，就在这里死循环（Jump and Link）
```

---

### 4. 数据段定义

这些数据会被 `userinit` 函数通过 `uvminit` 拷贝到物理内存页中。

代码段

```
init:
  .string "/init\0"      # 定义文件路径字符串

.p2align 2               # 确保 4 字节对齐（指针需要对齐访问）
argv:
  .long init             # argv[0] 指向上面的字符串地址
  .long 0                # argv[1] 为 NULL，标记数组结束
```

## 15. init.c 用户态初始化程序

```c
// init: The initial user-level program



#include "kernel/types.h"

#include "kernel/stat.h"

#include "kernel/spinlock.h"

#include "kernel/sleeplock.h"

#include "kernel/fs.h"

#include "kernel/file.h"

#include "user/user.h"

#include "kernel/fcntl.h"



char *argv[] = { "sh", 0 };



int

main(void)

{

  int pid, wpid;



  if(open("console", O_RDWR) < 0){

    mknod("console", CONSOLE, 0);

    open("console", O_RDWR);

  }

  dup(0);  // stdout

  dup(0);  // stderr



  for(;;){

    printf("init: starting sh\n");

    pid = fork();

    if(pid < 0){

      printf("init: fork failed\n");

      exit(1);

    }

    if(pid == 0){

      exec("sh", argv);

      printf("init: exec sh failed\n");

      exit(1);

    }



    for(;;){

      // this call to wait() returns if the shell exits,

      // or if a parentless process exits.

      wpid = wait((int *) 0);

      if(wpid == pid){

        // the shell exited; restart it.

        break;

      } else if(wpid < 0){

        printf("init: wait returned an error\n");

        exit(1);

      } else {

        // it was a parentless process; do nothing.

      }

    }

  }

}
```

在内核搭起第一个用户进程后，之后发生的一切都很简单了。init.c拉起了一个shell，使得用户程序可以正常运转。

</div>

## 六、真实世界

- 多线程机制 (Threads)：xv6 进程内部只有单条执行流（单线程）。而 Linux/Windows 支持一个进程包含多个共享地址空间
  的线程。Linux 通过 clone() 系统调用精细控制线程间共享的资源。
- 内核架构：Linux 采用宏内核；L4 / Minix / QNX 采用微内核，广泛应用于嵌入式与高安全领域。
