---
theme: ../seriph-theme
fonts:
  sans: 'PT Serif, Noto Color Emoji'
  serif: 'PT Serif, Noto Color Emoji'
background: /ics-bg.png
title: ICS Lab - Assembly
info: |
  Introduction to Assembling Programming

# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: fade
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 50min
---

# 计算机系统基础Ⅱ实验

## Linux 与 DOS 上的汇编

<style>
/* 字体：思源黑体（副标题/作者）、思源宋体（主标题回退）取自 Google Fonts */
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500&family=Noto+Serif+SC:wght@500;600&display=swap");

.slidev-layout.cover {
  --navy: #16324f;
  --gray: #4d4d4d;
  position: relative;
  padding: 0 9%;
  text-align: left;
  color: #000 !important;
  /* 浅蓝科技电路图；去掉主题默认叠加的黑色遮罩 */
  background: url("/ics-bg.png") center/cover no-repeat !important;
}

/* 半透明白色渐变遮罩：弱化背景干扰、保证文字可读 */
.slidev-layout.cover::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  background: linear-gradient(100deg,
    rgba(255, 255, 255, .95) 0%,
    rgba(255, 255, 255, .85) 32%,
    rgba(255, 255, 255, .4) 58%,
    rgba(255, 255, 255, 0) 78%);
}

.slidev-layout.cover > * { z-index: 1; }

/* 主标题：华文中宋，深藏青，字距微宽 */
.slidev-layout.cover h1 {
  margin: 0 0 1.2rem;
  color: var(--navy) !important;

  font: 600 3.6rem/1.15 "华文中宋", "STZhongsong", "Noto Serif SC", "Songti SC", SimSun, serif;
  letter-spacing: .08em;
}

/* 副标题 / 作者：思源黑体，深灰 */
.slidev-layout.cover :is(h2, .cover-author) {
  margin: 0;
  color: var(--gray) !important;
  font-family: "Noto Sans SC", "Source Han Sans SC", "思源黑体", sans-serif;
  font-weight: 400;
}
.slidev-layout.cover h2 { font-size: 1.7rem; letter-spacing: .18em; }
/* 作者：左下角，左对齐 */
.slidev-layout.cover .cover-author {
  position: absolute;
  left: 9%;
  bottom: 2.6rem;
  z-index: 1;
  font-size: 1.05rem;
  letter-spacing: .12em;
}
</style>

---

# 课程事务
Class logistics

⚠️ [Lab2 截止 12 月 18 日 23:59（今晚）]{.text-orange-500}
Online Judge 将会同时关闭 {.opacity-60}

Lab3 DOSLab 预计今晚 20:00 发布在智慧树(AI 教学中心)平台，截止时间 **2027 年 1 月 4 日 23:59**.

2027 年 1 月 1 日（周五）*元旦放假*，因此实验截止时间延长到 1 月 4 日晚，好好过个元旦👴

**实验要求**（详细要求见[实验讲义](https://chrjeb.cn/ics-lab3.html)）：
- **文件命名** `Lab3-姓名-学号.pdf` 和 `Lab3-Code-姓名-学号.zip`
- **实验报告内容** 包括实验过程（重点：简述程序的思路）与截图（编写代码、汇编并运行程序）、遇到的问题（如果有）.

**实验内容**：

本次实验，你允许在**AI**的辅助下阅读相关文档，但需要自己独立完成汇编代码的编写与调试。

**NOTE** 本次实验检查形式为**课上检查**

---

# 实验展示
Presentation

- `3cedb46f7f0fb13be21294a21d1f1c2273ab9debc3ef737f4d910fa6667dc49e` - Lab2 BombLab（11.20）
- `ef1ab43f38cfd68bb731ef7fe1bae3f1563f8905f8747a048cc7048998456af8` - Lab2 BombLab（12.11，上周）
- `28761b4773da301b38f9960060cdad646c6dcb4578f1507b60e7d95c7f3fefec` - Lab2 BombLab

为了~~好玩~~保护隐私，上面是同学的 `学号||姓名` sha256

```bash
$ echo "114514张三" | sha256sum
53fdd7f13a22d4a0e793df1c8f480960512ddc44d65d552e680b99d62e96b4f0  -
```

---

# Plan for Today

- A hello world program on Linux
- A hello world program on DOS
- RTFM

![20261210-db397c3a6f5dff5e.png](/20261210-db397c3a6f5dff5e.png){ .w-500px .mx-auto }

---

# Assemblers
Architectures -> Assemblers

**GAS**

GNU as is really a family of assemblers. as is primarily intended to assemble the output of the GNU C compiler gcc for use by the linker ld. Nevertheless, we’ve tried to make as assemble correctly everything that other assemblers for the same machine would assemble.

**NASM**

The Netwide Assembler, NASM, is an 80x86 and x86-64 assembler designed for portability and modularity. It supports a range of object file formats, including Linux and BSD a.out, ELF, Mach-O, 16-bit and 32-bit .obj (OMF) format, COFF (including its Win32 and Win64 variants.)

**MASM**

Microsoft® Macro Assembler (MASM) provides a logical programming syntax suited to the segmented architecture of the 8086, 8088, 80186, 80188, 80286, and 80386 microprocessors (8086-family), and the 8087, 80287, and 80387 math coprocessors (8087-family).

---

# A hello world program on Linux
AT&T VS. Intel

尽管已经提到过，我们还是要再次强调 *AT&T* 语法与 *Intel* 语法之间的区别，因此接下来我们会通过 *NASM* 和 *GAS* 两种汇编器来讲解 *AT&T* 和 *Intel* 语法。

想要写出一个 Hello World 汇编程序，可以先从 C 语言入手，编译一个简单的 Hello World 程序：

```c
#include <stdio.h>
int main() {
  printf("Hello World!\n");
  return 0;
}
```

*注：我们以 32 位程序举例，在 Linux 上编写一个汇编程序，当我们提到 32 位程序时，即是指一个能在 i386、80386、x86 机器上运行的程序（前面这些术语都是指同一个平台）。**后文不再区分***

---

# 纠正
如何正确地初始化数据

在上节课有一个小细节需要纠正一下，我们曾用 `.byte` 初始化 `n`，但这只是定义了一个字节，用下面的示意图来表示 `n` 处四个字节的内存情况：

```asm
n:
	.byte	0x12
/*
  | 0x12 | 0x?? | 0x?? | 0x?? |
*/
```

我们在 `.text` 中的代码是：

```asm
	movl	$n, %ebx
	movl	(%ebx), %eax
```

因此会从 `n` 的内存取出四个字节，当三个未知字节的值恰好是 0 的时候，`EAX` 的值是 `0x00000012`，而若三个未知字节中存的是脏值，比如若是下面的内存布局，`EAX` 的值就会是 `0x4ecabf12`：

```text
| 0x12 | 0xbf | 0xca | 0x4e |
```

---

# 纠正
如何正确地初始化

因此，正确的初始化方式应该是：

```asm
n:
	.byte	0x12, 0x0, 0x0, 0x0
/* 或者使用这个伪指令↓ */
n:
	.long 0x12
```

或者，我们可以假定 `n` 就是一个 1 Byte 的变量，那么我们可以在代码中这样获取他的值：

```asm
	movl	$n, %ebx
	movzbl	(%ebx), %eax /* 对 (%ebx) 先进行 0 扩展，然后再将值赋给 EAX */
```

---
layout: two-cols-header
---

# 纠正
直接寻址

这里还需要更正上节课的一个说法：

- `$n` 的准确含义实际上是将这个 label 当作一个**立即数**，假设 `n` 的地址是 `0xbc4009`，那么 `movl	$n, %ebx` 等价于 `movl	$0xbc4009, %ebx`；
- `n` 的含义则是将这个 label 当作一个**内存操作数**，那么 `movl	n, %ebx` 实际上等价于 `movl	0xbc4009, %ebx`。  
注意，这里的 `0xbc4009` 并没有前缀 `$`，表示这里是一个内存操作数，而不是一个立即数，属于***直接寻址***，上节课说不能直接从 `n` 所在的内存取出值并赋值给一个寄存器实际上是**错的**！

因此，取出 `n` 处的值并赋值给 `EAX` 有了更简单的方法：

::left::

```asm
/* n 是 4 Byte 的数据 */
	.section	.data
n:
	.long	0x12
	.text
	movl n, %eax
```

::right::
```asm
/* n 是 1 Byte 的数据 */
	.section	.data
n:
	.byte	0x12
	.text
	movzbl n, %eax
```

---

# A hello world program on Linux
AT&T VS. Intel

通过 C 语言程序，我们可以反向推导出一个简单的 `hello_s.s`，这个程序是一个以 main() 作为 C 程序入口函数的基本框架。通过观察 GCC 生成的汇编代码，我们可以进一步了解 _start 如何启动程序，以及 main() 如何被调用。我们还可以再简化一些，为了编写一个更简单的程序，我们需要先了解这些文档：

- Man Pages: [syscall(2)](https://www.man7.org/linux/man-pages/man2/syscall.2.html)、[syscalls(2)](https://www.man7.org/linux/man-pages/man2/syscalls.2.html)
- [Linux Kernel syscall List](https://x86-64.net/abi/linux-syscalls/#i386)

---

# A hello world program on Linux
一个简单的汇编程序（AT&T）

我们可以利用前面所讲的文档写出一个可以使用 *GAS* 正常汇编的程序：

```asm
	.section	.rodata
hello:
	.string	"Hello World.\n"
	.set msg_len, . - hello  /* 定义一个 msg_len(Symbol) 其值为 hello */
													 /* 字符串的长度                          */

	.globl	_start
	.text
_start:
	/* write(1, "Hello World.\n", 14); */
	movl	$4, %eax        /* 系统调用编号 */
	movl	$1, %ebx        /* 参数 1: 文件描述符 */
	movl	$hello, %ecx    /* 参数 2：字符串地址 */
	movl	$msg_len, %edx  /* 参数 3: 写入字节数 */
	int	$0x80
	
	/* exit(0) */
	movl	$1, %eax      /* 系统调用编号 */
	movl	$0, %ebx      /* 参数 1: exit code */
	int	$0x80

```

---

# A hello world program on Linux
一个简单的汇编程序（Intel）

我们可以写出一个可以使用 [*NASM*](https://www.nasm.us/docs/3.02/nasm00.html) 正常汇编的程序：

```asm
	SECTION	.rodata
hello:
	db	"Hello World.", 10, 0
msg_len	equ	$-hello			; 定义一个 msg_len(Symbol) 其值为 hello
												; 字符串的长度

	global	_start
	SECTION	.text
_start:
	; write(1, "Hello World.\n", 14);
	mov	eax, 4				; 系统调用编号
	mov	ebx, 1				; 参数 1: 文件描述符
	mov	ecx, hello		; 参数 2：字符串地址
	mov	edx, msg_len	; 参数 3: 写入字节数
	int	0x80
	
	; exit(0)
	mov	eax, 1		; 系统调用编号
	mov	ebx, 0		; 参数 1: exit code
	int	0x80

```

---

# A hello world program on Linux
关于 NASM

实际上，使用 *GAS* 也可以编写 Intel 语法的汇编程序，只需要添加一条使用 Intel 语法的伪指令（请自行查阅）。

还有一点需要注意的是，尽管 `mov` 这些指令在不同汇编器上是共通的（这是指令集规定的），但是伪指令却是汇编器自行实现的，因此，更换不同的汇编器可能要注意不要误用伪指令。

两种汇编器你都可以使用，如果要安装 *NASM*，你可以使用:

```bash
# Ubuntu
sudo apt install nasm
```

Tips: *NASM* 还可以在 Windows 上安装运行，留给同学们自行探索。

---

# 总结
A hello world program on Linux

如何编写一个能在 Linux 运行的 i386 汇编程序？

- 提供一个入口点，即在汇编代码中暴露一个 `_start` 符号，使得链接器能够找到它，并将符号指向的地址作为 *ELF Entry Point*；
- 在程序结束时调用 [exit(2)](https://man7.org/linux/man-pages/man2/exit.2.html) 系统调用；

我们会在稍后与 DOS 上的要求做比较。

---
layout: cover
background: #ffffff
---

# Q & A
~~中场休息~~

---

# A hello world program on DOS
Real-Address Mode

DOS 是 *[Disk Operating System](https://en.wikipedia.org/wiki/Disk_operating_system)*，即*磁盘操作系统*的缩写，但是由于 *MS-DOS*（早期 Microsoft Windows 的底层运行环境）相当流行，因此现在谈及 DOS，大家总是将其与 MS-DOS 及与其兼容的操作系统联系在一起。

**我们讨论的“DOS”指的就是“MS-DOS”及相似的系统，为了方便讨论，简称为 DOS*。

我们的 DOS 模拟器运行在 ***80386 Real-Address Mode***([*i386.pdf Chapter14*]{.opacity-50})，之所以选择在 DOS 上编写程序，正是为了让大家熟悉实模式的概念。

### 目标

Environment: DOSBox (80386 Real Mode)  
Syntax: Intel  
Target File Format: *.EXE*  

> DOSBox is an x86* PC DOS-emulator for running old DOS games or programs.  
> 此处的 x86 实际上是一种泛指*

---

# Operating Modes
*Operating Mode 决定处理器所采用的执行环境及其系统级行为，包括地址转换机制、保护机制、特权级和默认操作数/地址大小等。

**Real Mode**

*Real mode* (aka. *real address mode*), is an operating mode of all x86-compatible CPUs. The mode gets its name from the fact that addresses in real mode always correspond to real locations in memory.

**Protected Mode**

*Protected mode* (aka. *protected virtual address mode*) is an operational mode of x86-compatible central processing units (CPUs). It allows system software to use features such as segmentation, virtual memory, paging and safe multi-tasking designed to increase an operating system's control over application software.

**Long Mode**

In the x86-64 computer architecture, long mode is the mode where a 64-bit operating system can access 64-bit instructions and registers. 64-bit programs are run in a sub-mode called 64-bit mode, while 32-bit programs and 16-bit protected mode programs are executed in a sub-mode called compatibility mode. Real mode or virtual 8086 mode programs cannot be natively run in long mode.

---
hide: true
---

# From Real-Address Mode to Long Mode
Real Mode & 8086

Real Mode 首次在 8086 芯片上出现，但可以在后续推出的某些x86系列芯片（如 80286）上以直接或兼容的方式执行。

8086 CPU 可以操作 16-bit 的操作数；同时具有 20-bit 的地址总线（Address Bus），这意味着他可以访问 1MB 大小的地址空间。

注意到这里说这款芯片可以操作 16-bit 的操作数（Operands），即其使用的寄存器最大就是 16 bit。而我们平时说这个 CPU 是多少位的，这个多少位一般就是说他可以操作的操作数大小，但并不是指地址总线的大小。

---

# 从 0 到 1 发明 Operating Modes
从设计意图理解为什么这样设计

去记忆哪种操作模式是怎样管理内存的，怎样进行权限控制的，未免有些过于教科书式了，同时也很难记忆和理解（我也一直是这样记忆的）。借着这次机会，我同大家一起来从 0 到 1 发明 Operating Modes（换个不那么夸张的说法：从设计者的角度理解 Operating Modes）.

本来是想这样讲的👇，但是这太牢了

![20261214-b948be7b4125815d.png](/20261214-b948be7b4125815d.png){ .w-800px .mx-auto }

---

# 最简单的模型
如果你有一块内存

我们首先有以下假设，在之后我们会逐一收紧/取消我们的假设：

1. 内存需求是固定不变的，在芯片设计之初就已经知道用户需要的内存是多少；
2. 一个时间内只有一个程序在执行，执行完毕后再切换到下一个程序或返回操作系统；
3. 物理地址可以任由当前运行的程序直接访问。

**情景** 你在设计一款 CPU，其 Operand Size 是 $16$ bit，你的 CPU 需要能够访问 64 KiB 的内存。你会怎么做？

<v-click>

当然是直接访问物理地址！

```asm
mov ax, [<16-bit address>]
```

*注：此处用 AX 来演示目标操作数，实际上可以替换为其他任意可用的操作数*

为了访问 $64 \text{KiB} = 2^{16} B$ 的内存，我们可以设计 $16$ Bit 的地址总线，当程序需要访问某个地址时，只需要将 $16$ Bit 的地址交给 CPU，然后让 CPU 去访问它就行了。

</v-click>

<v-click>
<img
  src="/20261214-0ff323d0aca126f4.png"
  alt="Example"
  class="fixed left-1/2 top-1/2 z-100 -translate-x-1/2 -translate-y-1/2 max-w-900px object-contain rounded-lg shadow-2xl"
/>
</v-click>

---

# 更大的内存
From $64$ KiB to $1$ MiB

**情景** 假设我们做出了一些突破，让地址总线从 $16$ Bit 的大小突破到了 $20$ Bit，这意味着我们可以访问到 $1$ MiB 的内存，然而 CPU 的操作数大小仍然是 $16$ Bit，你要怎么做才能用 $16$ Bit 的寄存器去访问 $1$ MiB 的地址空间呢？


<v-click>
没有什么聪明的办法，我们只能使用两个 operands 来表达一个 20-bit 的数据：

```asm
mov ax, [<段寄存器>:<偏移>]
```

恭喜你，发明了 8086 CPU！🤪

![20261214-288a74981e7bd187.png](/20261214-288a74981e7bd187.png) { .w[525px] .mx-auto }

</v-click>

<v-click>
<img
  src="/20261214-b8b7767ce15b1603.png"
  alt="Example"
  class="fixed left-1/2 top-3/5 z-100 -translate-x-1/2 -translate-y-1/2 max-w-900px object-contain rounded-lg shadow-2xl"
/>
</v-click>

---

# 更大的内存
Overlap & Wrap-around

- 为什么不多不少，地址总线就设计为 20-bit？
- 因为段寄存器和偏移的这种设计，导致同一个物理地址可以使用多种普通的段寄存器和偏移的组合计算出来
  - 因此相邻两个段之间存在大段的重叠
  - 为什么段寄存器要设计成 16-Bit 而不是 4-Bit 并采用右移 16 位的方式？
- 为什么要设计成 20-Bit 的地址总线呢？更大的地址总线不是可以访问更大的地址空间吗？

![20261214-2424276806d67252.png](/20261214-2424276806d67252.png) { .w-370px .mx-auto }

---

# Real Mode on 80386 or 8086
Critical Differences

实际上，在 80386 上与最初在 8086 上运行的 Real Mode 还是有一些区别的，但总体上，一个运行为实模式的 80386 可以视作一个扩展了指令集和寄存器的高速 8086。**除了以下几个重要的区分，大家在完成实验时完全将其当做一个 8086 CPU 也不会有什么问题**:

1. 在 8086 实模式上，超出 *1* MiB 的地址会发生*回绕（wrap-around）*，比如假设 `ds` 为 `0xFF00`， `mov ax, [ds:0x1010]`，计算出来的物理地址是 `0x100010`，实际上访问的是 `0x10`；
2. 在 80386 实模式上，通过一定设置可以访问到 `EAX` 等大小大于 $16$ Bit 的寄存器（仅作为了解）；

我们的发明之路暂时先到这里，接下来，我们完成在 DOS 上的 hello world 程序编写。

---
layout: two-cols-header
---

# A hello world program on DOS(Box)
80386 Real-Address Mode

::left::

其实 Linux 的 ELF 与 DOS 的可执行文件都是一脉相承的，我们先来看看我们最终需要编译出来的可执行文件格式 [*MS-DOS EXE*](https://wiki.osdev.org/MZ) 的一个简单描述（*MASM_v5.1.pdf p10*）

与 ELF 类似，MZ 同样有一个 file header，描述了某些控制和重定位信息；而需要加载到内存中的数据和代码作为一个整体（被称为加载模块（load module）），加载到内存中。

::right::

![20261215-0e500d4301e64b25.png](/20261215-0e500d4301e64b25.png) { .w-500px }

![/20261215-8378e4316c0e867d.png](/20261215-8378e4316c0e867d.png) { .w-500px }

---
layout: two-cols
---

# A hello world program on DOS(Box)
80386 Real-Address Mode

类似的，在 DOS 上，想要编译一个汇编程序，其步骤与 Linux 也是一致的。

对于我们的实验而言，需要首先使用 MASM 汇编器将汇编源代码汇编成*目标文件*（*.OBJ*），然后使用 LINK 链接器将 *.OBJ* 文件链接成 *.EXE* 文件。（*MASM_v5.1.pdf 1.3 p11*）

那么怎么编写一个可以在 DOS 上运行的汇编程序呢？回忆一下 Linux 上的要求：

- 提供一个入口点，即在汇编代码中暴露一个 `_start` 符号，使得链接器能够找到它，并将符号指向的地址作为 *ELF Entry Point*；
- 在程序结束时调用 [exit(2)](https://man7.org/linux/man-pages/man2/exit.2.html) 系统调用；

::right::

![20261215-3da4018ffcf3ce8c.png](/20261215-3da4018ffcf3ce8c.png) { .w-340px .mx-auto }

---
layout: two-cols-header
---

# A hello world program on DOS(Box)
80386 Real-Address Mode

实际上是一致的，只需要提供入口点并正确退出就可以了。那么最大的差异在哪里呢？  
::left::

```asm {*}{lines:true}
; MASM_v5.1.pdf 1.4.1 p14
        TITLE   hello
        DOSSEG
        .MODEL  SMALL
        .STACK  100h
        .DATA
message DB      "Hello, world.", 13, 10
lmessage EQU    $ - message
        .CODE
start:  mov     ax,@DATA
        mov     ds, ax
        mov     bx, 1
        mov     cx, lmessage
        mov     dx, OFFSET message
        mov     ah, 40h
        int     21h
        mov     ax, 4C00h
        int     21h        ; 调用系统调用退出
        END     start      ; 提供入口点
;
```

::right::

```asm
; Old Version (掌握) MASM_v5.1.pdf 5.2 p95
        TITLE   hello
        ASSUME cs:CODE, ds:DATA, es:DATA
DATA    SEGMENT
message DB      "Hello, world.", 13, 10
lmessage EQU    $ - message
DATA    ENDS
CODE    SEGMENT
start:  mov     ax, DATA
        mov     ds, ax
        mov     bx, 1
        mov     cx, lmessage
        lea     dx, message   ; 执行结果等价
        mov     ah, 40h
        int     21h
        mov     ax, 4C00h
        int     21h        ; 调用系统调用退出
CODE    ENDS
        END     start      ; 提供入口点
```

---
layout: two-cols-header
---

# Section Vs. Segment
代码组织方式

**在编写汇编代码时**，Linux ELF 的 Section 和 DOS MASM 的 Segment 都可以作为汇编器组织代码与数据的逻辑单位，并交由链接器进一步处理。

::left::

- **组织方式**
  - Linux ELF：通过 `.section` 将代码、只读数据、可读写数据等组织到不同 Section 中。
  - DOS MASM：通过 `SEGMENT` / `ENDS` 将代码和数据组织到不同 Segment 中。
- **寻址限制**
  - DOS 使用 16-bit Offset，段内偏移范围为 `0x0000`–`0xFFFF`，因此单个 Segment 最多容纳 64 KiB。
  - ELF Section 不受 16-bit Offset 的限制，其大小不必限制在 64 KiB 以内。

::right::

- **更深层次的原因**：
  - DOS 使用“段+偏移”的内存模型；
  - Linux（IA-32）采用 Flat Memory Model（平坦内存模型）：典型用户态代码段和数据段的基址均为 0，段界限覆盖 4 GiB 地址空间；
  - 因此 DOS 段的概念已经不适合用来组织 Linux 中的代码了，改为使用 Section（节）的概念，用来区分数据、代码等权限不同的 portiones.

---

# 更更大的内存
EMS

内存永远是不够用的，随着技术的进步，我们需要能够访问更大内存空间，于是人们推出了诸如 EMS（Expanded Memory Specification，扩展内存规范）的解决方案，让程序能够稍微突破 20 位地址总线的限制。

但是像 EMS 这样的“权宜之计”还不够，不仅仅是为了访问更大的内存，人们可能还不希望程序之间能互相访问内存，这可能导致恶意程序读取用户隐私等隐患。因此对于前面的假设，我们修改为：

1. ~~内存需求是固定不变的，在芯片设计之初就已经知道用户需要的内存是多少；~~  
内存需求是增长的，我们需要提供一种机制来让 CPU 访问到更大的内存
2. 一个时间内只有一个程序在执行，执行完毕后再切换到下一个程序或返回操作系统；
3. ~~物理地址可以任由当前运行的程序访问。~~  
我们需要一种方式来管理内存，让程序只能访问被允许访问的内存（*内存隔离*，*Memory Isolation*）。

---

# 🌶MMU：内存隔离 & 更大的地址空间
虚拟内存与段描述符表

**情景** 随着技术的发展，我们可以访问 24-bit 的地址总线（CPU 仍然是 16-bit），为了能够用 16 bit 的操作数来访问 $2^{24} \text{Bytes} = 16 MiB$ 的地址空间，同时满足内存隔离的要求，应该怎么做呢？

<v-click>

- 显然，我们需要一个屏障（或者当成一个中间人/代理）——程序不能直接访问内存，必须通过这个屏障才能访问——（MMU，内存管理单元）
- 有了这个代理，那么当我们说：“我的段寄存器是 `0x2A30`，我的偏移是 `0x122a`”，这个代理就不一定返回`0X2B52A` 的数据，而是可以返回 `0x316A48` 处的数据（当然，程序并不知道），这个值已经超出了 $1$ MiB！
  - 而如果对于同一个段寄存器和偏移，MMU 根据不同的程序给出不同物理地址（当然也可以是相同的）的数据，并且还做一定的权限检查，这不就是**虚拟内存**吗？

回过头看看，我们已经通过虚拟内存实现了内存隔离，同时为程序提供了更大的空间（注意，这套机制还具备扩展性，只需要设计好 MMU 内部的映射关系，就能扩展更多的物理内存）。

</v-click>

---

# Protected Mode
released with 80286

是的，你发明了 80286 的 Protected Mode（保护模式）✌️！

![20261215-a0e48bec3eaa9a53.png](/20261215-a0e48bec3eaa9a53.png)
*By <a href="//commons.wikimedia.org/wiki/User:Wzwz" title="User:Wzwz">Wzwz</a> - <span class="int-own-work" lang="en">Own work</span>, Public Domain, <a href="https://commons.wikimedia.org/wiki/Special:Redirect/page/4537078">Link</a>* { .opacity-80 }

---

# 80286 还是败了
向后兼容

80286 上电后默认进入 Real Mode，兼容 8086/8088 的运行环境。大多数 8086 应用程序可以不经修改，直接在 80286 Real Mode 下运行。甚至部分程序经过重新编译或汇编后，也可以在 Protected Mode 下运行。但兼容性并不完整，许多 DOS 程序依赖 Real Mode 的行为，无法直接在 Protected Mode 下运行：

- Segment Arithmetic：直接进行段地址运算。
- Privileged Instructions：使用特权指令。
- Direct Hardware Access：直接访问硬件。
- Self-Modifying Code：修改代码段内容。
- Overlapping Segments：利用段重叠访问内存。
- BIOS / DOS Calls：依赖 Real Mode 下的 BIOS 和 DOS 中断服务。

并且 80286 无法方便地从 Protected Mode 返回 Real Mode（通常需要重置 CPU）；加上切换段寄存器需要加载 Segment Descriptor，带来额外性能开销。因此 80286 在当时并不算流行。

---

# Protected Mode & Long Mode
IA-32 & x64

于是 80386 出现了，这是一款 32 位的处理器，能够寻址 4GB 内存，它支持 Protected Mode，以及其的子模式 VM86，用于更高效地运行多个并发实模式应用程序。用今天的虚拟机比喻，VM86 充当虚拟机虚拟机管理程序，为处理器提供一种机制，使其进入一种行为类似实模式但由保护模式 MMU 支持的模式\[1\]。

实际上，80386（IA-32）还引入了分页（Paging）机制，为虚拟内存管理和不同任务之间的内存隔离提供了硬件支持。这与 Virtual 8086 Mode 相结合，使操作系统能够在 Protected Mode 下运行并管理多个 8086 兼容任务。

关于 IA-32 和 x64，不管是理论课还是实验课，实际上都已经讨论了很多了，我们就不再展开了。

---

# RTFM
为什么要读手册

- 手册是最细致的指导
  - 观察汇编文件 `globl.S`，有没有注意到两个函数之间细微的差别？
  - 答案就在 *[GAS-Doc: 7.43 .globl symbol](https://sourceware.org/binutils/docs-2.47/as.html#g_t_002eglobal-symbol_002c-_002eglobl-symbol)*
- 因为细致，所以读起来很煎熬😂
- 读不懂就问 AI，在 AI 时代一边看手册一边问 AI 的好处在于学到的知识相当扎实：
  - 👴：阅读 [Manual](https://sourceware.org/binutils/docs-2.47/as.html) `HPPA` 是什么？
  - 🤖 (GPT6 Free)：  
  ```text
  HPPA 是 Hewlett-Packard Precision Architecture 的缩写，即惠普精简指令集架构（通常称为 PA-RISC）。
  它是惠普设计的一种处理器指令集架构（ISA），属于 RISC（Reduced Instruction Set Computer，精简指令集计算机）架构。
  在 GNU as（GNU Assembler）的文档中，HPPA 指的就是 GNU 汇编器对这种处理器架构的支持，而不是一种汇编伪指令。

  为什么 GNU as 要单独介绍它？
  因为不同 CPU 架构的汇编语法、指令、寄存器、寻址方式和伪指令可能完全不同。
  GNU as 是一个多架构汇编器（Multi-architecture Assembler），不仅支持 x86，还支持 ARM、AArch64、MIPS、HPPA 等架构。
  ```
  - 听完 GPT 的解释你就知道暂时不需要学习这一部分，涉及 HPPA 的东西都可以暂时略过 🤓。

---

# RTFM
真的还需要 RTFM 吗？

- [NASM_v3.02](https://www.nasm.us/docs/3.02/nasm03.html)
- [MASM_v5.1](https://www.bitsavers.org/pdf/microsoft/masm/Microsoft_MASM_5.1_1987/410610014-500-R00-0787_MASM_5.1_Programmers_Guide_198707.pdf?utm_source=chatgpt.com)
- [GAS_v2.47](https://sourceware.org/binutils/docs-2.47/as/index.html)
- [INTEL 80386](https://css.csail.mit.edu/6.858/2014/readings/i386/toc.htm)

随便一本手册就是四五百页，肯定不想读下去，尤其是读了一天才读了十来页，然而似乎自己并没有学到什么，确实让人沮丧。

因此我们希望通过在 DOSLab 中明确指出需要阅读的范围，让同学们能够通过阅读手册而获得一种“通过编程验证手册”的掌控感，相信大家完成实验后就不会对 Manual 如此恐惧了。

但是在 AI 降临的时代，到底需不需要花费大量时间来训练自己阅读手册的能力，似乎也成为了一个疑问，但是在这个实验中，大家通过阅读手册，一定是有所收获的😉。

**甚至很多时候 Manual 可能只是起到一个提纲挈领的作用，但这却是能让我们的学习路线不要跑偏，不会遗漏一些人类直觉认为重要的东西**

---

# 可能能够帮到你

- [x86 Assembly Guide](https://flint.cs.yale.edu/cs421/papers/x86-asm/asm.html)：着重讲解寄存器、基础指令的 x86 入门教程
<!-- - [NASM Tutorial](https://cs.lmu.edu/~ray/notes/nasmtutorial/): 在 x64 上使用 Intel 语法（NASM汇编器）讲解的入门教程 （LMU）-->
- [Assembly HOWTO](https://www.linuxdoc.org/HOWTO/Assembly-HOWTO.html): 在 x64 上使用 Intel/AT&T 语法编写汇编程序。
- [GAS Examples](https://cs.lmu.edu/~ray/notes/gasexamples/)： 在 x64 上使用 AT&T 语法（GAS 汇编器）编写较复杂的程序（LMU）
- [LMU CMSI 2210 COMPUTER SYSTEMS ORGANIZATION](https://cs.lmu.edu/~ray/classes/sp/): 非常不错的课程讲义，按需学习

---

# References

- \[1\] [From 0 to 1 MB in DOS](https://blogsystem5.substack.com/p/from-0-to-1-mb-in-dos)
- \[2\] [Wikipedia - RTFM](https://en.wikipedia.org/wiki/RTFM)
- \[3\] [Wikipedia - Long mode](https://en.wikipedia.org/wiki/Long_mode)
- \[4\] [Wikipedia - Protected mode](https://en.wikipedia.org/wiki/Protected_mode)
- \[5\] [Wikipedia - Real mode](https://en.wikipedia.org/wiki/Real_mode)

---
layout: end
---

# 谢谢
