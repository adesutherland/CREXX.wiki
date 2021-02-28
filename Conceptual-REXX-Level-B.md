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