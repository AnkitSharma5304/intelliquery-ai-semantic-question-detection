# 🤖 IntelliQuery AI — Semantic Duplicate Question Detection using Advanced NLP & Machine Learning

IntelliQuery AI is an advanced Natural Language Processing (NLP) and Machine Learning project designed to identify semantically similar or duplicate questions. The system analyzes pairs of questions and predicts whether they convey the same intent, even if written differently.

This project leverages the publicly available **Quora Question Pairs Dataset** containing more than **400,000 real-world question pairs** to build an intelligent semantic similarity detection pipeline.

---

## 📌 Problem Statement

Online discussion platforms frequently encounter duplicate or semantically identical questions written in different forms. Detecting such duplicate queries is essential for:

* Improving search efficiency
* Reducing redundant content
* Enhancing user experience
* Organizing knowledge repositories

### Example:

* “What is the most populous state in the USA?”
* “Which state in the United States has the highest population?”

Although structurally different, both questions express the same semantic meaning.

The objective of this project is to build an AI-powered system capable of automatically detecting such semantic similarities using NLP and Machine Learning techniques.

---

## 📁 Dataset Overview

* **Dataset Source:** Quora Question Pairs Dataset
* **Dataset Size:** 400,000+ question pairs
* **Task Type:** Binary Classification

### Dataset Features

* `id` → Unique identifier for each question pair
* `qid1`, `qid2` → Unique question identifiers
* `question1`, `question2` → Input question pairs
* `is_duplicate` → Target label (1 = duplicate, 0 = non-duplicate)

---

## ⚙️ System Architecture & Workflow

### 1️⃣ Data Preprocessing & Cleaning

* Handling missing and null values
* Lowercasing and normalization
* Punctuation removal
* Stopword removal
* Tokenization and stemming

---

### 2️⃣ Exploratory Data Analysis (EDA)

* Duplicate vs non-duplicate distribution analysis
* Question length distribution
* Common word frequency analysis
* Semantic pattern visualization

---

### 3️⃣ Feature Engineering

The project utilizes multiple NLP-based similarity features including:

* TF-IDF vectorization
* Word overlap ratio
* Cosine similarity
* Fuzzy string matching
* Length-based statistical features
* Embedding-based semantic representations

---

### 4️⃣ Machine Learning Models

Multiple supervised learning models were implemented and compared:

* Logistic Regression
* Random Forest Classifier
* XGBoost Classifier

---

### 5️⃣ Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Curve
* Confusion Matrix

---

## 🧠 Technologies & Libraries Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK
* SpaCy
* XGBoost
* Matplotlib
* Seaborn

---

## 📊 Results & Performance

✅ Achieved semantic duplicate detection accuracy of **79.2%**

✅ Successfully identified semantically equivalent questions despite structural differences

✅ Improved contextual similarity detection using NLP feature engineering techniques

---

## 🚀 Key Highlights

* End-to-end NLP pipeline implementation
* Semantic similarity analysis
* Advanced feature engineering
* Real-world dataset handling
* Machine Learning model comparison
* Text preprocessing and vectorization
* Classification model optimization

---

## 🔮 Future Improvements

* Deep Learning based Siamese Networks
* Transformer-based architectures (BERT)
* Real-time API deployment
* Streamlit web interface
* Multilingual semantic similarity detection

---

## 🙏 Acknowledgements

* Quora for providing the open-source dataset
* Kaggle community for dataset hosting and research discussions

---

## 👨‍💻 Author

### Ankit Sharma

B.Tech MnC (BTech. Mathematics and Computing)

Passionate about:

* Artificial Intelligence
* Machine Learning
* NLP
* Competitive Programming
* Full Stack Development

### Coding Profiles

* GitHub: https://github.com/AnkitSharma5304

---
# intelliquery-ai-semantic-question-detection
