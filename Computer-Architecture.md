# CS42 — 3.3 — Computer Architecture

## Overview

During this sprint, we will introduce you to the basics of computer architecture. Topics include number bases, bitwise operations, the system stack, subroutines, and CALL:RET.

## Basics and Number Bases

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

- System bus: A collection of wires on the motherboard between the CPU, memory, and peripherals.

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

---

## Module 02 — Bitwise Operations

---

## Module 03 — The System Stack

---

## Module 04 — Subroutines and CALL:RET

---