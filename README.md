Customer Churn Prediction using ANN
Description

This project predicts customer churn for a bank using an Artificial Neural Network (ANN). Using the Churn Modelling dataset, the model analyzes customer features such as Credit Score, Geography, Gender, Age, Tenure, Balance, Number of Products, Credit Card ownership, Active Membership, and Estimated Salary to predict whether a customer is likely to leave the bank.

The project includes:

Data preprocessing: Label encoding, one-hot encoding, and feature scaling.

Model architecture: A sequential ANN with multiple hidden layers.

Training: Compiled with the Adam optimizer and binary cross-entropy loss.

Saved artifacts: Trained model (.keras), encoders, and scalers for deployment.

Technologies Used

Python

TensorFlow / Keras

Pandas, NumPy, Scikit-learn

Dataset

The project uses the Churn Modelling dataset, which contains customer demographic and account information.

How It Works

Load the dataset and perform preprocessing (encoding categorical features, scaling numeric features).

Build a sequential ANN model with input, hidden, and output layers.

Train the model using binary cross-entropy loss and the Adam optimizer.

Save the trained model, encoders, and scalers for future predictions.

Make predictions on new customer data to identify potential churners.

Objective

Provide banks with a tool to identify at-risk customers and take proactive measures to improve customer retention.
