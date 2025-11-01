# ML Pipelines for Supervised Learning -- Regression & Classification

This project demonstrates **end-to-end supervised machine learning pipelines** in Python, solving both a **regression task** and a **classification task** using real-world datasets. It showcases data preprocessing, model training, pipeline construction, and evaluation using proper metrics.

---

## 🎯 Project Overview

- **Goal:** Learn and apply supervised ML techniques for prediction tasks.
- **Tasks:**
    - Regression — predict numeric outcomes (Customer Attributes dataset).
    - Classification — predict binary outcomes (Sports Betting dataset).
- **Motivation:** Gain hands-on experience in choosing the right ML models, building pipelines, and interpreting results.

---

## 🛠️ Features

### 🔵 Regression Task — Customer Attributes Dataset

- **Target Variable:** Age (numeric)
- **Preprocessing:**
    - Imputation of missing values (`SimpleImputer`)
    - Scaling with `StandardScaler`
    - Encoding categorical variables (`OneHotEncoder`)
- **Models Implemented:**
    - Linear Regression
    - Random Forest Regressor
- **Evaluation Metrics:** Mean Squared Error (MSE), R²

### 🟢 Classification Task — Sports Betting Dataset

- **Target Variable:** Actual Winner (binary outcome)
- **Features:** Predicted Winner, Home Team, Away Team, betting odds, draw odds
- **Preprocessing:**
    - Handling categorical and numeric features with `ColumnTransformer`
    - Scaling & encoding pipelines
- **Models Implemented:**
    - Decision Tree Classifier
    - Logistic Regression
- **Evaluation Metrics:** Accuracy, Precision, Recall

---

## 🤖 Tech Stack

- **Language:** Python 3.x
- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn
- **Tools:** Jupyter Notebook

---

## 🚀 How to Run

git clone https://github.com/yourusername/supervised-ml-pipelines.git
cd supervised-ml-pipelines
pip install -r requirements.txt
jupyter notebook supervised_learning.ipynb


---

## 📊 Example Outputs

- Regression: Random Forest achieved lower MSE and higher R² than Linear Regression.
- Classification: Decision Tree and Logistic Regression were compared, with trade-offs in interpretability vs. accuracy.

---

## ✅ Skills Demonstrated

- Supervised learning (regression + classification)
- Data preprocessing (imputation, scaling, encoding)
- Pipeline building with `Pipeline` & `ColumnTransformer`
- Model evaluation with task-appropriate metrics
- Comparative analysis of multiple algorithms

---

## 📂 Project Structure

supervised-ml-pipelines/

├── supervised_learning.ipynb # main notebook

├── requirements.txt # dependencies

├── report.pdf # optional write-up

└── README.md # documentation
