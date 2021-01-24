# Grammar Specification 

## ANSI Standard

The current REXX ANSI specification describes the grammar in terms of
implementation details, specifically pulling out details across the interactions 
between a stateful lexer and parser (although it does not describe it in these
terms). And although not explicitly stated, it is possible that the parser is assumed 
to be a LALR one.

The difficulty with this approach is that the specification logic is split up and
therefore hard to interpret or indeed validate. Also it is often not clear where 
certain rules are:
- Essential to the REXX Grammar being described
- Needed to remove ambiguities in the grammar inherent in REXX itself
- Needed to overcome weaknesses in the the LALR parser (i.e. with one lookahead)

## Parsing Expression Grammar (PEG)

We want a format that describes the grammar in an implementation 
independent fashion that allows comprehension for a REXX programmer.

We at the logical level we will use [PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar) 
grammar to describe REXX syntax, and (for REXX Level C - Classic REXX) convert the 
ANSI specification to this format.

For readability, we will assume that the Parser / Grammar can support Left 
Recursion.

For Phases 0-2 we will specify (at the Physical Level) how we implement these 
grammars in the 3 stages - lexer, parsers, and finally AST Manipulation.

For Phase 3 we intend to use a PEG parser delivered in REXX Level L directly; 
likely a [PIKA Parser](https://github.com/lukehutch/pikaparser). We are therefore 
using the PEG format defined/inspired by its reference implementation.

## Parser Errors

For all cREXX Phases and REXX levels - parsing errors will be embedded into the 
AST tree, and it is expected that a AST Manipulation stage (even for phase 3)
will be needed to ensure that error reporting is useful and standards compliant.

## PEG Format

Based (taken) from the
[PIKA Parser Reference implementation on Github](https://github.com/lukehutch/pikaparser).

The rules are of the form `RuleName <- Clause;`. AST node labels may be
specified in the form `RuleName <- ASTNodeLabel:Clause;`. The rule name may
be followed by optional square brackets containing the precedence of the
rule (as an integer), optionally followed by an associativity modifier
(`,L` or `,R`).

Nonterminal clauses can be specified using the following notation:

- `X Y Z` for a sequence of matches (`X` should match, followed by `Y`,
  followed by `Z`), i.e. `Seq`
- `X / Y / Z` for ordered choice (`X` should match, or if it doesn't, `Y`
  should match, or if it doesn't' `Z` should match) , i.e. `First`
- `X+` to indicate that `X` must match one or more times, i.e. `OneOrMore`
- `X*` to indicate that `X` must match zero or more times, i.e. `ZeroOrMore`
- `X?` to indicate that `X` may optionally match, i.e. `Optional`
- `&X` to look ahead and require `X` to match without consuming characters, i.e. `FollowedBy`
- `!X` to look ahead and require that there is no match (the logical negation of `&X`), i.e. `NotFollowedBy`

Terminal clauses can be specified using the following notation. Standard 
character escaping is supported, including for Unicode codepoints.

- `'['` for individual characters
- `"import"` for strings of characters
- `[0-9]` for character ranges
- `[+\-*/]` for character sets (note `-` is escaped)
- `[^\n]` for negated character sets (note that this will slow down the parser,
  since a negated matching rule will spuriously match in many more places)
  
### Grammar description file example: `arithmetic.grammar`

```
Program <- Statement+;
Statement <- var:[a-z]+ '=' E ';';
E[4] <- '(' E ')';
E[3] <- num:[0-9]+ / sym:[a-z]+;
E[2] <- arith:(op:'-' E);
E[1,L] <- arith:(E op:('*' / '/') E);
E[0,L] <- arith:(E op:('+' / '-') E);
```
