# AI-Powered Multilingual Language Translation System


## Project Overview
This project is an AI-based multilingual language translation system.
It automatically detects the input language, translates the text into
a selected target language, and generates voice output for the translated text.


## Problem Statement
Language barriers make communication difficult between people speaking
different languages. Manual translation is slow and not scalable.


## Objective
- Detect the input language automatically
- Translate text into multiple languages
- Generate voice output for translated text
- Provide an easy-to-use interface


## Model Used
- facebook/nllb-200-distilled-600M


## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- langdetect
- gTTS
- ipywidgets
- Jupyter Notebook


## Features
- Automatic language detection
- Supports multiple Indian and international languages
- High-quality neural machine translation
- Text-to-speech voice output
- Interactive UI using ipywidgets


## How to Run the Project
1. Install required libraries:

    pip install -r requirements.txt

2. Open the notebook:

    jupyter notebook "language Translation System.ipynb"

3. Run all cells and start translating


## Project Structure
Language-Translation-System/
├── language_translation.ipynb
├── requirements.txt
├── README.md
└── output.mp3


## Ethical Considerations
- Translations may not be 100% accurate
- User input is not stored
- Not recommended for legal or medical use without verification


