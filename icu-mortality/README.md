# ICU mortality prediction

**[Open the notebook](icu_mortality.ipynb)** · [All projects](../README.md)

The original validation set included 15,592 ICU admissions. In 1,346 cases, the patient died during the hospital stay. The model flagged about three quarters of these cases, but most alerts were false alarms.

| Original validation result | Value |
|---|---:|
| Share of deaths the model flagged (recall) | 77% |
| Share of alerts that were correct (precision) | 31% |
| ROC AUC | 0.8933 |

I changed the split to keep each patient's admissions together and set aside a separate group to calibrate the scores. The notebook compares false alarms and missed cases at two thresholds.

**These figures come from the earlier model.** I tested the revised code on synthetic records because the original CSV was unavailable. Some measurements come from the first ICU day, so the study cannot establish how well an alert would work at admission.

**Data.** The original file had 77,956 rows and 186 columns. Its class counts match an 85% split of [WiDS Datathon 2020](https://www.kaggle.com/competitions/widsdatathon2020/data). The exact source and split remain unconfirmed.

**Run it.** Install the [dependencies](requirements.txt) with `python -m pip install -r requirements.txt`. Set `DATA` in `icu_mortality.ipynb` to an authorized CSV with `patient_id`, `hospital_death` and predictors. Choose **Run All** in Jupyter or VS Code. Keep the data and fitted model private.
