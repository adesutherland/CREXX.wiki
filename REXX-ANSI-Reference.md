# REXX ANSI Reference

_This are extracted requirements from the ANSI specification used to cross 
reference and validate compliance_



### 6.2.1 Lexical elements
#### 6.2.1.1 Events
The fully capitalized identifiers in the BNF syntax (see section 6.2.2) represent events. An event
is either supplied by the configuration or occurs as result of a look-ahead in left-to-right parsing.
The following events are defined:

<a name="6-2-1-1-a"></a>– EOL occurs at the end of a line of the source. It is provided by Config_SourceChar, see
section 5.4.1.

– EOS occurs at the end of the source. It is provided by Config_SourceChar.

– RADIX occurs when the character about to be scanned is 'X' or 'x' or 'B' or 'b' not followed
by a general_letter, or a digit, or '.'.

– CONTINUE occurs when the character about to be scanned is ',', and the characters after
the ',' up to EOL represent a repetition of comment or blank, and the EOL is not immediately
followed by an EOS.

– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.

– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.
– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.
– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.
– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.
– EXPONENT_SIGN occurs when the character about to be scanned is '+' or '-', and the
characters to the left of the sign, currently parsed as part of Const_symbol, represent a
plain_number followed by 'E' or 'e', and the characters to the right of the sign represent a
repetition of digit not followed by a general_letter or '.'.



[link text](#6-2-1-1-a).