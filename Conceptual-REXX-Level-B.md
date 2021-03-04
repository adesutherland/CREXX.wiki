# Conceptual REXX Level B
*Page Status: This page is ready for review for Phase 0 (PoC). It may have errors 
and be changed based on feedback and implementation experience*

This level is equivalent to REXX Level A except that the syntax has been updated without 
attempting backward compatibility.

Similar to Level A, Level B does not include the full REXX Runtime Library (built in functions) 
but rather only includes low level functions, each one implemented as a bytecode instruction.

Level B forms the foundation implementation for higher REXX levels not requiring Classic REXX compatibility. 
See [REXX Language Levels](Conceptual#rexx-language-levels). 

It is expected that "REXX built in REXX" components will use REXX Level B.

The key differences with Level A (and therefore Classic REXX) are:
- Keywords are reserved
- Typed language
- Object support
- Tighter syntax rules designed to highlight potential REXX bugs quickly
- Other Changes

Where REXX Level C (Classic REXX) is built on Level A (i.e. with the complete
classic runtime library), REXX Level G (TypeREXX) is built on Level B.  

## Language Level
By default the language processor assumes Level C (Classic REXX) syntax. 

- This default behaviour may be overridden by the "level" command line option `-level xyz`, or by build or other site wide configuration (to be defined).

Level B Programs must start with the command

    REXXLEVEL B

This must be the first command (i.e. non-whitespace and non-comment text in the file). 

## Module Management
Language sub-options can be loaded using the command

    REXXOPTION option1 option2 ...

This must be directly after the `REXXLEVEL` command (except comments / whitespace). 
There can only be one `REXXOPTION` command in the program file.

It is envisaged that the REXX options will either be built in to the language 
processor or be supplied by external files. These will effect program parsing and 
therefore need to be included before other commands in the program.

`REXXOPTION` is not available for REXX Level A and related levels (including 
Level C - Classic REXX).

## Keywords
Keywords (instructions and operators) cannot be used for variables or constant
names.

## Typed Variables
This approach has been proposed to be be as simple and REXX-like as possible 
but introduce type safety which allows more bugs to be highlighted before
runtime.

## Declaration
Variables will be implicitly declared to be of a certain type on their first
assignment. E.g

- Integer `Variable = 0;`
- Float `Variable = 0.0;`
- String `Variable = ""`

We will also allow 
- Integer `Variable = .INT` where INT is the integer built in type (value 0).
- Class `Instance = .ACLASS` Class with via the default factory
- Class `Instance = .ACLASS()` Class with via the default factory
- Class `Instance = .ACLASS(ARG1,ARG2)` via a factory function with 2 arguments 
  
Once a variable has been assigned a type, then the type cannot be changed.

## Function Arguments
Arguments will be treated as per OOREXX USE STRICT (i.e. passing objects)

By example:

`ARG a1 = 0, a2 = .Int, a3? = .ACLASS, a3 = .ACLASS(), ... = .STRING`

- Arg 1 is an optional int (and 0 if not specified in the call)
- Arg 2 is a mandatory int
- Arg 3 is a mandatory ACLASS
- Arg 4 ia a optional ACLASS (value from the default factory if not specified in the call)
- ... means there are additional string arguments

PARSE ARG is more like Classic REXX (converts to strings), and using ARG() and "..." 
allows a user to be bypass argument number checking  

### Type promotion/safety
REXX will automatically convert / promote variable types between Integer, Float
and String - **this may cause a compile time or run time error (signal)**.

### Constants
Constants are symbols that are unassigned REXX variables, these are readonly and
have a value equal to their name.

If a symbol is used as a constant it cannot be subsequently used as a variable:

    SAY CONSTANT_SYM; /* Prints "CONSTANT_SYM" */
    CONSTANT_SYM = 1; /* "CONSTANT_SYM is a constant" error */ 

## Objects
This proposal is a simple but powerful object scheme which aligns to classic 
REXX's philosophy.

- Object access syntax extends Classic REXX's stem concept
  - This includes class methods that can accept arbitrary compound values (i.e. 
    in `stem.xxx`, the `xxx`)
- Objects are created by a class factory function
- Classes and Objects can implement one or more interface specifications
- There is no class hierarchy
- Abstract classes are supported but they need the missing methods added on 
  creation. The aim is to have a simple syntax to support "anonymous" classes 
  and "injection" patterns. 
- Classic STEMs will be implemented by a REXX class, this will use:
- A foundation/native STEM-like array object will be used as the base mechanism 
  for storing collections 
 
### Object Access Syntax

Stem like syntax 

`ACLASS.ATTRIBUTE`

or 

`ACLASS.METHOD()`

### Defining Classes

    ACLASS: CLASS EXPOSE APUBLIC_MEMBER APUBLIC_VIRTUAL_MEMBER APUBLIC_METHOD

        ACLASS: FACTORY /* Default Factory */
            RETURN INSTANCE

        SPECIAL: FACTORY /* Special Factory - usage: Instance = .ACLASS.SPECIAL */
            RETURN INSTANCE

        AMEMBER = 0; /* Integer member */
        APUBLIC_MEMBER = 0.0; /* PUBLIC MEMBER */

        APUBLIC_METHOD: METHOD = 0.0 /* Returns a float */
            ARG ...
            RETURN ret

        APRIVATE_METHOD: METHOD = 0 /* Returns an int */
            ARG ...
            RETURN ret

        APUBLIC_VIRTUAL_MEMBER: GETMETHOD = .STRING
            ...
            RETURN val

        APUBLIC_VIRTUAL_MEMBER: SETMETHOD
            ARG val = .STRING
            ...
            RETURN

        *: METHOD /* Called / matches any method call e.g. Instance.blahblah()
        *: GETMETHOD
        *: SETMETHOD
     
    END`

This makes a default Interface called `ACLASS`

### Defining Interfaces

    ABEHAVOUR: INTERFACE EXPOSE APUBLIC_MEMBER APUBLIC_METHOD

        APUBLIC_MEMBER = .FLOAT; 

        APUBLIC_METHOD: METHOD = 0.0 /* Returns a float */
            ARG ...
    END`

### Using an Interface

    ACLASS: CLASS EXPOSE .ABEHAVOUR
      ...
    END

Also for Anonymous Classes

    Instance = .ABEHAVOUR WITH
        APUBLIC_MEMBER = 3.5;

        APUBLIC_METHOD: METHOD = 0.0 /* Returns a float */
            ...
            RETURN result
    END

And (most useful) with Args

    ARG Arg1 = .ABEHAVOUR

Note a Class can support multiple interfaces as long as there is no "overlap"

### Abstract Classes

Created by a class with a method declared (directly or via a Interface) but with no body

    AACLASS: CLASS EXPOSE APUBLIC_METHOD

        AACLASS: FACTORY /* Default Factory */
            RETURN INSTANCE

        APUBLIC_METHOD: METHOD = 0.0 /* Returns a float */
    END

When Instantiated the missing methods need adding

    Instance = .AACLASS WITH
        APUBLIC_METHOD: METHOD = 0.0 /* Returns a float */
            ...
            RETURN result
        END

The use case is injection - e.g. logic for a UI Widget

    MyForm.ADD_WIDGET(.BUTTON WITH 
              Colour = "RED"
              Label = "Alarm"
              ONPRESS: METHOD
                  /* Do stuff when the red button is presed */
                  Call Panic
                  RETURN
              END
          )

### Arrays

These look like STEMS but actually are a 1 based array with .0 as the array size.

Designed to be simple and fast and cover many use cases.

    ARRAY.0 = 2
    ARRAY.1 = "Value"
    ARRAY.2 = "Last Value"

Declared by

    arrayInstance. = "";             /* Array of Strings */
    arrayInstance. = .STRING;        /* Array of Strings */

Usage
   
    array.0 = 10 /* [re]sizes */
    array.100 = "Hey 100>10!"; /* Will grow the array automatically if need be */
    say array.101; /* ERROR - reading out of bounds will case a SIGNAL */
    array.1.0 = 3  /* Automatically adds dimentions */

### The Classic STEM object

Implemented in REXX, of course, as a class.

Declaring

    stem_instance = .STEM(.STRING, .STRING)

or
    stem_instance = .STEM("",""); 

Then usage is "Classic"

    stem_instance.PING = PONG


### Other Standards Classes

*TBC!*

## Tighter Syntax Rules
*Syntax Changes to be confirmed once the tge Phase 0 PoC implementation has been 
reviewed.*

## Other Changes
*Changes to be confirmed once the tge Phase 0 PoC implementation has been
reviewed.*

Known changes to date:

- % (Int Div) and // (Remainder) deprecated with alternative operators (mod and idiv) 
  added as replacements. Note that REXX and C like languages have divergent 
  meaning for %.

## Phase 0 (PoC Prototype) Scope
The following elements are supported in Phase 0:

- REXXLEVEL
- Integer and String Variables
  - Excluding Objects / Containers / Stems
- Expressions
    - Operators + - / *
    - Concat || Abuttal
    - Comparison EQ NE LT GT
- Comments
- Assignments
- Grouping  
  - IF THEN ELSE
  - DO END (Instruction Grouping)
  - DO TO ("for loop")
  - LEAVE
  - ITERATE
  - NOP
- Input / Output
  - PARSE PULL
  - SAY
  - ADDRESS COMMAND  
- Functions
  - CALL / PROCEDURE / RETURN
  - PARSE ARG
  - Core Functions: CONFIG_SUBSTR CONFIG_LENGTH CONFIG_PULL  
  - REXX BiF: SUBSTR, WORD, WORDS, LENGTH