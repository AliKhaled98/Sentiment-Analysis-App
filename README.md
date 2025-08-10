# Sentiment-Analysis-App
You can download the dataset and model files here:  
https://drive.google.com/drive/folders/1QaUHTI_phmYWbl3j4B9ga3a4BYds6zgs?usp=sharing  
  
This project is a sentiment analysis tool designed to classify the emotional tone of Twitter posts. It combines **rule-based natural language processing** with **state-of-the-art transformer models** to deliver accurate and explainable sentiment predictions.  
  
The goal is to take raw, messy Twitter data and transform it into **actionable insights** — determining whether the public opinion around a topic is **positive, negative, or neutral**. 

---

## 🚀 Features

- **Data Preprocessing**
  - Cleans raw tweets by removing URLs, mentions, hashtags, emojis, and punctuation.
  - Tokenizes and lemmatizes words for consistent NLP processing.
  
- **Exploratory Data Analysis**
  - Visualizes sentiment trends and word distributions.
  - Creates plots for polarity, subjectivity, and class distribution.

- **Sentiment Analysis Models**
  - **VADER**: A lexicon-based sentiment scoring method optimized for social media text.
  - **RoBERTa**: A transformer-based deep learning model (`cardiffnlp/twitter-roberta-base-sentiment`) fine-tuned for Twitter data.

- **Model Comparison**
  - Evaluate VADER and RoBERTa performance using accuracy, precision, recall, F1 score, and confusion matrices.

- **Reusable Model Pipeline**
  - Save and load trained transformer models for fast inference on new tweets.

- **Flask Web Interface**
  - Simple web app to input text and instantly see the sentiment prediction with confidence scores.
