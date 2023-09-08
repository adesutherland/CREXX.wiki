# Normalisation Algorithms

The REXX code serves as a code generator that outputs C code tailored for the re2c lexer generator. Its purpose is to create efficient Unicode processors. The REXX script reads the Unicode data file, processes various Unicode attributes like canonical combining classes, decompositions, and more, and then generates C code that incorporates these attributes into a series of character classes and conditions.

## NFD Normalizer

### Preprocessing Steps

1. **Read Unicode Data File**: Parse each line from the Unicode data file to extract various fields.
    - **Reference**: Unicode Standard, Section 4.1, "Unicode Character Database"

2. **Handle Hangul Syllables**: Algorithmically add all Hangul syllables to the list of code points if the line indicates the start of Hangul syllables.
    - **Reference**: Unicode Standard, Section 3.12, "Conjoining Jamo Behavior"

3. **Store Record**: Store attributes like name, general category, canonical combining class, etc., for each code point.
    - **Reference**: Unicode Standard, Section 4.1, "Unicode Character Database"

4. **Process Decompositions**: Recursively process the canonical and compatibility decompositions for each code point.
    - **Reference**: Unicode Standard, Section 3.7, "Decomposition"

5. **Generate Character Classes**: Create character classes for characters grouped by their canonical combining class.
    - **Reference**: Unicode Standard, Section 3.6, "Combining Characters"

### Main Loop

1. **Start Main Loop**: Iterate through the entire input string.
    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

#### Handling Different Cases

1. **Characters with No Canonical Decomposition**: Check if each code point has a Canonical Combining Class (CCC) but no canonical decomposition.
    - **Action**: Depending on the CCC, go to either the `starter` or `single` label.
    - **Reference**: Unicode Standard, Section 3.6, "Combining Characters"

2. **Characters with Canonical Decomposition**: Identify code points with a canonical decomposition.
    - **Action**: Navigate to one of the following labels based on decomposition and CCCs: `starter`, `single`, `starter_then_non_starter`, or `complex`.
    - **Reference**: Unicode Standard, Section 3.7, "Decomposition"

3. **Complex Cases**: Handle characters with complex canonical decompositions involving multiple code points with different CCCs.
    - **Action**: Navigate to the `complex` label.
    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

4. **Starter Followed by Non-Starter**: Manage sequences where a starter is followed by one or more non-starters.
    - **Action**: Navigate to the `starter_then_non_starter` label.
    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

### Error Handling and End of Input

1. **Anything Else**: Catch any characters that don't fit into the defined categories, print an error message, and return 1.
  
2. **Invalid Input**: Similar to the above but specifically for invalid input. Print an error message and return 1.

3. **End of Input**: Handle the end of the input stream by breaking the loop.

### Branch Targets for Special Cases

1. **Starter**: Handle single codepoint starters and sequences that begin and end with a starter.
  
2. **Single**: Manage single codepoint non-starters by adding them to a queue sorted by CCC.
  
3. **Starter Then Non-Starter**: Handle sequences that start with a starter and are followed by a non-starter.
  
4. **Complex**: Manage complex cases, such as code points before a starter, between starters, or following the last starter.

### Final Write-Out

1. **Write Out Any Queued Code Points**: After all the looping and branching, write out any remaining queued code points.

### Performance Optimization

- The use of `goto` labels and pre-computed arrays optimizes performance.
  
- Utilizing re2c for generating the state machine ensures high efficiency in the normalization process.

By automating the tedious task of writing lexer conditions and actions for Unicode normalization, this REXX script makes it easier to create an efficient and accurate NFD normalizer.

## NFKD Normalizer: A Canonical vs. Compatibility Variant of NFD

The NFKD (Normalization Form KD) normalizer is fundamentally similar to the NFD (Normalization Form D) normalizer in its algorithmic framework. Both are designed to decompose Unicode characters into their constituent parts for easier processing. However, the key difference lies in the types of decompositions they handle:

### Canonical vs. Compatibility Decompositions

- **NFD**: Focuses solely on Canonical Decompositions, adhering to the Unicode Standard, Section 3.7, "Decomposition."
  
- **NFKD**: Extends this to include Compatibility Decompositions, in line with the Unicode Standard, Section 3.7, "Decomposition."

This distinction allows NFKD to handle a broader range of Unicode characters, including those that have compatibility mappings, making it more versatile for certain applications.

By understanding this core difference, one can appreciate how NFKD serves as an extension of NFD, built on the same algorithmic foundation but designed to handle additional types of Unicode characters.
