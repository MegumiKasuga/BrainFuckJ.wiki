# 关于BrainFuck
[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AboutBrainFuck)
[![zh-cn](https://img.shields.io/badge/lang-汉语-green.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AboutBrainFuck.zh-cn)
### 简明介绍
Brainfuck，简称 BF，是一种极小化的程序语言，由 Urban Müller 在1993年创造。
<br>它的核心思路是极简化，即使用最少的语义符号表达构建一个基本可用、图灵完备的编程语言。
<br>基础版本的 BrainFuck 只包含有8个语义符号，它们分别是"+", "-", "<", ">", "\[", "\]", ".", ","，其他的符号在编译时都会被忽略。
<br>显然 BrainFuck 并不是一种易读的编程语言，因此并没有真正将其用于正式开发场景的案例，在现实语境中其一般是作为某种玩笑出现的。
<br> BrainFuckJ 是 BrainFuck 的一个 java 解释器实现，它支持自定义操作符，并且默认提供了一种稍扩展的 BrainFuck+ 符号集，以简化 BrainFuck 程序的实现。同时， BrainFuckJ也提供事件总线，开发者可用通过事件总线来订阅和监控编译、运行的全过程。

## 符号集
### 基本符号集
'pointer' 用以指代内存指针。
<br>'cell\[pointer\]' 指代当前内存里的数据。

| 符号 | 意涵 | 用法 |
|------|------|-----|
| +     | cell\[pointer\] += 1                                                                                                          | [用法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn) |
| -     | cell\[pointer\] -= 1                                                                                                          | [用法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn) |
| \<    | pointer -= 1                                                                                                                  | [用法]() |
| \>    | pointer += 1                                                                                                                  | [用法]() |
| \[     | 若 cell\[pointer\] > 0, 运行循环; 否则, 跳到其所对应的 '\]' 后面一个符号处。                                                                        | [用法]() |
| \]     | 循环末尾符, 跳到其所对应的循环头符号 '\['    | [用法]() |
| ,     | cell\[pointer\] = input()<br>1. 回车键 = 10<br>2. 若输入值长度为1, 输入会被处理成char.<br>3. 输入长度 > 1，处理成0~255的数字, 若为NaN, 报错                   | [用法]() |
| .     | 输出 cell\[pointer\]                                                                                                            | [用法]() |

### 扩展集
'pointer' 用以指代内存指针。
<br>'cell\[pointer\]' 指代当前内存里的数据。
<br>'cp' 指代程序指针。

| 符号    | 意涵                                                                                                                            | 用法 |
|-------|-------------------------------------------------------------------------------------------------------------------------------|----|
| (     | cell\[pointer\] <<= 1                                                                                                         | [用法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn) |
| )     | cell\[pointer\] >>= 1                                                                                                         | [用法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn) |
| @     | cell\[pointer\] = 0                                                                                                           | [用法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn) |
| ^     | pointer = cell\[pointer\]                                                                                                     | [用法]() |
| \|    | pointer = 0                                                                                                                   | [用法]() |
| !     | 清空内存                                                                                                                          | [用法]() |
| $     | 代码标记, 一个脚本中最多有256个。                                                                                                           | [用法]() |
| *     | cp = mark\[cell\[pointer\]\]                                                                                                  | [用法]() |
| {     | 压栈跳转, cp = mark\[cell\[pointer\]\], 然后将当前符号入栈                                                                                 | [用法]() |
| }     | 弹栈跳转, 将栈顶'{'取出, 跳转到它的后一个符号处                                                                                                   | [用法]() |
| %     | 复制, cell\[pointer\] = cell\[cell\[pointer\]\]                                                                                 | [用法]() |