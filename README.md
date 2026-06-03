# Twitter-Bot-Detection
 NLP-based Twitter bot detection using Logistic Regression | 74% accuracy | Python, Scikit-learn, Pandas
# 🤖 Twitter Bot Detection

> An NLP-based machine learning project to detect bot accounts on Twitter using Logistic Regression.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Accuracy](https://img.shields.io/badge/Accuracy-74%25-brightgreen?style=for-the-badge)

---

## 📌 Problem Statement

Social media platforms like Twitter are heavily polluted by bot accounts that spread misinformation, manipulate trends, and engage in spam. This project builds a machine learning model that can automatically classify a Twitter account as a **bot** or **genuine user** based on account behavior and tweet patterns.

---

## 🎯 Objective

- Detect bot accounts on Twitter using NLP and machine learning
- Build a clean, interactive interface for prediction using Tkinter
- Achieve reliable classification accuracy on real-world data

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML Model | Logistic Regression (Scikit-learn) |
| Data Processing | Pandas, NumPy |
| NLP | Scikit-learn (TF-IDF / text features) |
| Visualization | Matplotlib |
| GUI | Tkinter |

---

## 📊 Dataset

- Source: [Kaggle / Twitter Bot Dataset — add your source here]
- Features used: tweet content, follower/following ratio, account age, tweet frequency, verified status, etc.

---

## ⚙️ Approach

1. **Data Collection & Loading** — Loaded dataset using Pandas
2. **Exploratory Data Analysis (EDA)** — Visualized class distribution, feature correlations
3. **Preprocessing** — Handled missing values, encoded categorical features, applied TF-IDF on text
4. **Feature Engineering** — Extracted behavioral and NLP-based features from account/tweet data
5. **Model Training** — Trained Logistic Regression classifier using Scikit-learn
6. **Evaluation** — Evaluated using accuracy, precision, recall, F1-score, and confusion matrix
7. **GUI** — Built an interactive Tkinter desktop app for prediction

---

## 📈 Results

| Metric | Score |
|---|---|
| Accuracy | **74%** |
| Model | Logistic Regression |
| Team Size | 4 members |

---

## 🗂️ Project Structure

```
twitter-bot-detection/
│
├── data/
│   └── twitter_bot_dataset.csv      # Dataset (or link below)
│
├── notebooks/
│   └── twitter_bot_detection.ipynb  # Main Jupyter/Colab notebook
│
├── src/
│   ├── preprocess.py                # Data preprocessing
│   ├── model.py                     # Model training and evaluation
│   └── app.py                       # Tkinter GUI app
│
├── outputs/
│   └── confusion_matrix.png         # Result visualizations
│
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run

**Step 1 — Clone the repo**
```bash
git clone https://github.com/PamuSaiGautham/twitter-bot-detection.git
cd twitter-bot-detection
```

**Step 2 — Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 3 — Run the app**
```bash
python src/app.py
```

---

## 📦 Requirements

```
pandas
numpy
scikit-learn
matplotlib
tkinter
```

---

## 👥 Team

Built as a 4-person collaborative academic project.

---

## 📬 Contact

**Sai Gautham Pamu**
📧 saigauthampamu@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/pamu-sai-gautham-406527277)
🐙 [GitHub](https://github.com/PamuSaiGautham)

