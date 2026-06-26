# HR Employee Attrition Prediction using LSTM

## 📌 Project Overview

This project develops a deep learning model using **Long Short-Term Memory (LSTM)** to predict employee attrition. The objective is to identify whether an employee is likely to leave the organization based on HR-related factors such as age, job role, monthly income, work-life balance, overtime, job satisfaction, years at the company, and other employee attributes.

The project demonstrates a complete machine learning workflow, including data preprocessing, feature engineering, model training, evaluation, and prediction using TensorFlow/Keras.

---

## 🚀 Features

* Employee Attrition Prediction using LSTM
* Data Cleaning and Preprocessing
* Missing Value Handling
* Removal of Irrelevant Features
* Categorical Data Encoding
* Feature Scaling with StandardScaler
* Train-Test Data Splitting
* LSTM Neural Network Implementation
* Model Evaluation using Accuracy, Precision, Recall, and AUC
* Prediction on New Employee Data
* Model Saving and Loading

---

## 📂 Dataset

The project uses the **HR Analytics Employee Attrition Dataset**, which contains employee demographic, professional, and performance-related information.

**Target Variable**

* `Attrition`

  * Yes → Employee is likely to leave
  * No → Employee is likely to stay

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## 📊 Project Workflow

1. Load the HR Analytics dataset.
2. Remove unnecessary columns.
3. Handle missing values.
4. Encode categorical features.
5. Scale numerical features.
6. Split the dataset into training and testing sets.
7. Reshape the data for the LSTM model.
8. Build the LSTM neural network.
9. Train the model.
10. Evaluate model performance.
11. Predict employee attrition for new data.
12. Save the trained model for future use.

---

## 🧠 Model Architecture

* LSTM Layer (64 Units)
* Dropout Layer
* Dense Layer (ReLU Activation)
* Output Layer (Sigmoid Activation)

---

## 📈 Evaluation Metrics

The model is evaluated using:

* Accuracy
* Precision
* Recall
* AUC (Area Under the ROC Curve)
* Binary Cross-Entropy Loss

---

## 📁 Project Structure

```text
HR-Employee-Attrition-Prediction/
│
├── dataset/
│   └── HR_Analytics.csv
│
├── notebook/
│   └── HR_Employee_Attrition_LSTM.ipynb
│
├── models/
│   ├── employee_attrition_lstm.keras
│   └── scaler.pkl
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/HR-Employee-Attrition-Prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook or Python script to train the model.

---

## 📌 Future Improvements

* Hyperparameter tuning
* Cross-validation
* Deployment with Flask or FastAPI
* Interactive Streamlit dashboard
* Explainable AI using SHAP or LIME

---

## 🤝 Contributions

Contributions, issues, and feature requests are welcome. Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
