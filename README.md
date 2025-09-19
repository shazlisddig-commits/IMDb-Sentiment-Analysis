# 🎬 IMDb Movie Reviews Sentiment Analysis  

## 📌 Project Overview  
This project analyzes **50,000 IMDb movie reviews** to classify them as **Positive** or **Negative** using **Natural Language Processing (NLP)** and **Machine Learning**.  
We built a pipeline with **TF-IDF + Logistic Regression**, achieving high accuracy (~89%).  

---

## 🚀 Project Steps  
1. **Data Cleaning & Preprocessing**  
   - Removed HTML tags, punctuation, and stopwords.  
   - Converted all text to lowercase.  
   - Tokenized reviews for analysis.  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution of positive vs. negative reviews.  
   - Review length analysis.  
   - Most frequent positive and negative words.  

3. **Machine Learning Pipeline**  
   - Converted text into numerical features using **TF-IDF Vectorizer**.  
   - Trained a **Logistic Regression model**.  

4. **Model Evaluation**  
   - Accuracy: ~**89%**  
   - Precision, Recall, F1-score from classification report.  
   - Confusion matrix to visualize results.  

---

## 📊 Results  
- ✅ **Accuracy:** ~89%  
- 🔑 **Top Positive Words:** `excellent, amazing, best, wonderful`  
- ❌ **Top Negative Words:** `worst, boring, bad, terrible`  

---

## 🛠️ Tech Stack  
- **Python**  
- **Pandas** – Data manipulation  
- **Scikit-Learn** – ML pipeline (TF-IDF + Logistic Regression)  
- **NLTK** – Text preprocessing  
- **Matplotlib / Seaborn** – Visualizations  

---

## 📂 Repository Structure  
