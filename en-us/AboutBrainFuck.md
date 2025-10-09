# About BrainFuck
[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AboutBrainFuck)
[![zh-cn](https://img.shields.io/badge/lang-汉语-green.svg)](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AboutBrainFuck.zh-cn)
### Brief Introduction
Brainfuck, abbreviated as BF, is an extremely minimal programming language created by Urban Müller in 1993.
Its core concept is radical simplicity: constructing a fundamentally usable, Turing-complete programming language using the fewest possible semantic symbols.

The base version of BrainFuck contains only eight semantic symbols: “+”, “-”, “<”, “>”, “\[”, “\]”, “.”, and “,”. All other symbols are ignored during compilation.

Clearly, BrainFuck is not a readable programming language. Consequently, there are no documented cases of its use in formal development scenarios. In practical contexts, it generally appears as a form of humor.

BrainFuckJ is a Java interpreter implementation of BrainFuck. It supports custom operators and provides a slightly extended BrainFuck+ symbol set by default to simplify BrainFuck program implementation. Additionally, BrainFuckJ offers an event bus, enabling developers to subscribe to and monitor the entire compilation and execution process.

## Symbol Set
### Basic Symbol Set
'pointer' refers to memory pointer.
<br>'cell\[pointer\]' refers to the data in the current cell. 

| Symbol |Meaning | Usage |
|--------|--------|-------|
| +      | cell\[pointer\] += 1                                                                                                                                                          | [usage](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus)  |
| -      | cell\[pointer\] -= 1                                                                                                                                                          | [usage](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus)  |
| \<     | pointer -= 1                                                                                                                                                                  | [usage]()  |
| \>     | pointer += 1                                                                                                                                                                  | [usage]()  |
| \[      | loop on cell\[pointer\] > 0, else, jump to the symbol after its paired '\]'                                                                                                   | [usage]()  |
| \]      | loop end, jump to its paired loop head '\['                                                                                                                                   | [usage]()  |
| ,      | cell\[pointer\] = input()<br>1. \<enter\> = 10<br>2. if (input.length == 1), input is converted to a char.<br>3. input.length > 1，a number between 0~255, error raised if NaN | [usage]()  |
| .      | output(cell\[pointer\])                                                                                                                                                       | [usage]()  |


### Extended Symbol Set
'pointer' refers to memory pointer.
<br>'cell\[pointer\]' refers to the data in the current cell. 
<br>'cp' refers to program pointer.

| Symbol | Meaning | Usage |
|--------|---------|-------|
| (      | cell\[pointer\] <<= 1                                                                                                                                                         | [usage](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus) |
| )      | cell\[pointer\] >>= 1                                                                                                                                                         | [usage](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus) |
| @      | cell\[pointer\] = 0                                                                                                                                                           | [usage](https://github.com/MegumiKasuga/BrainFuckJ/wiki/AddAndMinus) |
| ^      | pointer = cell\[pointer\]                                                                                                                                                     | [usage]() |
| \|     | pointer = 0                                                                                                                                                                   | [usage]() |
| !      | memory clear                                                                                                                                                                  | [usage]() |
| $      | script mark, with a maximum of 256 marks                                                                                                                                      | [usage]() |
| *      | cp = mark\[cell\[pointer\]\]                                                                                                                                                  | [usage]() |
| {      | stack jump, cp = mark\[cell\[pointer\]\], then stack.push(\<this symbol\>)                                                                                                    | [usage]() |
| }      | cp = stack.pop().index + 1                                                                                                                                                    | [usage]() |
| %      | copy, cell\[pointer\] = cell\[cell\[pointer\]\]                                                                                                                               | [usage]() |