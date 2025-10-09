# Basic Calculation
[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus)
[![zh-cn](https://img.shields.io/badge/lang-汉语-green.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus.zh-cn)

"+" and "-" in BrainFuck is used for basic calculation. Use them to increase (or decrease) the current pointed value in the memory bank.

| Symbol |       Meaning       |
|--------|---------------------|
| +      | cell\[pointer\] += 1|
| -      | cell\[pointer\] -= 1|

### Symbol: "+"
Add：See the graph below:
<br>![Add](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/add.gif)

Add - deal with overflow：See the graph below.
<br>![Add-Overflow](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/add-overflow.gif)

### Symbol: "-"
Sub：See the graph below.
<br>![Sub](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/sub.gif)

Sub - deal with overflow：See the graph below.
<br>![Sub-Overflow](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/sub-overflow.gif)

## Extension Set
| Symbol |       Meaning        |
|--------|----------------------|
| \(     | cell\[pointer\] <<= 1|
| \)     | cell\[pointer\] >>= 1|
|  @     | cell\[pointer\]  = 0 |
### Symbol: "\("
The symbol is used to left shift the value in the current memory cell.
<br>(`memory[pointer] <<= 1`)
<br>![Left Shift](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/lshift.gif)
<br>![Left Shift-Overflow](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/lshift-overflow.gif)



### Symbol: "\)"
The symbol is used to right shift the value in the current memory cell.
<br>(`memory[pointer] >>= 1`)
<br>![Right Shift](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/rshift.gif)

### Symbol: "@"
The symbol is used to set the value in the current memory cell to zero.
<br>`memory[pointer] = 0`
<br>![Right Shift-Overflow](https://github.com/MegumiKasuga/BrainFuckJ/wiki/gif/set_zero.gif)