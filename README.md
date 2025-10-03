# Task 8: K-Means Clustering

## 🎯 Objective
Perform unsupervised clustering on the **Mall Customer Segmentation dataset** using K-Means.

## 🛠️ Tools
- Python  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  

## 📊 Dataset
- **Mall_Customers.csv**  
- Features: CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)  
- We used **Annual Income** and **Spending Score** for clustering.  

## 🚀 Steps
1. Load dataset and preprocess features.  
2. Apply the **Elbow Method** to determine the best number of clusters (K).  
3. Train **K-Means** with optimal K (here K=5).  
4. Visualize clusters and centroids.  
5. Evaluate clustering with **Silhouette Score**.  

## 📈 Results
- Optimal clusters: **K = 5** (from Elbow Method).  
- Silhouette Score: ~0.55 (good separation).  
- Clear segmentation of customers by **income** and **spending habits**.  
