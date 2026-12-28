# Yorùbá Word Processing Toolkit

A Python package for preprocessing Yorùbá text, generating syllables
from Yorùbá words,  and checking whether a given string satisfies 
the basic structural requirements of a Yorùbá word.

The package provides three interconnected modules:

1. `formattex.py`
2. `yorusyllabifier.py`
3. `checkifyorubaword.py`

## Features

- Preprocessing and normalisation of Yorùbá text.
- Handling Yorùbá-specific characters during text processing.
- Syllabification of Yorùbá words.
- Identification of strings that cannot be syllabified.
- Preliminary validation of Yorùbá word structures.
- Modular design for integration into other Python projects.

## Package Structure

The package is organised as follows:

    yoruba_utilities/
    |
    |-- pyproject.toml
    |-- README.md
    |-- LICENSE
    |
    |-- /yoruba_utilities/
    |   |-- __init__.py
    |   |-- formattex.py
    |   |-- yorusyllabifier.py
    |   |-- checkifyorubaword.py
    |
    |-- tests/
        |-- test_formattex.py
        |-- test_yorusyllabifier.py
        |-- test_checkifyorubaword.py

## Module Descriptions

### 1. formattex.py

This module provides utility functions for preprocessing Yorùbá text.
It takes the original text in the character set used in Yorùbá language and represent it in a modified character set.
It also converts back to the original character set at the point of output.

It ensures that Yorùbá characters are appropriately handled before further linguistic processing.
Characters with multiple underlying representations but a single visual appearance are collapsed 
single standard representation respectively.

The module supports the `yorusyllabifier` module by preparing input strings for syllabification.

**Primary responsibility:**

Preprocessing Yorùbá text for consistent character handling.

### 2. yorusyllabifier.py

This module implements Yorùbá word syllabification.

It uses preprocessing functionality provided by `formattex.py`.

Given a Yorùbá word, the module attempts to identify
the syllables composing the word.

If the input cannot be syllabified according to the
implemented rules, the module returns the original
word prefixed with the `#` symbol.

**Expected behaviour:**

    Input:  Yorùbá word

    Output: Constituent syllables as a list of string(s) all in lowercase.

    OR

    Output: #original_word also as a singleton list

The `#` prefix indicates that the input could not be successfully syllabified.

**Primary responsibility:**

Rule-based syllabification of Yorùbá words.  
It implemented rules at the following levels:
Orthographic rules: To determine whether a word uses the appropriate Yorùbá characters and diacritics.
Graphotactic rules: To determine whether sequences of written characters are permissible.
Phonotactic rules: To model permissible sound patterns.

### 3. checkifyorubaword.py

This module performs preliminary validation of a
string to determine whether it satisfies the minimum
structural requirements of a Yorùbá word.

checkifyorubaword module checks whether a string has
characteristics that make it structurally plausible as a Yorùbá word.
It does not establish that the string is an actual Yorùbá word.

It uses the syllabification functionality provided
by `yorusyllabifier.py`.

The validation is based on linguistic and structural
rules rather than dictionary or lexicon lookup.

**Important limitation:**

A string that passes validation is not necessarily an existing Yorùbá word.

The module only determines whether the string meets
the basic requirements implemented by the package.

**Primary responsibility:**

Preliminary structural validation of Yorùbá words. The validation returns a boolean value, True or False
which can be saved into a variable and printed out.

## Module Dependencies

The three modules work together as follows:

    formattex.py
         |
         v
    yorusyllabifier.py
         |
         v
    checkifyorubaword.py

The dependency relationship is:

- `yorusyllabifier` uses `formattex`.
- `checkifyorubaword` uses `yorusyllabifier`.
- `yorusyllabifier` can also be used independently
  for syllabification.

## Installation

### Requirements

- >= Python 3.7
- Any additional dependencies listed in `pyproject.toml`

### Install from source

Clone the repository:

    git clone https://github.com/sobusola/Yoruba-NLP-Utilities

Navigate to the project directory:

    cd yoruba_utilities

Install the package:

    pip install .

For editable installation during development:

    pip install -e .

## Usage

The examples below illustrate the intended usage.

Replace the placeholder function names with the actual
function names implemented in your modules.

### Example 1: Preprocessing Yorùbá Text

```python
from yoruba_utilities.formattex import formatin, informat, formatout, outformat

text = "Àwọn ọmọ"

preprocessed_text = formatin(text)

print(processed_text)

postprocessed_text = formatout(preprocessed_text)
```

The preprocessing function prepares the input for
subsequent Yorùbá text processing operations. Note that informat is similar
to formatin and can be used instead. Similarly, outformat is similar to formatout.

### Example 2: Yorùbá Word Syllabification

```python
from yoruba_utilities.yorusyllabifier import syllabifier

word = "àkàrà"

result = syllabifier(word)

print(result)
```

The function returns the syllables composing the
input word.

If syllabification fails, the original word is
returned with the `#` prefix.

### Example 3: Preliminary Yorùbá Word Validation

```python
from yoruba_utilities.checkifyorubaword import check_word

word = "àkàrà"

result = check_word(word)

print(result)
```

The function checks whether the supplied string satisfies the 
minimum structural requirements implemented for Yorùbá words.
It does not validate that the word is a dictionary or meaningful word.

The validation does not involve dictionary lookup.


## Applications

This package may be useful for:

- Yorùbá natural language processing.
- Yorùbá text preprocessing.
- Rule-based Yorùbá syllabification.
- Preliminary word-form validation.
- Linguistic research.
- Educational applications.
- Development of Yorùbá language processing systems.

## Limitations

1. The package does not establish whether a word
   exists in a Yorùbá dictionary.

2. The word-validation functionality only checks
   the minimum structural requirements implemented
   in the package.

3. Syllabification is limited to the linguistic
   rules supported by the implementation.

4. Strings that cannot be syllabified are marked
   using the `#` prefix.

5. Passing structural validation does not guarantee
   that a string is a meaningful Yorùbá word.

## Testing

Tests can be organised in the `tests` directory.

If pytest is used, run:

    python -m pytest

Tests should cover:

- Yorùbá character preprocessing.
- Valid syllable structures.
- Unsupported syllable structures.
- Handling of malformed inputs.
- Preliminary word validation.
- Edge cases involving Yorùbá-specific characters.

## Contributing

Contributions, suggestions and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Add or update relevant tests.
5. Submit a pull request.

## Author

**Name:**  ASAHIAH Franklin Oladiipo

**Institution:** Department of Intelligent Systems Engineering, Obafemi Awolowo University, Ile-Ife, Nigeria

**Email:** fasahiah@gmail.com

## Licence

This project is distributed under the
[MIT] licence.

See the LICENSE file for details.

## Citation

If you use this package in academic research,
please cite it as follows:

[Asahiah Franklin Oladiipo. (2026). Yorùbá Word Processing Toolkit: A Python Package for Yorùbá Text Preprocessing, Syllabification and Preliminary Word Validation.]
or 
[Kumolalo, F. O., Adagunodo, E. R., & Odejobi, O. A. (2010). Development of a syllabicator for Yorùbá language. Proceedings of OAU TekConf, 47-51.]
[Repository URL](The syllabifier code is available at https://github.com/sobusola/Yoruba-Syllabifier)

## Acknowledgements
The Syllabicator-for-Yoruba-Language was  first developed as a Java package. This package is a Python version  updated twice.
[The first version of the syllabifier was first presented in the paper: Kumolalo, F. O., Adagunodo, E. R., & Odejobi, O. A. (2010). Development of a syllabicator for Yorùbá language. Proceedings of OAU TekConf, 47-51.](https://www.researchgate.net/profile/Franklin-Asahiah/publication/321184495_Development_of_a_Syllabicator_for_Yoruba_Language/links/5a14050b0f7e9b1e5730af94/Development-of-a-Syllabicator-for-Yoruba-Language.pdf)
