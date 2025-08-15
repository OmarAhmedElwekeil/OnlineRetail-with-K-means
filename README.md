# K-Means Clustering — Elbow Method

This project demonstrates how to use the **Elbow Method** to determine the optimal number of clusters (`k`) for **K-Means clustering** in Python using `scikit-learn`.

---

## 📌 Overview
The **Elbow Method** is a visual approach to find the `k` value that minimizes the **within-cluster sum of squares (WCSS)** without overfitting.  
We run K-Means for multiple `k` values and plot **inertia** (WCSS) vs. `k`.  
The “elbow” point in the graph is a good choice for `k`.

---

## 📦 Requirements
Make sure you have Python 3.8+ and install dependencies:

```bash
pip install -r requirements.txt
