# In-hospital mortality among ICU admissions

How many deaths would a model miss at different alert thresholds? This [notebook](icu_mortality.ipynb) compares missed cases and false alarms using records from the first ICU day. The outcome is death at any point in the hospital stay.

## Evaluation

- Split by patient before selecting features. Repeated admissions stay together. Roughly 60% of records train the model, 20% calibrate its probabilities and 20% form the final test.
- Exclude identifiers and the two APACHE mortality predictions. Estimate missingness, imputation values and category mappings using training records only.
- Fit a class-weighted XGBoost model. Use logistic regression on a separate sample to calibrate its raw scores.
- Report ROC AUC, average precision, Brier score and errors at two illustrative thresholds. The SHAP plot summarizes contributions to model scores across records.

The earlier validation run reported ROC AUC 0.8933 and precision 0.31 for the death class. The evaluation procedure has changed. **A new test score is pending** because the original CSV was unavailable. The revised workflow was checked on synthetic data.

This is a retrospective study. Some first-day measurements may come after the point when a decision would be needed. These results cannot establish safety at admission or generalization to another hospital.

## Run with authorized data

1. Follow the [setup instructions](../README.md#running-a-project). Keep the data outside the repository.
2. Set `DATA` in the first cell to the path of your CSV. It must include `patient_id`, binary `hospital_death` and the predictor columns.
3. Run the notebook. It saves the preprocessor, model and calibrator together in `models/icu.joblib`. Keep the fitted file private.

The original `icu_train.csv` had 77,956 rows and 186 columns. Its class counts match a stratified 85% subset of [WiDS Datathon 2020](https://www.kaggle.com/competitions/widsdatathon2020/data). The exact split is unknown. Using the competition's full `training_v2.csv` under its terms would produce a separate experiment.
