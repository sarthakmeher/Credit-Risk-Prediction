
# 💳 Credit Risk Prediction System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Machine-Learning-orange?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Model-Extra%20Trees-green" />
  <img src="https://img.shields.io/badge/Framework-Streamlit-red?logo=streamlit" />
</p>

<p align="center">
  A Machine Learning-based application for predicting credit risk using applicant financial information.
</p>

---

## 📌 Project Overview

Credit Risk Prediction is a machine learning project that evaluates applicant information and predicts whether an applicant represents **Good or Bad credit risk**.

The project uses the German Credit Dataset and an **Extra Trees Classifier** to develop a predictive model. An interactive Streamlit application allows users to enter applicant details and receive predictions.

## ✨ Features

- 💳 Credit risk classification using machine learning.
- 🌳 Extra Trees Classifier for prediction.
- 🧹 Data preprocessing and categorical encoding.
- 🤖 Saved machine learning model for predictions.
- 🌐 Interactive Streamlit web application.
- 📊 Applicant financial information analysis.
- ⚡ Instant Good or Bad credit risk predictions.

## 🧠 Machine Learning Model

**Algorithm:** Extra Trees Classifier

**Saved Model:** `best_extra_trees_model.pkl`

The trained model is loaded using Joblib and used to predict credit risk for new applicant records.

## 📂 Dataset

**Dataset:** German Credit Dataset

**File:** `german_credit_data.csv`

The dataset contains approximately 1,000 applicant records.

| Feature | Description |
|---|---|
| Age | Applicant's age |
| Sex | Applicant's gender |
| Job | Job category |
| Housing | Housing status |
| Saving accounts | Savings account category |
| Checking account | Checking account category |
| Credit amount | Requested credit amount |
| Duration | Loan duration |
| Purpose | Purpose of the loan |
| Risk | Credit risk label |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Programming language |
| 🐼 Pandas | Data manipulation |
| 🔢 NumPy | Numerical operations |
| 🤖 Scikit-learn | Machine learning |
| 🌳 Extra Trees | Classification algorithm |
| 📦 Joblib | Model serialization |
| 🌐 Streamlit | Web application |
| 📓 Jupyter Notebook | Data analysis and experimentation |
| 📊 Matplotlib & Seaborn | Data visualization |

## 📁 Project Structure

```text
Credit-Risk-Prediction/
│
├── 📄 app.py
├── 📓 analysis.ipynb
├── 📊 german_credit_data.csv
│
├── 🤖 best_extra_trees_model.pkl
│
├── 📦 Sex_label_encoder.pkl
├── 📦 Housing_label_encoder.pkl
├── 📦 Saving accounts_label_encoder.pkl
├── 📦 Checking account_label_encoder.pkl
├── 📦 Risk_label_encoder.pkl
│
├── 📄 requirements.txt
└── 📘 README.md
```

## ⚙️ Application Workflow

```text
📊 German Credit Dataset
          ↓
🧹 Data Preprocessing
          ↓
🔄 Categorical Encoding
          ↓
🌳 Extra Trees Classifier
          ↓
💾 Save Trained Model
          ↓
🌐 Streamlit Application
          ↓
💳 Credit Risk Prediction
          ↓
✅ Good Risk / ❌ Bad Risk
```

## 🚀 Installation and Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/sarthakmeher/Credit-Risk-Prediction.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd Credit-Risk-Prediction
```

### 3️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Run the Application

```bash
streamlit run app.py
```

🎉 The application will open in your default web browser.

## 📈 Prediction Output

The application accepts applicant information such as:

- 👤 Age and gender
- 💼 Job category
- 🏠 Housing status
- 💰 Savings and checking account information
- 💳 Credit amount
- 📅 Loan duration

The model generates one of two predictions:

- ✅ **Good:** Predicted credit risk is Good.
- ⚠️ **Bad:** Predicted credit risk is Bad.

## 🎯 Learning Outcomes

- 📊 Exploratory Data Analysis (EDA).
- 🧹 Data cleaning and preprocessing.
- 🔄 Categorical feature encoding.
- 🤖 Machine learning model development.
- 🌳 Classification using Extra Trees.
- 📦 Model serialization using Joblib.
- 🌐 Deployment of an ML model through Streamlit.

## 🔮 Future Improvements

- 📊 Compare multiple classification algorithms.
- 🎯 Improve model performance through hyperparameter tuning.
- 📈 Add model evaluation metrics.
- 🔍 Integrate explainable AI techniques.
- 📉 Display prediction probabilities.
- 🎨 Improve the Streamlit interface.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. Predictions should not be used as the sole basis for actual financial or lending decisions.

## 👨‍💻 Author

**Sarthak Meher**

🔗 GitHub: [github.com/sarthakmeher](https://github.com/sarthakmeher)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>
