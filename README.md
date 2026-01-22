# Dark Patterns NLP Detection

Machine learning–based detection of **dark patterns** in e-commerce UX texts using NLP techniques.

This project focuses on automatically identifying deceptive UX practices (dark patterns) such as scarcity, urgency, social proof, and misdirection, based solely on textual content extracted from e-commerce websites.

---

## 📌 Project Goals

- Detect whether a given UX text contains a **dark pattern**
- Classify detected dark patterns into specific categories
- Analyze linguistic characteristics of deceptive UX copy
- Evaluate classical machine learning models for text classification

---

## 🧠 Scope

The project addresses two classification tasks:

1. **Binary classification**
   - Dark Pattern vs. Not Dark Pattern

2. **Multiclass classification**
   - Scarcity  
   - Urgency  
   - Social Proof  
   - Misdirection  
   - Obstruction  
   - Sneaking  
   - Forced Action  

---

## 📊 Dataset

- Source: Dark Patterns dataset (Mathur et al., 2019) + neutral UX texts
- Total samples: **2,356**
- Class balance: **50% Dark Patterns / 50% Non-Dark**
- Data type: Short UX texts extracted from e-commerce websites

Each sample includes:
- `page_id`
- `text`
- `label`
- `pattern_category`

---

## 🛠️ Methods

### Text Preprocessing
- Lowercasing
- Whitespace trimming
- Stop-word removal
- TF-IDF vectorization  
  - n-grams: (1, 2)  
  - max features: 5000  

### Models Tested
- Logistic Regression
- Support Vector Machine (Linear)
- Random Forest
- Naive Bayes
- Gradient Boosting

---

## 🏆 Results

### Binary Classification
- **Best model:** Logistic Regression
- **F1-score:** ~93.6%
- **ROC AUC:** ~97.6%

### Key Findings
- Dark patterns use distinctive language related to:
  - urgency ("hurry", "limited")
  - scarcity ("only", "left", "stock")
  - social proof ("people", "purchased")
- Classical ML models with TF-IDF perform surprisingly well
- Rare categories suffer from data imbalance


---

## 🚀 Possible Extensions

- Transformer-based models (BERT, RoBERTa)
- Multimodal analysis (text + UI visuals)
- Browser extension warning users about dark patterns
- Data augmentation for underrepresented categories

---

## ⚖️ Ethical Context

Dark patterns undermine user autonomy and informed consent.  
This project aims to support **ethical UX design** and increase transparency in digital products.

---

## 📄 License

This project is released under the MIT License.

---

## 👤 Author

Created as a UX + Data Science research project by Katarzyna Stępień, dataset from Kaggle: https://www.kaggle.com/datasets/krishuppal/dark-patterns/data
