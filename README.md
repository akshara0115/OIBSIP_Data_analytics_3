# OIBSIP_Data_analytics_3
# Sentiment Analysis 

## Project Overview
This project focuses on building a **Sentiment Analysis Model** to classify text reviews into **Positive, Negative, or Neutral** sentiments. The main objective is to analyze textual data and extract meaningful insights about customer opinions, public feedback, and social media trends using **Natural Language Processing (NLP)** and **Machine Learning** techniques.
The project performs complete text preprocessing, feature engineering, model training, evaluation, and visualization to understand sentiment patterns effectively.
## Objectives
- Analyze textual review data to identify sentiment polarity.
- Preprocess and clean raw text data using NLP techniques.
- Convert text into numerical features using **TF-IDF Vectorization**.
- Train and compare machine learning models for sentiment classification.
- Evaluate model performance using accuracy, classification reports, and confusion matrices.
- Visualize sentiment distribution and frequently used words through charts and word clouds.
## Technologies Used
- Pandas
- NumPy
- Matplotlib & Seaborn
- NLTK
- Scikit-learn
- WordCloud
- Joblib
## Project Workflow
### 1. Data Collection
The project uses text review datasets such as:
- `Twitter_Data.csv`
- `apps.csv`
- `user_reviews.csv`
### 2. Data Preprocessing
- Handling missing values
- Lowercasing text
- Removing punctuation, numbers, URLs, and special characters
- Removing stopwords
- Cleaning and preparing text for analysis
### 3. Feature Engineering
- Transforming text into numerical format using **TF-IDF (Term Frequency-Inverse Document Frequency)**
- Using unigram and bigram features to improve model performance
### 4. Machine Learning Models
Implemented and compared:
- **Multinomial Naive Bayes**
- **Support Vector Machine (SVM)**
### 5. Model Evaluation
Performance measured using:
- Accuracy Score
- Classification Report
- Confusion Matrix
### 6. Data Visualization
Generated visual outputs including:
- Sentiment distribution charts
- Word clouds for positive, negative, and neutral reviews
- Confusion matrix heatmap
### 7. Model Saving
The trained model and TF-IDF vectorizer are saved for future predictions:
- `sentiment_model.pkl`
- `tfidf_vectorizer.pkl`
## Results
The model successfully classifies user reviews into sentiment categories and provides meaningful insights into customer opinions. The SVM model achieved strong accuracy and better sentiment prediction performance.
## Key Learnings
- Natural Language Processing (NLP)
- Text preprocessing techniques
- Feature extraction using TF-IDF
- Supervised machine learning for text classification
- Model evaluation and comparison
- Data visualization and interpretation
