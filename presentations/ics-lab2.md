---
# try also 'default' to start simple
theme: ../seriph-theme
fonts:
  sans: 'PT Serif, Noto Color Emoji'
  serif: 'PT Serif, Noto Color Emoji'
background: /ics-bg.png
title: ICS Lab Intro. to BombLab
info: |
  Introduction to BombLab

# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: fade
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 40min
# 允许下载
---

# 计算机系统基础Ⅱ实验

## Lab2 发布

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

⚠️ [Lab1 截止 11 月 13 日 23:59（今晚）]{.text-red-500}

实验已经发布在智慧树(AI 教学中心)平台，截止时间 **12 月 18 日 23:59**.

**实验要求**（详细要求见[实验讲义](https://chrjeb.cn/ics-lab2.html)）：

- **文件命名** `Lab2-姓名-学号.pdf`
- **实验报告内容** 包括实验过程与截图、实验结果与分析、遇到的问题（如果有）.

**实验内容**：

本次实验，你需要在**不使用** IDA Pro 等高级反编译工具的前提下，借助 `objdump`、`pwndbg`、`readelf` 等工具逆向我们提供的 bomb，还原出其中的部分检验逻辑，写出解法代码，如果你的解法是正确的，那么炸弹就成功拆除了，否则，就会引发爆炸 :^)

---

# Plan for Today

- 一个 C 程序是怎么被编译出来的
- 汇编基础
- GDB 基本技巧
- 拆除炸弹的方法
- GDB 的基本原理（off topic）

---

# GCC 编译的四个阶段
C 程序的一生

一个 C 程序要经过预处理（Pre-processing）、编译（Compiling）、汇编(Assembling)、链接（Linking）.

Note: 编译 != 汇编

![20261113-007257f6cdea81b3.png](/20261113-007257f6cdea81b3.png){width=500px class="mx-auto block"}

---
layout: two-cols-header
---

# 从符号的可见性看编译
游离于高级语言和汇编语言的 C

::left::

```c
/* a.c */
static int n = 1;
int m;
extern int y;

// 默认 extern
int test(int x);


static int test2(int a) {
  printf("print n in a.c (before test()): %d\n", n);
  a = test(a);
  printf("print n in a.c (after test()): %d\n", n);
  return a * 2;
}

void a_wrap4test2(int a) {
  return test2(a);
}
```

::right::
```c
/* b.c */
int y;
static int n;

int test(int x) {
  /* 非法 */
  // m = 0;

  n = 2;
  printf("print n in b.c: %d\n", n);
}

static int test2(int a) {
  return a + 1;
}

void b_wrap4test2(int a) {
  return test2(a);
}
```

---

# 从符号的可见性看编译

```c
/* main.c */
void a_wrap4test2(int a);
void b_wrap4test2(int a);
int main() {
  int a = 114;
  printf("a_test2: %d\n", a_wrap4test2(a));
  printf("b_test2: %d\n", b_wrap4test2(a));
}
```

---

# 汇编基础

## 直接上手

---

# GDB 基本技巧

## 直接上手

---

# 拆除炸弹的基本方法

## 直接上手

---

# GDB 的基本原理（off topic）

## 直接上手

---
layout: end
---

# 谢谢
