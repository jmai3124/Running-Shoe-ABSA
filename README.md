# Aspect-Based Sentiment Analysis of Running Shoe Reviews

Final project: finding **which shoe aspect** a review sentence talks about (fit, cushioning, stability, weight, durability, grip, price) and **whether the reviewer is positive or negative** about it, using Amazon running shoe reviews.

## Methods compared
1. Lexicon baseline (Hu & Liu, 2004)
2. TF-IDF + logistic regression / SVM
3. Fine-tuned BERT sentence-pair model (Sun et al., 2019), trained first on SemEval-2014
4. Zero-shot LLM

## Data
Raw data is **not** stored in this repo because the files are too large. To recreate it:
- Amazon Reviews 2023, `Clothing_Shoes_and_Jewelry` category: https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023
- SemEval-2014 Task 4: https://alt.qcri.org/semeval2014/task4/
- Hu & Liu Opinion Lexicon: https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html

`01_get_data` **streams** the Amazon files from Hugging Face line by line (no full download needed) and saves only the running shoe products and reviews to `data/`.

## Project structure
```
data/        downloaded and generated data (not uploaded to GitHub)
notebooks/
  01_get_data       stream Amazon data and filter to running shoes
  02_clean          clean review text (HTML, short reviews, duplicates, non-English)
  02b_sentences     split reviews into sentences (spaCy) and find common nouns for the ontology
  03_labels         hand-labeled test set and weak labels
  04_models         lexicon, TF-IDF, BERT, and zero-shot LLM models
  05_evaluate       metrics, error analysis, and per-shoe summaries
results/     tables and charts
```

## Setup
Built and tested with **Python 3.14** on macOS.

1. Install Python 3.14.
2. From the project folder, create a virtual environment and install the libraries:
   ```
   python3 -m venv .venv
   .venv/bin/python -m pip install --upgrade pip
   .venv/bin/python -m pip install ipykernel -r requirements.txt
   ```
3. Download the spaCy English model: `.venv/bin/python -m spacy download en_core_web_sm`
4. Run the notebooks in order.