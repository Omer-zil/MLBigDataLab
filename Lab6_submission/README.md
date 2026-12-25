# Lab 6: Clustering, Anomaly Detection, and PCA

## Overview

This laboratory explores unsupervised machine learning techniques using Python and Scikit-learn. It focuses on discovering patterns in service usage data, reducing dimensionality, and identifying unusual transaction patterns.

## Objectives

- Inspect and preprocess numerical datasets.
- Handle missing values using median imputation.
- Standardize features using StandardScaler.
- Apply K-Means clustering and evaluate different values of K.
- Interpret cluster profiles using original feature values.
- Compare K-Means with hierarchical clustering.
- Apply Principal Component Analysis (PCA).
- Detect unusual observations using Isolation Forest.

## Datasets

### 1. Service Usage Dataset
`service_usage_unsupervised_900.csv`

Contains 900 service records used for clustering and PCA.

Features include:
- Monthly requests
- Average resolution hours
- Knowledge-base usage
- Service satisfaction

### 2. Transaction Anomaly Dataset
`transaction_patterns_anomaly.csv`

Contains 725 transaction records used for anomaly detection.

Features include:
- Daily transactions
- Average transaction value
- Distinct locations

Identifier columns are excluded from model training.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Main Results

| Experiment | Result |
|---|---:|
| Selected K-Means clusters | 4 |
| Best silhouette score | 0.523 |
| K-Means vs. hierarchical ARI | 0.953 |
| Raw vs. scaled clustering ARI | 0.997 |
| PCA variance retained by first two components | 90.7% |
| Isolation Forest anomalies detected | 22 |

## Project Structure

```text
Clustering_Anomaly_Detection_PCA/
│
├── datasets/
│   ├── service_usage_unsupervised_900.csv
│   └── transaction_patterns_anomaly.csv
│
├── Lab6_Clustering_Anomaly_Detection_PCA.ipynb
└── README.md
```

## Conclusion

This laboratory demonstrates how unsupervised learning can discover groups, identify relationships, reduce dimensions, and detect unusual observations.

K-Means and hierarchical clustering revealed similar group structures, PCA retained 90.7% of the variance in two components, and Isolation Forest identified 22 unusual transaction records.

Anomaly detection results indicate unusual patterns, not confirmed fraudulent activity.