# Customer Segmentation Using K-Means Clustering

## Overview

This project implements customer segmentation using **K-Means Clustering**, an unsupervised machine learning algorithm.

The objective is to group customers based on their annual income and spending score to identify different customer behaviour patterns.

The Mall Customers dataset is used to explore how clustering algorithms discover groups without predefined target labels.

## Dataset

- **Dataset:** Mall Customers
- **Total Records:** 200 customers
- **Total Columns:** 5

### Features

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Customer spending score |

For this experiment, the following two features were selected:

- Annual Income (k$)
- Spending Score (1-100)

CustomerID, Gender, and Age were excluded from the initial clustering experiment.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Implementation

### 1. Data Inspection and Preparation

- Inspected dataset shape, columns, data types, and statistical information.
- Checked missing values and duplicate records.
- Removed the customer identifier from the selected feature set.
- Selected Annual Income and Spending Score for clustering.

### 2. Exploratory Data Visualization

Created a scatter plot to understand the relationship between annual income and spending score before applying clustering.

### 3. Feature Scaling

Applied `StandardScaler` to standardize both numerical features.

This is important because K-Means uses distance calculations, and features with larger numerical scales can disproportionately influence the clustering process.

### 4. K-Means Clustering

Implemented K-Means using Scikit-learn.

Initial configuration:

- Number of clusters (K): 5
- Random state: 42
- Number of initializations: 10

The algorithm assigned each customer to one of five clusters based on similarity.

### 5. Centroid Analysis

Converted the standardized centroids back into their original units using `inverse_transform()`.

**K = 5 centroid results:**

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 0 | 55.30 | 49.52 |
| 1 | 86.54 | 82.13 |
| 2 | 25.73 | 79.36 |
| 3 | 88.20 | 17.11 |
| 4 | 26.30 | 20.91 |

### 6. Elbow Method

Used Within-Cluster Sum of Squares (WCSS), also known as inertia in Scikit-learn, to investigate a suitable number of clusters.

Tested K values from 1 to 10.

The graph showed a significant reduction in WCSS up to approximately K = 5, followed by a slower reduction.

Therefore, K = 5 was selected as a reasonable clustering configuration.

### 7. K = 5 vs K = 7 Experiment

Compared two different cluster configurations.

| Cluster Configuration | Number of Customers |
|---|---:|
| K = 5 | 200 |
| K = 7 | 200 |

**K = 5 cluster distribution:**

| Cluster | Customers |
|---|---:|
| 0 | 81 |
| 1 | 39 |
| 2 | 22 |
| 3 | 35 |
| 4 | 23 |

**K = 7 cluster distribution:**

| Cluster | Customers |
|---|---:|
| 0 | 22 |
| 1 | 79 |
| 2 | 23 |
| 3 | 27 |
| 4 | 10 |
| 5 | 10 |
| 6 | 29 |

Increasing K created more specific customer groups, but also divided some existing groups into smaller segments.

For this dataset, K = 5 provided a reasonable balance between interpretability and the number of customer segments.

## Customer Segments Identified

Based on the K = 5 centroids, five customer segments were identified:

| Cluster | Customer Segment |
|---|---|
| 0 | Medium income, medium spending |
| 1 | High income, high spending |
| 2 | Low income, high spending |
| 3 | High income, low spending |
| 4 | Low income, low spending |

These segments can help businesses understand customer behaviour and develop targeted marketing strategies.

## Key Concepts Learned

- Unsupervised Machine Learning
- K-Means Clustering
- Feature Selection
- Feature Scaling using StandardScaler
- Euclidean Distance
- Cluster Labels
- Centroids
- Within-Cluster Sum of Squares (WCSS)
- Elbow Method
- Hyperparameter K
- Cluster Visualization
- Customer Segmentation
- Limitations of K-Means

## Limitations of K-Means

- Requires the number of clusters to be specified.
- Sensitive to initial centroid selection.
- Sensitive to outliers.
- Feature scaling is important.
- Can struggle with irregularly shaped clusters.

## Conclusion

Implemented K-Means clustering to segment 200 customers based on annual income and spending score.

Experimented with different values of K and used the Elbow Method to identify a reasonable number of clusters.

The experiment demonstrated how unsupervised learning can discover meaningful customer groups without predefined labels and how these groups can support business decisions.
