# Big Data Customer Analytics with Apache Spark

Term project for *Special Topics in Engineering II* (Fatih Sultan Mehmet Vakif University, Software Engineering).

The project uses Apache Spark to analyze about 540,000 transactions from a UK-based online retailer. It covers three ways of working with data in Spark: RDD-based MapReduce, Spark SQL and Spark ML. The goal is not only to process the data, but to turn it into information a business could act on: which markets bring revenue, who the most valuable customers are, and which customers are at risk of leaving.

**Tech stack:** PySpark (RDD, Spark SQL, Spark ML), pandas, scikit-learn, Matplotlib, Seaborn, Jupyter

## Dataset

[Online Retail Data Set](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI Machine Learning Repository): 541,909 transactions from December 2010 to December 2011, with invoice, product, quantity, price, customer ID and country.

After removing rows without a customer ID and returned or cancelled orders (negative quantity), **397,924 transactions from 4,339 customers** remain for the customer-level analysis.

## Project structure

```
notebooks/
  01_mapreduce_revenue_by_country.ipynb   # RDD MapReduce: total revenue per country
  02_spark_sql_customer_queries.ipynb     # Spark SQL: high-value customers, order value by country
  03_rfm_segmentation_kmeans.ipynb        # RFM features + K-Means customer segmentation
  04_churn_classification_logreg.ipynb    # Churn classification with logistic regression
report/
  Term_Project_Report.pdf                 # Full project report
```

## Pipeline and results

### 1. Revenue by country with MapReduce (RDD)
Each transaction is mapped to a `(country, revenue)` pair and combined with `reduceByKey`. Cancelled invoices and negative quantities are filtered out in the map step.

- The United Kingdom brings about £8.8M, far ahead of every other market.
- The next largest markets are the Netherlands, Ireland (EIRE), Germany and France (about £0.2–0.3M each).

### 2. Customer queries with Spark SQL
The data is registered as a temporary view and analyzed with nested queries, `GROUP BY` and `HAVING`:

- **High-value customers:** customers with more than £10,000 total revenue, ranked by revenue.
- **Order value by country:** countries whose average order value is above the global average. Singapore, the Netherlands and Australia have the highest average order values, even though their total revenue is much lower than the UK's.

### 3. Customer segmentation with RFM and K-Means
For each customer, three features are built: **Recency** (days since last purchase), **Frequency** (number of purchases) and **Monetary** (total spend). The features are standardized and clustered with K-Means. k = 3 was chosen with the elbow method.

**Silhouette score: 0.75**

| Segment | Customers | Avg. recency (days) | Avg. frequency | Avg. spend (£) |
|---|---|---|---|---|
| Standard | 3,244 | 41 | 102 | 2,010 |
| At-risk | 1,080 | 247 | 28 | 637 |
| VIP | 15 | 4 | 2,513 | 113,548 |

The VIP group is very small but spends more than 50 times as much as a standard customer, so it is worth handling separately.

### 4. Churn classification with logistic regression
A customer is labeled as **churned** if they have not purchased for longer than the average recency (**92 days**). This gives 1,424 churned and 2,915 active customers.

A logistic regression model is trained on **Frequency and Monetary only**. Recency is deliberately left out: the label is created from recency, so using it as a feature would leak the answer into the model and make the results look better than they really are.

**AUC on a 20% hold-out set: 0.75**

The notebook also includes the ROC curve, the confusion matrix, the model coefficients and the distribution of predicted churn probabilities.

## How to run

1. Install Java (8, 11 or 17) and the Python packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Download the dataset from UCI, convert it to CSV and save it as `online_retail.csv` **in the `notebooks/` folder** (the notebooks read it from their own folder).
3. Start Jupyter and run the notebooks in order:
   ```bash
   jupyter notebook notebooks/
   ```

> Note: Code comments and some printed outputs in the notebooks are in Turkish. The full English explanation is in the [project report](report/Term_Project_Report.pdf).

## Author

Ömer Talha Yurttutan · [LinkedIn](https://www.linkedin.com/in/%C3%B6mer-talha-yurttutan-15351723b/)
