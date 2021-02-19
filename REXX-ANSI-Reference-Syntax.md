# REXX ANSI Reference (Syntax)

*This are extracted requirements from the ANSI specification used to cross 
reference and validate compliance. Some bullets and paragraphs have been converted to numbered lists 
to aid referencing.*

| ANSI Ref | CREXX Ref | Specification |
| --- | --- | --- |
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
