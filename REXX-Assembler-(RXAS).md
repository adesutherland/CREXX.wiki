# REXX Assembler Specification

See also [the cREXX VM logical level details](Logical-REXX-VM).

## Features Required to Support cREXX Languages

The following table maps REXX features to RXAS capabilities to explain the motivation for RXAS capabilities and approach for implementing REXX features. Details of the REXX Features themselves are documented in the REXX specifications, and more details of the RXAS capabilities follow.
| REXX Features | RXAS Capabilities | REXX Implementation Approach / Notes | Available in RXAS |
| --- | --- | --- | --- |
| Error Reporting | - Source line annotation and debug pool<br />- Runtime Error Exits | Source line information stored in a "debug" pool to allow source line error reporting. Run time error conditions (signals) call REXX Exit functions | No |
| Program Flow (e.g. Loops, IF, SELECT) | conditional and unconditional branches | Compiler to code REXX Loops in RXAS code | Yes |
| Simple Variables | Local Registers | | Yes |
| STEM Variables | See Classes | STEMs implemented as a REXXb class | N/A |
| PROCEDURES | procedures || Yes |
| SIGNAL / Labels | branches / labels | Issue: Compiler may need to duplicate code if jumps between procedures are required | Yes |
| Static EXPOSE | pass by reference arguments | EXPOSED variables are passed by reference as arguments | Yes |
| Dynamic EXPOSE | No Additional | Supported by a variable pool implemented in REXX | N/A |
| VALUE() | No Additional | Supported by a variable pool implemented in REXX | N/A |
| INTERPRET | Dynamic Creation/linking of RXBIN Code | Complex. Version 1 will require the compiler / assembler linked into the runtime. Version 2 (REXX on REXX) will requires advanced REXX parsing | No |
| REXXb Classes | Registers contain sub-registers | Class Attributes (always private) are stored in sub-registers. Member functions are statically linked and use a naming convention "class.member". The first argument to the member is the object | No |
| REXXc Singleton Classes | global registers | Singleton Classes replace static classes / members in other languages. The singleton is stored in a global register and exposed with a naming convention "class.@1". Note that "@" cannot be used from REXX programs directly | Yes |
| REXXb Interface | - Registers can hold a function pointer which can be called dynamically<br />- The constant pool can hold a function lookup table (used by special lookup instructions) | Classes can implement multiple interfaces. When calling an interface instance's member the correct function can be looked up (using a naming convention "object_class_name:interface_name.member") from the static lookup table | No |
| Dynamic / Late binding | Registers can hold a function pointer which can be called dynamically | Dynamic Lookups will be done by REXXb class(s) | No | 
| Arbitrary Precision Maths | No Additional | Implemented in REXXb class(s) | N/A |
| ADDRESS | Generic RXAS shell instructions with platform specific implementations | | No |
| External Functions | Generic RXAS external functions instructions with platform/call type specific implementations | Dynamic discovery and linking, call-backs to access variable pool. Classic REXX implementation will need to ensure all required variables are available in the variable pool | No |
  
## RXAS Source Syntax and Structure  
   
## RXAS Capabilities (alphabetical) 

### Branching and Labels

### Code Annotation and Debug Pool

### Constant Pool

### Dynamic Access to Registers (including Arguments)

### Dynamic Procedure Pointers

### External Functions 

### Injecting Dynamic Code

### Procedures and Arguments

### Procedure Lookup Tables

### Registers

### Runtime Error Conditions and Exit Functions 

### Shell Instructions

### Sub-Registers




## Registers

1. Each register holds 5 values (more to be added w.r.t. objects later) - String, float, integer and object, and a type flag which indicates which values are valid. Note that arbitrary position maths is handled as objects,

2. In most cases it is for the compiler to decide what values to use, and how/if to set the type flag. Only a few dynamic scenarios will need some extended functions (see following).

3. The type values are 0=unset, 1=string, 2=decimal, 4=float, 8=integer, 16=object (tbc). This means type promotion is guaranteed to work high-low (i.e. you can always convert an integer->float->decimal->string). Each register can have multiple types set as valid.

4. The compiler sets the valid types explicitly with instructions - this is not an automatic runtime capability.

5. All registers will be initialized on entry to a procedure on the register "stack". The rationale is that all the memory can be malloced at once which is faster/safer. Registers hold references to their parent/owner for memory freeing purposes, the owner can change for example the owner of a returned register.

6. At runtime the VM has no need nor the *ability* to validate data - no "ifs" are needed to decide if a string value has been cached. Any caching has to be achieved by compiler logic.

## Procedures, Registers, Arguments and REXX Variables
Each time a procedure/function is called a new "stack frame" is provided. This 
means that the called function has its own set of registers.

The function header defines how many registers (called
locals) the function can access - for practical purposes we can consider that 
any number of registers can be assigned to a function (especially on a 
64-bit system!).

In a function with `n` locals
- R1 ... Rn - are registers to be used by the function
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

## Static Type Instructions

### Type coding
Instructions have prefix to determine type: s=string, i=integer, f-float, d-decimal

### Maths
As an example, the add family will have 
- iadd reg,reg,reg  
- fadd reg,reg,reg
- etc. 

Each function just uses the corresponding registers value (int, float, etc).

### Load
- [s/i/f/d]load - lost loads the corresponding type value only
- load (i.e. with no prefix) copies all values and the type flag to the target register

### Conversion
Converting means setting a value for a type based on the value on another type in the same register, e.g.
- itos reg - sets the string value to the string representation of the integer value of reg 
- ftos reg
- stof reg - This converts the string to a float, or triggers a signal if it can't

Note: this replaces prime/master.

### SAY / ADDRESS etc.
Where an instruction needs a string it will only have a string "version". For clarity we will have

 - say
 - address

but there will not be a isay etc. Instead the compiler might need to do a "itos" first.

## Dynamic Type Instructions

The compiler will be able to manage which registers have what values most of the time but there will be certain dynamic situations where the value type is not known (we will know details of this better with experience but let's predict the future problem now!)

To handle this the compiler can use the reisters type flag,

- gettp reg - This gets the type flag value (combined 0=unset, 1=string, 2=decimal, 4=float, 8=integer, 16=object)

- getandtp reg, reg - This gets the flag value and does a bitwise AND on it so that a particular type can be checked

- settp reg - sets the flag

- setortp reg - sets the flag by doing a bitwise OR on it so that an additional particular type can be set

The following instructions are the only ones that actually use the flag. Other than these it is up to the compiler to generate the right code to process the type flag.

These convert the value to integer, string etc. from whatever is the most appropriate value determined by the type flag
- toi reg
- tos reg
- tof reg
- tod reg

## Super Instructions

Once we see what the code generated by the compiler looks like we may combine some of these instructions in to super instructions for performance reasons.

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
