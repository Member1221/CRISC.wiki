# Your first CRISC Assembly Program

Assembly is a programming language, which is very close to pure raw machine code.

CRISC Assembly is a very simplified assembly language. And should be easier to understand than X86 or ARM assembly.

CRISC Assembly will be known as CRISC ASM below.

## The basics of an CRISC CPU (Central Processing Unit)

CPUs are very simple pieces of machinery, they take numbers and crunch them. 
To do this the CPU has some built-in temporary storage spaces called registers. CRISC CPUs has 256 of those, with 2 of them (254 and 255) being special registers.

To address a register in CRISC ASM, you write `@` followed by the ID of the register. 
The CRISC assembler can parse both decimal and hexadecimal numbers.

As an example, if you wanted to put the value `1` to register `10` you would write `mov 1 @10`

An CRISC CPU also reserves some memory space for the stack, the stack is strip of memory used to store essential data for executing subroutines (something that will be talked about later).

## The anatomy of an CRISC instruction

Instructions are the meat of an CRISC ASM program. Almost every instruction in CRISC ASM takes so called arguments. Arguments are small pieces of data the instruction deals with.

For example, `mov` takes 2 arguments, the first being what value to move, the second being where to move it.

`push` on the other hand takes 1 argument. Which is the (source of the) value you want to push to the stack.

Finally `ret` and `halt` take no arguments.

To put it simply, the anatomy of an instruction is `instruction (argument A) (argument B)`.

## First program

Let's write a small program that adds 2 numbers together.

```asm
mov 10 @0
mov 25 @1
add @0 @1
dbg PRT_REG @1
halt
```

Copy this code in to a file called test.asm, run `criscasm test.asm` then `criscexec test.bin` to run the code.

***


So, let's go over what happens here.

`mov 10 @0` Here, we move the value 10 to the register 0.

`mov 25 @1` Here, we move the value 25 to the register 1.

`add @0 @1` Here, we add the values from register 0 and register 1 together, then store the result in register 1.

`dbg PRT_REG @1` This is a special instruction, which prints the value of a register to the screen.

`halt` This instruction ends the program, remember to end your code with this so that the program can end correctly and not run code it wasn't meant to.

## Code commenting

Code can very quickly get hard to read, hence why most assemblers and programming languages has comments.

Comments are simple peices of text the assembler discards when turning the .asm file in to .bin files, comments are not treated as code.

In CRISC ASM, comments are denoted with `;`, everything after `;` is a comment until the next line.

Let's comment our old program

```asm
; My CRISC ASM program.

; Move 10 to register 0
mov 10 @0

; Mov 25 to register 1
mov 25 @1

; Add register 0 and 1 together.
add @0 @1

; Print result
dbg PRT_REG @1

; End program
halt
```

As you can tell, the code is easier to read when it has comments, remember to comment your code, though don't overdo it for pieces of code that are self explanatory, for example.

## Flow control

### JMPing
Let's say we want to make a program that loops forever. for this we will need `jmp`

```asm
; Loop program

; move value 1 to register 0
mov 1 @0

; This is a label, labels are used to simplify writing jmp instructions and subroutines.
; The assembler takes this label, figures out what instruction is after it.
; That gets used to translate the label in to the instruction offset, making programs more readable.
; In the output, this label will become 0x02 at every place it's referenced.
loop_label:
    ; Add 1 to register 0
    add 1 @0

    ; Print value
    dbg PRT_REG @0

    ; Here's the second important bit, the jmp instruction.
    ; jmp jumps to a specific address in memory and executes code from there.
    ; In the output, this will become jmp 0x02.
    jmp #loop_label

; End program
halt
```

This program will loop forever, now I've written comments that explain jmp and labels. you can try running the code if you want to.

***

### Interlude: Special Registers

The CRISC Status Register, is a register at address 255, this special register is used in conditional jmp instructions as the value you want to test against.

The CRISC Program Counter, is a register at address 254, this special register can only be read from, it returns the position of the current running instruction.

***

### JMPing with conditions

Now, what if you wanted to jump _only_ if a condition was met.

Let me introduce you to these instructions:

**Instruction**|**Description**
:-----:|:-----:
jmpeq|Jumps to address A if B is equal to value in status register
jmpneq|Jumps to address A if B is not equal to value in status register
jmpleq|Jumps to address A if B is larger than or equal to value in status register
jmpseq|Jumps to address A if B is smaller than or equal to value in status register

Let's improve our infinite loop and turn it in to a [truth machine](https://esolangs.org/wiki/Truth-machine)

```asm
; Truth Machine

; move value 1 to register 0
; change this to 0 if you want to see the false state of the truth machine.
mov 1 @0

; The label we jump back to if condition is not met.
loop_label:
    ; Print value
    dbg PRT_REG @0

    ; move the value from register 0 to status register
    mov @0 @255

    ; jump back if value in status register is equal to 1
    jmpeq #loop_label 1

; End program
halt    
```

This program will loop forever printing the value 1 if register @255 is 1.

If register @255 is 0 on the other hand, it will print the value once then quit.

***

# Ending notes

This was just a small glance at what CRISC ASM can do, you can read up on the other instructions in the README.md to see what they do.