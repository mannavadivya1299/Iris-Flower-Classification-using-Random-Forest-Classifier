# 🌸 Iris Flower Classification using Random Forest Classifier

## 📌 Project Overview

This project focuses on predicting the species of Iris flowers using a **Random Forest Classifier**, a supervised machine learning algorithm.

The model classifies flowers into three different species based on their physical measurements:

- Setosa
- Versicolor
- Virginica

The objective is to build an accurate classification model, evaluate its performance, and experiment with different hyperparameters to improve prediction accuracy.

## 🎯 Project Objective

To develop a Random Forest Classification model that predicts the species of an Iris flower using four input features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## 📊 Dataset Information

**Dataset:** Iris Dataset

**Source:** Scikit-learn (`load_iris()`)

The dataset originally contains 150 observations, four numerical features, and three target classes. One duplicate record was identified and removed during data cleaning, leaving 149 records.

### Input Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

### Target Variable

| Encoded Value | Flower Species |
|---|---|
| 0 | Setosa |
| 1 | Versicolor |
| 2 | Virginica |

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

1. **Data Collection:** Loaded the Iris dataset using Scikit-learn.
2. **Data Understanding:** Examined dataset shape, information, and descriptive statistics.
3. **Data Cleaning:** Checked missing values and duplicate records.
4. **Exploratory Data Analysis:** Analyzed species distribution, feature distributions, and relationships between features.
5. **Feature Selection:** Selected four independent variables and one target variable.
6. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data using `random_state=42` and `stratify=y`.
7. **Model Building:** Implemented Random Forest Classifier.
8. **Prediction:** Predicted flower species using test data and new measurements.
9. **Model Evaluation:** Evaluated performance using Accuracy, Confusion Matrix, Precision, Recall, and F1-Score.
10. **Hyperparameter Experimentation:** Compared different values of `n_estimators` and `max_depth`.

## 🌳 Random Forest Classifier

Random Forest is an ensemble machine learning algorithm that combines multiple Decision Trees to perform classification.

Each decision tree makes an individual prediction, and the final output is determined through majority voting.

### Model Configuration

The initial model was trained using:

```python
RandomForestClassifier(
    n_estimators=100,
    max_depth=None,
    criterion='gini',
    random_state=42
)
```

### Hyperparameters

| Hyperparameter | Description |
|---|---|
| n_estimators | Number of decision trees |
| max_depth | Maximum depth of each decision tree |
| criterion | Function used to measure split quality |
| random_state | Controls randomness for reproducibility |

## 📈 Model Evaluation

The initial Random Forest model achieved:

### Initial Model Performance

| Metric | Result |
|---|---:|
| Accuracy | **93.33%** |

### Classification Report

| Species | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Setosa | 1.00 | 1.00 | 1.00 |
| Versicolor | 0.90 | 0.90 | 0.90 |
| Virginica | 0.90 | 0.90 | 0.90 |

### Confusion Matrix

| Actual / Predicted | Setosa | Versicolor | Virginica |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0 |
| Versicolor | 0 | 9 | 1 |
| Virginica | 0 | 1 | 9 |

## ⚙️ Hyperparameter Experimentation

To identify better model configurations, multiple combinations of hyperparameters were tested.

### Parameters Tested

- `n_estimators`: [10, 50, 100, 200]
- `max_depth`: [2, 3, 5, None]
- `criterion`: 'gini'
- `random_state`: 42

A total of 16 model configurations were evaluated.

### Best Observed Results

| n_estimators | max_depth | Accuracy |
|---:|---:|---:|
| 50 | 3 | 96.67% |
| 50 | 5 | 96.67% |
| 100 | 3 | 96.67% |
| 100 | 5 | 96.67% |
| 200 | 3 | 96.67% |
| 200 | 5 | 96.67% |

**Best observed accuracy: 96.67%**

Multiple configurations achieved the same highest test accuracy.

*Note: These configurations were compared on the same test set. Cross-validation on training data is recommended for more reliable hyperparameter selection.*

## 💡 Key Learnings

- Understanding supervised machine learning classification.
- Performing data cleaning and exploratory data analysis.
- Selecting independent and dependent variables.
- Implementing Random Forest Classifier.
- Understanding ensemble learning and majority voting.
- Evaluating classification models using different performance metrics.
- Experimenting with hyperparameters to improve model performance.
- Predicting flower species using new input measurements.

## 🚀 Conclusion

The Random Forest Classifier successfully classified Iris flower species using four physical measurements.

The initial model achieved an accuracy of **93.33%**, while hyperparameter experimentation produced a best observed test accuracy of **96.67%**.

This project demonstrates how ensemble learning can be used to solve multiclass classification problems and how hyperparameter experimentation can help improve model performance.


**Project:** Iris Flower Classification  
**Algorithm:** Random Forest Classifier  
**Domain:** Machine Learning  
**Task:** Multiclass Classification
