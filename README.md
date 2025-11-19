# customer_segmentation
This documentation explains a simple customer segmentation example using K-Means clustering. The process includes loading a dataset, preprocessing it, applying clustering, and visualizing the results.

1. Importing Required Libraries
The following Python libraries are used: - pandas: Data manipulation - matplotlib: Visualization - sklearn.preprocessing.StandardScaler: Feature scaling - sklearn.cluster.KMeans: Clustering algorithm

2. Sample Dataset
A sample dataset containing customer details is used: - CustomerID - Age - Annual Income (k$) - Spending Score (1–100)
The dataset is stored in a dictionary and converted to a Pandas DataFrame.

3. Feature Selection
The model uses the following numerical features as input for clustering: - Age - Annual Income - Spending Score
These features are extracted into variable X.

4. Data Standardization
K-Means clustering performs better when features are on the same scale.
StandardScaler() is used to: - Normalize the values - Convert data to standard normal distribution
The standardized data is stored in X_scaled.

5. Applying K-Means Clustering
K-Means is configured with: - n_clusters = 3 (three customer segments) - random_state = 42 (for consistent results) - n_init = 10 (number of initial centroid attempts)
The resulting cluster labels are added to the DataFrame as a new column named Cluster.

6. Visualizing the Clusters
A scatter plot is created using: - X-axis: Annual Income - Y-axis: Spending Score - Point Color: Cluster group
The visualization helps in understanding how customers are grouped.

7. Summary
This example demonstrates: - How to prepare data for clustering - How to apply K-Means - How to visualize segmentation results
It serves as a foundational example for customer segmentation and can be extended with additional features or datasets.
Google Colab Notebook Link
You can access the interactive notebook here: https://colab.research.google.com/drive/1FW4HoLwwnhMLq3lzxPjaJ6J80ZaFG1AD?usp=sharing
