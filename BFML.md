# What is BFML?
BFML is an esoteric markup language. It, like HTML, markdown and other markup languages, is used to stylize plain text based on a file. With it being esoteric, it isn't necessarily meant to be useful. Rather, it is meant to be fun to play around with. That said, this doesn't make BFML unusable, but it isn't intended for professional use.

Pbfml is based on my understanding of the [esolang wiki page for BFML](https://esolangs.org/wiki/Brainfuck_Markup_Language).

While HTML handles text markup using tags and CSS, BFML is quite different from most other markup languages, as it is based on a very specific modified version of BrainFuck. Because many may be unfamiliar with BrainFuck, and because it is the foundation for the function of BFML, it will also be covered on this page. 

## What is BrainFuck?
BrainFuck is an ultra-simple esoteric programming language, that only accepts 8 commands, those being: `+-<>[],.`.

These commands are used to manipulate and navigate an array of memory cells, called a tape, that, depending on the implementation, may or may not be infinite.

### Navigating the tape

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
In the implementation pbfml uses, if we try to move the pointer left while it is already at the leftmost cell on the tape, it wraps around:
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

# How does BFML work?
As mentioned, BFML implements BrainFuck with 36-bit cells. The values of these cells will determine how to mark up the text. The first line of a BFML file is a valid BrainFuck program. The rest of the file is read by pbfml as the text that is supposed to be marked up. Let's look at a simple "hello, world" program:
```
This is a comment
Hello, world!
```
As the first line is a BrainFuck program, it will not be visible when the document is viewed. By default in BFML, all characters are not marked up, and are just black and the regular text size without any styling. Thus, the above program just shows as "Hello world!" in plain text when viewed.

## The cells 

Each character in the plain text part of the file is mapped to a cell in the tape, such that the first character gets the first cell, the second character gets the second cell, and so on. In our above program, this can be shown as:
```
|0|0|0|0|0|0|0|0|0|0|0|0|0|
 H e l l o ,   w o r l d !
```
Notice that even white space gets a cell. Each cell is 0, because we did not manipulate them in the BrainFuck program.

Currently, in pbfml, the BrainFuck program gets a cell tape ***twice the length of the plain text part of the file***
### The anatomy of a cell
Now, how does a cell determine how our text is marked up? It's actually pretty "simple." The 36 bits of the cell are laid out as such:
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

## Repetitions in BFML
In brainfuck, if you want to increment 5 times, you have to type `+++++` in your program. As you in BFML will sometimes need to increment cells millions of times, you can instead write `+5`. The same goes for `<` and `>`, but not for `[` and `]`, as there is not much use in that.

***It is very important to use repetitions such as +5 instead of +++++ when dealing with millions of repetitions, as pbfml evaluates +5 much more efficiently***

## The dot
In regular BrainFuck, the `,` instruction reads user input and puts its ASCII value into the current cell, while `.` prints the current cell as an ASCII character. This is not the case in BFML, and the "BrainFuck" part of a BFML file does neither terminal input nor terminal output.

Instead, in BFML, `,` isn't used, and `.` is used as an EOF detector.

`.` checks if the current pointer location is lower than or equal to the length of the plain text part (the first line with the program doesn't count). If it is, `0` will be written to the cell that the pointer points to. If the current pointer location is higher than the text length, it returns 1. This means, that if the pointer points to a cell that is mapped to a character, `.` writes a `0` to the current cell, while, if the pointer points to a cell that is beyond the end of the plain text, it returns 1.

This basically means that 

# Writing BFML
Let's write a BFML document!

In this part, we will go through a BFML document and what each instruction does for the plain text markup. 

First, let's set a goal: Let's make a document where every single character is always blue, no matter how many characters there are. This means that we aren't going to manually set each text colour to blue, but rather make the document do that for us. 

In order to make such a program, we want to go through every single cell that is mapped to a character in the text, and increase its value 255 times. This corresponds to setting the "blue" bits in the cell to `11111111`. To achieve this task, we need to know where the last cell on the tape that corresponds to a piece of plain text is. If we have the file:
```
program
Hello, world!
```
That cell would be the 14th cell, as there are 13 characters in the plain text. 

We can detect the end of the plain text part with the `.` instruction, as it returns 1 if we are outside the cells that correspond to a character. We can actually construct a loop that crawls to the end of the file:
```
-[+>.-]
```
What does this do? Well, first it subtracts one from the first cell. The first cell is `0`, so it should wrap around to the maximum value of the cell, `68719476735`. `[` only skips to its corresponding `]` if the value of the current cell is `0`. The value of the current cell is not 0, so we get to go to the next part, where we add 1 to the cell again, putting it back to `0`. We then shift one cell to the right on the tape with `>` and use the `.` operator. If we are still within the text cells, this will return `0`, so when we decrease the current cell value by `1`, we once again wrap it to `68719476735`. `]` sees that the cell value isn't `0`, and thus jumps back to the corresponding `[`. The cell value is then put back to `0` as the cycle is repeated.

When we reach the first cell that is "out of bounds" for the text file, the `.` instruction in the loop will suddenly return `1`! Now, when we decrease it, we get the cell value of `0`, meaning that the loop is broken, as the `]` reads this value.

Now we have successfully traveled across all of the cells that are mapped to a character and found the end of these cells on the tape. All we need now is to increase each cell value from `0` to `255`. Let's revisit our program:
```
-[+>.-]
```
The job of the `+` in this code is to increase the cell value back to `0` before we move on to the next cell. However, it doesn't really matter for our loop, which value we increase the cell by, as we're going to move on before the cell is "scanned" by our `]` again. 

That means, we can increase any number of times, and the loop will still work. This leads to the solution:
```
-[+256>.-]
```
Instead of increasing the cell by one back to `0` from `68719476735`, we can just increase it by `256`, making the cell value 255 as we spend one `+` wrapping back around to 0. 

Let's make a BFML document using this program:
```
-[+256>.-]
Hello, world!
``` 
After converting to HTML, we get the following when viewing in a web browser:

![Output of the blue hello world program](https://i.imgur.com/emGkuT6.png)

This showcase has demonstrated a few of the nifty features of BFML and how to make writing in it entertaining and hopefully not too painful.