# REXX Assembler Specification

## Standards/Rules for VM Instruction Implementation

The following are the rules that should be followed when implementing VM Instructions.

### Key Principles

1. To maximise CPU performance with respect to speculative execution (including simple pipelining) branches should be avoided and if required (e.g. when dispatching to the next instruction) the target address should be calculated and assigned as early as possible.

2. The compiler (or human writing the assembler code) is responsible for producing valid assembler including ensuring that assembler registers are initiated and have the required type, and ensuring (for example) then bound checks have been done. Run time validation at the VM Instruction levels should be avoided except for
- When in debug mode
- When "safe" versions of instructions are used by the compiler - see later.

Badly formed REXX Assembler code will have undefined runtime behaviour.

Justification for this approach is that SPECTRE attacks mean that it is possible for a program to access all process memory in a VM despite any access checks implemented by the VM (see Google's SPECTRE JavaScript demonstrator). 

For information, a SPECTRE attack uses the non-functional performance improvement of a data read associated with a speculative execution of an invalid instruction that moved data into the L1 cache. My assessment (and that of security advice) is that designers should assume untrusted code can read across an entire process memory space (and across a CPU core too) and that countermeasures will have limited impact because of the fundamental need for the performance boost provided by speculative execution and caches (we are not giving those up!) 

Therefore when deploying cREXX code in a secure manner each VM instance will need to be in its own process space - and that is the way we will need to protect against nefarious code. All the cleaver work done in the Java and .NET VMs to prove code is safe might very well be proved to be pointless :-(

### Rules

1. Calculate the next instruction address as early as possible.
2. Do not use "if" statements and validation (unless for "s_" instructions - see later)
3. Conversion errors should cause SIGNALS ("goto SIGNAL;")
4. When needed by the compiler we will define large instructions that combine several instructions into one - this avoid multiple instruction dispatches. 
5. Use DEBUG Macros to store debug validation - these will be not included in production/release compiled code.
6. Where we think it is sensible we will define "s" instructions (for safe or slow!). These will be be prefixed "s_". E.g. s_add might be a instruction that validates that the target register is initiated and initiates it if need be.

# Variable Pool

## Overview
In the current code for the VM we have registers which point to a variable structure (that can contain string, integers etc). These can be considered to be “anonymous variables” – the compiler will assign a register to hold a variable at compile time.

In this way “80%” of the needs for REXX programs will be handled – but not all. Some aspects of REXX needs dynamic variable names – e.g. Some EXPOSE scenarios, INTERPRET, VALUE, and the REXXCOMM / SAA API. When these are needed the compiler needs to work in what I am calling “Pedantic” mode. In this mode variables are also given a string index in a variable pool, this index can be searched for dynamically at runtime.

## Variable Pool
Each stack frame will also include its own variable pool. This is a name/value index (via a HASH or TREE) whereby a variable can be found via the index string.

- When a procedure exits and the stack frame is torn down, the corresponding variable pool and variables also need freeing.
- To facilitate EXPOSE, a variable pool index can be linked to a parent pool variable. This is a future requirement.
- A register can point to an anonymous variable (as implemented today in the code) or to a variable in the variable pool. This is why we don’t initiate the registers automatically because we don’t know if they should be initiated anonymously or not.
- For the moment we are ignoring stem names – this is because STEMS may be implemented as objects (tbc)

## Instructions
(Apologies if these rename existing instructions – the name does not matter but hopefully this explains what is needed).

### Anonymous Variables

- `INIT REG` – Initiates a register with memory

- `LOAD REG, VALUE` – Puts the value into an initiated register
  (Obviously, these are just one of many instructions in the same family (e.g. LOAD REG, INT, LOAD REG STRING, etc)

- `FREE REG` – Clears and deletes the variable (only really relevant for variable pool variables as anonymous ones are automatically freed)

- `MOVE REG, REG` – this moves the variable (i.e. the pointer of the target is set to that of the source – and the source pointer is set to zero – uninitialized).

- `LINK REG, REG` – I envisaged this to make both registers point to the same variable. HOWEVER I think this will lead to memory leaks and it probably a very bad idea!! Lets drop it!

This implies we should have (I think this is what we have implemented today under the “wrong” name)

- `S_LOAD REG, VALUE` - This check if the variable is initiated, and if not initiates it, and then puts the value into it.

### Variable Pool Variables
(Again, obviously, these are just one of many instructions in the same family)

- `MAPFROM REG, STRING` – This takes an existing (or makes a new) variable in the variable pool and maps it the register. Note 1/ that if the register is already initialised then the existing variable needs to be freed. 2/ This is inevitably quite a slow instruction anyway, so don’t worry, we can add safety checks without performance concerns.

- `MAPTO REG,STRING` – This replaces the variable pool entry with the one from the register. Note 1/ The existing variable pool entry will need freeing 2/ The ownership (for memory management) of the variable moved to the variable pool. 3/ This is inevitably quite a slow instruction anyway, so don’t worry, we can add safety checks without performance concerns.

- `FREE REG` – As above (in the Anonymous Variables section) – this deletes the variable mapped to the register

- `FREE STRING` – deletes the variable with the name.

- `UNMAP REG` – this disassociates the register from the variable in the variable pool. At this point the register in not initiated anymore.

## Usage Examples

### REXX

```
a = 1
b = 2
say a + b
```

### Fast mode
```
S_LOAD R1,1
S_LOAD R2,2
IADD R0,R1,R2
SAY R0
```

### Pedantic mode
```
MAPFROM R1, “a”
MAPFROM R2, “b”
LOAD R1,1
LOAD R1,2
IADD R0,R1,R2
SAY R0
```

Note that (as can be seen) even in Pedantic mode the vast majority of 
variable access will be via direct access of the correct register.

# PoC 2 - Instructions

* REXX Assembly Instruction List
```  
  0x0001 addf       {REG,REG,REG}        Convert and Add to Float (op1=op2+op3)
  0x0002 addf       {REG,REG,FLOAT}      Convert and Add to Float (op1=op2+op3)
  0x0003 addi       {REG,REG,REG}        Convert and Add to Integer (op1=op2+op3)
  0x0004 addi       {REG,REG,INT}        Convert and Add to Integer (op1=op2+op3)
  0x0005 amap       {REG,REG}            Map op1 to arg register index in op2
  0x0006 amap       {REG,INT}            Map op1 to arg register index  op2
  0x0007 br         {ID}                 Branch to op1
  0x0008 brf        {ID,REG}             Branch to op1 if op2 false
  0x0009 brt        {ID,REG}             Branch to op1 if op2 true
  0x000a call       {REG,FUNC}           Call procedure (op1=op2())
  0x000b call       {REG,FUNC,REG}       Call procedure (op1=op2(op3...) )
  0x000c call       {FUNC}               Call procedure (op1())
  0x000d concats    {REG,REG,REG}        Convert and Concat to String (op1=op2||op3)
  0x000e concats    {REG,REG,STRING}     Convert and Concat to String (op1=op2||op3)
  0x000f concats    {REG,STRING,REG}     Convert and Concat to String (op1=op2||op3)
  0x0010 copy       {REG,REG}            Copy op2 to op1
  0x0011 cprime     {REG}                Char Prime op1
  0x0012 dec        {REG}                Decrement Int (op1--)
  0x0013 dec0       no operand           Decrement R0-- Int
  0x0014 dec1       no operand           Decrement R0-- Int
  0x0015 dec2       no operand           Decrement R0-- Int
  0x0016 divf       {REG,REG,REG}        Convert and Divide to Float (op1=op2/op3)
  0x0017 divf       {REG,REG,FLOAT}      Convert and Divide to Float (op1=op2/op3)
  0x0018 divf       {REG,FLOAT,REG}      Convert and Divide to Float (op1=op2/op3)
  0x0019 divi       {REG,REG,REG}        Convert and Divide to Integer (op1=op2/op3)
  0x001a divi       {REG,REG,INT}        Convert and Divide to Integer (op1=op2/op3)
  0x001b exit       no operand           Exit
  0x001c exit       {REG}                Exit op1
  0x001d exit       {INT}                Exit op1
  0x001e fadd       {REG,REG,REG}        Float Add (op1=op2+op3)
  0x001f fadd       {REG,REG,FLOAT}      Float Add (op1=op2+op3)
  0x0020 fdiv       {REG,REG,REG}        Float Divide (op1=op2/op3)
  0x0021 fdiv       {REG,REG,FLOAT}      Float Divide (op1=op2/op3)
  0x0022 fdiv       {REG,FLOAT,REG}      Float Divide (op1=op2/op3)
  0x0023 fmult      {REG,REG,REG}        Float Multiply (op1=op2*op3)
  0x0024 fmult      {REG,REG,FLOAT}      Float Multiply (op1=op2*op3)
  0x0025 fprime     {REG}                Float Prime op1
  0x0026 fsub       {REG,REG,REG}        Float Subtract (op1=op2-op3)
  0x0027 fsub       {REG,REG,FLOAT}      Float Subtract (op1=op2-op3)
  0x0028 fsub       {REG,FLOAT,REG}      Float Subtract (op1=op2-op3)
  0x0029 gmap       {REG,REG}            Map op1 to global var name in op2
  0x002a gmap       {REG,STRING}         Map op1 to global var name op2
  0x002b iadd       {REG,REG,REG}        Integer Add (op1=op2+op3)
  0x002c iadd       {REG,REG,INT}        Integer Add (op1=op2+op3)
  0x002d idiv       {REG,REG,REG}        Integer Divide (op1=op2/op3)
  0x002e idiv       {REG,REG,INT}        Integer Divide (op1=op2/op3)
  0x002f ieq        {REG,REG,REG}        Int Equals op1=(op2==op3)
  0x0030 ieq        {REG,REG,INT}        Int Equals op1=(op2==op3)
  0x0031 igt        {REG,REG,REG}        Int Greater than op1=(op2>op3)
  0x0032 igt        {REG,REG,INT}        Int Greater than op1=(op2>op3)
  0x0033 igt        {REG,INT,REG}        Int Greater than op1=(op2>op3)
  0x0034 igte       {REG,REG,REG}        Int Greater than equals op1=(op2>=op3)
  0x0035 igte       {REG,REG,INT}        Int Greater than equals op1=(op2>=op3)
  0x0036 igte       {REG,INT,REG}        Int Greater than equals op1=(op2>=op3)
  0x0037 ilt        {REG,REG,REG}        Int Less than op1=(op2<op3)
  0x0038 ilt        {REG,REG,INT}        Int Less than op1=(op2<op3)
  0x0039 ilt        {REG,INT,REG}        Int Less than op1=(op2<op3)
  0x003a ilte       {REG,REG,REG}        Int Less than equals op1=(op2<=op3)
  0x003b ilte       {REG,REG,INT}        Int Less than equals op1=(op2<=op3)
  0x003c ilte       {REG,INT,REG}        Int Less than equals op1=(op2<=op3)
  0x003d imaster    {REG}                Make int the master value for op1
  0x003e imult      {REG,REG,REG}        Integer Multiply (op1=op2*op3)
  0x003f imult      {REG,REG,INT}        Integer Multiply (op1=op2*op3)
  0x0040 inc        {REG}                Increment Int (op1++)
  0x0041 inc0       no operand           Increment R0++ Int
  0x0042 inc1       no operand           Increment R0++ Int
  0x0043 inc2       no operand           Increment R0++ Int
  0x0044 ine        {REG,REG,REG}        Int Not equals op1=(op2!=op3)
  0x0045 ine        {REG,REG,INT}        Int Not equals op1=(op2!=op3)
  0x0046 iprime     {REG}                Int Prime op1
  0x0047 isub       {REG,REG,REG}        Integer Subtract (op1=op2-op3)
  0x0048 isub       {REG,REG,INT}        Integer Subtract (op1=op2-op3)
  0x0049 link       {REG,REG}            Link op2 to op1
  0x004a load       {REG,INT}            Load op1 with op2
  0x004b load       {REG,FLOAT}          Load op1 with op2
  0x004c load       {REG,CHAR}           Load op1 with op2
  0x004d load       {REG,STRING}         Load op1 with op2
  0x004e map        {REG,REG}            Map op1 to var name in op2
  0x004f map        {REG,STRING}         Map op1 to var name op2
  0x0050 move       {REG,REG}            Move op2 to op1
  0x0051 multf      {REG,REG,REG}        Convert and Multiply to Float (op1=op2*op3)
  0x0052 multf      {REG,REG,FLOAT}      Convert and Multiply to Float (op1=op2*op3)
  0x0053 multi      {REG,REG,REG}        Convert and Multiply to Integer (op1=op2*op3)
  0x0054 multi      {REG,REG,INT}        Convert and Multiply to Integer (op1=op2*op3)
  0x0055 nsmap      {REG,REG,REG}        Map op1 to namespace in op2 var name in op3
  0x0056 nsmap      {REG,REG,STRING}     Map op1 to namespace in op2 var name op3
  0x0057 nsmap      {REG,STRING,REG}     Map op1 to namespace op2 var name in op3
  0x0058 nsmap      {REG,STRING,STRING}  Map op1 to namespace op2 var name op3
  0x0059 null       {REG}                Null op1
  0x005a pmap       {REG,REG}            Map op1 to parent var name in op2
  0x005b pmap       {REG,STRING}         Map op1 to parent var name op2
  0x005c ret        no operand           Return NULL
  0x005d ret        {REG}                Return op1
  0x005e ret        {INT}                Return op1
  0x005f ret        {FLOAT}              Return op1
  0x0060 ret        {CHAR}               Return op1
  0x0061 ret        {STRING}             Return op1
  0x0062 say        {REG}                Say op1
  0x0063 say        {INT}                Say op1
  0x0064 say        {FLOAT}              Say op1
  0x0065 say        {CHAR}               Say op1
  0x0066 say        {STRING}             Say op1
  0x0067 sconcat    {REG,REG,REG}        String Concat (op1=op2||op3)
  0x0068 sconcat    {REG,REG,STRING}     String Concat (op1=op2||op3)
  0x0069 sconcat    {REG,STRING,REG}     String Concat (op1=op2||op3)
  0x006a sprime     {REG}                String Prime op1
  0x006b str2char   {REG,REG,REG}        String to Char op1 = op2[op3]
  0x006c str2int    {REG,REG,REG}        String to Int op1 = op2[op3]
  0x006d strlen     {REG,REG}            String Length op1 = length(op2)
  0x006e subf       {REG,REG,REG}        Convert and Subtract to Float (op1=op2-op3)
  0x006f subf       {REG,REG,FLOAT}      Convert and Subtract to Float (op1=op2-op3)
  0x0070 subf       {REG,FLOAT,REG}      Convert and Subtract to Float (op1=op2-op3)
  0x0071 subi       {REG,REG,REG}        Convert and Subtract to Integer (op1=op2-op3)
  0x0072 subi       {REG,REG,INT}        Convert and Subtract to Integer (op1=op2-op3)
  0x0073 time       {REG}                Put time into op1
  0x0074 triml      {REG,REG}            Trim String (op1) from Left by (op2) Chars
  0x0075 trimr      {REG,REG}            Trim String (op1) from Right by (op2) Chars
  0x0076 unlink     {REG}                Unlink op1
  0x0077 unmap      {REG}                Unmap op1
```
