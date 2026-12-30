# Machine Learning Projects

Three studies in clustering, image classification and risk estimation. Each folder contains a notebook, a short write-up and the packages needed to run it.

| Project | Approach | Finding or status |
|---|---|---|
| [Customer segmentation](customer-segmentation/) | PCA, K-Means and Gaussian mixtures | The higher-spending group averaged 2.0 discounted purchases versus 2.5 in the other group. |
| [CIFAR-10 image classification](cifar10-cnn/) | Convolutional network in PyTorch | 78.66% test accuracy over 25 epochs. Cats and dogs were the most frequently confused pair. |
| [ICU mortality prediction](icu-mortality/) | XGBoost, probability calibration and SHAP | Patient separation and scoring tested on synthetic data. Evaluation on real records is pending. |

## Running a project

Use Python 3.12. Open a terminal in the project folder and create a virtual environment. Check that project's README for data access and CPU installation options.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

In Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`. Open the notebook and run the cells in order. The ICU project requires an authorized local CSV. Datasets and trained models are excluded from this collection.
