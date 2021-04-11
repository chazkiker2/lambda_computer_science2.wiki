# CS42 — 3.3 — Computer Architecture

## Table of Contents

- [CS42 — 3.3 — Computer Architecture](#cs42--33--computer-architecture)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Basics and Number Bases](#basics-and-number-bases)
  - [Bitwise Operations](#bitwise-operations)
  - [The System Stack](#the-system-stack)
  - [Subroutines and CALL:RET](#subroutines-and-callret)
  - [Module 01 — Basics and Number Bases](#module-01--basics-and-number-bases)
    - [Objective 01 — Describe the functional components of a CPU](#objective-01--describe-the-functional-components-of-a-cpu)
      - [Overview](#overview-1)
      - [Follow Along](#follow-along)
      - [Challenge](#challenge)
    - [Objective 02 — Convert between and understand decimal, binary, and hexadecimal](#objective-02--convert-between-and-understand-decimal-binary-and-hexadecimal)
      - [Overview](#overview-2)
      - [Follow Along](#follow-along-1)
        - [On Numbers](#on-numbers)
        - [On Bases](#on-bases)
        - [On Binary](#on-binary)
        - [Convert Binary to Decimal](#convert-binary-to-decimal)
        - [Convert Decimal to Binary](#convert-decimal-to-binary)
        - [Hexadecimal](#hexadecimal)
        - [Converting Binary to Hex](#converting-binary-to-hex)
      - [Challenge](#challenge-1)
        - [Count to `0x20` in hex](#count-to-0x20-in-hex)
        - [What is `0x2F` in binary?](#what-is-0x2f-in-binary)
      - [Additional Resources](#additional-resources)
      - [Cheat-Sheet](#cheat-sheet)
        - [Convert 0b11011 to decimal](#convert-0b11011-to-decimal)
        - [What is `0b11100111` in hex?](#what-is-0b11100111-in-hex)
        - [What is 27 in binary](#what-is-27-in-binary)
  - [Module 02 — Bitwise Operations](#module-02--bitwise-operations)
    - [Objective 01 - Perform basic bitwise operations](#objective-01---perform-basic-bitwise-operations)
      - [Overview](#overview-3)
      - [Follow Along](#follow-along-2)
      - [Challenge](#challenge-2)
        - [What is the result of `11011111 NOR 00010111`?](#what-is-the-result-of-11011111-nor-00010111)
        - [What is the result of `10101010 XOR 11110000`?](#what-is-the-result-of-10101010-xor-11110000)
        - [What is the result of `11011 AND 101`?](#what-is-the-result-of-11011-and-101)
  - [Module 03 — The System Stack](#module-03--the-system-stack)
    - [Objective 01 - Describe the CPU stack and how it's useful](#objective-01---describe-the-cpu-stack-and-how-its-useful)
      - [Overview](#overview-4)
      - [Follow Along](#follow-along-3)
      - [Challenge](#challenge-3)
    - [Objective 02 - Describe how interrupts work and why they're useful](#objective-02---describe-how-interrupts-work-and-why-theyre-useful)
      - [Overview](#overview-5)
      - [Follow Along](#follow-along-4)
      - [Challenge](#challenge-4)
  - [Module 04 — Subroutines and CALL:RET](#module-04--subroutines-and-callret)

## Overview

During this sprint, we will introduce you to the basics of computer architecture. Topics include number bases, bitwise operations, the system stack, subroutines, and CALL:RET.

## [Basics and Number Bases](#module-01--basics-and-number-bases)

This module will teach about the functional components of a CPU, decimal, binary, and hexadecimal numbers.

## Bitwise Operations

In this module, you will learn how to perform basic bitwise operations.

## The System Stack

This module will teach how to describe the CPU stack and its uses and how interrupts work.

## Subroutines and CALL:RET

In this module, you will learn how the CPU handles subroutines.

---

## Module 01 — Basics and Number Bases

### Objective 01 — Describe the functional components of a CPU

#### Overview

Part of demystifying the black box that is the computer involves learning what the individual components are within it, the composition of those components, and the communication links between them.

We'll investigate the basics of computers from the ground up. We'll learn about common boolean operations in hardware, and how components work together to make computation possible.

We'll walk through several definitions and diagrams of how computers are constructed, including:

- what a CPU word is
- how RAM works
- how different parts of the CPU communicate
- what a CPU instruction is
- what a CPU register is
- what the CPU clock represents
- what the system bus is and what size it is
- how the CPU provides concurrency

#### Follow Along

- **CPU word**: The natural size of a piece of data with which the CPU can interact. Usually written down in the bit "size" of the CPU, i.e., "This is a 64-bit CPU."
The CPU can quickly perform math and other operations on data of its word size.

It can also work with other size data, though it might not be as speedy about it.

- **Random Access Memory (RAM)**: Your computer needs a place to keep track of variables to run your code. RAM is where these variables are stored.

One way to conceptualize your RAM is like a large bookcase with billions and billions of shelves. Each shelf has a number (like the index of an array). The number of a shelf is called an address. Each shelf in RAM can hold 8 bits (1 byte).

The middleman between your computer's processor and RAM is the Memory Controller. The Memory Controller can directly access any address in RAM. It can jump between addresses 1 and 10,000 exceptionally quickly.

Your processor also has a series of caches where it can store a copy of the things it has recently accessed in RAM. If your processor asks for the contents of address 500, the memory controller will also send along the contents of the nearby addresses. That way, if the processor requests the contents of address 500, 501, 502, and 503, it will only have to access RAM on the first request, and the nearby addresses can be accessed from the even faster cache. This fact explains why even though the memory controller has direct access to every address in RAM, reading from sequential memory is still quicker than jumping around to different addresses.

- **CPU instruction**: A byte or sequence of bytes in RAM that the computer knows how to interpret and perform actions based on.
There are instructions to do math, like `ADD` and `SUB`, instructions for comparing values like `CMP`, instructions for jumping to other parts of memory like `JMP`, and many more.

The exact instruction names and values vary depending on architecture.

- **CPU register**: The CPU has a fixed, small number of special storage locations built-in. Usually, there are 16 or 32 of these, and they have set names, such as R0, R1, R2, and so on. (Details vary by architecture.)
Think of them like variables you have at your disposal to use with the various instructions.

- CPU clock: When they say your CPU is 3.2 GHz, this is what they are referencing. It's the number of times per second the CPU does some processing.
Each time the clock cycles, the CPU does a bit more work.

Some instructions take one clock cycle to complete, but others might take several.

- **System bus**: A collection of wires on the motherboard between the CPU, memory, and peripherals.
  - The memory bus connects the CPU to RAM.
  - The I/O bus connects the CPU to peripherals.
  - The control bus allows the CPU to precisely say what it wants to do on the bus, e.g., read or write a word or byte.

- **Concurrency** and **Parallelism**: The CPU can do multiple things at once through a variety of mechanisms, including having multiple cores, or other features such as pipelining or hyperthreading (both out of scope for us.)

Additionally, by using interrupts, a single CPU can execute one program for a while (like 50 ms), and then switch to running another program for a while. While not true parallelism, this is how modern operating systems appear to do so much at once.

#### Challenge

- How long does it take the number of transistors on a CPU to double? What is the common name for this rule of thumb?
- Why are registers necessary? Why not just use RAM?
- Why is cache useful?
- What is a CPU word?
- What is the system bus and how wide is it?
- Describe the pins that are on a CPU chip
- What is a CPU instruction?

### Objective 02 — Convert between and understand decimal, binary, and hexadecimal

#### Overview

All major programming languages allow the user a method for converting between different number bases. Some number bases are more convenient to use and easier to understand than others in specific circumstances.

Being able to use binary, decimal, and hex effectively in an important skill that can speed development, and help programmers understand existing code and systems that use those number bases.

We'll see how number bases work, how to count in them, and how to convert between bases.

#### Follow Along

##### On Numbers

It's important to understand that when you have 12 apples on the table, it's still the same number of apples regardless of whether or not you say there are "12 apples" (decimal), or "C apples" (hexadecimal), or "1100 apples" (binary).

The count of the number of items doesn't change just because we refer to it in a numbering system of a different base.

In fact, the only place the numbering system matters is when we write down the number someplace (e.g. print it on the screen or write it in source code, etc.). And remember that when you do write it down, the count of what the number refers to remains the same regardless of the base you choose to write it down in.

Re-read the last paragraph for good measure and keep it in mind in the following review.

##### On Bases

The *base* of a numbering system refers to how many digits the numbering system has. Decimal numbers like we're used to have 10 digits: 0 through 9. Decimal numbers are base-10.

Similarly, binary numbers have two digits: 0 and 1. Binary is *base-2*.

*Hexadecimal* had 16 digits: 0-9 then A-F. It's *base-16*.

You might rarely encounter octal; it's *base-8*. (In Unix when you issue a command like `chmod 755` or `chmod 644`, those numbers are octal.)

These different bases have different ways of being represented in JavaScript:

```javascript
// All of these represent the number of apples on the table:

let numA = 12;     // decimal
let numB = 0xC;    // hexadecimal, leading 0x
let numC = 0b1100; // binary, leading 0b

numA === numB === numC; // TRUE!
```

##### On Binary

In decimal, we have 10 digits, 0-9. Multi-digit numbers have the 1's place, the 10's place, and the 100's place, etc.

E.g. 123 has `1` in the 100's place, `2` in the 10's place, and `3` in the 1's place.

In binary, we only have two digits, 0-1. Multi-digit numbers have the 1's place, the 2's place, the 4's place, the 8's place, the 16's place, etc.

It's convenient, as a developer, to have this sequence of powers of two memorized at least up to 1024:

```text
2^0 = 1
2^1 = 2
2^2 = 4
2^3 = 8
2^4 = 16
2^5 = 32
2^6 = 64
2^7 = 128
2^8 = 256
2^9 = 512
2^10 = 1024
2^11 = 2048 
2^12 = 4096 
2^13 = 8192 
2^14 = 16384 
2^15 = 32768 
2^16 = 65536
```

Computers find it convenient to represent numbers in base 2 for a variety of reasons. One is that it's easy to represent as a voltage on a wire: 0 volts is a `0` and 5 volts (or whatever) is a `1`. Another is that you can do boolean logic with `0` being `FALSE` and `1` being `TRUE`.

> There are 10 kinds of people in the world: those who understand binary and those who don't.

##### Convert Binary to Decimal

In JavaScript

```javascript
// Binary literals:

let myBinary = 0b101; // 101 binary is 5 decimal

// Converting a binary string to a Number

let myValue1 = Number('0b101');

// or

let myValue2 = parseInt('101', 2); // base 2

// All these print 5:
console.log(myBinary); // 5
console.log(myValue1); // 5
console.log(myValue2); // 5
```

By hand

```text
101 binary == 5 decimal.

+----- 4's place
|+---- 2's place
||+--- 1's place
|||
101
```

```text
1010 binary == 10 decimal.

+------ 8's place
|+----- 4's place
||+---- 2's place
|||+--- 1's place
||||
1010
```

The above example has one 8, zero 4s, one 2, and zero 1s. That is, it has one 8
and one 2. One 8 and one 2 is 10, `8+2=10`, so:

1010 binary == 10 decimal.

##### Convert Decimal to Binary

In Javascript

```javascript
// Decimal literals (just like normal)

const val = 123;

// Converting a decimal to a binary string

const binVal = val.toString(2); // convert to base 2 number string

console.log(`${val} decimal is ${binVal} in binary`);
```

Note that the result is a string. This makes sense because you already
had the number in `val` as a `Number` type; the only other way to
represent it is as a `String`.

By Hand

This one's a little trickier, since you have to work the binary-to-decimal
conversion backwards.

Example: convert `123` decimal into binary. You have to come up with sum of the
powers of two that add up to it.

Start with the highest power of two that's lower than the number: `2^6=64`. We
know we have zero `2^7=128`s in the number, because it's only 123. But there
must be a 64 in there.

So let's put a 1 in the 64s place:

```text
1xxxxxx     All the x's are unknown
```

Now we compute `123-64` because we've taken the 64 out of there.
`123-64=59`. So let's go to the next power of two down: `2^5=32`.


`59 > 32` so we must have a 1 in the `2^5=32`s place:

```text
11xxxxx     All the x's are unknown
```

Then we compute 59-32=27 and go down to the next power of two: 16. There's one
16 in 27, so that's a 1 in the 16s place:

```text
111xxxx     All the x's are unknown
```

Then we compute 27-16=11 and do the next power of two: 8. There's 1 8 in 11,
so that's 1, too:

```text
1111xxx     All the x's are unknown
```

Then we compute 11-8=3 and do the next power of two: 4. There are zero 4s in 1. so that's a 0 for a change:

```text
11110xx     All the x's are unknown
```

We're still at 3 decimal, but we drop to the next power of two: 2. There is one
2 in 3, so that's a 1:

```text
111101x     All the x's are unknown
```

And we compute 3-2=1, and drop to the last power of two: 1. There is
one 1 in 1, so that's a 1:

```text
1111011     All places are known -- 123 decimal == 1111011 binary
```

##### Hexadecimal

Hex is a base-16 numbering system. It has 6 more digits than decimal
(which is base 10). These 6 digits, which come after 9, are A, B, C, D,
E, and F.

Counting to decimal 16 in hexadecimal goes like this:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F 10
```

You might have already seen hexadecimal numbers in CSS colors, such as
`#ccff00`.

##### Converting Binary to Hex

Fortunately, since 16 and 2 are powers of two, there are an even number
of binary bits per hex digit: 4 bits per hex digit.

So if we have a 1-byte number, like `01101100`, we split it in segments
of 4 bits and convert each of those to a hex digit. It might be more
convenient to convert do decimal first for numbers over 9 decimal.

```text
00111100
```

split into sequences of 4 bits.

```text
0011 1100
```

convert to hex (or decimal then hex, if more convenient):

```text
0011 1100
 3    C      (C hex == 12 decimal == 1100 binary)
```

So `0b00111100` is equivalent to `0x3c`. (Hex constants are written with
a leading 0x in JS, C, and many other languages.)

Converting hex to binary is the same in reverse. 4 bits per hex digit.

#### Challenge

- Count to 0x20 in hex
- What is 0x2F in binary?
- Convert 0b11011 to decimal
- What is 0b11100111 in hex?
- What is 27 in binary?
- Write a program that outputs a value in binary. Hint: >> and &

##### Count to `0x20` in hex

| Decimal | Binary    | 4-Bit Binary | Hexadecimal |
| :------ | :-------- | :----------- | :---------- |
| `0`     | `0b0000`  | `0000`       | `0x0`       |
| `1`     | `0b0001`  | `0001`       | `0x1`       |
| `2`     | `0b0010`  | `0010`       | `0x2`       |
| `3`     | `0b0011`  | `0011`       | `0x3`       |
| `4`     | `0b0100`  | `0100`       | `0x4`       |
| `5`     | `0b0101`  | `0101`       | `0x5`       |
| `6`     | `0b0110`  | `0110`       | `0x6`       |
| `7`     | `0b0111`  | `0111`       | `0x7`       |
| `8`     | `0b1000`  | `1000`       | `0x8`       |
| `9`     | `0b1001`  | `1001`       | `0x9`       |
| `10`    | `0b1010`  | `1010`       | `0xA`       |
| `11`    | `0b1011`  | `1011`       | `0xB`       |
| `12`    | `0b1100`  | `1100`       | `0xC`       |
| `13`    | `0b1101`  | `1101`       | `0xD`       |
| `14`    | `0b1110`  | `1110`       | `0xE`       |
| `15`    | `0b1111`  | `1111`       | `0xF`       |
| `16`    | `0b10000` | `0001 0000`  | `0x10`      |
| `17`    | `0b10001` | `0001 0001`  | `0x11`      |
| `18`    | `0b10010` | `0001 0010`  | `0x12`      |
| `19`    | `0b10011` | `0001 0011`  | `0x13`      |
| `20`    | `0b10100` | `0001 0100`  | `0x14`      |
| `21`    | `0b10101` | `0001 0101`  | `0x15`      |
| `22`    | `0b10110` | `0001 0110`  | `0x16`      |
| `23`    | `0b10111` | `0001 0111`  | `0x17`      |
| `24`    | `0b11000` | `0001 1000`  | `0x18`      |
| `25`    | `0b11001` | `0001 1001`  | `0x19`      |
| `26`    | `0b11010` | `0001 1010`  | `0x1A`      |
| `27`    | `0b11011` | `0001 1011`  | `0x1B`      |

##### What is `0x2F` in binary?

<dl>
<dt>Hexadecimal to Decimal</dt>
<dd>0x2f => 0x20 + 0xF => 32 + 15 => 47</dd>
<dt>Hexadecimal to Binary</dt>
<dd>0x2f => 0x20 + 0xF => 32 + 15 => 47 => 0b101111 => 0010 1111</dd>
</dl>

#### Additional Resources

- [Ars Technica: Gangnam Style overflows INT_MAX, forces YouTube to go 64-bit](https://arstechnica.com/information-technology/2014/12/gangnam-style-overflows-int_max-forces-youtube-to-go-64-bit/)

#### Cheat-Sheet

Powers of Two

```text
First 16 Powers of Two

2^0  = 1
2^1  = 2
2^2  = 4
2^3  = 8
2^4  = 16
2^5  = 32
2^6  = 64
2^7  = 128
2^8  = 256
2^9  = 512
2^10 = 1024
2^11 = 2048 
2^12 = 4096 
2^13 = 8192 
2^14 = 16384 
2^15 = 32768 
2^16 = 65536
```

##### Convert 0b11011 to decimal

`0b11011` => `16 + 8 + _ + 2 + 1` => `27`

##### What is `0b11100111` in hex?

1. `0b11100111`
1. `1110 0111`
1. `(8 + 4 + 2 + _) + (_ + 4 + 2 + 1)`
1. `14 + 7`
1. `0xE + 0x7`
1. `0xE7`

##### What is 27 in binary

`27` => `16 + 8 + _ + 2 + 1` => `0b11011`

---

## Module 02 — Bitwise Operations

### Objective 01 - Perform basic bitwise operations

#### Overview

The boolean operations you already know from using `if` and `while` can be applied to individual bits at a low level using what are called *bitwise* operations.

This is useful for masking out portions of a number, or for sometimes doing math in a faster way than you might be able to with other non-bitwise operators.

The instructor will build a truth table for the various bitwise operations and how they work with single bit numbers.

Starting with the familiar AND, OR, and NOT, we'll progress on to the less familiar XOR, NOR, and NAND.

#### Follow Along

The basic boolean operations are often demonstrated with truth tables. A truth
table shows, for a variety of input, what the output of a certain booleans
operation or gate will be.

For example, the *NOT* gate (also called an *inverter*), has a single input and
a single output. If that input is 1 (or TRUE), then the output is 0 (FALSE).

Here is the truth table for NOT (remember that 0 is FALSE and 1 is TRUE):

| A   | NOT A |
| --- | ----- |
| 0   | 1     |
| 1   | 0     |

> Quick note: ***XOR*** is ***exclusive OR***; its result is true if ***only one*** of its
> inputs is true.
>
> ***NAND*** is "not and"; it's an ***AND*** gate with a ***NOT*** gate on
> the output. ***NOR*** is similar, except for ***OR***.

The output is the rightmost columns. The other columns on the left are inputs.
You can clearly see that if `A` is `0`, `NOT A` is `1`.

The truth table for other operations are similar, but have two inputs:

| A   | B   | A AND B | A OR B | A XOR B | A NOR B | A NAND B |
| --- | --- | ------- | ------ | ------- | ------- | -------- |
| 0   | 0   | 0       | 0      | 0       | 1       | 1        |
| 0   | 1   | 0       | 1      | 1       | 0       | 1        |
| 1   | 0   | 0       | 1      | 1       | 0       | 1        |
| 1   | 1   | 1       | 1      | 0       | 0       | 0        |

When you are performing a boolean operation on a multi-bit number, each pair of
bits is considered in isolation. In the following example, we perform a
bitwise-AND on two bytes. We consider the top bit and bottom bit of each
position to determine the result:

```text
    1 1 0 1 0 1 1 0
AND 1 1 1 1 0 0 0 0
-------------------
    1 1 0 1 0 0 0 0
```

#### Challenge

- How would you perform an NOR operation between two numbers `x` and `y` if you didn't have an NOR operator? How could you use the other bitwise operators to the same effect?
- How would you perform an XOR operation between two numbers `x` and `y` if you didn't have an XOR operator? How could you use the other bitwise operators to the same effect?
- What is the result of `11011111 NOR 00010111`?
- What is the result of `10101010 XOR 11110000`?
- What is the result of `11011 AND 101`?

##### What is the result of `11011111 NOR 00010111`?

```text
     1 1 0 1 1 1 1 1
NOR  0 0 0 1 0 1 1 1
-------------------
     0 0 1 0 0 0 0 0
```

##### What is the result of `10101010 XOR 11110000`?

```text
    1 0 1 0 1 0 1 0 
XOR 1 1 1 1 0 0 0 0
-------------------
    0 1 0 1 1 0 1 0
```

##### What is the result of `11011 AND 101`?

```text
    1 1 0 1 1
AND 1 0 1
-------------------
    1 0 0 1 1  
```

---

## Module 03 — The System Stack

### Objective 01 - Describe the CPU stack and how it's useful

#### Overview

Most CPUs have a built-in stack that's useful for keeping temporary data, making subroutine calls, and handling interrupts. We'll learn how the stack operates.

Since the number of registers is limited on a CPU, the stack is a useful place to store data temporarily. We'll examine a sample scenario where this is the case.

#### Follow Along

The stack is a data structure so useful that CPU designers typically include it in their instruction sets.

Common uses are:

- Temporarily storing values if you need to free registers for other uses.
- Saving registers so they can be restored after a function call or interrupt handler.
- Allocating space for local variables in a subroutine call.

The minimalist stack consists of just a few things:

- An array for storing values (a chunk of RAM).
- A pointer to the top element of the stack (known as the *stack pointer* or commonly `SP`)
- `PUSH` and `POP` instructions.
- Usually there's no specific instruction for peeking at the value at the top of the stack. A standard memory access instruction such as `LD` is used for that purpose, if necessary.
- In many architectures, the stack begins at a high address in `RAM` and grows downward. That is, the `SP` is decremented when additional items are pushed on the stack. If it helps, imagine that gravity is reversed and your stack is growing down from the ceiling as you push onto it.

To `PUSH` a value in a register onto the stack:

- Decrement `SP`.
- Store the value in the register into `RAM` at the address stored in `SP`.

To `POP` a value from the stack into a register:

- Retrieve the value from RAM at the address stored in `SP`, and store that value in the register.
- Increment `SP`.

#### Challenge

- What happens if you `PUSH` too many items on the stack?
- What happens if you `POP` from an empty stack?
- How can you detect if the stack is empty?
- What information must be saved on the stack when the CPU is servicing an interrupt? Why?

### Objective 02 - Describe how interrupts work and why they're useful

#### Overview

Normally the CPU is busy processing instructions, getting some tough, serious work done. But from time to time, a *peripheral* (a device attached to the motherboard that's not part of the CPU) gets some work done and has to notify the CPU that the work is complete.

It does this through a mechanism called an *interrupt*. When the CPU needs to be notified, the peripheral raises a signal that the CPU detects. The CPU then stops its regular processing, and redirects to another program elsewhere in memory to *handle* (or *service*) the interrupt.

Interrupts prevent the CPU from needing to continuously *poll* all the peripherals, freeing it up for computation.

When the interrupt comes in, the CPU saves all its work on the stack so that it can continue processing where it left off after the interrupt handler has completed.

We'll examine some common peripherals and show how they work with the CPU.

#### Follow Along

*Note that this is a simplified view, but a good start on the basics.*

When a peripheral needs attention from the CPU because it has completed a task, it gets the CPU's attention through an *interrupt*.

Before executing its regularly-scheduled instruction, the CPU checks to see if any interrupts have occurred.

If any have, the CPU saves all its work (i.e. pushes all the registers and flags and program counter, and anything else it was working on onto the stack) and then begins executing the *interrupt handler* code which is located somewhere else in memory.

The job of the interrupt handler is to do whatever needs doing with the data that's arrived from the peripheral. Sometimes it's adding a keystroke to a buffer. Sometimes it's telling the operating system that a block of data from the disk is ready to hand over to a program.

Once the interrupt handler is complete, we say the interrupt has been *serviced*. Then all the registers and flags are popped off the stack and the CPU resumes execution where it left off, as if nothing happened.

If a peripheral is low-bandwidth, i.e. it doesn't need to transfer more than a few bytes of data (keyboards, mice, etc.), a common pattern is:

- CPU receives the interrupt
- CPU looks into RAM (in the case of *memory-mapped peripherals*) to get the value from the peripheral.
  - Some CPUs use a concept called *I/O ports* to gets the bytes from the peripheral instead.

For devices that need to send more than a few bytes of data to the CPU (disks, SSDs, etc.), they use interrupts in conjunction with something called *Direct Memory Access* (DMA) to communicate with the CPU.

#### Challenge

- Describe how a program would get input from a keyboard if interrupts did not exist.
- Same question, except using interrupts.
- How often would an external temperature sensor want to interrupt the CPU with new information? Why not more or less frequently?

---

## Module 04 — Subroutines and CALL:RET

---