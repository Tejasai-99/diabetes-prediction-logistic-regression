# Diabetes Prediction using Logistic Regression

## 📌 Project Overview

This project predicts whether a person has diabetes using the **Pima Indians Diabetes Dataset**.
A **Logistic Regression** machine learning model is used to classify whether the patient has diabetes or not.

## 📊 Dataset

The dataset used is the **Pima Indians Diabetes Dataset**.

Features in the dataset:

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

Target variable:

* **Outcome**

  * 0 → No Diabetes
  * 1 → Diabetes

## ⚙️ Technologies Used

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn

## 🚀 Machine Learning Workflow

1. Load dataset using pandas
2. Separate features and target variable
3. Split dataset into training and testing sets
4. Train Logistic Regression model
5. Predict results using test data
6. Evaluate model using accuracy score

## 📈 Model Performance

The Logistic Regression model achieved an accuracy of approximately:

**74%**

## 📂 Project Structure

```
diabetes-prediction-logistic-regression
│
├── diabetes.csv
├── diabetes_model.py
├── requirements.txt
└── README.md
```

## ▶️ How to Run the Project

Install required libraries:

```
pip install -r requirements.txt
```

Run the model:

```
python diabetes_model.py
```

## 📌 Future Improvements

* Feature scaling
* Hyperparameter tuning
* Try advanced models like Random Forest
* Add visualization graphs

## 👨‍💻 Author

Teja Sai
