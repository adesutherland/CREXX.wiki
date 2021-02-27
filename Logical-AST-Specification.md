# CREXX Logical AST Specification

The AST specification covers all phases of the project and all REXX levels, 
this means that a single language processor (compiler backend) will be 
able to be used across the project.

Obviously the initial specification will only handle Phase 0 scope and language levels A and B 
but the intention is that this will be extended (where possible 
without breaking existing code - "backwards compatible") 

The AST notation is described 
[here](Logical-Grammar-Specification#ast-generation), essentially:

    (root child1 child2 child3) - simple tree with 3 children
    (root child1 (subroot subchild1 subshild2) child3) - a tree with a subtree

## AST Node List

| Node Type       | Description                    | Terminal |
| --------------- | ------------------------------ | -------- |
| `ADDRESS`       | Address Instruction            | No       |
| `ASSIGN`        | Assign Instruction             | No       |
| `CALL`          | Call Instruction               | No       |
| `CONST_SYMBOL`  | Constant Symbol                | Yes      |
| `DO`            | Do Instruction                 | No       |
| `ERROR`         | Error Marker                   | No       |
| `FUNCTION`      | Function                       | No       |
| `IF`            | If Instruction                 | No       |
| `INSTRUCTIONS`  | Instruction List               | No       |
| `ITERATE`       | Iterate Instruction            | No       |
| `LABEL`         | Label                          | Yes      |
| `LEAVE`         | Leave Instruction              | No       |
| `NUMBER`        | Number                         | Yes      |
| `OP_ADD`        | Add/Subtraction Op             | No       |
| `OP_AND`        | And Op                         | No       |
| `OP_COMPARE`    | Compare Op                     | No       |
| `OP_CONCAT`     | Concat Op                      | No       |
| `OP_MULT`       | Multiply/divide OP             | No       |
| `OP_OR`         | Or Op                          | No       |
| `OP_POWER`      | Power Op                       | No       |
| `OP_PREFIX`     | Prefix Op (+, -, \)            | No       |
| `OP_SCONCAT`    | Concat with space Op           | No       |
| `PARSE`         | Parse Instruction              | No       |
| `PROCEDURE`     | Procedure                      | No       |
| `PROGRAM_FILE`  | AST Root for a file            | No       |
| `RETURN`        | Return Instruction             | No       |
| `REXX`          | Language Level and Options     | No       |
| `TOKEN`         | Generic token                  | Yes      |
| `SAY`           | Say Instruction                | No       |
| `STRING`        | String                         | Yes      |
| `VAR_SYMBOL`    | Variable                       | Yes      |

## Format of Non-Terminal Nodes

### File Scope
    (PROGRAM_FILE REXX INSTRUCTIONS?) 

### Language Options
    (REXX level:CONST_SYMBOL options:CONST_SYMBOL*)

### Error
    (ERROR TOKEN+)
This node is not a actual token instead it is inserted into token stream,
the actual offending TOKEN(s) are added as children  

### Instructions
    (INSTRUCTION instruction*)

Where instruction is one of: 
- ADDRESS, ASSIGN, CALL, DO, IF, ITERATE, LABEL, LEAVE, 
PARSE, PROCEDURE, RETURN, SAY

### Expressions
Expression nodes are one of:

    (OP_OR expr expr)
    (OP_AND expr expr)
    (OP_COMPARE expr expr)
    (OP_CONCAT expr expr)
    (OP_SCONCAT expr expr) 
    (OP_ADD expr expr)
    (OP_MULT expr expr)
    (OP_POWER expr expr)
    (OP_PREFIX expr)
    (FUNCTION expr*)
    CONST_SYMBOL
    VAR_SYMBOL
    NUMBER
    STRING

### Assignments
(ASSIGNMENT v e)

