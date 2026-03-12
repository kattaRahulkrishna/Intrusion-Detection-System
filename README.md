# 🛡️ Intrusion Detection System Using Machine Learning

A machine learning-based **Network Intrusion Detection System (IDS)** that identifies malicious network traffic patterns using a comprehensive pipeline of preprocessing, feature engineering, dimensionality reduction, and multiple classification models — with **XGBoost** achieving the best overall performance.

> 🎓 Academic ML Project — B.Tech Computer Science, Amrita Vishwa Vidyapeetham (2024)  
> 👤 **Katta Rahul Krishna** | Group 9

---

## 🔍 Overview

Traditional rule-based intrusion detection systems struggle to adapt to novel and evolving cyber threats. This project applies a wide spectrum of **supervised**, **unsupervised**, **probabilistic**, and **ensemble** machine learning techniques to automate the detection of network intrusions from traffic data.

The system was built across two review phases:

| Phase | Focus |
|---|---|
| **Review 1** | Preprocessing, Feature Selection, Feature Engineering, Logistic Regression, Decision Tree, Naive Bayes, SVM |
| **Review 2** | Probabilistic Models, Unsupervised Clustering, Dimensionality Reduction, Ensemble Methods (Random Forest, XGBoost) |

---

## 🎯 Problem Statement

Network intrusions pose a critical threat to information systems. Manual detection is impractical at scale due to the high volume of network traffic. This project aims to build an automated, accurate, and efficient IDS that can classify network connections as **normal** or **malicious (attack)** using machine learning — minimizing false positives while maximizing detection reliability.

---

## 📊 Dataset

- **File**: `Train_data_Dataset.csv`
- **Source**: [Kaggle Datasets](https://www.kaggle.com/datasets) (KDD Cup / NSL-KDD style network traffic dataset)
- **Features**: Network connection attributes (protocol type, service, flag, byte counts, error rates, etc.)
- **Target**: Binary classification — Normal vs. Attack traffic
- **Preprocessing Notes**:
  - No missing values found
  - Duplicate rows removed
  - Label Encoding applied to categorical features
  - Log transformation applied to reduce outlier impact
  - Binning used for continuous numeric features

---

## 🔧 Project Pipeline

```
Raw Dataset
    │
    ▼
Data Preprocessing
(cleaning, encoding, normalization)
    │
    ▼
Feature Selection
(Heatmap correlation, RFE with Random Forest & Decision Tree)
    │
    ▼
Feature Engineering
(domain-based attributes, binning, log transformation)
    │
    ▼
Model Training & Evaluation
(Supervised → Unsupervised → Probabilistic → Ensemble)
    │
    ▼
Hyperparameter Tuning (GridSearchCV)
    │
    ▼
Performance Comparison & Best Model Selection
```

---

## 🤖 Models Implemented

### ✅ Review 1 — Supervised Models

| Model | Notes |
|---|---|
| Logistic Regression | Baseline classifier with SelectKBest + F_classif feature selection |
| Decision Tree | Learning curves and accuracy visualization included |
| Naive Bayes | Probabilistic baseline |
| Support Vector Machine (SVM) | Kernel-based classification |

### ✅ Review 2 — Advanced Models

#### Probabilistic Models
| Model | Description |
|---|---|
| Gaussian Mixture Model (GMM) | Density estimation via mixture of Gaussians |
| Naive Bayes Classifier | Bayes' theorem-based probabilistic classifier |
| Hidden Markov Model (HMM) | Sequential state-based model |

#### Unsupervised Models
| Model | Description |
|---|---|
| K-Means Clustering | Partitioning by feature similarity |
| DBSCAN | Density-based clustering for anomaly detection |
| Hierarchical Clustering | Tree-based agglomerative clustering |

#### Dimensionality Reduction
| Model | Description |
|---|---|
| PCA | Variance-preserving linear projection |
| t-SNE | Non-linear high-dimensional visualization |

#### Ensemble Models
| Model | Description |
|---|---|
| Random Forest | Bagging of decision trees |
| **XGBoost (Best)** | Gradient boosting — highest accuracy achieved |

---

## 📈 Results & Comparison

### Supervised Models (Review 1)

| Model | Performance |
|---|---|
| Logistic Regression | Baseline — moderate accuracy |
| Decision Tree | Improved — visualized with accuracy curves |
| Naive Bayes | Competitive for probabilistic baseline |
| SVM | Strong — robust on feature-engineered data |

### Probabilistic Models Comparison
> **Naive Bayes** significantly outperformed GMM and HMM in accuracy.

### Unsupervised Models Comparison
> **K-Means** achieved the highest Silhouette Score compared to DBSCAN and Hierarchical Clustering.

### Dimensionality Reduction Comparison
> **PCA** significantly outperformed t-SNE in classification accuracy on reduced features.

### 🏆 Ensemble Models Comparison

| Model | Accuracy |
|---|---|
| Random Forest | High |
| **XGBoost (Gradient Boosting)** | **Highest — Best Model** ✅ |

> **Conclusion**: XGBoost is the optimal model for this IDS dataset, offering superior accuracy and robustness compared to all other approaches tested.

---

## 🛠️ Tech Stack

| Tool / Library | Purpose |
|---|---|
| Python 3.x | Core language |
| Jupyter Notebook | Development environment |
| Pandas | Data loading and manipulation |
| NumPy | Numerical computation |
| Scikit-learn | ML models, feature selection, GridSearchCV, metrics |
| XGBoost | Gradient boosting classifier |
| Matplotlib | Data visualization and plots |
| Seaborn | Heatmaps and statistical visualization |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
```

### Run Review 1 Notebook

```bash
jupyter notebook "REVIEW-1 CODE FILE.ipynb"
```

### Run Review 2 Notebook

```bash
jupyter notebook "REVIEW-2 CODE FILE.ipynb"
```

> Make sure `Train_data_Dataset.csv` is in the same directory as the notebooks before running.

---

## 💡 Key Findings

- **Feature Engineering** using domain knowledge (binning, log transformation) meaningfully improved model performance over raw features
- **Recursive Feature Elimination (RFE)** with Random Forest identified a compact, high-signal feature subset — reducing noise and training time
- **XGBoost** consistently outperformed all other models, making it the recommended classifier for production IDS deployment
- **Unsupervised methods** (K-Means) showed promise for anomaly detection without labeled data — useful when attack labels aren't available
- **PCA** reduced dimensionality effectively while retaining classification accuracy, unlike t-SNE which is better suited for visualization only
- **Hyperparameter tuning** via GridSearchCV provided measurable accuracy gains across ensemble models

---

## 🔮 Future Enhancements

- 🌐 Deploy as a real-time network monitoring API using Flask or FastAPI
- 📡 Integrate with live packet capture tools (e.g., Wireshark / Scapy)
- 🧠 Experiment with deep learning models (LSTM, Autoencoders) for sequential traffic analysis
- 📊 Build an interactive dashboard (Power BI / Dash) for real-time threat visualization
- 🔁 Implement online learning to adapt to new attack patterns without full retraining
- 🧪 Test on additional datasets: NSL-KDD, CICIDS 2017, UNSW-NB15

---

## 📚 References

- [GeeksforGeeks — Intrusion Detection System using ML](https://www.geeksforgeeks.org/intrusion-detection-system-using-machine-learning-algorithms/)
- [Palo Alto Networks — What is an IDS?](https://www.paloaltonetworks.com/cyberpedia/what-is-an-intrusion-detection-system-ids)
- [Journal of Big Data — ML for Intrusion Detection in IoT](https://journalofbigdata.springeropen.com/articles/10.1186/s40537-018-0145-4)
- [ITM Web of Conferences — IDS using ML and Data Mining](https://www.itmconferences.org/articles/itmconf/abs/2022/06/itmconf_iceas2022_02003/itmconf_iceas2022_02003.html)
- [Kaggle Datasets](https://www.kaggle.com/datasets)

---

## 👨‍💻 Author

**Katta Rahul Krishna**
- 📧 kattarahulkrishna05853@gmail.com
- 💻 [GitHub](https://github.com/kattaRahulkrishna)
- 🔗 [LinkedIn](https://linkedin.com/in/katta-rahul-krishna)

---

## 📄 License

This project was developed for academic purposes as part of the B.Tech Computer Science curriculum at Amrita Vishwa Vidyapeetham, Coimbatore.
