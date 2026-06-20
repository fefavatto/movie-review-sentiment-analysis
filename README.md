# Movie Review Sentiment Analysis

## Project Description

This project was developed as part of the TripleTen Data Science program.

Film Junky Union, a community for classic movie enthusiasts, aims to build a system capable of automatically detecting negative movie reviews. Using a labeled IMDB review dataset, machine learning models were trained to classify reviews as positive or negative.

The project focuses on Natural Language Processing (NLP), text preprocessing, feature extraction, and sentiment classification.

---

## Objective

Develop a sentiment analysis model capable of classifying movie reviews as positive or negative while achieving an F1-score of at least 0.85.

---

## Dataset

The dataset contains movie reviews collected from IMDB.

### Features

- `review` — review text
- `ds_part` — dataset split (train/test)

### Target Variable

- `pos`
  - 1 = Positive review
  - 0 = Negative review

---

## Machine Learning Workflow

### 1. Data Preparation

- Data loading and inspection
- Missing value verification
- Class balance analysis

### 2. Text Preprocessing

- Text cleaning
- Lowercasing
- Tokenization
- Stopword removal
- Text normalization

### 3. Feature Extraction

Text features were transformed into numerical representations using techniques such as:

- Bag of Words
- TF-IDF

### 4. Model Training

Multiple machine learning models were trained and compared, including:

- Logistic Regression
- Random Forest
- Gradient Boosting

### 5. Model Evaluation

Models were evaluated using:

- F1-score
- Accuracy
- Classification metrics

### 6. Custom Review Testing

Custom-written reviews were classified using all trained models to evaluate real-world performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- NLTK
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure

```text
movie-review-sentiment-analysis/
│
├── data/
│   └── imdb_reviews.tsv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── README.md
└── requirements.txt
```

---

## Skills Demonstrated

- Natural Language Processing (NLP)
- Sentiment Analysis
- Text Classification
- TF-IDF Vectorization
- Feature Engineering
- Machine Learning
- Model Evaluation
- F1-Score Optimization

---

## Business Value

The resulting sentiment analysis model helps automatically categorize movie reviews, improving content moderation, recommendation systems, and user experience within the Film Junky Union platform.