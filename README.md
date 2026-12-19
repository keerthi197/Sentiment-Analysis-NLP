
Sentiment Analysis Through Text (NLP)

An end-to-end Natural Language Processing (NLP) machine learning project that classifies text sentiment by cleaning raw textual data, extracting linguistic features, and evaluating predictive classification models.

Overview

This project processes unstructured text datasets to automatically detect and categorize sentiment polarity. Built in Python using Google Colab, the pipeline handles text normalization, stopword removal, vectorization, and model performance evaluation.

Tech Stack & Libraries

• Language: Python 3
• NLP & Text Processing: NLTK (nltk.corpus), Regular Expressions (re), string
• Data Manipulation & Visualization: Pandas, NumPy, Matplotlib / Seaborn
• Machine Learning: Scikit-learn (TF-IDF / CountVectorizer, Classification Models, Evaluation Metrics)
• Environment: Google Colab (idp_sentiment.ipynb)

Key Features & Workflow

1. Data Cleaning & Preprocessing: Removed punctuation, special characters, numbers, and stopwords; applied lowercase normalization and tokenization using nltk and re.
2. Feature Engineering: Converted cleaned text tokens into numerical feature vectors using TF-IDF / Bag-of-Words representations to capture term importance.
3. Model Training & Optimization: Trained and compared supervised classification models while tuning feature extraction parameters to improve classification accuracy.
4. Performance Evaluation: Validated predictions using accuracy scores, confusion matrices, and precision/recall metrics, visualizing results with Matplotlib.
