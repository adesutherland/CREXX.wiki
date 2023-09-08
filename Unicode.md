# Normalisation Algorithms

The REXX code serves as a code generator that outputs C code tailored for the re2c lexer generator. The purpose is to create an efficient Unicode processors. The REXX script reads the Unicode data file, processes the various Unicode attributes like canonical combining classes, decompositions, and so on, and then generates C code that incorporates these attributes into a series of character classes and conditions.

### How It Works:

1. **Reading Unicode Data**: The REXX script reads the Unicode data file line by line, parsing each line into various fields like code point, name, canonical combining class, and decomposition type.

2. **Special Handling for Hangul**: If the script encounters the start and end of the Hangul syllables, it algorithmically generates all Hangul syllables and their attributes.

3. **Storing Attributes**: For each code point, the script stores its various attributes in REXX associative arrays (stem variables).

4. **Recursive Decomposition**: The script also recursively processes the canonical and compatibility decompositions for each code point.

5. **Character Classes**: The script generates C code for character classes that group characters by their canonical combining classes. These character classes are used in the re2c lexer to efficiently match sequences of characters based on their combining classes.

6. **Decomposition Handling**: The script generates C code that handles different types of decompositions—canonical, compatibility, and complex cases. This is done by creating conditions in the re2c lexer that match these decompositions and replace them as needed.

7. **Output to File**: All the generated C code is written to an output file, which can then be used with re2c to generate the final lexer code for NFD normalization.

By doing this, the REXX script automates the tedious and error-prone task of writing lexer conditions and actions for Unicode normalization, making it easier to create an efficient and accurate NFD normalizer.

### Algorithm Description for NFD Normalization with Preprocessing

#### Preprocessing

1. **Read Unicode Data File**: Read each line from the Unicode data file and parse the various fields.

    - **Reference**: Unicode Standard, Section 4.1, "Unicode Character Database"

2. **Handle Hangul Syllables**: If the line indicates the start of Hangul syllables, algorithmically add all Hangul syllables to the list of code points.

    - **Reference**: Unicode Standard, Section 3.12, "Conjoining Jamo Behavior"

3. **Store Record**: For each code point, store its various attributes like name, general category, canonical combining class, and so on.

    - **Reference**: Unicode Standard, Section 4.1, "Unicode Character Database"

4. **Process Decompositions**: For each code point, process its canonical and compatibility decompositions recursively.

    - **Reference**: Unicode Standard, Section 3.7, "Decomposition"

5. **Generate Character Classes**: Generate character classes for characters with no canonical or compatibility decomposition, grouped by their canonical combining class.

    - **Reference**: Unicode Standard, Section 3.6, "Combining Characters"


#### Main Loop

2. **Start Main Loop**: Loop through the entire input string.

    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

#### Case 1: Characters with No Canonical Decomposition

3. **Check for Characters with No Canonical Decomposition**: For each code point, check if it has a Canonical Combining Class (CCC) but no canonical decomposition.

    - **Action**: If the CCC is zero, go to the `starter` label. If the CCC is non-zero, go to the `single` label.
  
    - **Reference**: Unicode Standard, Section 3.6, "Combining Characters"

#### Case 2: Characters with Canonical Decomposition

4. **Check for Characters with Canonical Decomposition**: For each code point, check if it has a canonical decomposition.

    - **Action**: Depending on the decomposition and CCCs, go to one of the following labels: `starter`, `single`, `starter_then_non_starter`, or `complex`.
  
    - **Reference**: Unicode Standard, Section 3.7, "Decomposition"

#### Case 3: Complex Cases

5. **Handle Complex Cases**: For characters that have complex canonical decompositions involving multiple code points with different CCCs.

    - **Action**: Go to the `complex` label and handle the decomposition accordingly.
  
    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

#### Case 4: Starter Followed by Non-Starter

6. **Handle Starter Followed by Non-Starter**: For sequences where a starter is immediately followed by one or more non-starters.

    - **Action**: Go to the `starter_then_non_starter` label and handle the sequence accordingly.
  
    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

#### Finalization

7. **End of String**: Once the end of the string is reached, finalize the output.

    - **Reference**: Unicode Standard, Section 3.11, "Normalization Forms"

#### Performance Optimization

- The use of `goto` labels and pre-computed arrays for code points, lengths, and CCCs is aimed at optimizing performance.
  
- The use of re2c for generating the state machine ensures that the normalization process is highly efficient.


