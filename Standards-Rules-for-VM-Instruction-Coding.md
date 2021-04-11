# Standards/Rules for VM Instruction Coding

The following are the rules that should be followed when implementing VM Instructions.

## Key Principles

1. To maximise CPU performance with respect to speculative execution (including simple pipelining) branches should be avoided and if required (e.g. when dispatching to the next instruction) the target address should be calculated and assigned as early as possible.

2. The compiler (or human writing the assembler code) is responsible for producing valid assembler including ensuring that assembler registers are initiated and have the required type, and ensuring (for example) then bound checks have been done. Run time validation at the VM Instruction levels should be avoided except for
- When in debug mode
- When "safe" versions of instructions are used by the compiler - see later.

Badly formed REXX Assembler code will have undefined runtime behaviour.

Justification for this approach is that SPECTRE attacks mean that it is possible for a program to access all process memory in a VM despite any access checks implemented by the VM (see Google's SPECTRE JavaScript demonstrator). 

For information, a SPECTRE attack uses the non-functional performance improvement of a data read associated with a speculative execution of an invalid instruction that moved data into the L1 cache. My assessment (and that of security advice) is that designers should assume untrusted code can read across an entire process memory space (and across a CPU core too) and that countermeasures will have limited impact because of the fundamental need for the performance boost provided by speculative execution and caches (we are not giving those up!) 

Therefore when deploying cREXX code in a secure manner each VM instance will need to be in its own process space - and that is the way we will need to protect against nefarious code. All the cleaver work done in the Java and .NET VMs to prove code is safe might very well be proved to be pointless :-(

# Rules

1. Calculate the next instruction address as early as possible.
2. Do not use "if" statements and validation (unless for "s_" instructions - see later)
3. Conversion errors should cause SIGNALS ("goto SIGNAL;")
4. When needed by the compiler we will define large instructions that combine several instructions into one - this avoid multiple instruction dispatches. 
5. Use DEBUG Macros to store debug validation - these will be not included in production/release compiled code.
6. Where we think it is sensible we will define "s" instructions (for safe or slow!). These will be be prefixed "s_". E.g. s_add might be a instruction that validates that the target register is initiated and initiates it if need be.


