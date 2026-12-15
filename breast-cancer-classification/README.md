# Breast Cancer Classification Using Machine Learning

## About the Project

This project implements multiple Machine Learning classification algorithms to predict whether a breast tumour is **Benign (B)** or **Malignant (M)** using the Breast Cancer Wisconsin Diagnostic dataset.

The project explores and compares five supervised Machine Learning algorithms:

- K-Nearest Neighbors (KNN)
- Decision Tree (Gini)
- Decision Tree (Entropy)
- Random Forest
- Gaussian Naive Bayes

It demonstrates an end-to-end Machine Learning workflow, including data preprocessing, feature standardization, model training, prediction, and performance evaluation.

This is an educational project developed to gain practical experience with Machine Learning concepts and Python libraries.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab
- Jupyter Notebook

## Dataset

The project uses the **Breast Cancer Wisconsin Diagnostic dataset**.

**Dataset Information:**

- Total records: 569
- Input features: 30
- Target variable: Diagnosis
- Classes:
  - B – Benign
  - M – Malignant

## Machine Learning Workflow

The following steps were implemented:

1. **Data Loading:** Loaded the CSV dataset using Pandas.
2. **Data Exploration:** Examined dataset structure, dimensions, columns, and missing values.
3. **Data Cleaning:** Removed unnecessary ID and completely empty columns.
4. **Feature and Target Separation:** Separated independent variables (X) and dependent variable (y).
5. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data.
6. **Feature Standardization:** Applied StandardScaler to standardize numerical features.
7. **Model Implementation:** Implemented five classification algorithms.
8. **Model Training:** Trained each classifier using the training dataset.
9. **Prediction:** Generated predictions using unseen test data.
10. **Model Evaluation:** Evaluated performance using accuracy, precision, recall, F1-score, and confusion matrix.
11. **Model Comparison:** Compared the performance of all five algorithms.
12. **Hyperparameter Experimentation:** Tested different K values for KNN.

## Machine Learning Algorithms Implemented

### 1. K-Nearest Neighbors (KNN)

KNN is a supervised classification algorithm that predicts a class based on the majority class among its nearest neighbors.

Different K values were experimented with to evaluate model performance.

### 2. Decision Tree Classifier

A Decision Tree classifies data by splitting it into smaller subsets based on feature conditions.

Two splitting criteria were implemented:

- **Gini Impurity:** Measures the impurity of a node.
- **Entropy:** Measures the uncertainty or disorder in a node.

### 3. Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple Decision Trees.

It uses random sampling of training records and random feature selection to build diverse trees. The final classification is determined through majority voting.

### 4. Gaussian Naive Bayes

Gaussian Naive Bayes is a probabilistic classification algorithm based on Bayes' theorem.

It assumes conditional independence between features and models continuous feature values using Gaussian distributions.

## Model Performance

All five classification algorithms were evaluated using the same train-test split.

### Accuracy Comparison

| Algorithm | Accuracy |
|---|---:|
| KNN | 95.61% |
| Decision Tree – Gini | 93.86% |
| Decision Tree – Entropy | 96.49% |
| Random Forest | **97.37%** |
| Gaussian Naive Bayes | 92.11% |

Random Forest achieved the highest observed accuracy of **97.37%** on the test dataset.

### Detailed Classification Metrics

The models were further evaluated using precision, recall, and F1-score for both Benign (B) and Malignant (M) classes.

| Model | B Precision | B Recall | B F1 |
|---|---:|---:|---:|
| KNN | 0.9467 | 0.9861 | 0.9660 |
| Decision Tree – Gini | 0.9577 | 0.9444 | 0.9510 |
| Decision Tree – Entropy | 0.9474 | 1.0000 | 0.9730 |
| Random Forest | 0.9600 | 1.0000 | 0.9796 |
| Gaussian Naive Bayes | 0.9200 | 0.9583 | 0.9388 |

| Model | M Precision | M Recall | M F1 |
|---|---:|---:|---:|
| KNN | 0.9744 | 0.9048 | 0.9383 |
| Decision Tree – Gini | 0.9070 | 0.9286 | 0.9176 |
| Decision Tree – Entropy | 1.0000 | 0.9048 | 0.9500 |
| Random Forest | 1.0000 | 0.9286 | 0.9630 |
| Gaussian Naive Bayes | 0.9231 | 0.8571 | 0.8889 |

**Note:** Classification metrics are based on the same test dataset and the displayed results are rounded to four decimal places.

### Model Evaluation

The following evaluation metrics were used:

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Precision:** Measures how many predicted positive cases were actually positive.
- **Recall:** Measures how many actual positive cases were correctly identified.
- **F1-score:** Represents the harmonic mean of precision and recall.
- **Confusion Matrix:** Shows correct and incorrect predictions for each class.

Particular attention was given to Malignant (M) recall because failing to identify an actual malignant case is an important classification error.

## Project Structure

```text
breast-cancer-classification/
│
├── .gitignore
├── Readme.md
│
├── dataset/
│   └── data.csv
│
├── notebooks/
│   ├── breast_cancer_knn.ipynb
│   └── breast_cancer_using_classfication_algortihms.ipynb
│
└── knn_model_saved_files/
    ├── knn_model.pkl
    └── scaler.pkl
```

## How to Run

1. Clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd breast-cancer-classification
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas scikit-learn matplotlib
   ```

4. Open the notebooks using Jupyter Notebook or upload them to Google Colab.

5. Ensure the dataset path is configured correctly.

6. Execute the notebook cells sequentially.

## Future Improvements

- Implement Support Vector Machine (SVM).
- Implement Logistic Regression.
- Perform cross-validation.
- Apply hyperparameter tuning.
- Explore additional classification algorithms.
- Improve model evaluation and visualization.
- Experiment with feature engineering.

## Disclaimer

This project is developed strictly for educational purposes. It is not intended for real-world medical diagnosis or clinical decision-making. The implemented models should not be used as a substitute for professional medical evaluation.
