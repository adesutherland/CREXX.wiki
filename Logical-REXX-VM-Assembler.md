# REXX VM and Assembler Specification

*Page Status: This page is work in progress, incomplete, inconsistent and full of errors ... read with care!*

## Acknowledgement
Much of this work is based on the excellent "Language Implementation Patterns" 
by Terence Parr. 

https://pragprog.com/titles/tpdsl/language-implementation-patterns/

## REXX VM Components - Summary

The REXX interpreter simulates a computer with the following components:

- Code memory: This 64 or 32-bit unsigned integer array holds a program’s "bytecode" instructions
  (bytecodes plus operands). Addresses are integers.

- ip register: The instruction pointer is a special-purpose “register” that
  points into code memory at the next instruction to execute.

- Variable Pool: Holds slots for variables, each function/procedure has its own
  pool, and a function/procedure can "link" to variables from the parents pool (to
  support dynamic expose scenarios).
  The memory slots can point at Integer, Float, String, and struct instances.
  Variables are accessed via a linked register. This linking can be done statically
  or dynamically via a variable search capability

- CPU: To execute instructions, the interpreter has a simulated CPU that
  conceptually amounts to a loop around a giant “switch on bytecode” statement.
  This is called the instruction dispatcher. We will use a Threaded VM instead.

- Constant pool: Anything that we can’t store as an integer operand
  goes into the constant pool. This includes strings, arbitrary precision numbers,
  and function symbols. Instructions like `sconst` and `fconst` use an index into
  the constant pool instead of the actual operand.

- Function call stack: The interpreter has a stack to hold function call return
  addresses as well as parameters and local variables.

- fp register: A special-purpose register called the frame pointer that points
  to the top of the function call stack. StackFrame represents the information
  we need to invoke functions.

- An infinite and regular register set per function call. Functions can access
  any element in the register array, whereas a stack can only access elements
  at the end. Our register machine implementation uses
  register 0 to hold function return values.

## REXX Machine Architecture

cREXX will target a bytecode interpreter tuned for the specific needs of 
the REXX language. This has two advantages

- Provides platform independence and portability

- Provides a much simpler target for the cREXX compile compared to real CPU's
  instruction sets (which after all have to be implemented in hardware)

A bytecode interpreter is like a real processor. The biggest difference is 
that bytecode instruction sets are much simpler. Also, for example, we can 
assume there are an infinite number of registers.
 
The cREXX VM is a register based bytecode interpreter that uses Threading
and Super-Instructions, meaning:

### Register Based
A Register Based VM instructions use registers. The cREXX VM gives each 
stack frame an “infinite” set of registers.

### Threading
Threading means that the "bytecode" loader converts instruction opcodes to 
the address of the subroutine that emulates the instruction. This reduces 
an indirection to each instruction (i.e. instead of 
`switch(opcode) {case ...})` we can do `goto opcode_address`).

In addition, the code to dispatch to the next instruction is repeated at the 
end of each instruction subroutine rather than having a single dispatcher.
This allows the real CPU's pipelining logic to work better.

The following two examples demonstrate the concept.

#### Traditional Interpreter

```
char code[] = {
  ICONST_1, ICONST_2,
  IADD, ...
}
char *pc = code;

/* dispatch loop */
while(true) {
  switch(*pc++) {
    case ICONST_1: *++sp = 1; break;
    case ICONST_2: *++sp = 2; break;
    case IADD:
      sp[-1] += *sp; --sp; break;
   ...
  }
}
```

#### Equivalent Threaded Interpreter 

```
void *code[] = {
  &&ICONST_1, &&ICONST_2,
  &&IADD, ...
}
void **pc = code;

/* implementations */
goto **(pc);

ICONST_1: pc++; *++sp = 1; goto **(pc);
ICONST_2: pc++; *++sp = 2; goto **(pc);
IADD:
  pc++; sp[-1] += *sp; --sp; goto **(pc);
...
```

Note how the next instruction pointer `pc` is calculated up front (`pc++`) before
the instruction logic. This is to allow the CPU pipeline to work; by the
time the `goto` is being decoded the value of `pc` *should* have completed.

### Super Instructions

In any interpreter the dispatch to the next instruction is an overhead. The 
fewer instructions needed to execute logic then the less dispatching overhead. 
Moreover a complex instruction's native implementation code running linearly
maximises the effectiveness of the real CPU's pipeline.

We therefore will have a large number of instructions to cater for common 
sequences, for example a decrement (decr) instruction might often be followed by a 
branch if not zero instruction (brnz), e.g. for a loop - a super-instruction combines 
these two instructions to one (e.g. decrbrnz).

### Low-level Function Instructions

The VM provides low-level functions as instruction, for example covering 
aspects like variable manipulation (like substr()), IO functions, 
Environment access, and virtual hardware like the timer. This ensures that: 

- Platform independence / platform drivers / porting etc. is
achieved only by implementing these instructions for each platform. 

- Higher level functionality can all be implemented in REXX.

### Instruction coding
There is a balance here - memory usage verses performance, made more complicated 
because reducing memory usage also has performance benefits. Tests will be 
needed across different CPUs types to validate our optimisations.

#### Compiled Mode
REXX VM binary code can be generated for storage (i.e. compiled) to be loaded 
and run later. In this case the code will have to be loaded and then threaded.

The threading process converts the op_codes into addresses, branches to addresses
constant indexes to addresses - everything is converted into real addresses
of the machine running the REXX VM, so that when executed (for example) data is 
accessed via its real address with no lookups/indexes needed. This needs to
be all done at load time as the exact real addresses will be different on each machine
and for each run (modern OS's randomise load addresses).

We will investigate if there is value in compressing the saved REXX VM binary 
to speed load times. Java uses ZIP for this and cREXX could do the same - and/or 
we could pack the instruction coding. 

In the short term we will save it as 32 or 64 bit instructions (see following).

This means that the threading process can simply
replace the opcode with the opcode address - the 32 or 64 bit memory address can
fit in the 32 or 64 bit int instruction code location, we overwrite the opcode 
integer with the opcode function address.

#### Interpreter Mode
When interpreting a REXX program the compiler will emit code that will be 
executed there and then. In principle all the real addresses will be known and 
this means that the compiler can generate threaded code from the get-go. This
way the loading / threading stage can be skipped.

Initial versions will only use the Compiler Mode while the Interpreter Mode is
checked for feasibility and to see if there is a noticeable performance gain. One 
issue we may have is that the loader/threader may be needed anyway for other reasons
like late binding/linking of libraries.

#### Endianness
Where the compiler and runtime are known to be on the same machine then the 
Endianness and float format will be machine specific.

Where the REXX VM is to be saved then big-endianness / "network order" will be
used. And for floats we will use big-endianness double (IEEE 754 / binary64).

The loader / threader will need to convert as need be.

#### 32 / 64 bit
Although we are only expecting a few hundred opcodes (if that!!), we need to store
then in an integer of the same size as the machine address pointer size because 
of the need to overwrite the op_code with its implementation address.

For a 64bit OS we therefore need to store all opcodes and register numbers as 64-bit
integers. 

**Note: If not for threading, there could have been many schemes to compress this,
for example a 64bit integer could have held a 16-bit opcode and 3 16-bit register
numbers as parameters - very efficient. Therefore we will confirm that the 
threaded interpreter is still faster than a classic interpreter using this more
efficient scheme. Modern CPU's may be much smarter at pipelining!**

The 64 bit machine code format is therefore
- A 64bit Opcode, followed by
- Zero or more (depending on opcode) 64bit parameters. Each parameter (depending on
  the opcode) can be one of:
  - An integer constant
  - An double float constant
  - Index to an item in the constant pool (e.g. a String, High-precision Number
    or Object Constant)  
  - Register Number
  - An instruction Number (i.e. a virtual address for a jump)
    
For 32-bit machines we can use two options

1. Have an alternative but equivalent format using 32bit integers/floats/addresses.
   This reduces the size of binaries but reduces compatability between 64-bit and 
   32-bit machines. 2 versions of binaries may be needed, or the loader could covert 
   on load. An issue is that Float constants would need to be put in the Constant 
   pool.
2. Use the 64-bit format for 32 bit machines. This means that 50% of the program
   space will be wasted but will provide compatibility. Note that only 
   4,294,967,295 registers per stack frame will be supported!

We will explore the different options here including looking at program size
and performance.

## Procedures, Registers, Arguments and REXX Variables
Each time a procedure/function is called a new "stack frame" is provided. This 
means that the called function has its own set of registers.

The function header (see Assembler Language) defines how many registers (called
locals) the function can access - for practical purposes we can consider that 
any number of registers can be assigned to a function (especially on a 
64-bit system!).

In a function with `n` locals
- R1 ... Rn - are registers to be used by the function
- R0 is used to hold the return value
- R(n+1) holds the number of arguments (a)
- R(n+2) ... R(n+a+1) holds the arguments

This ordering allows a dynamic numbers of arguments. 

*Note that all arguments are pass by reference, therefore arguments needs to be copied
to another register by the caller or the callee if pass by reference is not wanted. 
This approach is a way to support moves rather than copies - especially 
important to avoid slow object and string copies.*

### REXX Language Consideration
The previous is how the Assembler works; at the REXX level the argument list starts with
exposed variables (exposed variables are essentially pass by reference arguments). 

After the fixed number of exposed variables, the are the actual arguments.

So if we had
    
    CALL FUNC D
    ...
    FUNC: PROCEDURE EXPOSE A B.
    ...
 
The first argument would be A, then B. and then D - again to allow a dynamic number 
of `CALL` arguments.

In addition, to support wildcard exposed `EXPOSE (a)` there are instructions to 
dynamically line a register to a variable of the function or from the callers 
variable pool. 

*Note: If we need to support a dynamic list of EXPOSED variables then we need
to define a protocol to support this*

### Register Mapping in a Call

A functions Registers are independent to the caller's registers.

What happens is that the VM maps its registers to the registers in the caller.

This example demonstrates the process

```
.def main: locals=3 ;
  ... 
  iconst r1, 10 ; put 10 into r1
  iconst r2, 5  ; put 5 into r2
  call2 f(), r3, r1, r2 ; call f with 2 arguments, arguments are r1, r2. result goes in r3
  print r3 ; print return value
  ...
  halt
  
.def f: locals=2, minargs=2 ; return 2*(a+b) 
  ; Note that r3 is 2, the number of arguments 
  ; - not used here but this would be needed in dynamic senarios
  iconst r1,2 ; 
  iadd r2,r4,r5 ; a+b - r4 is the first arg, result put in r2
  imult r0,r1,r2 ; mult by 2 and put the result in r0 
  ret ; return value in r0
```

In the above caller's r1 is mapped to callee's r4, and caller's
r2 is mapped to callee's r5.

As well as a stack frame a variable pool is created for each function. 
A register can be mapped to a rexx variable either statically
or dynamically via an instruction.
