# Customer segmentation

Do high-spending customers make more purchases on discount? In this sample, the group with higher average spending on wine and meat made **fewer** discounted purchases per customer.

| Group | Customers | Mean income | Wine spend | Meat spend | Discount purchases |
|---|---:|---:|---:|---:|---:|
| Lower spend | 1,344 (60.6%) | 39,170 | 108 | 38 | 2.5 |
| Higher spend | 872 (39.4%) | 72,403 | 609 | 366 | 2.0 |

All figures after the customer count are group means. These differences describe past purchases. A randomized offer would help test whether discounts actually change spending.

## Why two groups?

I excluded the customer ID, two constant fields and 24 records with missing income. After scaling 23 numeric features, 12 principal components retained 80.9% of the variance. K-Means gave its highest silhouette score at two clusters (0.305) across the seven options I tried.

Ten other seeds produced the same partition. A Gaussian mixture gave a different grouping (adjusted Rand index 0.597), so the boundaries depend on the model. The [notebook](customer_segmentation.ipynb) shows the scores and a UMAP view.

## Run

Follow the [setup instructions](../README.md#running-a-project) in this folder. The notebook reads a local tab-separated `marketing_campaign.csv` or downloads version 1 of [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) with KaggleHub.

For the saved run, I used a [public copy](https://github.com/business-science/free_r_tips/blob/f626ef0eca76a306202858a5f99c5909b32d9f64/063_tidyclust/data/marketing_campaign.csv) converted to tab-separated text. The group sizes and means match the original notebook.
