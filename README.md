# 📧 Email Spam Detection System

A Machine Learning-based web application that classifies emails as **Spam** or **Not Spam** in real time using **Natural Language Processing (NLP)** and **Machine Learning** techniques.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red?logo=streamlit)


---

## 🚀 Features

- 📩 Real-time email spam detection
- 🤖 Machine Learning-based prediction
- 🧹 NLP text preprocessing
- 🔍 TF-IDF feature extraction
- ⚡ Fast and accurate classification
- 💻 Interactive Streamlit web application

---

## 🛠️ Tech Stack

### Programming Language
- Python

### Machine Learning
- Scikit-learn
- Multinomial Naive Bayes

### NLP
- NLTK
- TF-IDF Vectorizer

### Web Framework
- Streamlit

### Libraries
- Pandas
- NumPy
- Pickle

### Tools
- Git
- GitHub
- VS Code

---

## 📂 Project Structure

```text
Email-Spam-Detection/
│── app.py
│── Email_Spam_Classifier.ipynb
│── model.pkl
│── vectorizer.pkl
│── requirements.txt
│── README.md
│── spam.csv
│── screenshots/
```

---

## ⚙️ How It Works

1. User enters the email message.
2. Text preprocessing is performed:
   - Convert to lowercase
   - Remove punctuation
   - Tokenization
   - Remove stopwords
   - Stemming
3. TF-IDF converts text into numerical vectors.
4. The trained **Multinomial Naive Bayes** model predicts whether the email is **Spam** or **Not Spam**.
5. The prediction is displayed instantly on the Streamlit interface.

---

## 🧠 Machine Learning Pipeline

- Data Collection
- Data Cleaning
- Text Preprocessing
- Feature Extraction (TF-IDF)
- Model Training
- Model Evaluation
- Real-Time Prediction

---

## 📊 Model Evaluation

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📥 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Email-Spam-Detection.git
```

### Go to the Project Directory

```bash
cd Email-Spam-Detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

## 📸 Screenshots

### Home Page

![Home](screenshots/home.png)

### Prediction Result

![Prediction](screenshots/prediction.png)

---

## 🎯 Future Enhancements

- Gmail API Integration
- Email Upload (.eml/.txt)
- Deep Learning (LSTM/BERT)
- Docker Support
- User Authentication
- Cloud Deployment
- Explainable AI
- Multi-language Spam Detection

---

## 📚 Skills Demonstrated

- Machine Learning
- Natural Language Processing
- Data Preprocessing
- Feature Engineering
- Text Classification
- Model Evaluation
- Python Development
- Streamlit Deployment

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository

2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 👨‍💻 Author

**Keshari Nandan**


---




