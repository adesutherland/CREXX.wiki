# REXX Assembler Specification

## Overview

[Work in Progress]

[Additional details of the RXVM virtual machine](Logical-REXX-VM)

## Features Required to Support cREXX Languages

The following table maps REXX features to RXAS capabilities to explain the motivation for RXAS capabilities and approach for implementing REXX features. Details of the REXX Features themselves are documented in the REXX specifications, and more details of the RXAS capabilities follow.
| REXX Features | RXAS Capabilities | REXX Implementation Approach / Notes | Available in RXAS |
| --- | --- | --- | --- |
| Error Reporting | * Source line annotation and debug pool<br />* Runtime Error Exits | Source line information stored in a "debug" pool to allow source line error reporting. Run time error conditions (signals) call REXX Exit functions | No |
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
| REXXb Interface | * Registers can hold a function pointer which can be called dynamically<br />* The constant pool can hold a function lookup table (used by special lookup instructions) | Classes can implement multiple interfaces. When calling an interface instance's member the correct function can be looked up (using a naming convention "object_class_name:interface_name.member") from the static lookup table | No |
| Dynamic / Late binding | Registers can hold a function pointer which can be called dynamically | Dynamic Lookups will be done by REXXb class(s) | No | 
| Arbitrary Precision Maths | No Additional | Implemented in REXXb class(s) | N/A |
| ADDRESS | Generic RXAS shell instructions with platform specific implementations | | No |
| External Functions | Generic RXAS external functions instructions with platform/call type specific implementations | Dynamic discovery and linking, call-backs to access variable pool. Classic REXX implementation will need to ensure all required variables are available in the variable pool | No |
  
## RXAS Source Syntax and Structure  
   
### Structure

1. Global Variable definition or Declaration
2. Procedure Definition or Declaration (repeated)

### Comments

    /* Block Comment */

    * Line Comment

### Instructions

These have the format OP_CODE [ARG1[,ARG2[,ARG3]]] where each argument can be a
 
* Register - e.g. r0...1 (for locals), a0...n (for arguments) or g0...n (for globals) 
* String - e.g. "hello"
* Integer - e.g. 5
* Float - e.g. 5.0
* Function - e.g. proc()
* Identifiers / Label - e.g. label1

### Directives
RXAS supports the following directives. 
| Directive | Description | Status |
| --- | --- | --- |
| .globals = {INT} | Defines the number of globals defined for the file | Implemented |
| .locals = {INT} | Defines the number of local registers in a procedure | Implemented | 
| .expose = {ID} | Defines the exposed index of a global register or procedure. These are used for linking between files/modules | Implemented |
| .file = {STRING} | Defines the logical source file name for error reporting and debugging purposes | Not Implemented |  
| .line = {INT} [{STRING}] | Defines the logical source line number for error reporting and debugging purposes | Not Implemented |
| .clause | Defines a clause boundary for debugging purposes | Not Implemented |
| .regname | Defines the variable name of a register for debugging purposes | Not Implemented |
| .ptable | Defines the class procedures implementing the interfaces that the class supports | Not Implemented |

### File Scope Global Registers

    .globals={int}

Defines {int} global variable g0 ... gn. These can be used
within any procedure in the file. 

### Global Registers

Any global register marked as exposed is available to any file
which also has the corresponding exposed index/name.

#### File 1

    .globals=2            * 2 Global Registers
    g0 .expose=namespace.var_name   * 

#### File 2

    .globals=3            * 3 Global Registers
    g2 .expose=namespace.var_name   * 

In this case file 1 g0 is mapped to file 2 g2 under the 
index/name of "namespace.var_name".

### File Scope Procedure

The locals define how many local registers, r0 to r(locals-1), are needed by the procedure.

    * The ".locals" shows the procedure is defined in here
    file_scope_proc() .locals=3
    ...
    ret

### Global Procedures

Global Procedures can be called between file/modules.

#### File 1

    * The ".locals" shows the procedure is defined in here
    proc() .locals=3 .expose=namespace.proc
    ret

#### File 2    

    * No ".locals" here! Showing that the procedure is only being declared 
    rproc() .expose=namespace.proc

    main() .locals=3 
    call rproc()
    ret

In this case main() in File 2, calls rproc() which is globally provided
under the index/name of "namespace.proc". In File 1, proc() is exposed under
this name and hence called from File 1. 

Note: that "namespace" hints at the use of namespaces as part of exposed names; this facility is used by the compiler to define classes.

Also, as shown names can be mapped - they don't have to be the same in the source 
and in the target.

## RXAS Capabilities (alphabetical) 

### Branching and Labels

Within a procedure labels can be defined as branch targets. Conditional and unconditional branch instructions can target these labels. The following example shows a loop structure.

```
   ...                   * Code before loop
l75:                     * Loop start label
   igt r0,r1,r4          * Does a integer compare of r1 and r4 - puts true (1) or false (0) into r0
   brt l37,r0            * Branch if true to l37 (i.e. branch out of the loop)
   ...                   * Instructions in the loop
   inc r1                * Increment r1 (the loop counter)
   br l75                * Unconditional Branch to the start of the loop
l37:                     * Loop end Label 
   ...                   * Instructions following the loop
```

### Code Annotation and Debug Pool

NOT IMPLEMENTED

cREXX needs to support appropriate error messages (including source line number / text), breakpoints, and tracing. RXAS directives (.file and .line) allow the source file, source line to be defined. The .clause directive allow clause boundaries to be defined. 

```
.file = "testfile.rexx"   * Source file name 
proc()   .locals=3
   .regname r1,a          * Maps r1 to an id for debugging purposes 
   .regname r2,b
   .line 9 "a=5; b=6"     * The line number and source string
   .clause                * REXX clause boundary
   load r1,5
   .clause
   load r2,6
   .line 10 "say a+b"
   .clause
   iadd r0,r1,r2
   itos r0
   say r0
   .line 11 "return"
   .clause
   ret
```

The directives are processed at "build time" and the debug constant pool is created which allow assembler instructions to be mapped back to source lines. In this way error messages can be generated as if the source file was being interpreted "classically" but with no run-time overhead.

In addition, tracing/debugging is implemented by the VM machine using the clause boundaries stored in the debug pool. The VM can set a breakpoint by replacing the instruction at the appropriate address with a breakpoint instruction. When the breakpoint is reached it uses the clause boundary information to determine where the next breakpoint should be set. Tools can be made available to allow a REXX programmer to set a breakpoint at a REXX source code line number.

The debug pool also contains the information to display the rexx variable name stored in a register.

Note that accessing debug information is a significant overhead as the debug pool will need repeated searching, and will only be used for debugging/tracing (or creating an error message) where performance is not critical. The reason this approach is used is that when there is no debugging in action there is no runtime performance overhead at all (obviously the size of the rxbin binary file is made larger with the debug pool).

### Constant Pool

Each File/Module has a constant pool that stores:
* String Constants
* Procedure Details
* PTable information (mapping class to interface procedures for a class and objects)

### Dynamic Access to Registers (including Arguments)

Dynamic access to a register is enabled by additional members of the link family of instructions these allow a register to point to the same value as a dynmically number primary register.

```
alink secondary_reg, arg_reg_num * Links secondary_reg to the argument register with number stored in the int value of arg_reg_num 
glink secondary_reg, global_reg_num * Links secondary_reg to the global register with number stored in the int value of global_reg_num 
```
### Dynamic Type Instructions

The compiler will be able to manage which registers have what values most of the time but there will be certain dynamic situations where the value type or status is not known. To handle this the compiler use the registers type flag:
```
gettp - gets the register type flag (op1 = op2.typeflag)
settp - sets the register type flag (op1.typeflag = op2)
setortp - or the register type flag (op1.typeflag = op1.typeflag || op2)
brtpt - if op2.typeflag true then goto op1
brtpandt - if op2.typeflag && op3 true then goto op1
```
The typeflag is a 64bit integer and its usage is defined by convention only (see arguments section).

### Dynamic Procedure Pointers

This capability is to support interfaces. Where the compiler knows the object's class it can link statically to the correct member by using the procedure name (i.e. class_name.member_name(), however when the object is only known to implement an interface (i.e. its class is not known) then the VM needs to dynamically link interface members to the object's class specific implementation.

Each register, that contains an object whose call implements an interface, has a pointer to a entry in the constant pool. This entry allows the the interface name and member number to be searched at runtime, returning its implementation procedure pointer. This is known as the register's static ptable. The static ptable also stores the name of the objects class. 

*Note: Where an object members are dynamically assigned at runtime (not an immediately required capability) the dynamic mapping from member name to procedure pointer will be done within the REXX runtime library (i.e. not applicable to RXAS).*

A directive defines the entry

    .ptable class_name interface1_name(impl1_1(), impl1_2(), ...) interface2_name(impl2_1() ...) ...

This creates the entry into the constant pool with links to the procedure implementing an interfaces members #1,#2 etc.

The object is linked to the entry with an instruction:

    setptable r1,class_name

This sets the register r1 ptable to the entry "class_name" in the constant pool.

Finally the entry can be used at runtime:

    srcptable r2,"interface_name",3

In this example r2 is a class instance (object) implementing interface "interface_name". This instruction looks up the object's procedure implementing member #3 of interface "interface_name" and sets the procedure pointer of r2 to this. Then

    dyncall r0, r2, r3

calls the procedure in r2, with arguments from r3 and puts the result in r0. 

### External Functions 

### Injecting Dynamic Code

### Instructions

#### Type coding
Instructions have prefix to determine type: s=string, i=integer, f=float, o=object

#### Maths
As an example, the add family will have 
* iadd reg,reg,reg  
* fadd reg,reg,reg
* etc. 

Each function just uses the corresponding registers value (int, float, etc).

#### Load
* [s/i/f/d]load - lost loads the corresponding type value only
* load (i.e. with no prefix) copies all values and the type flag to the target register

#### Conversion
Converting means setting a value for a type based on the value on another type in the same register, e.g.
* itos reg - sets the string value to the string representation of the integer value of reg 
* ftos reg
* stof reg - This converts the string to a float, or triggers a signal if it can't

Note: this replaces prime/master.

#### SAY / ADDRESS etc.
Where an instruction needs a string it will only have a string "version". For clarity we will have

* say
* address

but there will not be a isay etc. Instead the compiler might need to do a "itos" first.

### Procedures and Arguments

Each time a procedure/function is called a new "stack frame" is provided. This 
means that the called function has its own set of registers.

The function header defines how many registers (called
locals) the function can access - for practical purposes we can consider that 
any number of registers can be assigned to a function.

In addition, each file defines a number of global registers that can be shared between procedures.

In a function with 'a' arguments, 'n' locals, and 'm' globals: 
* R0 ... R(n-1) - are local registers to be used by the function
* R(n) ... R(n+m-1) - are the global registers, i.e. g(0) ... g(m-1)
* R(n+m) - holds the number of arguments (a)
* R(n+m+1) ... R(n+m+a) holds the arguments, i.e. a(1) ... a(a)

This ordering allows a dynamic numbers of arguments. 

#### cREXX Calling Convention

All arguments within RXAS are pass by reference, therefore arguments needs to be copied to another register if pass by reference is not wanted. 
This approach is a way to support moves rather than copies - especially important to avoid slow object and string copies.

It is mandatory to use this calling convention between REXX and RXAS procedures. Although not necessary, it is recommended to also use this convention between RXAS procedures.

In this convention the caller is responsible for setting argument registers' typeflag. This is used to indicate if an optional argument is present, and if a pass-by-value string or object argument needs preserving.

The callee (procedure) is responsible for applying default values for optional arguments, and for ensuring that pass-by-value arguments are kept constant (so they are not changed, effecting the caller logic) if required. The callee uses the typeflag for this.   

**Register Type Flag Byte Values**

The register typeflag is used to optimise function arguments.

* Bit 1 - REGTP_VAL - ONLY used for optional arguments; setting (1) means the register has a specified value

* Bit 2 - REGTP_NOTSYM - ONLY used for "pass be value" and ONLY large (strings, objects) registers; setting (2) means that
it is not a symbol so does not need copying as even if it is changed as the caller will not use its original value. 
Note: Small registers (int, float) are always copied as this is faster than setting and checking this flag; the REGTP_NOTSYM flag is not set or read for integers and floats.

The following examples demonstrate the calling convention.

**Basic Call by Reference**

REXX Program
<pre>
/* Test Basic Call by Reference */
options levelb

a = 4
call func a
say a

func: procedure = .int
  arg expose x = .int
  x = x * 2
  return 0
</pre>
Annotated Generated RXAS
<pre>
/*
 * cREXX COMPILER VERSION : cREXX F0034
 * SOURCE                 : scratch
 * BUILT                  : 2021-10-02 17:00:02
 */

.globals=0

main() .locals=5 .expose=scratch.main
   * Line 3: a = 4
   load r1,4
   * Line 4: call func a
   * Line 4: func a
   load r2,1                 <b>* Indicated that there is one Argument</b>
   swap r3,r1                <b>* Moves the register for the call (i.e. after r2)</b>
   call r4,func(),r2
   swap r1,r3                <b>* Moves the register back</b>
   * Line 5: say a
   itos r1
   say r1
   * Line 5: 
   ret 0

func() .locals=1 .expose=scratch.func
   * Line 8: x = .int
   * Line 9: x = x * 2
   imult a1,a1,2             <b>* Pass by reference - so nothing extra needs to be done</b>     
   * Line 10: return 0
   ret 0
</pre>

**Optional Call by Reference**

REXX Program
<pre>
/* Test Optional Call by Reference */
options levelb

a = 4
call func a                  <b>/* Optional argument specified */</b>
say a

call func                    <b>/* Optional argument not specified */</b>

func: procedure = .int
  arg expose x = 0           <b>/* Expose makes the argument as pass by reference */</b>
  x = x * 2
  return 0
</pre>
Annotated Generated RXAS
<pre>
/*
 * cREXX COMPILER VERSION : cREXX F0034
 * SOURCE                 : scratch
 * BUILT                  : 2021-10-02 17:41:44
 */

.globals=0

main() .locals=6 .expose=scratch.main
   * Line 3: a = 4
   load r1,4
   * Line 4: call func a
   * Line 4: func a
   load r2,1
   imult a1,a1,2
   settp r1,1                <b>* Set the typeflag to REGTP_VAL (1) indicating the value is specified </b>
   swap r3,r1                <b>* The swap of registers also included the flags - the compiler does it this way round</b>
   call r4,func(),r2
   swap r1,r3
   * Line 5: say a
   itos r1
   say r1
   * Line 7: call func
   * Line 7: func
   load r2,1
   settp r3,0                <b>* Set the typeflag to 0 - resetting REGTP_VAL - indicating the value is NOT specified</b>
                             <b>* Note the compiler does not need to do a swap as it sets the flag on the r3 register</b>
   call r5,func(),r2
   * Line 7: 
   ret 0

func() .locals=1 .expose=scratch.func
   * Line 10: x = 0          <b>* Branches on the REGTP_VAL (1) bit - if it is not set the default value is used</b>
   brtpandt l15a,a1,1
   load a1,0
l15a:
   * Line 11: x = x * 2
   imult a1,a1,2
   * Line 12: return 0
   ret 0
</pre>

**Call By Value Integer and Optimisations**

In this example, REGTP_NOTSYM is not used as the parameter is an integer.

REXX Program
<pre>
/* Test Call By Value Integer and Optimisations */
options levelb

a = 4
call func a                  <b>/* Call function with a variable */</b>
a = a + 1                    <b>/* The variable is not a constant - it needs preserving and should not be turned to a constant */</b>
say a

call func                    <b>/* Optional argument not specified */</b>

call func 4                  <b>/* Call function with a constant */</b>

call func2 4                 <b>/* Call function func2 with a constant */</b>

func: procedure = .int
  arg x = 0                  <b>/* Pass by value */</b>
  x = x * 2                  <b>/* Argument is changed - the called must not be impacted by this modification */</b>
  return 0

func2: procedure = .int      <b>/* In this function x is a constant */</b>
  arg x = 0
  return 0
</pre>

Annotated Generated RXAS
<pre>
/*
 * cREXX COMPILER VERSION : cREXX F0034
 * SOURCE                 : scratch
 * BUILT                  : 2021-10-02 20:59:44
 */

.globals=0

main() .locals=7 .expose=scratch.main
   * Line 3: a = 4
   load r1,4
   * Line 4: call func a
   * Line 4: func a
   load r2,1
   settp r1,1                <b>* Set the REGTP_VAL flag as the value is present</b>
   swap r3,r1
   call r4,func(),r2
   swap r1,r3
   * Line 5: a = a + 1
   iadd r1,r1,1
   * Line 6: say a
   itos r1
   say r1
   * Line 8: call func
   * Line 8: func
   load r2,1
   settp r3,0                <b>* Reset the REGTP_VAL flag as the value is NOT present</b>
   call r5,func(),r2
   * Line 10: call func 4
   * Line 10: func 4
   load r2,1
   load r3,4
   settp r3,1                <b>* Set the REGTP_VAL flag as the value is present. Note that REGTP_NOTSYM is not used</b>
   call r6,func(),r2
   * Line 12: call func2 4   <b>* Call function 2 the same way</b>
   * Line 12: func2 4
   load r2,1
   load r3,4
   settp r3,1
   call r7,func2(),r2
   * Line 12: 
   ret 0

func() .locals=2 .expose=scratch.func
   * Line 13: x = 0
   brtpandt l23a,a1,1        <b>* Check REGTP_VAL</b>
   load r1,0                 <b>* Default Value</b>
   br l23b
l23a:
   icopy r1,a1               <b>* Always copy the integer value (fast) to protect the caller from the change to x</b>
l23b:
   * Line 14: x = x * 2
   imult r1,r1,2
   * Line 15: return 0
   ret 0

func2() .locals=1 .expose=scratch.func2
   * Line 20: x = 0
   brtpandt l39a,a1,1
   load a1,0
l39a:                        <b>* In func2 there is no need to copy x as it is not changed anyway</b>
   * Line 21: return 0
   ret 0
</pre>

**Call By Value Strings and Optimisations (optional arguments)**

In this example, REGTP_NOTSYM is used as the parameter is an string in optional arguments.

REXX Program
<pre>
call func a                  <b>/* Call function with a variable */</b>

/* Test Call By Value Strings and Optimisations (optional arguments) */
options levelb

a = "Peter"
call func a
a = a "and René"
say a "were here"

call func

call func "Mike"

call func2 "Mike"

func: procedure = .int
  arg x = "Adrian"
  x = x "likes cREXX level B"
  say x
  return 0

func2: procedure = .int
  arg x = "Adrian"
  say x "in func 2"
  return 0
</pre>

Annotated Generated RXAS
<pre>
/*
 * cREXX COMPILER VERSION : cREXX F0034
 * SOURCE                 : scratch
 * BUILT                  : 2021-10-03 12:56:52
 */

.globals=0

main() .locals=8 .expose=scratch.main
   * Line 3: a = "Peter"
   load r1,"Peter"
   * Line 4: call func a
   * Line 4: func a
   load r2,1
   settp r1,1                <b>* Set the REGTP_VAL flag as the value is present</b>
   swap r3,r1
   call r4,func(),r2
   swap r1,r3
   * Line 5: a = a "and René"
   sconcat r1,r1,"and René"  <b>* Make sure 'a' is not a constant</b>
   * Line 6: say a "were here"
   sconcat r3,r1,"were here"
   say r3
   * Line 8: call func
   * Line 8: func
   load r2,1
   settp r3,2                <b>* This resets REGTP_VAL as there is no specified argument and</b> 
                             <b>* sets REGTP_NOTSYM flag as the argument is not a variable.</b>
                             <b>* Setting REGTP_NOTSYM is arguably pedantic and unnecessary but this is what the compiler does</b>
   call r5,func(),r2
   * Line 10: call func "Mike"
   * Line 10: func "Mike"
   load r2,1
   load r3,"Mike"
   settp r3,3                <b>* This sets both REGTP_VAL (there is an argument) and REGTP_NOTSYM (it is not a symbol)</b>
   call r6,func(),r2
   * Line 12: call func2 "Mike"
   * Line 12: func2 "Mike"
   load r2,1                 <b>* Calls func2() in the same way</b>
   load r3,"Mike"
   settp r3,3                <b>* This sets both REGTP_VAL and REGTP_NOTSYM</b>
   call r7,func2(),r2
   * Line 12: 
   ret 0

func() .locals=2 .expose=scratch.func
   * Line 15: x = "Adrian"
   brtpandt l28a,a1,1
   load r1,"Adrian"
   br l28d
l28a:
   brtpandt l28c,a1,2
   scopy r1,a1
   br l28d
l28c:
   swap r1,a1
l28d:
   * Line 16: x = x "likes cREXX level B"
   sconcat r1,r1,"likes cREXX level B"
   * Line 17: say x
   say r1
   * Line 18: return 0
   ret 0

func2() .locals=2 .expose=scratch.func2
   * Line 21: x = "Adrian"
   brtpandt l43a,a1,1
   load a1,"Adrian"
l43a:
   * Line 22: say x "in func 2"
   sconcat r1,a1,"in func 2"
   say r1
   * Line 23: return 0
   ret 0
</pre>


**Call By Value Strings and Optimisations (mandatory arguments)**

In this example, REGTP_NOTSYM is used as the parameter is an string in mandatory arguments.

REXX Program
<pre>
call func a                  <b>/* Call function with a variable */</b>
</pre>

Annotated Generated RXAS
<pre>
   settp r1,1                <b>* Set the REGTP_VAL flag as the value is present</b>
</pre>





#### REXX Language Consideration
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

#### Register Mapping in a Call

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

### Procedure Lookup Tables

### Registers

#### Register Data

Each register holds 5 values - String, float, integer and object, and a type flag which is used to indicate which values are valid. Note that arbitrary position maths is handled as objects.

In most cases it is for the compiler to decide what values to use, and how/if to set the type flag. Only a few dynamic scenarios will need some extended functions (see following). The type values are 0=unset, 1=string, 2=float, 4=integer, 8=object, 16=interface. Each register can have multiple types set as valid. The compiler sets the valid types explicitly with instructions - this is not an automatic runtime capability. At runtime the VM has no need nor the *ability* to validate data. Any caching has to be achieved by compiler logic.

An Object has an pointer to its static ptable entry in the constant pool as well as an array of sub-registers. These sub-registers are the private attributes of the object.

#### Register Initialisation

All registers are initialized on entry to a procedure on the register "stack". The rationale is that all the memory can be malloced at once which is faster/safer. The pointers to globals and arguments are also setup. 

In addition a shadow set of pointers to the procedure's registers are setup. These are used by the unlink instruction, they holding the base/initial register pointer, and unlink sets the register pointer to the pointer held in the respective shadow value. 

Registers hold references to their parent/owner for memory freeing purposes. The owner can change, for example the owner of a returned register is set to the caller. When an object, stack frame, global pool is being deleted the registers are also freed/deleted if the registers owner is the same as the container being deleted.

#### Register Re-Mapping Facilities

There are a few scenarios where the contents of a register is needed in another register number: a call requires the arguments to be in consecutive registers, object sub-registers need to be copied to registers, or accessing an arbitrary argument registers (i.e. when the number of arguments is only known at runtime).

Copying the contents of registers to achieve this would be slow (and for large strings or objects, very slow). Also it is inconsistent because an integer copy and an object pointer copy (which is a copy by reference) behave differently (integers become independent but a change to the object changes it in each "copy"). 

We provide 2 facilities to allow very fast and safe register moves:

* SWAP. This swaps two registers. This is very fast as it requires only 6 pointer copies (3 swapping the two register pointers and 3 swapping the two shadow pointers). It allows the programmer to swap two registers (arguments, globals, registers) to get the register into a convenient register number (perhaps for a call). Doing the swap again restores the register numbers.

* LINK/UNLINK. The link instruction makes two register numbers point to the same register (one is primary, the other secondary). Unlink makes the *secondary* register revert back to it original state by using the shadow register pointer. Each instruction only requires one pointer copy.

The behaviour should normally be quite simple - however swapping or linking already linked or swapped registers may cause complex outcomes. Developers should consider the above behaviour descriptions to untangle this!

### Runtime Error Conditions and Exit Functions 

### Shell Instructions

### Sub-Registers

### Super Instructions

Once we see what the code generated by the compiler looks like we may combine some of these instructions in to super instructions for performance reasons.

## Variable Pool in REXX

In the current code for the VM we have registers which point to a variable structure (that can contain string, integers etc). These can be considered to be “anonymous variables” – the compiler will assign a register to hold a variable at compile time.

In this way “80%” of the needs for REXX programs will be handled – but not all. Some aspects of REXX needs dynamic variable names – e.g. Some EXPOSE scenarios, INTERPRET, VALUE, and the REXXCOMM / SAA API. When these are needed the compiler needs to work in what I am calling “Pedantic” mode. In this mode variables are also given a string index in a variable pool, this index can be searched for dynamically at runtime.

Each stack frame will also include its own variable pool. This is a name/value index (via a HASH or TREE) whereby a variable can be found via the index string. *This will be implemented in REXXb.*

* When a procedure exits and the stack frame is torn down, the corresponding variable pool and variables also need freeing.
* To facilitate EXPOSE, a variable pool index can be linked to a parent pool variable. 
* A register can point to an anonymous variable (as implemented today in the code) or mapped to a variable in the variable pool.


# RXAS Instructions (4 Sept 2021)

Note: Get an updated list with the command

    rxas -i

```  
* REXX Assembly Instruction List
0x0013 addf       {REG,REG,REG}        Convert and Add to Float (op1=op2+op3)
0x0014 addf       {REG,REG,FLOAT}      Convert and Add to Float (op1=op2+op3)
0x0003 addi       {REG,REG,REG}        Convert and Add to Integer (op1=op2+op3)
0x0004 addi       {REG,REG,INT}        Convert and Add to Integer (op1=op2+op3)
0x0075 amap       {REG,REG}            Map op1 to arg register index in op2
0x0076 amap       {REG,INT}            Map op1 to arg register index  op2
0x0070 and        {REG,REG,REG}        Logical (int) and op1=(op2 && op3)
0x0033 appendchar {REG,REG}            Append Concat Char op2 (as int) on op1
0x0089 br         {ID}                 Branch to op1
0x008b brf        {ID,REG}             Branch to op1 if op2 false
0x008a brt        {ID,REG}             Branch to op1 if op2 true
0x0081 call       {REG,FUNC}           Call procedure (op1=op2())
0x0082 call       {REG,FUNC,REG}       Call procedure (op1=op2(op3...) )
0x0080 call       {FUNC}               Call procedure (op1())
0x0030 concat     {REG,REG,REG}        String Concat (op1=op2||op3)
0x0031 concat     {REG,REG,STRING}     String Concat (op1=op2||op3)
0x0032 concat     {REG,STRING,REG}     String Concat (op1=op2||op3)
0x008e copy       {REG,REG}            Copy op2 to op1
0x0026 dec        {REG}                Decrement Int (op1--)
0x0028 dec0       no operand           Decrement R0-- Int
0x002a dec1       no operand           Decrement R0-- Int
0x002c dec2       no operand           Decrement R0-- Int
0x0022 divf       {REG,REG,REG}        Convert and Divide to Float (op1=op2/op3)
0x0023 divf       {REG,REG,FLOAT}      Convert and Divide to Float (op1=op2/op3)
0x0024 divf       {REG,FLOAT,REG}      Convert and Divide to Float (op1=op2/op3)
0x000f divi       {REG,REG,REG}        Convert and Divide to Integer (op1=op2/op3)
0x0010 divi       {REG,REG,INT}        Convert and Divide to Integer (op1=op2/op3)
0x009f exit       no operand           Exit
0x00a0 exit       {REG}                Exit op1
0x00a1 exit       {INT}                Exit op1
0x0011 fadd       {REG,REG,REG}        Float Add (op1=op2+op3)
0x0012 fadd       {REG,REG,FLOAT}      Float Add (op1=op2+op3)
0x0090 fcopy      {REG,REG}            Copy Float op2 to op1
0x001f fdiv       {REG,REG,REG}        Float Divide (op1=op2/op3)
0x0020 fdiv       {REG,REG,FLOAT}      Float Divide (op1=op2/op3)
0x0021 fdiv       {REG,FLOAT,REG}      Float Divide (op1=op2/op3)
0x0050 feq        {REG,REG,REG}        Float Equals op1=(op2==op3)
0x0051 feq        {REG,REG,FLOAT}      Float Equals op1=(op2==op3)
0x0054 fgt        {REG,REG,REG}        Float Greater than op1=(op2>op3)
0x0055 fgt        {REG,REG,FLOAT}      Float Greater than op1=(op2>op3)
0x0056 fgt        {REG,FLOAT,REG}      Float Greater than op1=(op2>op3)
0x0057 fgte       {REG,REG,REG}        Float Greater than equals op1=(op2>=op3)
0x0058 fgte       {REG,REG,FLOAT}      Float Greater than equals op1=(op2>=op3)
0x0059 fgte       {REG,FLOAT,REG}      Float Greater than equals op1=(op2>=op3)
0x005a flt        {REG,REG,REG}        Float Less than op1=(op2<op3)
0x005b flt        {REG,REG,FLOAT}      Float Less than op1=(op2<op3)
0x005c flt        {REG,FLOAT,REG}      Float Less than op1=(op2<op3)
0x005d flte       {REG,REG,REG}        Float Less than equals op1=(op2<=op3)
0x005e flte       {REG,REG,FLOAT}      Float Less than equals op1=(op2<=op3)
0x005f flte       {REG,FLOAT,REG}      Float Less than equals op1=(op2<=op3)
0x001b fmult      {REG,REG,REG}        Float Multiply (op1=op2*op3)
0x001c fmult      {REG,REG,FLOAT}      Float Multiply (op1=op2*op3)
0x0052 fne        {REG,REG,REG}        Float Not equals op1=(op2!=op3)
0x0053 fne        {REG,REG,FLOAT}      Float Not equals op1=(op2!=op3)
0x0015 fsub       {REG,REG,REG}        Float Subtract (op1=op2-op3)
0x0016 fsub       {REG,REG,FLOAT}      Float Subtract (op1=op2-op3)
0x0017 fsub       {REG,FLOAT,REG}      Float Subtract (op1=op2-op3)
0x00a5 ftoi       {REG}                Set register int value from its float value
0x00a3 ftos       {REG}                Set register string value from its float value
0x003e getstrpos  {REG,REG}            Get String (op2) charpos into op1
0x0079 gmap       {REG,REG}            Map op1 to global var name in op2
0x007a gmap       {REG,STRING}         Map op1 to global var name op2
0x0001 iadd       {REG,REG,REG}        Integer Add (op1=op2+op3)
0x0002 iadd       {REG,REG,INT}        Integer Add (op1=op2+op3)
0x008f icopy      {REG,REG}            Copy Integer op2 to op1
0x000d idiv       {REG,REG,REG}        Integer Divide (op1=op2/op3)
0x000e idiv       {REG,REG,INT}        Integer Divide (op1=op2/op3)
0x0040 ieq        {REG,REG,REG}        Int Equals op1=(op2==op3)
0x0041 ieq        {REG,REG,INT}        Int Equals op1=(op2==op3)
0x0044 igt        {REG,REG,REG}        Int Greater than op1=(op2>op3)
0x0045 igt        {REG,REG,INT}        Int Greater than op1=(op2>op3)
0x0046 igt        {REG,INT,REG}        Int Greater than op1=(op2>op3)
0x0047 igte       {REG,REG,REG}        Int Greater than equals op1=(op2>=op3)
0x0048 igte       {REG,REG,INT}        Int Greater than equals op1=(op2>=op3)
0x0049 igte       {REG,INT,REG}        Int Greater than equals op1=(op2>=op3)
0x004a ilt        {REG,REG,REG}        Int Less than op1=(op2<op3)
0x004b ilt        {REG,REG,INT}        Int Less than op1=(op2<op3)
0x004c ilt        {REG,INT,REG}        Int Less than op1=(op2<op3)
0x004d ilte       {REG,REG,REG}        Int Less than equals op1=(op2<=op3)
0x004e ilte       {REG,REG,INT}        Int Less than equals op1=(op2<=op3)
0x004f ilte       {REG,INT,REG}        Int Less than equals op1=(op2<=op3)
0x0009 imult      {REG,REG,REG}        Integer Multiply (op1=op2*op3)
0x000a imult      {REG,REG,INT}        Integer Multiply (op1=op2*op3)
0x0025 inc        {REG}                Increment Int (op1++)
0x0027 inc0       no operand           Increment R0++ Int
0x0029 inc1       no operand           Increment R0++ Int
0x002b inc2       no operand           Increment R0++ Int
0x0042 ine        {REG,REG,REG}        Int Not equals op1=(op2!=op3)
0x0043 ine        {REG,REG,INT}        Int Not equals op1=(op2!=op3)
0x00a6 ipow       {REG,REG,REG}        op1=op2**op3
0x00a7 ipow       {REG,REG,INT}        op1=op2**op3
0x0005 isub       {REG,REG,REG}        Integer Subtract (op1=op2-op3)
0x0006 isub       {REG,REG,INT}        Integer Subtract (op1=op2-op3)
0x00a4 itof       {REG}                Set register float value from its int value
0x00a2 itos       {REG}                Set register string value from its int value
0x0092 link       {REG,REG}            Link op2 to op1
0x0095 load       {REG,INT}            Load op1 with op2
0x0096 load       {REG,FLOAT}          Load op1 with op2
0x0098 load       {REG,CHAR}           Load op1 with op2
0x0097 load       {REG,STRING}         Load op1 with op2
0x0073 map        {REG,REG}            Map op1 to var name in op2
0x0074 map        {REG,STRING}         Map op1 to var name op2
0x008c move       {REG,REG}            Move op2 to op1 (Deprecated use swap)
0x001d multf      {REG,REG,REG}        Convert and Multiply to Float (op1=op2*op3)
0x001e multf      {REG,REG,FLOAT}      Convert and Multiply to Float (op1=op2*op3)
0x000b multi      {REG,REG,REG}        Convert and Multiply to Integer (op1=op2*op3)
0x000c multi      {REG,REG,INT}        Convert and Multiply to Integer (op1=op2*op3)
0x007b nsmap      {REG,REG,REG}        Map op1 to namespace in op2 var name in op3
0x007c nsmap      {REG,REG,STRING}     Map op1 to namespace in op2 var name op3
0x007e nsmap      {REG,STRING,REG}     Map op1 to namespace op2 var name in op3
0x007d nsmap      {REG,STRING,STRING}  Map op1 to namespace op2 var name op3
0x0094 null       {REG}                Null op1
0x0071 or         {REG,REG,REG}        Logical (int) or op1=(op2 || op3)
0x0077 pmap       {REG,REG}            Map op1 to parent var name in op2
0x0078 pmap       {REG,STRING}         Map op1 to parent var name op2
0x0083 ret        no operand           Return VOID
0x0084 ret        {REG}                Return op1
0x0085 ret        {INT}                Return op1
0x0086 ret        {FLOAT}              Return op1
0x0087 ret        {CHAR}               Return op1
0x0088 ret        {STRING}             Return op1
0x0099 say        {REG}                Say op1 (as string)
0x009b say        {INT}                Say op1
0x009c say        {FLOAT}              Say op1
0x009e say        {CHAR}               Say op1
0x009d say        {STRING}             Say op1
0x002d sconcat    {REG,REG,REG}        String Concat with space (op1=op2||op3)
0x002e sconcat    {REG,REG,STRING}     String Concat with space (op1=op2||op3)
0x002f sconcat    {REG,STRING,REG}     String Concat with space (op1=op2||op3)
0x0091 scopy      {REG,REG}            Copy String op2 to op1
0x0060 seq        {REG,REG,REG}        String Equals op1=(op2==op3)
0x0061 seq        {REG,REG,STRING}     String Equals op1=(op2==op3)
0x003d setstrpos  {REG,REG}            Set String (op1) charpos set to op2
0x0064 sgt        {REG,REG,REG}        String Greater than op1=(op2>op3)
0x0065 sgt        {REG,REG,STRING}     String Greater than op1=(op2>op3)
0x0066 sgt        {REG,STRING,REG}     String Greater than op1=(op2>op3)
0x0067 sgte       {REG,REG,REG}        String Greater than equals op1=(op2>=op3)
0x0068 sgte       {REG,REG,STRING}     String Greater than equals op1=(op2>=op3)
0x0069 sgte       {REG,STRING,REG}     String Greater than equals op1=(op2>=op3)
0x006a slt        {REG,REG,REG}        String Less than op1=(op2<op3)
0x006b slt        {REG,REG,STRING}     String Less than op1=(op2<op3)
0x006c slt        {REG,STRING,REG}     String Less than op1=(op2<op3)
0x006d slte       {REG,REG,REG}        String Less than equals op1=(op2<=op3)
0x006e slte       {REG,REG,STRING}     String Less than equals op1=(op2<=op3)
0x006f slte       {REG,STRING,REG}     String Less than equals op1=(op2<=op3)
0x0062 sne        {REG,REG,REG}        String Not equals op1=(op2!=op3)
0x0063 sne        {REG,REG,STRING}     String Not equals op1=(op2!=op3)
0x009a ssay       {REG}                String Say op1 (Deprecated use 'say reg')
0x003c strchar    {REG,REG}            op1 (as int) = op2[charpos]
0x003b strchar    {REG,REG,REG}        op1 (as int) = op2[op3]
0x003a strlen     {REG,REG}            String Length op1 = length(op2)
0x0018 subf       {REG,REG,REG}        Convert and Subtract to Float (op1=op2-op3)
0x0019 subf       {REG,REG,FLOAT}      Convert and Subtract to Float (op1=op2-op3)
0x001a subf       {REG,FLOAT,REG}      Convert and Subtract to Float (op1=op2-op3)
0x0007 subi       {REG,REG,REG}        Convert and Subtract to Integer (op1=op2-op3)
0x0008 subi       {REG,REG,INT}        Convert and Subtract to Integer (op1=op2-op3)
0x003f substr     {REG,REG,REG}        op1 = op2[charpos]...op2[charpos+op3-1]
0x008d swap       {REG,REG}            Swap op1 and op2
0x0072 time       {REG}                Put time into op1
0x0034 triml      {REG,REG}            Trim String (op1) from Left by (op2) Chars
0x0037 triml      {REG,REG,REG}        Trim String (op2) from Left by (op3) Chars into op1
0x0035 trimr      {REG,REG}            Trim String (op1) from Right by (op2) Chars
0x0038 trimr      {REG,REG,REG}        Trim String (op2) from Right by (op3) Chars into op1
0x0036 trunc      {REG,REG}            Trunc String (op1) to (op2) Chars
0x0039 trunc      {REG,REG,REG}        Trunc String (op2) to (op3) Chars into op1
0x0093 unlink     {REG}                Unlink op1
0x007f unmap      {REG}                Unmap op1
```
