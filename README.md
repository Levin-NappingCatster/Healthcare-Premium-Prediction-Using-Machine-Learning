# Healthcare Premium Prediction Using Machine Learning

An end-to-end Machine Learning project that predicts healthcare insurance premiums based on demographic, lifestyle, financial, and medical risk factors using multiple ML models and a Streamlit web application.

---

## 🚀 Project Overview

Healthcare insurance premiums vary significantly depending on several factors such as:

* Age
* Income
* BMI
* Smoking habits
* Medical history
* Genetic risk
* Insurance plan
* Employment status

This project leverages Machine Learning to estimate insurance costs accurately and provide a user-friendly prediction system through a Streamlit web app.

The application intelligently uses separate models for:

* Young individuals (Age ≤ 25)
* Adults (Age > 25)

to improve prediction accuracy.

---

## 🎯 Features

✅ End-to-End ML Model Building 
✅ Data Preprocessing & Feature Engineering
✅ Risk Score Normalization
✅ Multiple Trained ML Models
✅ Streamlit Interactive Web App
✅ Separate Models for Different Age Groups
✅ Model Serialization using Joblib
✅ Clean UI for Real-Time Predictions

---

## 🛠️ Tech Stack

### Programming & Libraries

* Python
* Pandas
* NumPy
* Scikit-Learn
* Joblib

### Visualization & App

* Streamlit

### ML Concepts Used

* Data Cleaning
* Feature Engineering
* One-Hot Encoding
* Feature Scaling
* Risk Normalization
* Model Training
* Error Analysis
* Model Serialization

---

## 📂 Project Structure

```bash
Healthcare-Premium-Prediction-Using-Machine-Learning/
│
├── artifacts/
│   ├── model_rest.joblib
│   ├── model_young.joblib
│   ├── scaler_rest.joblib
│   └── scaler_young.joblib
│
├── ml model training/
│   ├── data_segmentation.ipynb
│   ├── ml_premium_prediction.ipynb
│   ├── ml_premium_prediction_rest.ipynb
│   ├── ml_premium_prediction_rest_with_gr.ipynb
│   ├── ml_premium_prediction_young.ipynb
│   └── ml_premium_prediction_young_with_gr.ipynb
│
├── main.py
├── prediction_helper.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How It Works

### 1. User Inputs Data

The Streamlit application collects:

* Age
* Income
* Gender
* BMI Category
* Smoking Status
* Medical History
* Insurance Plan
* Genetic Risk
* Employment Status
* Region
* Dependants

---

### 2. Feature Engineering

The system:

* Encodes categorical variables
* Calculates normalized medical risk score
* Applies scaling transformations
* Prepares input features for prediction

---

### 3. Intelligent Model Selection

The project uses:

* `model_young.joblib` → for users aged 25 or below
* `model_rest.joblib` → for users above 25

This improves prediction performance across age groups.

---

### 4. Prediction Output

The final predicted healthcare premium is displayed instantly through the web application.

---

## 📊 Machine Learning Workflow

```text
Data Collection
       ↓
Data Cleaning
       ↓
Feature Engineering
       ↓
Data Segmentation
       ↓
Feature Scaling
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Model Serialization
       ↓
Streamlit Deployment
```

---

## ▶️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/Levin-NappingCatster/Healthcare-Premium-Prediction-Using-Machine-Learning.git
```

---

### 2. Navigate to Project

```bash
cd Healthcare-Premium-Prediction-Using-Machine-Learning
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Run Streamlit App

```bash
streamlit run main.py
```

---

## 💡 Sample Prediction Factors

The prediction model considers:

* High medical risks
* Smoking habits
* Obesity
* Dependants
* Income level
* Insurance plan type
* Genetic health risk

to estimate healthcare premium costs more accurately.

---

## 📈 Future Improvements

* Deploy on Streamlit Cloud / AWS / Azure
* Add Deep Learning models
* Improve model explainability using SHAP
* Add premium comparison dashboard
* Include real-time database integration
* Build REST API using FastAPI
* Add Docker support

---

## 🧠 Learning Outcomes

This project helped in understanding:

* Real-world ML workflows
* Data preprocessing techniques
* Risk-based feature engineering
* Model deployment
* Streamlit application development
* ML project structuring

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Fork the repository and create a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Levinjoe**
Mechanical Engineer | Data Analytics & ML Enthusiast

Passionate about AI, Machine Learning, Data Analytics, and Intelligent Systems.
