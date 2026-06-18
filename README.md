# Customer Churn Prediction Model

## Project Overview

This project focuses on building a machine learning model to predict whether a customer is likely to churn within the next 60 days.

The main goal was to identify customers who may leave soon so that the business can take action before churn actually happens. The model can be used to support retention campaigns and help teams focus on customers that are at higher risk.

In this part of the project I worked on data preparation model training model evaluation and threshold selection.

---

## Dataset

**Source Dataset**

* rfm_modeling_snapshot.csv

**Total Customers**

* 2,400

**Target Variable**

* churn_next_60d

---

## Repository Structure

```text
.
├── README.md
├── churn_model.ipynb
├── model.pkl
├── metrics.json
├── error_analysis.md
├── model_card.md
└── requirements.txt
```

---

## Project Workflow

### 1. Data Preparation

The dataset was loaded and reviewed before model training.

Steps performed:

* Loaded the modelling dataset
* Removed fields that could cause leakage
* Encoded categorical features
* Used the provided train validation and test split

---

### 2. Leakage Prevention

Special attention was given to avoiding data leakage.

The following columns were excluded:

* customer_id
* snapshot_date
* split
* churn_next_60d

Only information available before the prediction period was used.

---

### 3. Models Trained

Two models were trained and compared.

#### Baseline Model

* Logistic Regression

#### Advanced Model

* Random Forest

---

### 4. Model Selection

After comparing both models the Logistic Regression model performed better overall and was selected as the final model.

Selection was based on:

* Recall
* F1 Score
* ROC-AUC

---

## Final Model Performance

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 80.36% |
| Precision | 81.48% |
| Recall    | 78.57% |
| F1 Score  | 80.00% |
| ROC-AUC   | 88.57% |

The results show that the model performs well at identifying customers who are likely to churn while maintaining a good balance between precision and recall.

---

## Threshold Selection

Different probability thresholds were tested before selecting the final cutoff.

**Selected Threshold**

```text
0.40
```

This threshold provided the best balance between recall and precision while also supporting retention focused business decisions.

---

## Feature Importance

### Strong Churn Indicators

The following features had the strongest relationship with churn:

1. return_rate_180d
2. avg_discount_pct_180d
3. negative_ticket_rate_90d
4. ticket_count_90d

### Strong Retention Indicators

The following features were associated with customer retention:

1. loyalty_tier_Platinum
2. acquisition_channel_Organic
3. frequency_180d
4. campaign_clicks_30d

---

## Saving and Loading the Model

### Save Model

```python
import joblib

joblib.dump(log_model, "model.pkl")
```

### Load Model

```python
import joblib

model = joblib.load("model.pkl")
```

---

## Business Impact

This model can help the business:

* Prioritise retention campaigns
* Reduce customer churn
* Improve customer lifetime value
* Optimise marketing budget allocation

---

## Conclusion

The churn prediction model was able to identify customers who are at risk of leaving with strong overall performance. By combining proper feature preparation leakage prevention and model evaluation the final solution provides a practical tool that can support customer retention efforts and improve business outcomes.
