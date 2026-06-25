# Diabetes Prediction Using Deep Learning

A deep learning project that predicts whether a patient is diabetic based on medical attributes using Artificial Neural Networks (ANN). The project also explores hyperparameter tuning with Keras Tuner to improve model performance.

---

## Project Overview

Diabetes is one of the most common chronic diseases worldwide. Early detection can significantly improve treatment outcomes.

This project uses the **Pima Indians Diabetes Dataset** to build a binary classification model capable of predicting whether a patient has diabetes based on diagnostic measurements.

The notebook walks through the complete deep learning pipeline—from data preprocessing to model optimization.

---

## Features

- Load and preprocess diabetes dataset
- Exploratory Data Analysis (EDA)
- Data normalization using Scikit-learn
- Train-Test Split
- Artificial Neural Network (ANN)
- Hyperparameter tuning using Keras Tuner
- Model training and validation
- Accuracy and loss visualization
- Binary diabetes prediction

---

## Tech Stack

- Python
- TensorFlow
- Keras
- Keras Tuner
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook


---

## Dataset

The project uses the **Pima Indians Diabetes Dataset**.

### Input Features

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

### Target Variable

| Value | Meaning |
|-------|---------|
| 0 | Non-Diabetic |
| 1 | Diabetic |

---

## Deep Learning Model

The project experiments with multiple Artificial Neural Network (ANN) architectures.

### Model Components

- Dense Layers
- ReLU Activation
- Sigmoid Output Layer
- Adam, SGD, RMSprop, and Adadelta Optimizers
- Binary Crossentropy Loss
- Accuracy Metric

The notebook also performs **hyperparameter tuning** to optimize:

- Optimizer
- Number of hidden layers
- Number of neurons
- Network architecture

using **Keras Tuner Random Search**.

---


##  Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open

```
diabetes-prediction.ipynb
```

Run all cells sequentially.

---

## Workflow

1. Import libraries
2. Load dataset
3. Data preprocessing
4. Exploratory Data Analysis
5. Feature scaling
6. Train-test split
7. Build ANN model
8. Train the model
9. Hyperparameter tuning
10. Compare different models
11. Evaluate final model

---

## Libraries Used

- TensorFlow
- Keras
- Keras Tuner
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
