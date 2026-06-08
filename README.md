# Lab 3: Clustering Analysis using K-Means and K-Medoids

## Overview
This project demonstrates clustering techniques using the Wine dataset from sklearn. The goal is to compare K-Means and K-Medoids clustering algorithms and evaluate their performance using Silhouette Score and Adjusted Rand Index (ARI).

---

## Dataset
The Wine dataset contains chemical properties of different types of wines. It includes 13 numerical features and 3 target classes.

---

## Methods Used

### 1. K-Means Clustering
K-Means groups data into clusters by minimizing distance between data points and cluster centroids.

### 2. K-Medoids Clustering
K-Medoids selects actual data points as cluster centers, making it more robust to outliers.

---

## Data Preprocessing
- StandardScaler was used to normalize features
- PCA was applied for visualization

---

## Evaluation Metrics
- Silhouette Score: Measures cluster separation
- Adjusted Rand Index (ARI): Compares clustering with true labels

---

## Results Summary
- Both K-Means and K-Medoids successfully formed 3 clusters.
- K-Means generally showed slightly better cluster separation.
- K-Medoids provided more stable clustering due to reduced sensitivity to outliers.

---

## Files in Repository
- Jupyter Notebook (.ipynb)
- README.md

---

## Tools Used
- Python
- Jupyter Notebook
- Scikit-learn
- Matplotlib
- Pandas
