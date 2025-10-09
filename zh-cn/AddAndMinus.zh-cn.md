# 基础运算
[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus)
[![zh-cn](https://img.shields.io/badge/lang-汉语-green.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn)

"+" 和 "-" 两个符号承担着 BrainFuck 基础集里的运算的任务，它的功能是使当前内存指针所指的内存块里的值自增(自减)1.

| 符号  |         意涵         |
|-------|---------------------|
| +     | cell\[pointer\] += 1|
| -     | cell\[pointer\] -= 1|

### 符号: "+"
加法：图解
<br>![加法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/add.gif)

加法-处理溢出：图解
<br>![加法-溢出](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/add-overflow.gif)

### 符号: "-"
减法：图解
<br>![减法](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/sub.gif)

减法-处理溢出：图解
<br>![减法-处理溢出](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/sub-overflow.gif)


## 扩展集符号
| 符号  |         意涵          |
|-------|----------------------|
| \(    | cell\[pointer\] <<= 1|
| \)    | cell\[pointer\] >>= 1|
|  @    | cell\[pointer\]  = 0 |
### 符号: "\("
该符号的用途是将当前内存单元里的值左移一位
<br>(即`memory[pointer] <<= 1`)
<br>![左移-图解](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/lshift.gif)
<br>![左移-溢出处理](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/lshift-overflow.gif)



### 符号: "\)"
该符号的用途是将当前内存单元里的值右移一位
<br>(即`memory[pointer] >>= 1`)
<br>![右移-图解](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/rshift.gif)

### 符号: "@"
该符号用于将当前内存单元里的值置为0
<br>`memory[pointer] = 0`
<br>![清零-图解](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/set_zero.gif)
