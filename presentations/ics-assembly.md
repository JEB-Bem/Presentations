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

⚠️ [Lab2 截止 12 月 18 日 23:59（下周五）]{.text-orange-500}
Online Judge 将会同时关闭 {.opacity-60}

Lab0 与 Lab1 实验成绩已发布，有疑问的同学可以课后与助教交流。

<br/>

# 实验展示
Presentatinon

- ef1ab43f38cfd68bb731ef7fe1bae3f1563f8905f8747a048cc7048998456af8 - Lab1 BombLab

为了~~好玩~~保护隐私，上面是同学的 `学号||姓名` sha256

```bash
$ echo "114514张三" | sha256sum
53fdd7f13a22d4a0e793df1c8f480960512ddc44d65d552e680b99d62e96b4f0  -
```

---

# Plan for Today

- A hello world program on x86
- RTFM

![20261210-db397c3a6f5dff5e.png](./images/20261210-db397c3a6f5dff5e.png){ .w-[500px] .mx-auto }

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

*注：我们以 32 位程序举例，在 Linux 上编写一个汇编程序*

通过 C 语言程序，我们可以反向推导出一个简单的 `hello_s.s`，这个程序是一个基本的使用 `main()` 作为入口点的框架。我们还可以再简化一些，为了编写一个更简单的程序，我们需要先了解这些文档：

- [Man 2 syscall](https://www.man7.org/linux/man-pages/man2/syscall.2.html)
- [Man 2 syscalls](https://www.man7.org/linux/man-pages/man2/syscalls.2.html)
- [Linux Kernel syscall List](https://x86-64.net/abi/linux-syscalls/#i386)

---
hide: true
---

# A hello world program on DOS
Real-Address Mode

DOS 是 *[Disk Operating System](https://en.wikipedia.org/wiki/Disk_operating_system)*，即*磁盘操作系统*的缩写，但是由于 *MS-DOS*（早期 Microsoft Windows 的底层运行环境）太过于火爆，因此现在谈及 DOS，大家总是将其与 MS-DOS 及与其兼容的操作系统联系在一起。

*我们讨论的“DOS”指的就是“MS-DOS”及相似的系统，为了方便讨论，简称为 DOS*。*

我们的 DOS 模拟器运行在 ***80386 Real-Address Mode***([*i386.pdf Chapter14*]{.opacity-50})，之所以选择在 DOS 上编写程序，正是为了让大家熟悉实模式的概念。

*我们将在下节课展开讨论实模式（Real-Address Mode）、保护模式（Protected Mode）和长模式（Long Mode）。*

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
layout: end
---

# 谢谢
