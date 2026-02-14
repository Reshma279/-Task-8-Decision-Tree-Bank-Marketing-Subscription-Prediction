# 🌳 Bank Marketing Subscription Prediction using Decision Tree

## 📌 Project Overview
This project focuses on predicting whether a bank customer will subscribe to a **term deposit** using a **Decision Tree Classifier**.  
The model is built on the **Bank Marketing Dataset** and emphasizes both **prediction performance** and **business interpretability**.

---

## 🧰 Tools & Technologies
- Python  
- Pandas  
- Scikit-learn  
- Matplotlib / Graphviz   

---

## 📂 Dataset Information
- **Dataset:** Bank Marketing Dataset (Kaggle)
- **Total Records:** 11,162
- **Target Variable:** `deposit`
  - `yes` → Customer subscribed
  - `no` → Customer did not subscribe

---

## ⚙️ Project Workflow

### 1️⃣ Data Loading & Feature Analysis
- Loaded dataset using Pandas
- Identified features influencing customer subscription behavior such as:
  - Call duration
  - Previous campaign outcome
  - Housing loan status
  - Contact type
  - Customer balance

### 2️⃣ Data Cleaning
- Verified there are no missing values
- Replaced `"unknown"` values in categorical columns with the most frequent category
- Cleaned inconsistent text values using lowercase and trimming

### 3️⃣ Feature Encoding
- Applied **One-Hot Encoding** for categorical features
- Converted target variable (`deposit`) into numerical form:
  - `yes → 1`
  - `no → 0`

### 4️⃣ Train–Test Split
- Split the dataset into:
  - **80% training data**
  - **20% testing data**
- Used a fixed `random_state = 42` to ensure reproducibility

### 5️⃣ Model Training
- Trained a **Decision Tree Classifier**
- Limited tree depth (`max_depth = 4`) to reduce overfitting

### 6️⃣ Model Evaluation
- Evaluated performance using accuracy and classification metrics
- Compared training and testing accuracy to detect overfitting

---

## 📈 Model Performance

| Metric | Accuracy |
|------|----------|
| **Training Accuracy** | **79.61%** |
| **Testing Accuracy**  | **77.83%** |

### 🔍 Overfitting Analysis
- Training and testing accuracies are close
- Indicates **good generalization**
- No significant overfitting observed

---

## 🔑 Key Decision Tree Rules (Business Explanation)

### ✅ Rule 1
**If call duration is high (>300 seconds)**  
➡ Customer is **likely to subscribe**

📌 *Longer interactions indicate higher interest in the product.*

---

### ✅ Rule 2
**If previous campaign outcome = success**  
➡ **Very high chance of subscription**

📌 *Customers who responded positively earlier are more likely to subscribe again.*

---

### ✅ Rule 3
**If housing loan = yes AND call duration is short**  
➡ Customer is **unlikely to subscribe**

📌 *Existing financial commitments combined with low engagement reduce subscription probability.*

---

## 🧠 Key Insights
- Call duration is the most influential feature
- Decision Trees offer strong interpretability for business decisions
- Limiting tree depth helps prevent overfitting
- Extracted rules support targeted marketing strategies

---

## 📌 Conclusion
The Decision Tree model provides a balanced trade-off between accuracy and interpretability.  
With approximately **78% test accuracy**, it successfully captures customer subscription behavior while offering clear business insights.

---

## ▶️ How to Run the Project
1. Clone this repository  
2. Install required libraries  
   ```bash
   pip install pandas scikit-learn matplotlib
