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
    symbol <- VAR_SYMBOL / CONST_SYMBOL / NUMBER;

### Program & Structure
    program <- level_b_options instruction_list? EOS -> PROGRAM_FILE;
    end_of_clause <- ';' / EOL;
    ncl <- end_of_clause / ( e:.->(ERROR["21.1"] e) resync ); 
    resync <- .* &end_of_clause; # Resync after an error

    instruction_list <- labeled_instruction+ -> INSTRUCTIONS;

    labeled_instruction <- LABEL? ( group / ( single_instruction ncl ) / ncl );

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

### Language Options (Level B)
    level_b_options <- 'REXXLEVEL' level:CONST_SYMBOL end_of_clause
                       'REXXOPTION' options:CONST_SYMBOL* end_of_clause
                        -> (REXX level options);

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
    address <- 'ADDRESS' taken_constant expression ;
    taken_constant <- symbol;

### Arg
    arg <- 'ARG' template_list?;

### Call
    call <- 'CALL' (taken_constant / ( (. -> ERROR[19.2]) resync) ) expression_list?
    expression_list <- expr (',' expr)*;

### Iterate
    iterate <- 'ITERATE' ( VAR_SYMBOL / (. -> ERROR[20.2]) resync) )?;

### Leave
    leave <- 'LEAVE' ( VAR_SYMBOL / (. -> ERROR[20.2]) resync) )?;

### Nop
    nop <- 'NOP';

### Parse
    parse <- ('PARSE' (parse_type / (. -> ERROR[25.12]) resync)) template_list?) 
           / ('PARSE' 'UPPER' (parse_type / (. -> ERROR[25.13]) resync)) template_list?);
    parse_type <- parse_key;
    parse_key <- 'ARG' / 'PULL';

### Procedure
    procedure <- 'PROCEDURE';

### Pull
    pull <- 'PULL' template_list?;

### Return
    return <- 'RETURN' expression?;

### Say
    say <- 'SAY' expression?;

### Parse Templates
    template_list <- template (',' template)* ;
    template <- (trigger / target / ((. -> ERROR[38.1]) resync);
    target <- VAR_SYMBOL / '.';
    trigger <- pattern / positional;
    pattern <- STRING / vrefp;
    vrefp <- '(' 
                ( VAR_SYMBOL / ((. -> ERROR[19.7]) resync) ) 
                ( ')' / ((. -> ERROR[46.1]) resync) );
    positional <- absolute_positional / relative_positional; 
    absolute_positional <- NUMBER / '=' position;
    position <- NUMBER / vrefp / ((. -> ERROR[38.2]) resync);
    relative_positional <- ('+' / '-') position;

### Expressions
    expression <- expr  
               ( (',' -> ERROR[37.1] resync) / (')' -> ERROR[37.2] resync) )? ;

    expr <- and_expression / 
            ( (a:expr op:or_operator b:and_expression)->(op a b) );
    or_operator <- ('|' / '&&') -> OP_OR ;

    and_expression <- comparison / 
            ( (a:and_expression op:and_operator b:comparison)->(op a b) );
    and_operator <- ('&') -> OP_AND ;

    comparison <- concatenation / 
            ( (a: comparison op:comparison_operator b:concatenation)->(op a b) );
    comparison_operator <- (normal_compare / strict_compare) -> OP_COMPARE;
    normal_compare<- '=' / '\\=' / '<>' / '><' / '>' / '<' / '>=' / '<=' / '\\>' / '\\<';
    strict_compare<- '==' / '\\==' / '>>' / '<<' / '>>=' / '<<=' / '\\>>' / '\\<<';

    concatenation <- addition 
                    / ( (a:concatenation &| b:addition)->(OP_CONCAT a b) ) 
                    / ( (a:concatenation b:addition)->(OP_SCONCAT a b) )  
                    / ( (a:concatenation op:concat_operator b:addition)->(op a b) );
    concat_operator <- '||' -> OP_CONCAT ;

    addition <- multiplication 
                    / ( (a:addition op:additive_operator b:multiplication)->(op a b) );
    additive_operator <- ('+' / '\-')->OP_ADD;

    multiplication <- power_expression 
                    / (a:multiplication op:multiplicative_operator b:power_expression)->(op a b) );
    multiplicative_operator <- ('*' / '/' / '//' / '%')->OP_MULT;

    power_expression <- prefix_expression 
                    / ( (a:power_expression op:power_operator b:prefix_expression)->(op a b) );
    power_operator <- '**' -> OP_POWER ;

    prefix_expression <- ( (op:prefix_operator a:prefix_expression)->(op a) ) 
               / term 
               / ( ( e:.->(ERROR["35.1"] e) ) resync);
    prefix_operator <- ('+' / '-' / '\') -> OP_PREFIX ;

    term <- symbol 
          / STRING 
          / function 
          / '(' expr ( (e:',' -> (ERROR["37.1"] e) ) resync) / ')' 
          / ( ( e:. -> (ERROR["36"] e) ) resync) );

    function <- (f:taken_constant '(' p:expression_list? (')') -> (FUNCTION[f] p)
              / ((e:. -> (ERROR["36"] e)) resync);
