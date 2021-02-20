# REXX ANSI Reference (Syntax)

*This are extracted requirements from the ANSI specification used to cross 
reference and validate compliance. Some bullets and paragraphs have been converted to numbered lists 
to aid referencing.*

| ANSI Ref | CREXX Ref | Specification |
| --- | --- | --- |
| <a name="6.2">6.2</a>             |    | **Lexical** The lexical level processes the source and provides tokens for further recognition by the top syntax level
| <a name="6.2.1">6.2.1</a>         |    | **Lexical elements**
| <a name="6.2.1.1">6.2.1.1</a>     |    | **Events** The fully capitalized identifiers in the BNF syntax (see section 6.2.2) represent events. An event is either supplied by the configuration or occurs as result of a look-ahead in left-to-right parsing. The following events are defined:
| <a name="6.2.1.1.1">6.2.1.1.1</a> |    | - EOL occurs at the end of a line of the source. It is provided by Config_SourceChar, see section 5.4.1.
| <a name="6.2.1.1.2">6.2.1.1.2</a> |    | - EOS occurs at the end of the source. It is provided by Config_SourceChar.
| <a name="6.2.1.1.3">6.2.1.1.3</a> |    | - RADIX occurs when the character about to be scanned is 'X' or 'x' or 'B' or 'b' not followed by a general_letter, or a digit, or '.'.
| <a name="6.2.1.1.4">6.2.1.1.4</a> |    | - CONTINUE occurs when the character about to be scanned is ',', and the characters after the ',' up to EOL represent a repetition of comment or blank, and the EOL is not immediately followed by an EOS.
| <a name="6.2.1.1.5">6.2.1.1.5</a> |    | - EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the characters to the left of the sign, currently parsed as part of Const_symbol, represent a plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a repetition of digit not followed by a general_letter or '.'.
| <a name="6.2.1.2">6.2.1.2</a>     |    | **Actions and tokens** Mixed case identifiers with an initial capital letter cause an action when they appear as operands in a production. These actions perform further tests and create tokens for use by the top syntax level. The following actions are defined:
| <a name="6.2.1.2.1">6.2.1.2.1</a> |    | - Special supplies the source recognized as special to the top syntax level.
| <a name="6.2.1.2.2">6.2.1.2.2</a> |    | - Eol supplies a semicolon to the top syntax level.
| <a name="6.2.1.2.3">6.2.1.2.3</a> |    | - Eos supplies an end of source indication to the top syntax level.
| <a name="6.2.1.2.4">6.2.1.2.4</a> |    | - Var_symbol supplies the source recognized as Var_symbol to the top syntax level, as keywords or VAR_SYMBOL tokens, see section 6.2.3. The characters in a Var_symbol are converted by Config_Upper to uppercase. Msg30.1 shall be produced if Var_symbol contains more than #Limit_Name characters, see section 5.10.1.
| <a name="6.2.1.2.5">6.2.1.2.5</a> |    | - Const_symbol supplies the source recognized as Const_symbol to the top syntax level. If it is a number it is passed as a NUMBER token, otherwise it is passed as a CONST_SYMBOL token. The characters in a Const_symbol are converted by Config_Upper to become the characters that comprise that NUMBER or CONST_SYMBOL. Msg30.1 shall be produced if Const_symbol contains more than #Limit_Name characters.
| <a name="6.2.1.2.6">6.2.1.2.6</a> |    | - Embedded_quotation_mark records an occurrence of two consecutive quotation marks within a string delimited by quotation marks for further processing by the String action.31
| <a name="6.2.1.2.7">6.2.1.2.7</a> |    | - Embedded_apostrophe records an occurrence of two consecutive apostrophes within a string delimited by apostrophes for further processing by the String action.
| <a name="6.2.1.2.8">6.2.1.2.8</a> |    | - String supplies the source recognized as String to the top syntax level as a STRING token. Any occurrence of Embedded_quotation_mark or Embedded_apostrophe is replaced by a single quotation mark or apostrophe, respectively. Msg30.2 shall be produced if the resulting string contains more than #Limit_Literal characters.
| <a name="6.2.1.2.9">6.2.1.2.9</a> |    | - Binary_string supplies the converted binary string to the top syntax level as a STRING token, after checking conformance to the binary_string syntax. If the binary_string does not contain any occurrence of a binary_digit a string of length 0 is passed to the top syntax level. The occurrences of binary_digit are concatenated to form a number in radix 2. Zero digits are added at the left if necessary to make the number of digits a multiple of 8. If the resulting number of digits exceeds 8 times #Limit_Literal then Msg30.2 shall be produced. The binary digits are converted to an encoding, see section 5.4.5. The encoding is supplied to the top syntax level as a STRING token.
| <a name="6.2.1.2.10">6.2.1.2.10</a> |    | - Hex_string supplies the converted hexadecimal string to the top syntax level as a STRING token, after checking conformance to the hex_string syntax. If the hex_string does not contain any occurrence of a hex_digit a string of length 0 is passed to the top syntax level. The occurrences of hex_digit are each converted to a number with four binary digits and concatenated.  Zero digits are added at the left if necessary to make the number of digits a multiple of 8.  If the resulting number of digits exceeds 8 times #Limit_Literal then Msg30.2 shall be produced. The binary digits are converted to an encoding. The encoding is supplied to the top syntax level as a STRING token.
| <a name="6.2.1.2.11">6.2.1.2.11</a> |    | - Operator supplies the source recognized as Operator (excluding characters that are not operator_char ) to the top syntax level. Any occurrence of an other_negator within Operator is supplied as '\'. 
| <a name="6.2.1.2.12">6.2.1.2.12</a> |    | - Blank records the presence of a blank in the following token. This may subsequently be tested (see section 6.2.3).
| <a name="6.2.1.2.13">6.2.1.2.13</a> |    | Constructions of type Number, Const_symbol, Var_symbol or String are called operands. 
| <a name="6.2.1.3">6.2.1.3</a>       |    | **Source characters**
| <a name="6.2.1.3.1">6.2.1.3.1</a>   |    | The source is obtained from the configuration by the use of Config_SourceChar (see section 5.4.1). If no character is available because the source is not a correct encoding of characters, message Msg22.1 shall be produced.
| <a name="6.2.1.3.2">6.2.1.3.2</a>   |    | The terms extra_letter, other_blank_character, other_negator, and other_character used in the productions of the lexical level refer to characters of the groups extra_letters (see section 5.3.2), other_blank_characters (see section 5.3.3), other_negators (see section 5.3.4) and other_characters (see section 5.3.5), respectively. 
| <a name="6.2.1.4">6.2.1.4</a>       |    | **Rules** In scanning, recognition that causes an action (see section 6.2.1.2) only occurs if no other recognition is possible
| <a name="6.2.2">6.2.2</a>           |    | **Lexical level**
| <a name="6.2.2.1">6.2.2.1</a>       |    | digit := '0' \| '1' \| '2' \| '3' \| '4' \| '5' \| '6' \| '7' \| '8' \| '9'
| <a name="6.2.2.2">6.2.2.2</a>       |    | special := ',' \| ':' \| ';' \| ')' \| '('
| <a name="6.2.2.3">6.2.2.3</a>       |    | not := '\' \| other_negator
| <a name="6.2.2.4">6.2.2.4</a>       |    | operator_only := '+' \| '-' \| '%' \| '|' \| '&' \| '=' \| not \| '>' \| '<'
| <a name="6.2.2.5">6.2.2.5</a>       |    | operator_or_other := '/' \| '*'
| <a name="6.2.2.6">6.2.2.6</a>       |    | operator_char := operator_only \| operator_or_other
| <a name="6.2.2.7">6.2.2.7</a>       |    | general_letter := '_' \| '!' \| '?' \| extra_letter \| 'A' \| 'B' \| 'C' \| 'D' \| 'E' \| 'F' \| 'G' \| 'H' \| 'I' \| 'J' \| 'K' \| 'L' \| 'M' \| 'N' \| 'O' \| 'P' \| 'Q' \| 'R' \| 'S' \| 'T' \| 'U' \| 'V' \| 'W' \| 'X' \| 'Y' \| 'Z' \| 'a' \| 'b' \| 'c' \| 'd' \| 'e' \| 'f' \| 'g' \| 'h' \| 'i' \| 'j' \| 'k' \| 'l' \| 'm' \| 'n' \| 'o' \| 'p' \| 'q' \| 'r' \| 's' \| 't' \| 'u' \| 'v' \| 'w' \| 'x' \| 'y' \| 'z'
| <a name="6.2.2.8">6.2.2.8</a>       |    | blank := ' ' \| other_blank_character
| <a name="6.2.2.9">6.2.2.9</a>       |    | bo := [blank+]
| <a name="6.2.2.10">6.2.2.10</a>       |    | string_or_comment_char := digit \| '.' \| special \| operator_only \| general_letter \| blank \| other_character
| <a name="6.2.2.11">6.2.2.11</a>       |    | tokenize := [between+] [tokenbetween+] EOS Eos
| <a name="6.2.2.12">6.2.2.12</a>       |    | tokenbetween := token [between+]
| <a name="6.2.2.13">6.2.2.13</a>       |    | token := operand \| Operator \| Special
| <a name="6.2.2.14">6.2.2.14</a>       |    | operand := string_literal \| Var_symbol \| Const_symbol
| <a name="6.2.2.15">6.2.2.15</a>       |    | between := comment \| blank_run Blank \| EOL Eol \| Msg13.1
| <a name="6.2.2.16">6.2.2.16</a>       |    | blank_run := (blank \| continuation)+
| <a name="6.2.2.17">6.2.2.17</a>       |    | continuation := CONTINUE ',' [(comment \| blank)+] EOL
| <a name="6.2.2.18">6.2.2.18</a>       |    | comment := '/' '\*' [commentpart+] ['\*'+] ('\*' '/' \| EOS Msg6.1)
| <a name="6.2.2.19">6.2.2.19</a>       |    | commentpart := comment \| ['/'+] comment_char+ \| '*'+ comment_char+
| <a name="6.2.2.20">6.2.2.20</a>       |    | comment_char := string_or_comment_char \| '"' \| "'" \| EOL
| <a name="6.2.2.21">6.2.2.21</a>       |    | string_literal := Hex_string \| Binary_string \| String
| <a name="6.2.2.22">6.2.2.22</a>       |    | String := quoted_string
| <a name="6.2.2.23">6.2.2.23</a>       |    | Hex_string := quoted_string RADIX ('x' \| 'X')
| <a name="6.2.2.24">6.2.2.24</a>       |    | Binary_string := quoted_string RADIX ('b' \| 'B')
| <a name="6.2.2.25">6.2.2.25</a>       |    | quoted_string := quotation_mark_string [(Embedded_quotation_mark quotation_mark_string)+] \| | <a name="6.2.2.2">6.2.2.2</a>       |    | apostrophe_string [(Embedded_apostrophe apostrophe_string)+]
| <a name="6.2.2.26">6.2.2.26</a>       |    | quotation_mark_string := '"' [(string_char \| "'")+] ('"' \| EOL Msg6.3)
| <a name="6.2.2.27">6.2.2.27</a>       |    | apostrophe_string := "'" [(string_char \| '"')+] ("'" \| EOL Msg6.2)
| <a name="6.2.2.28">6.2.2.28</a>       |    | string_char := string_or_comment_char \| '*' \| '/'
| <a name="6.2.2.29">6.2.2.29</a>       |    | Var_symbol := general_letter [var_symbol_char+]
| <a name="6.2.2.30">6.2.2.30</a>       |    | var_symbol_char := general_letter \| digit \| '.'
| <a name="6.2.2.31">6.2.2.31</a>       |    | Const_symbol := (digit \| '.') [const_symbol_char+]
| <a name="6.2.2.32">6.2.2.32</a>       |    | const_symbol_char := var_symbol_char \| EXPONENT_SIGN ('+' \| '-')
| <a name="6.2.2.33">6.2.2.33</a>       |    | Special := special
| <a name="6.2.2.34">6.2.2.34</a>       |    | Operator := operator_char \| '|' bo '|' \| '/' bo '/' \| '*' bo '*' \| not bo '=' \| '>' bo '<' \| '<' bo '>' \| '>' bo '=' \| not bo '<' \| '<' bo '=' \| not bo '>' \| '=' bo '=' \| not bo '=' bo '=' \| '>' bo '>' \| '<' bo '<' \| '>' bo '>' bo '=' \| not bo '<' bo '<' \| '<' bo '<' bo '=' \| not bo '>' bo '>' \| '&' bo '&'
| <a name="6.2.2.35">6.2.2.35</a>       |    | number := plain_number [exponent]
| <a name="6.2.2.36">6.2.2.36</a>       |    | plain_number := ['.'] digit+ \| digit+ '.' [digit+]
| <a name="6.2.2.37">6.2.2.37</a>       |    | exponent := ('e' \| 'E') ['+' \| '-'] digit+
| <a name="6.2.2.38">6.2.2.38</a>       |    | hex_string := (hex_digit [break_hex_digit_pair+] \| [hex_digit hex_digit [break_hex_digit_pair+]]) \| (Msg15.1 \| Msg15.3)
| <a name="6.2.2.39">6.2.2.39</a>       |    | hex_digit := digit \| 'a' \| 'A' \| 'b' \| 'B' \| 'c' \| 'C' \| 'd' \| 'D' \| 'e' \| 'E' \| 'f' \| 'F'
| <a name="6.2.2.40">6.2.2.40</a>       |    | break_hex_digit_pair := bo hex_digit hex_digit
| <a name="6.2.2.41">6.2.2.41</a>       |    | binary_string := (binary_digit [break_binary_digit_quad+] \| binary_digit binary_digit [break_binary_digit_quad+] \| binary_digit binary_digit binary_digit [break_binary_digit_quad+] \| [binary_digit binary_digit binary_digit binary_digit [break_binary_digit_quad+]]) \| (Msg15.2 \| Msg15.4)
| <a name="6.2.2.42">6.2.2.42</a>       |    | binary_digit := '0' \| '1'
| <a name="6.2.2.43">6.2.2.43</a>       |    | break_binary_digit_quad := bo binary_digit binary_digit binary_digit binary_digit
| <a name="6.2.3">6.2.3</a>       |    | **Interaction between levels of syntax**
| <a name="6.2.3.0.1">6.2.3.0.1</a>       |    | When the lexical process recognizes tokens to be supplied to the top level, there can be changes made or tokens added. Recognition is performed by the lexical process and the top level process in a synchronized way. The tokens produced by the lexical level can be affected by what the top level syntax has recognized. Those tokens will affect subsequent recognition by the top level. Both processes operate on the characters and the tokens in the order they are produced. The term "context" refers to the progress of the recognition at some point, without consideration of unprocessed characters and tokens.
| <a name="6.2.3.0.2">6.2.3.0.2</a>       |    | If a token which is '+', '—', '\' or '(' appears in a lexical level context (other than after the keyword 'PARSE') where the keyword 'VALUE' could appear in the corresponding top level context, then 'VALUE' is passed to the top level before the token is passed.
| <a name="6.2.3.0.3">6.2.3.0.3</a>       |    | If an '=' operator_char appears in a lexical level context where it could be the '=' of an assignment in the corresponding top level context then theVar_symbolpreceding it is passed as a VAR_SYMBOL. If an operand is followed by a colon token in the lexical level context then the operand only is passed to the top level syntax as a LABEL, provided the context permits a LABEL.
| <a name="6.2.3.0.4">6.2.3.0.4</a>       |    | Except where the rules above determine the token passed, a Var_symbol is passed as a terminal (a keyword) rather than as a VAR_SYMBOL under the following circumstances:
| <a name="6.2.3.0.5">6.2.3.0.5</a>       |    | – If the symbol is spelled 'WHILE' or 'UNTIL' it is a keyword wherever a VAR_SYMBOL would be part of an expression within a do_specification.
| <a name="6.2.3.0.6">6.2.3.0.6</a>       |    | – If the symbol is spelled 'TO' , 'BY', or 'FOR' it is a keyword wherever a VAR_SYMBOL would be part of an expression within a do_rep.
| <a name="6.2.3.0.7">6.2.3.0.7</a>       |    | – If the symbol is spelled 'WITH' it is a keyword wherever a VAR_SYMBOL would be part of a parsevalue, or part of an expression or taken_constant within address.
| <a name="6.2.3.0.8">6.2.3.0.8</a>       |    | – If the symbol is spelled 'THEN' it is keyword wherever a VAR_SYMBOL would be part of an expression immediately following the keyword 'IF' or 'WHEN'.
| <a name="6.2.3.0.9">6.2.3.0.9</a>       |    | Except where the rules above determine the token passed, a Var_symbol is passed as a keyword if the spelling of it matches a keyword which the top level syntax recognizes in its current context, otherwise the Var_symbol is passed as a VAR_SYMBOL token.
| <a name="6.2.3.0.10">6.2.3.0.10</a>     |    | When a Var_symbol is passed as a terminal because of the spelling match it is referred to as a keyword.
| <a name="6.2.3.0.11">6.2.3.0.11</a>     |    | In a context where the top level syntax could accept a '||' token as the next token, a '||' operator or a ' ' operator may be inferred and passed to the top level provided that the next token from the lexical level is a left parenthesis or an operand that is not a keyword. If the blank action has recorded the presence of one or more blanks to the left of the next token then the ' ' operator is inferred. Otherwise, a '||' operator is inferred, except if the next token is a left parenthesis following an operand; in this case no operator is inferred.
| <a name="6.2.3.0.12">6.2.3.0.12</a>     |    | When any of the keywords 'OTHERWISE', 'THEN', or 'ELSE' is recognized, a semicolon token is supplied as the following token. A semicolon token is supplied as the previous token when the 'THEN' keyword is recognized. A semicolon token is supplied as the token following a LABEL.
| <a name="6.2.3.1">6.2.3.1</a>           |    | **Reserved symbols** A Const_symbol which starts with a period and is not a Number shall be spelled .MN, .RESULT, .RC, .RS, or .SIGL otherwise Msg50.1 is issued.
| <a name="6.2.3.2">6.2.3.2</a>           |    | **Function name syntax** A symbol which is the leftmost component of a function shall not end with a period, otherwise Msg51.1 is issued.
| <a name="6.3">6.3</a>                   |    | **Syntax**
| <a name="6.3.1">6.3.1</a>               |    | **Syntax elements** The tokens generated by the actions described in section 6.2.1 form the basis for recognizing larger constructs.
| <a name="6.3.2">6.3.2</a>               |    | **Syntax level**
| <a name="6.3.2.1">6.3.2.1</a>           |    | /* The first part introduces the overall structure of a program */<br />program := [ncl] [instruction_list] ['END' Msg10.1]
| <a name="6.3.2.2">6.3.2.2</a>           |    | ncl := null_clause+ \| Msg21.1
| <a name="6.3.2.3">6.3.2.3</a>           |    | null_clause := ';' [label_list]
| <a name="6.3.2.4">6.3.2.4</a>           |    | label_list := (LABEL ';')+
| <a name="6.3.2.5">6.3.2.5</a>           |    | instruction_list:= instruction+
| <a name="6.3.2.6">6.3.2.6</a>           |    | instruction := group \| single_instruction ncl
| <a name="6.3.2.7">6.3.2.7</a>           |    | single_instruction:= assignment \| keyword_instruction \| command
| <a name="6.3.2.8">6.3.2.8</a>           |    | assignment := VAR_SYMBOL '=' expression \| NUMBER '=' Msg31.1 \| CONST_SYMBOL '=' (Msg31.2 \| Msg31.3)
| <a name="6.3.2.9">6.3.2.9</a>           |    | keyword_instruction:= address \| arg \| call \| drop \| exit \| interpret \| iterate \| leave \| nop \| numeric \| options \| parse \| procedure \| pull \| push \| queue \| return \| say \| signal \| trace \| 'THEN' Msg8.1 \| 'ELSE' Msg8.2 \| 'WHEN' Msg9.1 \| 'OTHERWISE' Msg9.2
| <a name="6.3.2.10">6.3.2.10</a>         |    | command := expression
| <a name="6.3.2.11">6.3.2.11</a>         |    | group := do \| if \| select
| <a name="6.3.2.12">6.3.2.12</a>         |    | do := do_specification (ncl \| Msg21.1 \| Msg27.1) [instruction_list] do_ending
| <a name="6.3.2.13">6.3.2.13</a>         |    | do_ending := 'END' [VAR_SYMBOL] ncl \| EOS Msg14.1 \| Msg35.1
| <a name="6.3.2.14">6.3.2.14</a>         |    | if := 'IF' expression [ncl] (then \| Msg18.1) [else] 
| <a name="6.3.2.15">6.3.2.15</a>         |    | then := 'THEN' ncl (instruction \| EOS Msg14.3 \| 'END' Msg105)
| <a name="6.3.2.16">6.3.2.16</a>         |    | else := 'ELSE' ncl (instruction \| EOS Msg14.4 \| 'END' Msg10.6)
| <a name="6.3.2.17">6.3.2.17</a>         |    | select := 'SELECT' ncl select_body ('END' [VAR_SYMBOL Msg10.4] ncl \| EOS Msg14.2 \| Msg7.2)
| <a name="6.3.2.18">6.3.2.18</a>         |    | select_body := (when \| Msg7.1) [when+] [otherwise]
| <a name="6.3.2.19">6.3.2.19</a>         |    | when := 'WHEN' expression [ncl] (then \| Msg18.2)
| <a name="6.3.2.20">6.3.2.20</a>         |    | otherwise := 'OTHERWISE' ncl [instruction_list]
| <a name="6.3.2.21">6.3.2.21</a>         |    | /* Note: The next part concentrates on the instructions. It leaves unspecified the various forms of symbol, template and expression. */<br />address := 'ADDRESS' [(taken_constant [expression] \| Msg19.1 \| valueexp) [ 'WITH' connection]]
| <a name="6.3.2.22">6.3.2.22</a>         |    | taken_constant := symbol \| STRING
| <a name="6.3.2.23">6.3.2.23</a>         |    | valueexp := 'VALUE' expression
| <a name="6.3.2.24">6.3.2.24</a>         |    | connection := error [adio] \| input [adeo] \| output [adei] \| Msg25.5
| <a name="6.3.2.25">6.3.2.25</a>         |    | adio := input [output] \| output [input]
| <a name="6.3.2.26">6.3.2.26</a>         |    | input := 'INPUT' (resourcei \| Msg25.6)
| <a name="6.3.2.27">6.3.2.27</a>         |    | resourcei := resources \| 'NORMAL'
| <a name="6.3.2.28">6.3.2.28</a>         |    | output := 'OUTPUT' (resourceo \| Msg25.7)
| <a name="6.3.2.29">6.3.2.29</a>         |    | resourceo := 'APPEND' (resources \| Msg25.8) \| 'REPLACE' (resources \| Msg25.9) \| resources \| 'NORMAL'
| <a name="6.3.2.30">6.3.2.30</a>         |    | adeo := error [output] \| output [error]
| <a name="6.3.2.31">6.3.2.31</a>         |    | error := 'ERROR' (resourceo \| Msg25.14)
| <a name="6.3.2.32">6.3.2.32</a>         |    | adei := error [input] \| input [error]
| <a name="6.3.2.33">6.3.2.33</a>         |    | resources := 'STREAM' (VAR_SYMBOL \| Msg53.1) \| 'STEM' (VAR_SYMBOL \| Msg53.2)
| <a name="6.3.2.34">6.3.2.34</a>         |    | vref := '(' var_symbol (')' \| Msg46.1)
| <a name="6.3.2.35">6.3.2.35</a>         |    | var_symbol := VAR_SYMBOL \| Msg20.1
| <a name="6.3.2.36">6.3.2.36</a>         |    | arg := 'ARG' [template_list]
| <a name="6.3.2.37">6.3.2.37</a>         |    | call := 'CALL' (callon_spec\| (taken_constant\|Msg19.2)[expression_list])
| <a name="6.3.2.38">6.3.2.38</a>         |    | callon_spec := 'ON' (callable_condition \| Msg25.1) ['NAME' (taken_constant \| Msg19.3)] \| 'OFF' (callable_condition \| Msg25.2)
| <a name="6.3.2.39">6.3.2.39</a>         |    | callable_condition:= 'ERROR' \| 'FAILURE' \| 'HALT' \| 'NOTREADY'
| <a name="6.3.2.40">6.3.2.40</a>         |    | expression_list := expr \| [expr] ',' [expression_list]
| <a name="6.3.2.41">6.3.2.41</a>         |    | do_specification := do_simple \| do_repetitive
| <a name="6.3.2.42">6.3.2.41</a>         |    | do_simple := 'DO'
| <a name="6.3.2.43">6.3.2.43</a>         |    | do_repetitive := 'DO' dorep \| 'DO' docond \| 'DO' dorep docond \| 'DO' 'FOREVER' [docond \| Msg25.16]
| <a name="6.3.2.44">6.3.2.44</a>         |    | docond := 'WHILE' whileexpr \| 'UNTIL' untilexpr
| <a name="6.3.2.45">6.3.2.45</a>         |    | untilexpr := expression
| <a name="6.3.2.46">6.3.2.46</a>         |    | whileexpr := expression
| <a name="6.3.2.47">6.3.2.47</a>         |    | dorep := assignment [docount] \| repexpr
| <a name="6.3.2.48">6.3.2.48</a>         |    | repexpr := expression
| <a name="6.3.2.49">6.3.2.49</a>         |    | docount := dot [dobf] \| dob [dotf] \| dof [dotb]
| <a name="6.3.2.50">6.3.2.50</a>         |    | dobf := dob [dof] \| dof [dob]
| <a name="6.3.2.51">6.3.2.51</a>         |    | dotf := dot [dof] \| dof [dot]
| <a name="6.3.2.52">6.3.2.52</a>         |    | dotb := dot [dob] \| dob [dot]
| <a name="6.3.2.53">6.3.2.53</a>         |    | dot := 'TO' toexpr
| <a name="6.3.2.54">6.3.2.54</a>         |    | toexpr := expression
| <a name="6.3.2.55">6.3.2.55</a>         |    | dob := 'BY' byexpr
| <a name="6.3.2.56">6.3.2.56</a>         |    | byexpr := expression
| <a name="6.3.2.57">6.3.2.57</a>         |    | dof := 'FOR' forexpr
| <a name="6.3.2.58">6.3.2.58</a>         |    | forexpr := expression
| <a name="6.3.2.59">6.3.2.59</a>         |    | drop := 'DROP' variable_list
| <a name="6.3.2.60">6.3.2.60</a>         |    | variable_list := (vref \| var_symbol)+
| <a name="6.3.2.61">6.3.2.61</a>         |    | exit := 'EXIT' [expression]
| <a name="6.3.2.62">6.3.2.62</a>         |    | interpret := 'INTERPRET' expression
| <a name="6.3.2.63">6.3.2.63</a>         |    | iterate := 'ITERATE' [VAR_SYMBOL \| Msg20.2 ]
| <a name="6.3.2.64">6.3.2.64</a>         |    | leave := 'LEAVE' [VAR_SYMBOL \| Msg20.2 ]
| <a name="6.3.2.65">6.3.2.65</a>         |    | nop := 'NOP'
| <a name="6.3.2.66">6.3.2.66</a>         |    | numeric := 'NUMERIC' (numeric_digits \| numeric_form \| numeric_fuzz \| Msg25.15)
| <a name="6.3.2.67">6.3.2.67</a>         |    | numeric_digits := 'DIGITS' [expression]
| <a name="6.3.2.68">6.3.2.68</a>         |    | numeric_form := 'FORM' ('ENGINEERING' \| 'SCIENTIFIC' \| valueexp \| Msg25.11)
| <a name="6.3.2.69">6.3.2.69</a>         |    | numeric_fuzz := 'FUZZ' [expression]
| <a name="6.3.2.70">6.3.2.70</a>         |    | options := 'OPTIONS' expression
| <a name="6.3.2.71">6.3.2.71</a>         |    | parse := 'PARSE'(parse_type \| Msg25.12)[template_list] \| 'PARSE' 'UPPER' (parse_type \| Msg25.13) [template_list]
| <a name="6.3.2.72">6.3.2.72</a>         |    | parse_type := parse_key \| parse_value \| parse_var
| <a name="6.3.2.73">6.3.2.73</a>         |    | parse_key := 'ARG' \| 'PULL' \| 'SOURCE' \| 'LINEIN' \| 'VERSION'
| <a name="6.3.2.74">6.3.2.74</a>         |    | parse_value := 'VALUE' [expression] ('WITH' \| Msg38.3)
| <a name="6.3.2.75">6.3.2.75</a>         |    | parse_var := 'VAR' var_symbol
| <a name="6.3.2.76">6.3.2.76</a>         |    | procedure := 'PROCEDURE' ['EXPOSE' variable_list \| Msg25.17]
| <a name="6.3.2.77">6.3.2.77</a>         |    | pull := 'PULL' [template_list]
| <a name="6.3.2.78">6.3.2.78</a>         |    | push := 'PUSH' [expression]
| <a name="6.3.2.79">6.3.2.79</a>         |    | queue := 'QUEUE' [expression]
| <a name="6.3.2.80">6.3.2.80</a>         |    | return := 'RETURN' [expression]
| <a name="6.3.2.81">6.3.2.81</a>         |    | say := 'SAY' [expression]
| <a name="6.3.2.82">6.3.2.82</a>         |    | signal := 'SIGNAL' (signal_spec \| valueexp \| taken_constant \| Msg19.4)
| <a name="6.3.2.83">6.3.2.83</a>         |    | signal_spec := 'ON' (condition \| Msg25.3) ['NAME' (taken_constant \| Msg19.3)] \| 'OFF' (condition \| Msg25.4)
| <a name="6.3.2.84">6.3.2.84</a>         |    | condition := callable_condition \| 'NOVALUE' \| 'SYNTAX' \| 'LOSTDIGITS'
| <a name="6.3.2.85">6.3.2.85</a>         |    | trace := 'TRACE' [(taken_constant \| Msg19.6) \| valueexp]
| <a name="6.3.2.86">6.3.2.86</a>         |    | /* Note: The next section describes templates. */<br />template_list := template \| [template] ',' [template_list]
| <a name="6.3.2.87">6.3.2.87</a>         |    | template := (trigger \| target \| Msg38.1)+
| <a name="6.3.2.88">6.3.2.88</a>         |    | target := VAR_SYMBOL \| '.'
| <a name="6.3.2.89">6.3.2.89</a>         |    | trigger := pattern \| positional
| <a name="6.3.2.90">6.3.2.90</a>         |    | pattern := STRING \| vrefp
| <a name="6.3.2.91">6.3.2.91</a>         |    | vrefp := '(' (VAR_SYMBOL \| Msg19.7) (')' \| Msg46.1)
| <a name="6.3.2.92">6.3.2.92</a>         |    | positional := absolute_positional \| relative_positional
| <a name="6.3.2.93">6.3.2.93</a>         |    | absolute_positional:= NUMBER \| '=' position
| <a name="6.3.2.94">6.3.2.94</a>         |    | position := NUMBER \| vrefp \| Msg38.2
| <a name="6.3.2.95">6.3.2.95</a>         |    | relative_positional:= ('+' \| '-') position
| <a name="6.3.2.96">6.3.2.96</a>         |    | /* Note: The final part specifies the various forms of symbol, and expression. */<br />symbol := VAR_SYMBOL \| CONST_SYMBOL \| NUMBER
| <a name="6.3.2.97">6.3.2.97</a>         |    | expression := expr [(',' Msg37.1) \| (')' Msg37.2 )]
| <a name="6.3.2.98">6.3.2.98</a>         |    | expr := expr_alias
| <a name="6.3.2.99">6.3.2.99</a>         |    | expr_alias := and_expression \| expr_alias or_operator and_expression 
| <a name="6.3.2.100">6.3.2.100</a>       |    | or_operator := '\|' \| '&&' 
| <a name="6.3.2.101">6.3.2.101</a>       |    | and_expression := comparison \| and_expression '&' comparison
| <a name="6.3.2.102">6.3.2.102</a>       |    | comparison := concatenation \| comparison comparison_operator concatenation
| <a name="6.3.2.103">6.3.2.103</a>       |    | comparison_operator:= normal_compare \| strict_compare
| <a name="6.3.2.104">6.3.2.104</a>       |    | normal_compare:= '=' \| '\=' \| '<>' \| '><' \| '>' \| '<' \| '>=' \| '<=' \| '\>' \| '\<'
| <a name="6.3.2.105">6.3.2.105</a>       |    | strict_compare:= '==' \| '\==' \| '>>' \| '<<' \| '>>=' \| '<<=' \| '\>>' \| '\<<'
| <a name="6.3.2.106">6.3.2.106</a>       |    | concatenation := addition \| concatenation (' ' \| '\|\|') addition
| <a name="6.3.2.107">6.3.2.107</a>       |    | addition := multiplication \| addition additive_operator multiplication
| <a name="6.3.2.108">6.3.2.108</a>       |    | additive_operator:= '+' \| '-'
| <a name="6.3.2.109">6.3.2.109</a>       |    | multiplication := power_expression \| multiplication multiplicative_operator power_expression
| <a name="6.3.2.110">6.3.2.110</a>       |    | multiplicative_operator:= '*' \| '/' \| '//' \| '%'
| <a name="6.3.2.111">6.3.2.111</a>       |    | power_expression := prefix_expression \| power_expression '**' prefix_expression
| <a name="6.3.2.112">6.3.2.112</a>       |    | prefix_expression := ('+' \| '-' \| '\') prefix_expression \| term \| Msg35.1
| <a name="6.3.2.113">6.3.2.113</a>       |    | term := symbol \| STRING \| function \| '(' expr_alias (',' Msg37.1 \| ')' \| Msg36)
| <a name="6.3.2.114">6.3.2.114</a>       |    | function := taken_constant '(' [expression_list] (')' \| Msg36)
