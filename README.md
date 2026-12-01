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

Put the downloaded files in the `data/` folder.

## Project structure
```
data/        downloaded and generated data (not uploaded to GitHub)
notebooks/   01_get_data, 02_clean, 03_labels, 04_models, 05_evaluate
results/     tables and charts
```

## Setup
1. Install Python 3.11 or 3.12.
2. Create a virtual environment and install the libraries: `pip install -r requirements.txt`
3. Download the spaCy English model: `python -m spacy download en_core_web_sm`
4. Run the notebooks in order.
