# Breast Cancer Classification Using KNN

## About the Project

This project implements a Machine Learning classification model to predict whether a breast tumour is **Benign (B)** or **Malignant (M)** using the K-Nearest Neighbors (KNN) algorithm.

The project uses the Breast Cancer Wisconsin Diagnostic dataset and demonstrates an end-to-end supervised machine learning workflow, from data preprocessing to model evaluation.

This is an educational project developed to gain practical experience with Machine Learning concepts and Python libraries.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## Dataset

The project uses the Breast Cancer Wisconsin Diagnostic dataset.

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
7. **Model Training:** Trained a K-Nearest Neighbors classifier.
8. **Prediction:** Generated predictions using unseen test data.
9. **Model Evaluation:** Evaluated performance using accuracy, confusion matrix, precision, recall, and F1-score.
10. **Hyperparameter Experimentation:** Compared different K values.

## Model Performance

The KNN model was evaluated using different values of K.

| K Value | Accuracy |
|---|---:|
| 3 | 93.86% |
| 5 | 95.61% |
| 7 | 95.61% |
| 9 | 94.74% |

The best observed accuracy was **95.61%**, achieved with K = 5 and K = 7.

### Evaluation Metrics

The model was also evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics provide a better understanding of classification performance beyond accuracy alone.

## Project Structure

```text
breast-cancer-classification-using-knn/
│
├── breast_cancer_knn.ipynb
├── data.csv
└── README.md
```

## How to Run

1. Clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory.

3. Install the required libraries:

   ```bash
   pip install numpy pandas scikit-learn matplotlib
   ```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Ensure the dataset path is configured correctly.

6. Execute the notebook cells sequentially.

## Future Improvements

- Implement Logistic Regression.
- Experiment with Decision Tree and Random Forest classifiers.
- Perform cross-validation.
- Apply hyperparameter tuning.
- Compare different classification algorithms.
- Improve model evaluation and visualization.

## Disclaimer

This project is developed strictly for educational purposes. It is not intended for real-world medical diagnosis or clinical decision-making.
