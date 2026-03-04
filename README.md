# 📊 Customer Churn Prediction using Artificial Neural Network (ANN)

A Deep Learning project that predicts whether a customer will **leave a bank (churn)** or stay, using an Artificial Neural Network (ANN).

This project demonstrates end-to-end implementation including preprocessing, model training, evaluation, and prediction.

---

## 🚀 Project Overview

Customer churn prediction is a critical business problem.
Retaining customers is more cost-effective than acquiring new ones.

This project builds an ANN model to classify customers as:

* 0 → Not Churned
* 1 → Churned

---

## 📊 Dataset Information

* File: `Churn_Modelling.csv`
* Records: 10,000 customers
* Features include:

  * Credit Score
  * Geography
  * Gender
  * Age
  * Tenure
  * Balance
  * Number of Products
  * Has Credit Card
  * Is Active Member
  * Estimated Salary
* Target:

  * `Exited` (Churn)

---

## 🧠 Model Architecture

* Input Layer
* Hidden Dense Layer (ReLU)
* Hidden Dense Layer (ReLU)
* Output Layer (Sigmoid)

Loss Function:

* Binary Crossentropy

Optimizer:

* Adam

---

## 📈 Model Performance

### 🔹 Training Metrics

* Accuracy: **87.40%**
* Loss: 0.3020

### 🔹 Validation Metrics

* Validation Accuracy: **85.95%**
* Validation Loss: 0.3412

The model generalizes well with minimal overfitting.

---

## 🔄 Data Preprocessing

* Label Encoding (Gender)
* One-Hot Encoding (Geography)
* Feature Scaling using StandardScaler
* Train-Test Split

Saved preprocessing files:

* `label_encoder_gender.pkl`
* `onehot_encoder_geo.pkl`
* `scalar.pkl`

---

## 📂 Project Structure

```id="4zltxn"
churn-modeling-ann/
│
├── Churn_Modelling.csv
├── experiments.ipynb
├── prediction.ipynb
├── model1.keras
├── label_encoder_gender.pkl
├── onehot_encoder_geo.pkl
├── scalar.pkl
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How to Run

1️⃣ Install dependencies:

```bash id="h3jz7p"
pip install -r requirements.txt
```

2️⃣ Run training notebook:

```
experiments.ipynb
```

3️⃣ Run prediction notebook:

```
prediction.ipynb
```

---

## 🔍 Workflow

1. Data Cleaning
2. Feature Encoding
3. Feature Scaling
4. ANN Model Building
5. Model Evaluation
6. Model Saving
7. Prediction on new customer data

---

## 🛠 Technologies Used

* Python
* TensorFlow / Keras
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn
* Pickle

---

## 🎯 Key Learnings

* Handling categorical variables in neural networks
* Importance of feature scaling
* Preventing overfitting
* Saving preprocessing pipelines for deployment
* Binary classification using ANN

---

## 🔮 Future Improvements

* Add Dropout layers
* Hyperparameter tuning
* Deploy as a web app (Streamlit / Flask)
* Use cross-validation

---

## 👨‍💻 Author

Utkarsha Mahendra Etam
Artificial Intelligence & Data Science Graduate
Interested in Deep Learning & Predictive Modeling

---

⭐ If you found this project useful, give it a star!

```
```
