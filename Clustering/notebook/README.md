# Customer Segmentation Using Clustering Algorithms

## Overview

This project explores customer segmentation using unsupervised machine learning algorithms. The objective is to group customers based on their annual income and spending score to identify different customer behaviour patterns.

Using the Mall Customers dataset, this project implements and compares two clustering algorithms:

- K-Means Clustering
- Agglomerative Hierarchical Clustering

The experiments demonstrate how different clustering techniques identify customer groups without predefined target labels.

> **Project Status:** 🚧 In Progress — More clustering algorithms, experiments, and improvements will be added.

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

For the initial experiments, the following two features were selected:

- Annual Income (k$)
- Spending Score (1-100)

CustomerID, Gender, and Age were excluded from the initial clustering experiments.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn

## Clustering Algorithms Implemented

### 1. K-Means Clustering

K-Means is an unsupervised machine learning algorithm that partitions data points into a predefined number of clusters based on similarity and distance from cluster centroids.

#### Implementation

- Inspected dataset dimensions, columns, data types, and statistical information.
- Checked missing values and duplicate records.
- Selected Annual Income and Spending Score.
- Visualized the original customer distribution.
- Applied StandardScaler for feature scaling.
- Implemented K-Means using Scikit-learn.

**Initial configuration:**

| Parameter | Value |
|---|---|
| Number of clusters (K) | 5 |
| Random state | 42 |
| Number of initializations | 10 |

#### Centroid Analysis

Converted standardized centroids back into their original units using `inverse_transform()`.

**K = 5 centroid results:**

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 0 | 55.30 | 49.52 |
| 1 | 86.54 | 82.13 |
| 2 | 25.73 | 79.36 |
| 3 | 88.20 | 17.11 |
| 4 | 26.30 | 20.91 |

#### Elbow Method

Used Within-Cluster Sum of Squares (WCSS), also known as inertia in Scikit-learn, to investigate a suitable number of clusters.

- Tested K values from 1 to 10.
- Observed a significant reduction in WCSS up to approximately K = 5.
- The reduction became slower after K = 5.

Based on the Elbow Method, K = 5 was selected as a reasonable configuration.

#### K = 5 vs K = 7 Experiment

| Cluster Configuration | Number of Customers |
|---|---:|
| K = 5 | 200 |
| K = 7 | 200 |

**K = 5 distribution:**

| Cluster | Customers |
|---|---:|
| 0 | 81 |
| 1 | 39 |
| 2 | 22 |
| 3 | 35 |
| 4 | 23 |

**K = 7 distribution:**

| Cluster | Customers |
|---|---:|
| 0 | 22 |
| 1 | 79 |
| 2 | 23 |
| 3 | 27 |
| 4 | 10 |
| 5 | 10 |
| 6 | 29 |

Increasing K created more specific customer groups but also divided some existing groups into smaller segments.

For this dataset, K = 5 provided a reasonable balance between interpretability and the number of customer segments.

#### Customer Segments Identified

| Cluster | Customer Segment |
|---|---|
| 0 | Medium income, medium spending |
| 1 | High income, high spending |
| 2 | Low income, high spending |
| 3 | High income, low spending |
| 4 | Low income, low spending |

---

### 2. Agglomerative Hierarchical Clustering

Agglomerative Hierarchical Clustering is an unsupervised learning algorithm that follows a bottom-up approach.

Initially, every data point is treated as an individual cluster. The algorithm repeatedly merges the closest clusters until the desired number of clusters is reached.

#### Implementation

- Reused the Mall Customers dataset.
- Selected Annual Income and Spending Score.
- Applied StandardScaler.
- Implemented AgglomerativeClustering using Scikit-learn.
- Visualized hierarchical relationships using dendrograms.

#### Dendrogram Visualization

Used SciPy's `linkage()` and `dendrogram()` functions to visualize the hierarchical merging process.

Dendrograms help understand:

- How clusters are merged.
- The distance at which merging occurs.
- Potential cluster boundaries using horizontal cuts.

#### Linkage Methods Explored

Experimented with four different linkage methods using the same scaled dataset.

| Linkage | Description |
|---|---|
| Single | Uses the minimum distance between points in two clusters. |
| Complete | Uses the maximum distance between points in two clusters. |
| Average | Uses the average pairwise distance between two clusters. |
| Ward | Minimizes the increase in within-cluster variance. |

Generated dendrograms for all four methods to compare their merging structures.

#### Cluster Experiments Using Ward Linkage

Experimented with different cluster counts: K = 3, K = 4, and K = 5.

**K = 3 results:**

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 0 | 45.55 | 49.13 |
| 1 | 86.54 | 82.13 |
| 2 | 89.41 | 15.59 |

The first cluster contained customers with different income and spending behaviours, resulting in relatively broad segmentation.

**K = 4 results:**

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 0 | 49.53 | 43.12 |
| 1 | 86.54 | 82.13 |
| 2 | 89.41 | 15.59 |
| 3 | 25.10 | 80.05 |

The low-income, high-spending customers were separated, but some low-income, low-spending customers remained grouped with the medium-income segment.

**K = 5 results:**

| Cluster | Annual Income (k$) | Spending Score |
|---|---:|---:|
| 0 | 89.41 | 15.59 |
| 1 | 86.54 | 82.13 |
| 2 | 55.81 | 49.13 |
| 3 | 25.10 | 80.05 |
| 4 | 26.30 | 20.91 |

K = 5 produced five distinguishable customer segments and provided more interpretable results for this experiment.

#### Customer Segments Identified

| Cluster | Customer Segment |
|---|---|
| 0 | High income, low spending |
| 1 | High income, high spending |
| 2 | Medium income, medium spending |
| 3 | Low income, high spending |
| 4 | Low income, low spending |

---

## Algorithm Comparison

| Aspect | K-Means | Hierarchical Clustering |
|---|---|---|
| Learning type | Unsupervised | Unsupervised |
| Clustering approach | Centroid-based | Distance-based |
| Cluster formation | Assigns points to centroids | Repeatedly merges clusters |
| Selecting K | Elbow Method | Dendrogram |
| Main concept | Centroids | Linkage |
| Initialization | Random centroid initialization | Starts with individual clusters |
| Visualization | Cluster scatter plot | Dendrogram and cluster scatter plot |

## Key Concepts Learned

- Unsupervised Machine Learning
- Customer Segmentation
- Feature Selection
- Feature Scaling using StandardScaler
- Euclidean Distance
- K-Means Clustering
- Cluster Labels and Centroids
- Within-Cluster Sum of Squares (WCSS)
- Elbow Method
- Hyperparameter K
- Agglomerative Hierarchical Clustering
- Dendrogram Visualization
- Single, Complete, Average, and Ward Linkage
- Cluster Interpretation
- Limitations of Clustering Algorithms

## Limitations and Observations

### K-Means

- Requires the number of clusters to be specified.
- Sensitive to initial centroid selection.
- Sensitive to outliers.
- Feature scaling is important.
- Can struggle with irregularly shaped clusters.

### Hierarchical Clustering

- Can be computationally expensive for large datasets.
- Results depend on the selected linkage method.
- Sensitive to feature scaling and distance calculations.
- Early cluster merges cannot be undone in agglomerative clustering.
- Selecting the appropriate number of clusters requires interpretation.

## Conclusion

Implemented two unsupervised machine learning algorithms, K-Means and Agglomerative Hierarchical Clustering, to segment 200 customers based on annual income and spending score.

Experimented with different cluster counts, explored linkage methods, visualized dendrograms, and interpreted the resulting customer groups.

The experiments demonstrated how different clustering approaches discover patterns in unlabeled data and how algorithm selection and hyperparameter choices influence the resulting segments.

## Future Improvements

This project is still under development. Planned additions include:

- Implement additional clustering algorithms such as DBSCAN and Mean Shift.
- Experiment with datasets containing more features.
- Compare clustering algorithms using Silhouette Score and other evaluation metrics.
- Explore different distance metrics and clustering configurations.
- Improve cluster visualization and interpretation.
- Perform more detailed algorithm comparisons.

---

**Project Status:** 🚧 In Progress

More algorithms, experiments, and improvements will be added as the project evolves.
