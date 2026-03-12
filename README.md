# PCA and Clustering Assignment – Wine Dataset

 ## Dataset

Wine Dataset (wine.csv)

 ## Objective

The objective of this assignment is to understand how Principal Component Analysis (PCA) can be used for dimensionality reduction and how clustering results change when PCA is applied before clustering.

 Tasks Performed

 1. Exploratory Data Analysis (EDA)

* Loaded the wine dataset.
* Checked dataset structure and basic statistics.
* Visualized feature distributions using histograms.
* Analyzed correlations between features using a correlation heatmap.

 2. Data Preprocessing

* Standardized the dataset using StandardScaler to ensure that all features have mean 0 and standard deviation 1.

### 3. Dimensionality Reduction using PCA

* Applied Principal Component Analysis (PCA).
* Identified the number of important principal components using explained variance and scree plot.
* Transformed the dataset into principal components.

### 4. Clustering on Original Data

* Applied K-Means clustering on the standardized dataset.
* Visualized clustering results.
* Evaluated clustering performance using Silhouette Score and Davies-Bouldin Index.

### 5. Clustering on PCA Transformed Data

* Applied K-Means clustering on PCA-transformed dataset.
* Visualized PCA clusters using scatter plot.

### 6. Comparison and Analysis

* Compared clustering results obtained from original dataset and PCA-transformed dataset.
* Analyzed how dimensionality reduction impacts clustering performance and visualization.

### 7. Conclusion

PCA helped reduce the dimensionality of the dataset while preserving most of the important information.
Clustering after PCA made the clusters easier to visualize and reduced computational complexity.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

