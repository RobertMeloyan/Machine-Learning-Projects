# Robert Meloyan | Machine learning and deep learning

Three projects on shopping habits, image classification and ICU mortality. Open a notebook to read the code on GitHub. The first two include charts and results. The ICU notebook requires a separate dataset to run.

| Project | What I found | Notebook |
|---|---|---|
| [Customer segmentation](customer-segmentation/) | The higher-spending group averaged 2.0 discounted purchases per customer, compared with 2.5 in the other group. | [PCA and K-Means](customer-segmentation/customer_segmentation.ipynb) |
| [CIFAR-10](cifar10-cnn/) | The CNN classified 7,866 of 10,000 images correctly (78.66%). Cats and dogs accounted for 282 errors. | [Image classification in PyTorch](cifar10-cnn/cifar10_cnn.ipynb) |
| [ICU mortality](icu-mortality/) | In the original validation run, 31% of alerts corresponded to deaths. I tested the revised code on synthetic records only. | [XGBoost and calibration](icu-mortality/icu_mortality.ipynb) |

## Run a notebook

Each folder contains a notebook, a README and a list of dependencies. With Python 3.12, open a terminal in the project folder and run

```bash
python -m pip install -r requirements.txt
```

Open the notebook in Jupyter or VS Code, select the same Python environment and choose **Run All**.

Start with customer segmentation for the quickest example. CIFAR-10 downloads the images and trains for 25 epochs. The ICU notebook requires an authorized local CSV.
