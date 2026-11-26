# IMDb Movie Review Sentiment Analysis 🎬

## 📌 Project Overview
This project is a Machine Learning and Natural Language Processing (NLP) application that analyzes IMDb movie reviews and classifies them into two sentiment categories: **Positive** and **Negative**.

It uses a **Bidirectional Long Short-Term Memory (BiLSTM)** neural network to understand the context of review text and predict its sentiment. An interactive web interface built with Streamlit allows users to enter their own movie reviews and get instant predictions.

## 🎯 Objectives
- Analyze movie reviews using Natural Language Processing.
- Classify reviews as positive or negative.
- Apply deep learning techniques for sentiment classification.
- Build an interactive web application for real-time predictions.

## 📂 Dataset
- **Dataset:** IMDb Movie Reviews Dataset
- **Total Reviews:** 50,000
- **After removing duplicates:** 49,582 reviews
- **Classes:** Positive and Negative

## 🛠️ Technologies Used
- Python
- Natural Language Processing (NLP)
- TensorFlow / Keras
- Bidirectional LSTM (BiLSTM)
- TextVectorization
- Streamlit
- NumPy
- Pickle

## 🧠 Model Used
The project uses an **Embedding + Bidirectional LSTM** architecture.

- **TextVectorization:** Converts text reviews into numerical sequences.
- **Embedding Layer:** Converts words into dense vector representations.
- **Bidirectional LSTM:** Processes text in both forward and backward directions to capture contextual information.
- **Output Layer:** Predicts the sentiment as Positive or Negative.

## 📊 Model Performance
The model achieved a reported test accuracy of **86.59%**.

Evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🚀 Features
- Predicts sentiment from user-entered movie reviews.
- Classifies reviews as Positive or Negative.
- Provides an interactive Streamlit interface.
- Uses a trained deep learning model for predictions.

## 💻 How to Run the Project

### 1. Clone the Repository
```bash
git clone <your-repository-link>
cd <repository-folder>
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application
```bash
streamlit run app.py
```

### 4. Open in Browser
Open the local URL displayed in your terminal, usually:
```text
http://localhost:8501
```

## 📁 Project Structure
```text
IMDb-Sentiment-Analysis/
│
├── app.py
├── imdb_sentiment_model.keras
├── imdb_vectorizer (1).pkl
├── requirements.txt
├── README.md
└── .gitignore
```

## 🔮 Future Improvements
- Improve model accuracy through hyperparameter tuning.
- Extend sentiment classification to multiple sentiment categories.
- Deploy the application online.
- Improve the user interface and prediction visualization.

## 👨‍💻 Author
Developed as part of a Summer Training Programme on **Applied Deep Learning: From Theory to Real World** at the Central University of Haryana.
