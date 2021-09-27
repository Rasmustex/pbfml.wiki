# What is BFML?
BFML is an esoteric markup language. It, like HTML, markdown and other markup languages, is used to stylize plain text based on a file. With it being esoteric, it isn't necessarily meant to be useful. Rather, it is meant to be fun to play around with. That said, this doesn't make BFML unusable, but it isn't intended for professional use.

Pbfml is based on my understanding of the [esolang wiki page for BFML](https://esolangs.org/wiki/Brainfuck_Markup_Language).

While HTML handles text markup using tags and CSS, BFML is quite different from most other markup languages, as it is based on a very specific modified version of BrainFuck. Because many may be unfamiliar with BrainFuck, and because it is the foundation for the function of BFML, it will also be covered on this page. 

## What is BrainFuck?
BrainFuck is an ultra-simple esoteric programming language, that only accepts 8 commands, those being: `+-<>[],.`.

These commands are used to manipulate and navigate an array of memory cells, that, depending on the implementation, may or may not be infinite.

### Navigating the array

In BrainFuck, you start off with an array of memory cells, initialized to zero, such as this:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
```
You are given the ability to manipulate and navigate these cells using a pointer, initially at what we'll call position 0:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
 ^
```
We can move the arrow right with the `>` command:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
   ^
```
And we can move it left with the `<` command:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
 ^
```
In the implementation pbfml uses, if we try to move the pointer left while it is already at the leftmost cell in the array, it wraps around:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
                       ^
```
And if we use `>` at the rightmost cell, it also wraps around:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
 ^
```
This covers how to move the pointer. 
### Manipulating the cells 
We can use the `+` operator to increase the value of the cell at the pointer by 1:
```
|1|0|0|0|0|0|0|0|0|0|0|0|
 ^
```
and `-` to decrease it:
```
|0|0|0|0|0|0|0|0|0|0|0|0|
 ^
```
In BFML, each cell is a 36-bit unsigned integer. This means, that the maximum value of a cell is:
```
68719476735
or
0b111111111111111111111111111111111111
or
0xFFFFFFFFFF
```
In decimal, binary and hex respectively. If we use `+` to increase a cell that already has the maximum value, its value wraps around, and becomes 0. Likewise, if we use `-` to decrease a cell that is 0, its value wraps around, and becomes 68719476735
### Loops in BrainFuck
BrainFuck allows the creation of loops using the `[` and `]` operators. Let's have a look at some simple BrainFuck code to explain what these brackets do. This code decrements a cell until it reaches 0:
```
[-]
```
Let's look at what each instruction does. The `[` instruction checks if the value of the cell that the pointer is currently on is 0. If it is, we will skip to the corresponding `]`. If it isn't, the code between the brackets will be run. In this case it means, that if the cell isn't 0, we decrement it using `-`. 

The `]` instruction checks if value of the cell that the pointer is currently at is ***not*** 0. If the value is not 0, we will jump back to the corresponding `[`. If it is 0, the code just keeps going past the `]`

This means, that in the `[-]` case, it will keep looping until the cell is 0. Once it is 0, we are free from the loop, and will run the code after the loop.

We might have nested loops like this: 
```
[some code...[some other code...]more code...]
```
In that case, the inner `[` matches the inner `]`, meaning that if the value of the current cell is 0 here:
```
[some code...[some other code...]more code...]
             ^
```
We jump to here:
```
[some code...[some other code...]more code...]
                                ^
```
Given that the brackets always check the ***current cell***, code like this:
```
[>]
```
Will make the pointer shift right until we reach a cell with the value of 0.

***You can get caught in an infinite loop, in which case the program will not stop until you interrupt it***

### Comments
Everything that isn't one of the 8 instructions will be ignored by the interpreter, so they can be considered comments. For example:
```
This is a comment
```
Is a valid BrainFuck program that does nothing.

## How does BFML work?
As mentioned, BFML implements BrainFuck with 36-bit cells. The values of these cells will determine how to mark up the text. The first line of a BFML file is a valid BrainFuck program. The rest of the file is read by pbfml as the text that is supposed to be marked up. Let's look at a simple "hello, world" program:
```
This is a comment
Hello, world!
```
As the first line is a BrainFuck program, it will not be visible when the document is viewed. By default in BFML, all characters are not marked up, and are just black and the regular text size without any styling. Thus, the above program just shows as "Hello world!" in plain text when viewed.
### The cells 
Each character in the plain text part of the file is mapped to a cell in the array, such that the first character gets the first cell, the second character gets the second cell, and so on. In our above program, this can be shown as:
```
|0|0|0|0|0|0|0|0|0|0|0|0|0|
 H e l l o ,   w o r l d !
```
Notice that even white space gets a cell. Each cell is 0, because we did not manipulate them in the BrainFuck program.

Currently, in pbfml, the BrainFuck program gets a cell array ***twice the length of the plain text part of the file***
### The anatomy of a cell
Now, how does a cell determine how our text is marked up? It's actually pretty "simple" The 36 bits of the cell are laid out as such:
```
[0][0][0][00000000]0[00000000][00000000][00000000]
```
Where each 0 represents a bit. As can be seen from the above layout, the bits are "grouped." This is because certain groups of bits determine certain things about the text. These are:
- 1st bit: Bold text. If the bit is 1, the character will be bold; if not, the character will not be bold.
- 2nd bit: Italics. If 1, the character will be in italics; if 0, it will not
- 3rd bit: Underlined text. Same idea as the 2 first bits.
- bits 4-11: The decimal value of these bits determine the point-size of the character. If this group is [00000111] as an example, the text will have a size of 7pt. If all bits in this group are 0, use default HTML paragraph size.

The [esolang page on BFML](https://esolangs.org/wiki/Brainfuck_Markup_Language) is quite unclear on the last bits. It says that they represent the colour of the character in hex. I've interpreted that as "the last bits determine the RGB-value of the character, where each 8-bit group represents either R, G or B." This does, however, leave one bit unused, but it is kept there for the sake of staying true to the wiki page. This means that:
- bit 12: Buffer bit; does nothing.
- bits 13-20: The decimal value of these bits determines the Red value of the character colour, such that [11111111] means R=255 and [00000000] means R=255.
- bits 21-28: The same, but for the Green value.
- bits 29-36: The same, but for the Blue value.

### Repetitions in BFML
In brainfuck, if you want to increment 5 times, you have to type `+++++` in your program. As you in BFML will sometimes need to increment cells millions of times, you can instead write `+5`. The same goes for `<` and `>`, but not for `[` and `]`, as there is not much use in that.

***It is very important to use repetitions such as +5 instead of +++++ when dealing with millions of repetitions, as pbfml evaluates +5 much more efficiently***

### The dot
In regular BrainFuck, the `,` instruction reads user input and puts its ASCII value into the current cell, while `.` prints the current cell as an ASCII character. This is not the case in BFML, and the "BrainFuck" part of a BFML file does neither terminal input nor terminal output.

Instead, in BFML, `,` isn't used, and `.` is used as an EOF detector.

`.` checks if the current cell corresponds to a plain text character in your file (Are we still inside the boundaries of the cells that mark up plain text). If we are still inside these boundaries, it sets the value of the current cell to 0. If we are not, it sets it to 1.