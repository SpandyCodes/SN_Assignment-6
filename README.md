# Flower Classifier — Task 6

## Improve the Model with Feature Scaling and Evaluation

This repository contains Task 6 of the Flower Classifier project.  
The objective of this task is to improve the k-NN classifier using feature scaling and evaluate the model using detailed performance metrics.

---

## 📌 Objective

The goals of this task are to:
- Apply feature scaling to the dataset
- Train a scaled k-NN classifier
- Improve distance-based classification performance
- Evaluate the model using classification metrics
- Analyze prediction results using a confusion matrix

---

## 🛠️ Technologies Used

- Python
- scikit-learn
- Google Colab / Jupyter Notebook

---

## 📂 Dataset

Dataset used:
- Iris Dataset (built-in dataset from scikit-learn)

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target flower species:
- Setosa
- Versicolor
- Virginica

---

## 📖 Task Performed

### Feature Scaling
Feature scaling was applied using MinMaxScaler to normalize all feature values between 0 and 1.

### Model Training
A scaled k-Nearest Neighbors (k-NN) classifier was trained using the transformed dataset.

### Prediction
The model predicted flower species for the testing dataset.

### Model Evaluation
Performance was evaluated using:
- Accuracy Score
- Classification Report
- Confusion Matrix

---

## 📊 Key Observations

- Feature scaling improved consistency in distance calculations.
- The scaled k-NN model achieved high classification accuracy.
- Most flower species were classified correctly.
- The confusion matrix helped identify classification errors.

---

## 📈 Machine Learning Concepts Used

### Feature Scaling

Feature scaling ensures all features contribute equally during distance calculations.

MinMaxScaler transforms values into a range between:
- 0 and 1

This is especially important for distance-based algorithms like k-NN.

### Classification Report

The classification report provides:
- Precision
- Recall
- F1-score

for each flower species.

### Confusion Matrix

The confusion matrix shows:
- Correct predictions
- Incorrect classifications

for all classes.

---

## 🎯 Learning Outcomes

Through this task, the following concepts were learned:

- Feature scaling
- MinMaxScaler
- Distance normalization
- Model evaluation metrics
- Classification report analysis
- Confusion matrix interpretation

---
