# 🛍️ Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project aims to segment a customer dataset using **K-Means clustering** to identify distinct customer groups based on their purchasing behavior and demographics. By understanding these segments, a business can develop targeted marketing strategies to better meet the needs of each customer group.

## 📊 Dataset
The dataset contains information about various customer purchases, including item details, purchase amounts, customer demographics, and purchasing habits. It consists of 3900 rows and 19 columns, with no missing or duplicate values.

## 🔍 Key Findings
1. **Data Preprocessing is Crucial**: The raw data contained inconsistencies in categorical variables like Gender and Frequency of Purchases, which needed to be standardized to ensure data quality.
2. **Numerical Data Distribution**: The numerical features (Purchase Amount, Review Rating, Previous Purchases, and Age) were not normally distributed, but they also did not contain any significant outliers.
3. **Optimal Number of Clusters**: Using both the Elbow Method and Silhouette Score, the optimal number of clusters for this dataset was determined to be 4.
4. **Customer Segmentation**: The K-Means model successfully segmented the customers into four distinct groups.
5. **Customer Demographics**: Most customers are located in the Southern US, primarily purchase clothes, favor a size M, and prefer neutral colors.

## 📈 Steps
1. **Data Cleaning**: Inconsistencies in the 'Gender' and 'Frequency of Purchases' columns were identified and corrected. Engineered a new feature, Age, from the Birth Date column. In addition, the 'Location' and 'Color' columns were categorized into broader 'Region' and 'Main Color' groups to reduce the number of unique values for later encoding. The original 'Customer ID', 'Birth Date', and 'Color' columns were then dropped.
2. **Preprocessing**:
To prepare the data for the clustering algorithm, categorical features were converted into a numerical format. **Ordinal Encoding** was applied to 'Size' and 'Frequency of Purchases' due to their inherent order, while **One-Hot Encoding** was used for all other categorical variables. All numerical features were then scaled using **RobustScaler**. **Principal Component Analysis (PCA)** was applied to the preprocessed data to reduce the number of features while retaining most of the variance and the first three principal components were selected.
3. **Modeling and Evaluation**:
The **K-Means clustering** algorithm was used to segment the customer data. The optimal number of clusters, or 'k', was determined to be 4 by analyzing the **Elbow Method** and **Silhouette Score** plots. The model was then run with 4 clusters, and the characteristics of each cluster were analyzed by inverse transforming the data back to its original state.

## 💡 Conclusion
The K-Means clustering model successfully identified four distinct customer segments. Although the numerical features of these clusters are similar, there are notable differences in their categorical features. Based on these characteristics, specific, tailored marketing strategies can be designed to effectively target each customer segment.

## 🔮 Possible Future Works
1. **Advanced Clustering**: Explore other clustering algorithms like DBSCAN or Gaussian Mixture Models for potentially more nuanced segmentation.
2. **Deep Dive into Clusters:** Conduct a more in-depth analysis of each cluster's purchasing behavior, preferences, and demographics to create highly personalized marketing campaigns.
3. **Predictive Modeling**: Use the created clusters as a feature in a supervised machine learning model to predict future customer behavior or churn.

## 👨‍💻 Author
**Liliana Djaja Witama** | Undergraduate Data Science Student at BINUS University
