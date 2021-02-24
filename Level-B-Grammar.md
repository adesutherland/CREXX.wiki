# Level B Grammar Specification (Phase 0 PoC)

*Page Status: This page is work in progress, incomplete, inconsistent and full of errors ... read no further!*

## Notes 
- This document **only** covers Phase 0 (PoC Prototype) Scope
- CREXX Level B is *NOT* Compatible with Classic REXX (Level A/C)
- See [the REXX Language Level](Conceptual#rexx-language-levels) descriptions
- The [REXX PEG format](Logical-Grammar-Specification) is used to define the grammar (implementation independent)

## Global Rules - File / Line Endings / Whitespace / Comments

### Whitespace & Comments
    \COMMENT <- '/*' .* \COMMENT* .*  ('*/' / eos->ERROR[6.1]); # Get rid of comments
    WS <- [ \t\v\f]+;                                           # Simple Whitespace Characters
    CONTINUATION <- ',' WS* \EOL ^\EOF;                         # Continuation - trailing ','. Note: Comments already removed
    \WHITESPACE <- WS / CONTINUATION;                           # Whitespace includes continuation

### EOS
    EOS <- \EOF; # Platform specific detection of EOF (which is labelled End of Stream in ANSI REXX)
| Cross References | [ANSI](REXX-ANSI-Reference-Syntax#6.2.1.1.2) | [Phase 1](physical-phase-1-level-c#simple-tokens) | 
| --- | --- | --- |

### EOL
    EOL <- \EOL; # e.g. '\r\n' / '\n';  # Platform specific detection of EOL

### Characters
    DIGIT <- [0-9];
    LETTER <- [_!?A-Za-z];
    VAR_CHAR <- LETTER / DIGIT;

### Strings
    STRING <- ( '"'  ( (EOL -> ERROR[6.3]) / [^"] / '""'  )* '"' ) /
              ( '\'' ( (EOL -> ERROR[6.3]) / [^'] / '\'\'')* '\''); 
### Number
    NUMBER <- DIGIT+;

### Symbols
    CONST_SYMBOL <- VAR_CHAR+ -> CONST_SYMBOL;
    VAR_SYMBOL <- LETTER VAR_CHAR* -> VAR_SYMBOL;
    LABEL <- LETTER VAR_CHAR* ':' -> LABEL;

### Program & Structure
    program <- level_b_options instruction_list? EOS -> PROGRAM;
    end_of_clause <- ';' / EOL;
    ncl <- end_of_clause / ( .->ERROR[21.1] resync ); 
    resync <- .* end_of_clause; # Resync after an error

    instruction_list <- labeled_instruction+ -> INSTRUCTIONS;

    labeled_instruction <- label? ( group / ( single_instruction ncl ) / ncl );

    instruction <- group / ( single_instruction ncl );

    single_instruction <- assignment / keyword_instruction / command;

    assignment <-  v:var_symbol '=' e:expression -> (ASSIGNMENT v e)
                 / t:NUMBER '=' resync -> (ERROR[31.1] t) 
	         / &digit t:CONST_SYMBOL '=' resync -> (ERROR[Msg31.2] t)
		 / &'.' t:CONST_SYMBOL '=' resync -> (ERROR[Msg31.3] t);

    keyword_instruction <- address / arg / call / iterate 
                     / leave / nop / parse / procedure / pull / return / say  
		     / t:'THEN' resync -> (ERROR[8.1] t) 
		     / t:'ELSE' resync -> (ERROR[8.2] t) 
	    	     / t:'WHEN' resync -> (ERROR[9.1] t)
		     / t:'OTHERWISE' resync -> (ERROR[9.2] t);
                     / t:'END' resync -> ERROR[10.1] t);

    command <- expression -> COMMAND;

    group <- do / if ; 

### DO Group
    do <- do_specification (ncl / t:. resync -> (ERROR[27.1] t)) instruction_list? do_ending -> DO ;

    do_ending <- 'END' VAR_SYMBOL? ncl 
		 / EOS -> ERROR[14.1]
		 / t:. resync -> (ERROR[35.1] t);

    do_specification <- 'DO' dorep 
	              / 'DO' ;
    dorep <- ( assignment {? dot dob dof} ) -> REPEAT;
    dot <- 'TO' e:expression -> (TO e);
    dob <- 'BY' e:expression -> (BY e);
    dof <- 'FOR' e:expression -> (FOR e);

### IF Group
    if <- 'IF' expression ncl* (then / ((. -> ERROR[18.1]) resync )) else? -> IF;

    then <- 'THEN' ncl* (instruction -> INSTRUCTIONS / eos -> ERROR{14.3] / 'END' -> ERROR[10.5] ) ;

    else <- 'ELSE' ncl* (instruction -> INSTRUCTIONS / eos -> ERROR[14.4] / 'END' -> ERROR[10.6] ) ;

### ADDRESS
    address <- 'ADDRESS' 'COMMAND' expression ;

    taken_constant <- symbol / STRING

### Arg
    arg <- 'ARG' [template_list]

### Call
    call <- 'CALL' (callon_spec/ (taken_constant/Msg19.2)[expression_list])

    callon_spec <- 'ON' (callable_condition / Msg25.1) ['NAME' (taken_constant / Msg19.3)] / 'OFF' (callable_condition / Msg25.2)

    callable_condition<- 'ERROR' / 'FAILURE' / 'HALT' / 'NOTREADY'

    expression_list <- expr / [expr] ',' [expression_list]

### Iterate

    iterate <- 'ITERATE' [VAR_SYMBOL / Msg20.2 ]

### Leave

    leave <- 'LEAVE' [VAR_SYMBOL / Msg20.2 ]

### Nop

    nop <- 'NOP'


### Parse

    parse <- 'PARSE'(parse_type / Msg25.12)[template_list] / 'PARSE' 'UPPER' (parse_type / Msg25.13) [template_list]

    parse_type <- parse_key / parse_value / parse_var

    parse_key <- 'ARG' / 'PULL' / 'SOURCE' / 'LINEIN' / 'VERSION'

    parse_value <- 'VALUE' [expression] ('WITH' / Msg38.3)

    parse_var <- 'VAR' var_symbol

### Procedure

    procedure <- 'PROCEDURE' ['EXPOSE' variable_list / Msg25.17]

### Pull

    pull <- 'PULL' [template_list]

### Return

    return <- 'RETURN' [expression]

### Say

    say <- 'SAY' [expression]

### Parse Templates

    template_list <- template / [template] ',' [template_list]

    template <- (trigger / target / Msg38.1)+

    target <- VAR_SYMBOL / '.'

    trigger <- pattern / positional

    pattern <- STRING / vrefp

    vrefp <- '(' (VAR_SYMBOL / Msg19.7) (')' / Msg46.1)

    positional <- absolute_positional / relative_positional absolute_positional<- NUMBER / '=' position

    position <- NUMBER / vrefp / Msg38.2

    relative_positional<- ('+' / '-') position

    symbol <- VAR_SYMBOL / CONST_SYMBOL / NUMBER

### Expressions

    operator <- '+' / '/-' / '\/' / '*' / '\|\|' / '=' / '/=' / '>' / '<';

    expression <- expr [(',' Msg37.1) / (')' Msg37.2 )]

    expr <- expr_alias

    expr_alias <- and_expression / expr_alias or_operator and_expression

    or_operator <- '/' / '&&'

    and_expression <- comparison / and_expression '&' comparison

    comparison <- concatenation / comparison comparison_operator concatenation

    comparison_operator<- normal_compare / strict_compare

    normal_compare<- '=' / '\=' / '<>' / '><' / '>' / '<' / '>=' / '<=' / '\>' / '\<'

    strict_compare<- '==' / '\==' / '>>' / '<<' / '>>=' / '<<=' / '\>>' / '\<<'

    concatenation <- addition / concatenation (' ' / '//') addition
    addition <- multiplication / addition additive_operator multiplication

    additive_operator<- '+' / '-'

    multiplication <- power_expression / multiplication multiplicative_operator power_expression

    multiplicative_operator<- '*' / '/' / '//' / '%'

    power_expression <- prefix_expression / power_expression '**' prefix_expression

    prefix_expression <- ('+' / '-' / '\') prefix_expression / term / Msg35.1

    term <- symbol / STRING / function / '(' expr_alias (',' Msg37.1 / ')' / Msg36)

    function <- taken_constant '(' [expression_list] (')' / Msg3632
