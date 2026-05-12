# Healthcare Premium Prediction Using Machine Learning

## Project Overview
This project is a Machine Learning based healthcare insurance premium prediction system developed using Python and Streamlit. The application predicts the estimated health insurance premium cost based on user information such as age, BMI category, smoking habits, medical history, income, insurance plan, and other demographic details.

The primary goal of this project is to demonstrate how regression-based machine learning models can be applied in the healthcare and insurance domain to estimate premium costs accurately and efficiently. The application provides an interactive user interface where users can input their details and instantly receive a predicted insurance cost.

The project includes complete data preprocessing, feature engineering, scaling, model loading, and prediction pipelines integrated into a Streamlit web application. The prediction workflow dynamically selects different trained models based on the user’s age group to improve prediction accuracy.

---

## Features
- Interactive Streamlit-based web application
- Real-time healthcare premium prediction
- Handles categorical and numerical inputs
- Risk score calculation based on medical history
- Feature scaling and preprocessing pipeline
- Separate prediction models for young and older age groups
- User-friendly interface for easy prediction

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Streamlit

---

## Input Parameters
The model predicts insurance cost using:
- Age
- Number of Dependants
- Income in Lakhs
- Genetical Risk
- Insurance Plan
- Employment Status
- Gender
- Marital Status
- BMI Category
- Smoking Status
- Region
- Medical History

---

## Project Structure

```text
Healthcare-Premium-Prediction-Using-Machine-Learning/
│
├── main.py
├── prediction_helper.py
├── artifacts/
│   ├── model_rest.joblib
│   ├── model_young.joblib
│   ├── scaler_rest.joblib
│   └── scaler_young.joblib
│
├── requirements.txt
└── README.md
```

---

## How It Works
1. User enters healthcare and personal details.
2. Input data is preprocessed and encoded.
3. Medical history is converted into a normalized risk score.
4. Features are scaled using pretrained scalers.
5. Based on the age group, the appropriate ML model is selected.
6. The model predicts the estimated healthcare insurance premium.

---

## Running the Project

### Clone the Repository
```bash
git clone https://github.com/Levin-NappingCatster/Healthcare-Premium-Prediction-Using-Machine-Learning.git
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Run the Streamlit App
```bash
streamlit run main.py
```

---

## Future Improvements
- Deploy the application on cloud platforms
- Improve model accuracy with advanced algorithms
- Add more healthcare-related features
- Integrate database support
- Build REST API support for external integration

---

## Author
**Levinjoe M C K**  
Mechanical Engineer | Data Analytics & Machine Learning Enthusiast

---

## Repository
https://github.com/Levin-NappingCatster/Healthcare-Premium-Prediction-Using-Machine-Learning
