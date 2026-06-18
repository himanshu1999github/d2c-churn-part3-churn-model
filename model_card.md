# Model Card

## Model Name

**Customer Churn Prediction Model v1**

---

## What This Model Does

This model predicts whether a customer is likely to churn within the next 60 days.

The purpose of the model is to help identify customers who may leave soon so that retention actions can be taken before churn happens.

Some possible use cases are:

* Customer retention campaigns
* Marketing prioritisation
* Loyalty program targeting
* Customer success activities
* Revenue protection

---

## Intended Users

This model is mainly designed for business teams that work with customer retention and engagement.

Possible users include:

* Marketing Teams
* CRM Teams
* Customer Success Teams
* Product Managers
* Business Leaders

---

## Data Used

### Dataset

```text id="v9zq5e"
rfm_modeling_snapshot.csv
```

### Dataset Size

* 2,400 customers

### Features Included

The model uses information related to:

* Transaction history
* RFM metrics
* Return behaviour
* Support interactions
* Loyalty membership
* Website engagement
* Marketing engagement

### Target Variable

```text id="tk3mza"
churn_next_60d
```

---

## Leakage Prevention

One important goal during model development was to avoid data leakage.

Only information available on or before the customer snapshot date was used.

The following fields were removed before training:

* customer_id
* snapshot_date
* split
* churn_next_60d

No future information was included in the model inputs.

---

## Modeling Approach

Two different models were trained and compared.

### Baseline Model

* Logistic Regression

### Alternative Model

* Random Forest

### Final Selected Model

* Logistic Regression

### Why Logistic Regression?

Even though Random Forest was tested the Logistic Regression model produced better overall results on the evaluation metrics used in this project.

It achieved stronger:

* Recall
* F1 Score
* ROC-AUC

---

## Model Performance

### Test Set Results

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 80.36% |
| Precision | 81.48% |
| Recall    | 78.57% |
| F1 Score  | 80.00% |
| ROC-AUC   | 88.57% |

### Decision Threshold

```text id="4zebsp"
0.40
```

This threshold gave a good balance between precision and recall while still supporting retention focused business decisions.

---

## Important Features

### Features Associated With Churn

The strongest churn indicators were:

1. return_rate_180d
2. avg_discount_pct_180d
3. negative_ticket_rate_90d
4. category_diversity_180d

### Features Associated With Retention

The strongest retention indicators were:

1. loyalty_tier_Platinum
2. acquisition_channel_Organic
3. frequency_180d
4. campaign_clicks_30d

---

## Limitations

Like any machine learning model this one has some limitations.

The model may struggle when:

* Customer behaviour changes suddenly
* New customers have very little history
* External events affect customer activity
* Product related issues are not captured in the available features

Model performance may also reduce over time as customer behaviour changes.

---

## Ethical Considerations

A few risks should be considered when using this model.

Possible concerns include:

* Sending too many retention campaigns
* Excessive discount offers
* Uneven treatment of customer groups
* Making decisions only from model predictions

The model should support decision making and not replace human judgement.

---

## Monitoring

The following metrics should be tracked regularly after deployment:

* Recall
* Precision
* ROC-AUC
* Churn rate changes
* Feature drift
* Campaign response rates

If performance starts dropping the model should be retrained.

---

## When Not To Use This Model

This model should not be used:

* As the only factor in customer decisions
* For legal decisions
* For regulatory decisions
* For credit risk assessment
* Without periodic retraining
* On customer populations very different from the training data

---

## Recommendation

This model works best as a prioritisation tool.

Customers predicted as high risk should be reviewed and then targeted using retention actions that make sense for their business value and engagement history.

The model helps narrow down where attention should be focused but final decisions should still involve business judgement.
