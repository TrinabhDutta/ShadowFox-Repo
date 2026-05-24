# Autocorrect Keyboard System

An intelligent autocorrect keyboard system developed using Python and the SpellChecker library. The project detects misspelled words and automatically suggests corrections in real time to improve typing accuracy and user experience.

---

## Features

* Detects misspelled words
* Suggests correct words automatically
* Real-time autocorrection
* Lightweight and beginner-friendly
* Works in Jupyter Notebook and Python IDEs

---

## Technologies Used

* Python
* PySpellChecker Library
* Jupyter Notebook

---

## Project Objective

The objective of this project is to develop an autocorrect keyboard system that identifies spelling mistakes in user input and automatically corrects them using Python.

This helps improve text input accuracy and reduces manual correction effort.

---

## How to Run

### In Jupyter Notebook

Run:

```python
!pip install pyspellchecker
```

Then execute all notebook cells.

### In Python Terminal

```bash
python autocorrect.py
```

---

## Python Code

```python
from spellchecker import SpellChecker

# Initialize spell checker
spell = SpellChecker()

# Take input
text = input("Enter a sentence: ")

# Split words
words = text.split()

corrected_words = []

print("\nMisspelled Words and Suggestions:\n")

for word in words:

    clean_word = word.lower()

    # Check spelling
    if clean_word not in spell:

        # Get correction
        correction = spell.correction(clean_word)

        print(f"{word} ---> {correction}")

        corrected_words.append(correction)

    else:
        corrected_words.append(word)

# Final corrected sentence
corrected_sentence = " ".join(corrected_words)

print("\nCorrected Sentence:")
print(corrected_sentence)
```

---

## Example

### Input

```text
I wnat to lern pythn programing
```

### Output

```text
wnat ---> want
lern ---> learn
pythn ---> python
programing ---> programming

Corrected Sentence:
I want to learn python programming
```

---

## System Workflow

```text
User Input
    ↓
Text Processing
    ↓
SpellChecker Detection
    ↓
Correction Suggestions
    ↓
Autocorrect Output
```

---

## Applications

* Smart keyboards
* Chat applications
* Text editors
* Email correction systems
* AI typing assistants

---

## Future Enhancements

* Next-word prediction
* AI/NLP-based contextual correction
* Voice typing integration
* Multilingual support
* Deep learning language models

---

## Expected Outcome

The system improves typing accuracy by automatically detecting and correcting spelling mistakes in real time, thereby enhancing the overall user typing experience.

---

## Author

Trinabh Dutta

---

## License

This project is licensed under the MIT License.
