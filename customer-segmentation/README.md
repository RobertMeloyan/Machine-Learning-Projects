# Customer segmentation

**[Open the notebook](customer_segmentation.ipynb)** · [All projects](../README.md)

Among 2,216 customers, the group that spent more on wine and meat bought less often at a discount. It averaged **2.0 discounted purchases per customer**, compared with 2.5 in the other group.

| Group | Customers | Mean wine spend | Mean meat spend | Mean discounted purchases |
|---|---:|---:|---:|---:|
| Lower spending | 1,344 | 108.0 | 38.2 | 2.5 |
| Higher spending | 872 | 608.9 | 365.6 | 2.0 |

I tried two through eight clusters. Two gave the highest silhouette score (0.305). K-Means found the same split with ten other random seeds, though a Gaussian mixture grouped some customers differently.

Discount purchases were one of the inputs. To find out whether a promotion would change spending, I'd test the offer within each group.

**Data.** The notebook reads a [public copy](https://github.com/business-science/free_r_tips/blob/f626ef0eca76a306202858a5f99c5909b32d9f64/063_tidyclust/data/marketing_campaign.csv) of [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis). It also accepts a local `marketing_campaign.csv` with commas or tabs.

**Run it.** Install the [dependencies](requirements.txt) with `python -m pip install -r requirements.txt`. Open `customer_segmentation.ipynb` in Jupyter or VS Code and choose **Run All**.
