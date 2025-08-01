# ElevvoPathways Task2 - Customer Segmentation Analysis

## Overview
This project implements customer segmentation analysis using clustering algorithms on mall customer data. The analysis includes K-means clustering, DBSCAN clustering, and various visualization techniques to understand customer behavior patterns.

## Dataset
- **File**: `Mall_Customers.csv.xls`
- **Size**: 200 customers × 5 features
- **Features**:
  - CustomerID: Unique identifier for each customer
  - Gender: Customer gender (object)
  - Age: Customer age (int64)
  - Annual Income (k$): Annual income in thousands of dollars (int64)
  - Spending Score (1-100): Spending score from 1 to 100 (int64)

## Analysis Components

### 1. Data Loading and Preprocessing
- Loads the mall customer dataset
- Performs basic data exploration
- Scales features using StandardScaler

### 2. Exploratory Data Analysis (EDA)
- Scatter plot visualization of Annual Income vs Spending Score
- Color-coded by gender for additional insights

### 3. Clustering Analysis
- **Elbow Method**: Determines optimal number of clusters
- **Silhouette Score**: Validates clustering quality
- **K-means Clustering**: Primary clustering algorithm (5 clusters)
- **DBSCAN Clustering**: Bonus clustering algorithm

### 4. Visualizations
- Customer segments visualization
- Hexbin density plot
- Average spending score per cluster analysis

## Key Findings
The analysis reveals 5 distinct customer segments based on income and spending patterns:
- **Cluster 0**: Moderate spending (49.52 average score)
- **Cluster 1**: High spending (82.13 average score)
- **Cluster 2**: High spending (79.36 average score)
- **Cluster 3**: Low spending (17.11 average score)
- **Cluster 4**: Low spending (20.91 average score)

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Files
- `Task2.ipynb`: Main Jupyter notebook containing the analysis
- `Mall_Customers.csv.xls`: Dataset file
- `README.md`: Project documentation

## How to Run
1. Ensure you have the required Python packages installed
2. Open `Task2.ipynb` in Jupyter Notebook or JupyterLab
3. Run all cells to reproduce the analysis

## Dependencies
```
pandas
scikit-learn
matplotlib
seaborn
numpy
``` 