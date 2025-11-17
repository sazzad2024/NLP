# NLP Exploratory Data Analysis

A comprehensive Jupyter notebook for performing exploratory data analysis on text data, specifically Yelp restaurant reviews.

## Overview

This project demonstrates various NLP techniques for analyzing text data, including:
- Text preprocessing and cleaning
- Sentiment analysis using VADER
- Topic modeling with Latent Dirichlet Allocation (LDA)
- Word frequency analysis and visualization
- N-gram analysis (bigrams and trigrams)
- Interactive topic visualization with pyLDAvis

## Dataset

Uses the **Yelp Review Full** dataset from Hugging Face, which contains:
- 5,000 training reviews
- 5,000 test reviews
- Binary sentiment labels (positive/negative)

## Features

### 1. Text Preprocessing
- Lowercasing
- Special character removal
- Stop word removal
- Tokenization
- Lemmatization

### 2. Exploratory Analysis
- Text length and word count statistics
- Label distribution visualization
- Word clouds for positive/negative reviews

### 3. Sentiment Analysis
- VADER sentiment scoring
- Sentiment distribution by label
- Comparative sentiment analysis

### 4. Topic Modeling
- LDA topic extraction (5 topics)
- Interactive topic visualization
- Topic-word distribution analysis

### 5. N-gram Analysis
- Most frequent bigrams
- Most frequent trigrams

## Requirements

### Python Packages
```
pandas
matplotlib
seaborn
nltk
wordcloud
scikit-learn
vaderSentiment
datasets
spacy
gensim
pyLDAvis
google-generativeai
ipykernel
jupyter
```

### NLTK Data
The notebook automatically downloads required NLTK resources:
- `punkt` - Tokenizer
- `punkt_tab` - Tokenizer data
- `stopwords` - Stop word lists
- `wordnet` - Lemmatizer

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/sazzad2024/NLP.git
   cd NLP
   ```

2. **Create virtual environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate virtual environment**
   - Windows: `.venv\Scripts\Activate.ps1`
   - Mac/Linux: `source .venv/bin/activate`

4. **Install dependencies**
   ```bash
   pip install pandas matplotlib seaborn nltk wordcloud scikit-learn vaderSentiment datasets spacy gensim pyLDAvis google-generativeai ipykernel jupyter
   ```

5. **Download NLTK data** (if not auto-downloaded)
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('punkt_tab')
   nltk.download('stopwords')
   nltk.download('wordnet')
   ```

6. **Register Jupyter kernel** (optional)
   ```bash
   python -m ipykernel install --user --name nlp-venv --display-name "Python (.venv)"
   ```

## Usage

1. **Open Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
   Or use Jupyter Lab:
   ```bash
   jupyter lab
   ```

2. **Open `EDA_nlp.ipynb`**

3. **Select the correct kernel** (if using virtual environment)

4. **Run cells sequentially** or use "Run All"

## Project Structure

```
NLP/
├── EDA_nlp.ipynb          # Main analysis notebook
├── .venv/                 # Virtual environment (not tracked)
├── .gitignore             # Git ignore file
└── README.md              # This file
```

## Key Sections in Notebook

1. **Data Loading** - Loads Yelp dataset from Hugging Face
2. **Basic Exploration** - Text statistics and label distribution
3. **Text Preprocessing** - Cleaning and normalization
4. **Word Frequency Analysis** - Most common words by label
5. **Sentiment Analysis** - VADER sentiment scoring
6. **N-gram Analysis** - Bigrams and trigrams
7. **Topic Modeling** - LDA topic extraction and visualization

## Notes

- The dataset is automatically downloaded from Hugging Face on first run
- Some cells may take time to execute (especially topic modeling)
- Ensure you have sufficient memory for large datasets

## License

This project is for educational purposes.

## Author

sazzad2024

