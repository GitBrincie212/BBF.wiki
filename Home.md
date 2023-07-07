# Introduction
Welcome to the wiki for Beyond Brainfuck(BBF). This wiki explains the operators, config adjustments, custom operators and more that BBF currently has as of v1.0.5, talking about the language's history as well as talking about Brainfuck. Let's get started!

## Brainfuck / BF
Brainfuck was orginally developed by urban müller with the goal of making the smallest turing complete programming language. It featured 7 operators which are very few but these are operators that BBF also includes and even expands on. It also includes a memory tape which is a huge list with 30k cells that can be manipulated by the memory cursor(again expanded by BBF). Visualisations on the wiki can look something like this. Always the memory tape starts with all cells being 0. It can be configured via BBF to start with a different sets of number 

```
[0, 0, 0, 0, 0, 0...]
 ^
```

> Every Number in the array are individual memory cells

Now we can dive into the operators where we use them to not only manipulate the memory tape but also use to do loops, accept input and much more! Here is a table of all BF operators by syntax(how to write), name(symbol name) and description(short overview of what it does)

| Syntax      | Name | Description     |
| :---:        |    :----:   |          :---: |
| +      | Plus Sign       | Increment Memory Cell By +1   |
| -   | Minus Sign        | Decrement Memory Cell By -1      |
| >   | Right Arrow Sign        | Move Memory Cursor By +1 (To the right)      |
| <   | Left Arrow Sign        | Move Memory Cursor By -1 (To the left)      |
| .   | Dot Sign        | Print Memory Cell ASCII Character|
| ,   | Comma Sign        | Accept Input And Store it in Memory Cell      |
| [   | Left Bracket Sign        | If Memory Cell Equals To 0, Jump To "]"|
| ]   | Right Bracket Sign        | If Memory Cell Doesn't Equal To 0, Jump To "["      |

 
> input accepts 1 character in brainfuck. However in BBF it can accept way more

> Should be noted that the print operator takes into account the memory cell value(Number always). Then converts it to a ASCII character based on ascii. 
> Example of this is "A" has the ascii number 65. while "a" has the ascii number of 97. 
## 
> The same applies to the input operator but reverse which is translating the characters into ascii numbers. 
> Example of this is "B" has the ascii number 66, so the memory cell will be 66 if i input B like so
> ```zsh
> > B
> 
> # Memory Tape State
> # [66, 0, 0, 0, 0, 0...]
> #  ^^
> ```

Also BF is written in C compared to BBF which is in Javascript. Now that BF is out of the way. Lets discuss about BBF and some of its neat and useful features that can be helpful for developers building something

## Beyond Brainfuck / BBF
Beyond Brainfuck is created by McBrincie212(me). With the purpose of extending BF as well as making it less annoying work to do specific stuff like comparisons between cells. Unlike BF this lang can also be configured to your preference and even includes importing modules, this page will contain all the operators of BBF and features linked to a page respectively 

| Syntax      | Operator | Wiki Page     |
| :---:        |    :----:   |          :---: |
| +      | Memory Increment       | (WIP)   |
| -      | Memory Decrement       | (WIP)   |
| >      | Right Memory Cursor Arrow       | (WIP)   |
| <      | Left Memory Cursor Arrow       | (WIP)   |
| .      | Print Character | (WIP)   |
| ,      | Input Character(s)       | (WIP)   |
| [      | Conditional Loop Opening       | (WIP)   |
| ]      | Conditional Loop Closing       | (WIP)   |
| //      | Comment       | (WIP)   |
| ↥ | Memory Endup Position | (WIP) |
| ↧ | Memory Startup Position | (WIP) |
| º | ASCII Number Print | (WIP) |
| #      | Variable Creation       | (WIP)   |
| :      | Variable Removal       | (WIP)   |
| ±      | Variable Incremental       | (WIP)   |
| ∓     | Variable Decremental       | (WIP)   |
| »     | Right Variable Cursor Arrow       | (WIP)   |
| «     | Left Variable Cursor Arrow       | (WIP)   |
| ◊ | Variable Endup | (WIP) |
| ⥲ | Right Variable Cursor Move By Memory Cell | (WIP) |
| ⥳ | Left Variable Cursor Move By Memory Cell | (WIP) |
| ↝ | Right Memory Cursor Move By Variable Cell | (WIP) |
| ↜ | Left Memory Cursor Move By Variable Cell | (WIP) |
| Δ | Break Current Loop | (WIP) |
| ∇ | Continue Current Loop | (WIP) |
| ¿ | Condition +1 Startup | (WIP) |
| ⸮ | Condition +2 Startup | (WIP) |
| ⸘ | Condition +3 Startup | (WIP) |
| ⁈ | Condition +4 Startup | (WIP) |
| ? | Condition +1 Endup | (WIP) |
| ⁇ | Condition +2 Endup | (WIP) |
| ‽ | Condition +3 Endup | (WIP) |
| ! | NOT gate | (WIP) |
| O | Portal Opening | (WIP) |
| ø | Portal Teleportation | (WIP) |
| ~ | Swap Cells | (WIP) |
| * | Mathematical Multiplication | (WIP) |
| ÷ | Mathematical Division | (WIP) |
| ⊹ | Mathematical Absolute | (WIP) |
| ^ | Mathematical n'Power | (WIP) |
| √ | Mathematical n'root | (WIP) |
| % | Mathematical Modulo | (WIP) |
| ㏒ | Mathematical Natural Logarithm | (WIP) |
| { | Function Definition Opening | (WIP) |
| } | Function Definition Closing | (WIP) |
| • | Function Call | (WIP) |
| ¢ | Function Removal | (WIP) |
| ® | Function Return | (WIP) |
| ≥ | Right Function Cursor Arrow | (WIP) |
| ≤ | Left Function Cursor Arrow | (WIP) |
| £ | Preposition | (WIP) |
| & | Shell Recording | (WIP) |
| $ | Shell Execution | (WIP) |
| § | Memory Cell Set | (WIP) |
| \ | Backslash | (WIP) |
| ( | Argument Selector Opening | (WIP) |
| ) | Argument Selector Closing | (WIP) |
| ¶ | Argument Selector | (WIP) |
| ¬ | Argument Transfer | (WIP) |