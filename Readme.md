# Mall Customer Segmentation Analysis

## Project Overview
This project performs customer segmentation analysis on mall customer data to help the mall management team better understand their customer base. Using unsupervised machine learning techniques, the analysis identifies distinct customer groups based on their annual income and spending behavior, enabling targeted marketing strategies and improved customer service.

## Table of Contents
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Future Improvements](#future-improvements)

## Business Problem
The mall management team needs to understand their diverse customer base to:
- Develop targeted marketing campaigns
- Optimize product placement and pricing strategies
- Improve customer retention and satisfaction
- Allocate resources more effectively

By segmenting customers into distinct groups, the mall can tailor their approach to meet the specific needs and preferences of each customer segment.

## Dataset
**Source:** Mall_Customers.csv

The dataset contains 200 customer records with the following attributes:
- **CustomerID:** Unique identifier for each customer
- **Genre:** Gender of the customer (Male/Female)
- **Age:** Age of the customer
- **Annual Income:** Customer's annual income (in thousands)
- **Spending Score:** Score assigned by the mall based on customer behavior and spending patterns (1-100)

### Feature Selection
After exploratory data analysis, the following features were selected for clustering:
- **Annual Income (k$)** - Index 3
- **Spending Score (1-100)** - Index 4

Variables like CustomerID, Genre, and Age were excluded from the clustering model as they did not contribute significantly to identifying meaningful spending patterns.

## Methodology

### Clustering Approaches Tested
1. **K-Means Clustering** ✓ (Selected Model)
2. **Hierarchical Clustering**

### K-Means Implementation
The K-Means algorithm was chosen as it produced the most interpretable and actionable customer segments.

**Steps:**
1. **Data Preprocessing:** Loaded and prepared the dataset, selecting relevant features
2. **Optimal Cluster Determination:** Used the Elbow Method to identify the optimal number of clusters
3. **Model Training:** Applied K-Means algorithm with 5 clusters
4. **Visualization:** Created scatter plots to visualize customer segments

**Why K-Means?**
- Clear separation between clusters
- Better interpretability for business stakeholders
- Faster computation and scalability
- Well-defined centroids for each customer segment

## Results

### Five Distinct Customer Segments Identified:

1. **Cluster 1 (Red)** - Low Income, Low Spending
   - Budget-conscious customers with limited purchasing power

2. **Cluster 2 (Blue)** - Low Income, High Spending
   - Aspirational shoppers who spend beyond their income level

3. **Cluster 3 (Green)** - Medium Income, Medium Spending
   - Average customers with balanced spending habits

4. **Cluster 4 (Magenta)** - High Income, Low Spending
   - High earners who are selective with purchases

5. **Cluster 5 (Cyan)** - High Income, High Spending
   - Premium customers - the most valuable segment

### Visualization
The final model includes a scatter plot showing:
- Customer distribution across income and spending dimensions
- Cluster centroids (yellow) representing the center of each segment
- Clear visual separation between different customer groups

## Installation

### Prerequisites
- Python 3.12.7 or higher
- pip package manager

### Required Libraries
```bash
pip install numpy
pip install pandas
pip install matplotlib
pip install scikit-learn
```

Or install all dependencies at once:
```bash
pip install numpy pandas matplotlib scikit-learn
```

## Usage

1. **Clone the repository:**
```bash
git clone <git@github.com:Star-obiero/Mall-Customer-Segmentation-Analysis.git>
cd <Mall Customer Segmentation Analysis>
```

2. **Ensure the dataset is in the project directory:**
   - Place `Mall_Customers.csv` in the same folder as the notebook

3. **Run the Jupyter Notebook:**
```bash
jupyter notebook k_means.ipynb
```

4. **Execute cells sequentially:**
   - Import libraries
   - Load the dataset
   - Apply the Elbow Method
   - Train the K-Means model
   - Visualize the clusters

## Key Findings

### Business Insights:

- **Target High-Value Customers (Cluster 5):** Focus retention programs on high-income, high-spending customers
- **Upsell Opportunities (Cluster 4):** Develop strategies to convert high-income, low-spending customers into more active shoppers
- **Budget Line Expansion (Cluster 1):** Create affordable product lines for budget-conscious segments
- **Credit/Financing Options (Cluster 2):** Offer payment plans for aspirational shoppers
- **Loyalty Programs (Cluster 3):** Maintain engagement with the stable middle segment

### Model Performance:
- Successfully segmented 200 customers into 5 distinct groups
- Clear cluster separation indicates strong model performance
- Elbow Method confirmed 5 as the optimal number of clusters

## Technologies Used

- **Python 3.12.7** - Programming language
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Scikit-learn** - Machine learning algorithms (KMeans)
- **Jupyter Notebook** - Interactive development environment

## Future Improvements

1. **Feature Engineering:**
   - Include age and gender in multi-dimensional clustering
   - Consider temporal patterns if historical data becomes available

2. **Advanced Techniques:**
   - Implement DBSCAN for density-based clustering
   - Try Gaussian Mixture Models for probabilistic clustering
   - Apply dimensionality reduction (PCA) for high-dimensional data

3. **Model Validation:**
   - Calculate silhouette scores for cluster quality assessment
   - Perform cluster stability analysis
   - Use Davies-Bouldin Index for cluster evaluation

4. **Business Integration:**
   - Develop customer profiling dashboards
   - Create automated segmentation pipeline
   - Implement real-time customer classification

5. **Extended Analysis:**
   - Conduct RFM (Recency, Frequency, Monetary) analysis
   - Predict customer lifetime value
   - Identify churn risks within segments

## Project Structure
```
.
├── k_means.ipynb           # Main analysis notebook
├── Mall_Customers.csv      # Customer dataset
└── README.md              # Project documentation
```

## Author
Data Science Project - Mall Customer Segmentation

Prince Obiero
## License
This project is available for educational and analytical purposes.

## Acknowledgments
- Mall management team for providing the customer dataset
- Scikit-learn community for excellent machine learning tools

---

**Note:** This analysis uses anonymized customer data. All customer identifiers are for demonstration purposes only and do not represent real individuals.