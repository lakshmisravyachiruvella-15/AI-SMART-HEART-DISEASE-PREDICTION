# AI-SMART-HEART-DISEASE-PREDICTION
# ❤️ AI Smart Heart Disease Prediction

An AI-powered Machine Learning project that predicts whether a person is at risk of heart disease based on clinical health parameters. This project uses the **Random Forest Classifier** with **Hyperparameter Tuning** to improve prediction accuracy and overall model performance.

---

## 📌 Project Overview

Heart disease is one of the leading causes of death worldwide. Early prediction can help healthcare professionals make better clinical decisions.

This project builds a machine learning model using the **Heart Disease Dataset** to classify whether a patient is likely to have heart disease.

The model is trained using the **Random Forest Algorithm**, and its performance is improved through **Hyperparameter Tuning**.

---

## 🚀 Features

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature selection
- Random Forest Classifier
- Hyperparameter Tuning
- Model evaluation
- Heart disease prediction

---

## 📂 Dataset

The dataset contains **303 patient records** with **14 attributes**.

### Features

| Feature | Description |
|----------|-------------|
| age | Age of the patient |
| sex | Gender (1 = Male, 0 = Female) |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| fbs | Fasting blood sugar |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise induced angina |
| oldpeak | ST depression |
| slope | Slope of peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia |
| target | Target Variable (1 = Heart Disease, 0 = No Heart Disease) |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Algorithm

### Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to produce better prediction accuracy and reduce overfitting.

Advantages:

- High Accuracy
- Handles Non-linear Data
- Reduces Overfitting
- Robust to Noise
- Feature Importance Analysis

---

## ⚙️ Hyperparameter Tuning

The Random Forest model was optimized using **GridSearchCV**.

### Tuned Parameters

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf
- max_features
- bootstrap

Hyperparameter tuning helps improve the model's predictive performance by selecting the best combination of parameters.

---

## 📊 Model Workflow

1. Load Dataset
2. Data Cleaning
3. Exploratory Data Analysis
4. Split Dataset into Training and Testing Sets
5. Train Random Forest Model
6. Perform Hyperparameter Tuning
7. Evaluate Model
8. Predict Heart Disease

---

## 📈 Evaluation Metrics

The model performance is evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1 Score
- Classification Report

---

## 📁 Project Structure

```
AI-SMART-HEART-DISEASE-PREDICTION/
│
├── heart.csv
├── Heart_Disease_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/AI-SMART-HEART-DISEASE-PREDICTION.git
```

Move into the project folder

```bash
cd AI-SMART-HEART-DISEASE-PREDICTION
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 📦 Required Libraries

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

Install using

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

---

## 🎯 Future Improvements

- Deploy using Flask or Streamlit
- Add real-time prediction interface
- Improve model accuracy with XGBoost and LightGBM
- Feature importance visualization
- Deploy on Render or Hugging Face Spaces

---

## 📷 Sample Workflow

```
Patient Data
      │
      ▼
Data Preprocessing
      │
      ▼
Random Forest Classifier
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Best Model
      │
      ▼
Heart Disease Prediction
```

---

## 📚 References

- Scikit-learn Documentation
- UCI Machine Learning Repository
- Kaggle Heart Disease Dataset

---

## 👨‍💻 Author

**Lakshmi Sravya Chiruvella**

GitHub: https://github.com/lakshmisravyachiruvella-15

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

```

### Suggested repository structure

```
AI-SMART-HEART-DISEASE-PREDICTION/
│── heart.csv
│── Heart_Disease_Prediction.ipynb
│── README.md
│── requirements.txt
│── LICENSE
```

This README is suitable for **college major projects, resumes, and GitHub portfolios** and clearly highlights your use of **Random Forest** and **Hyperparameter Tuning**.
