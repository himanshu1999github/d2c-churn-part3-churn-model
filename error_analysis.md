# Error Analysis

## Overview

After training the final churn prediction model I spent some time looking at the mistakes made by the model.

Model metrics alone do not tell the complete story. Error analysis helps understand where the model performs well and where it struggles. In churn prediction this is especially important because different types of errors have different business impacts.

The final model used was Logistic Regression with a decision threshold of **0.40**.

### Test Performance

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 80.36% |
| Precision | 81.48% |
| Recall    | 78.57% |
| F1 Score  | 80.00% |
| ROC-AUC   | 88.57% |

### Confusion Matrix

| Actual / Predicted | Non-Churn | Churn |
| ------------------ | --------: | ----: |
| Non-Churn          |       138 |    30 |
| Churn              |        36 |   132 |

---

## False Positive Analysis

False Positives are customers that were predicted to churn but actually stayed active.

From a business point of view this usually means retention resources may be used on customers who did not really need intervention. Even though this creates some extra cost it is generally less damaging than missing an actual churned customer.

### Example Cases

### FP Case #108

**Customer Profile**

* Recency: 92 days
* Frequency: 2 orders
* Monetary Value: ₹1,622
* Predicted Churn Probability: 51.2%

**Observation**

The customer showed some inactivity and low purchase behaviour so the model classified them as churn risk. However the customer remained active.

**Suggested Action**

A simple reminder campaign would probably be enough.

---

### FP Case #247

**Customer Profile**

* Recency: 71 days
* Monetary Value: ₹1,182
* Discount Usage: 31%

**Observation**

The model may have interpreted high discount usage as a churn signal.

**Suggested Action**

Monitor future behaviour before offering aggressive discounts.

---

### FP Case #334

**Customer Profile**

* Recency: 148 days
* Predicted Churn Probability: 74.4%

**Observation**

Customer appeared inactive but eventually returned.

**Suggested Action**

Keep similar customers under observation.

---

### FP Case #436

**Customer Profile**

* Recency: 151 days
* Predicted Churn Probability: 92.7%

**Observation**

Strong churn indicators were present but the customer came back naturally.

**Suggested Action**

Study possible recovery triggers that caused the return.

---

### FP Case #490

**Customer Profile**

* Return Rate: 100%
* Support Ticket Present
* Predicted Churn Probability: 75.3%

**Observation**

The model correctly detected dissatisfaction signals but the customer still remained active.

**Suggested Action**

Continue monitoring customer experience and product satisfaction.

---

## False Negative Analysis

False Negatives are customers predicted as safe who later churned.

These are usually the most costly mistakes because the business misses a chance to take retention action before the customer leaves.

### Example Cases

### FN Case #87

**Customer Profile**

* Recency: 98 days
* Predicted Churn Probability: 38.5%

**Observation**

The customer showed some churn signals but remained below the selected threshold.

**Business Impact**

Missed retention opportunity.

---

### FN Case #183

**Customer Profile**

* Recency: 14 days
* Monetary Value: ₹2,456
* Predicted Churn Probability: 6.7%

**Observation**

Customer looked healthy based on historical activity but churned unexpectedly.

**Business Impact**

Sudden behavioural changes are difficult for the model to capture.

---

### FN Case #246

**Customer Profile**

* Discount Usage: 50%
* Predicted Churn Probability: 27.3%

**Observation**

Heavy use of discounts may have hidden the actual churn risk.

**Business Impact**

Possible over dependence on promotions.

---

### FN Case #277

**Customer Profile**

* Support Ticket Present
* Predicted Churn Probability: 49.6%

**Observation**

Customer was very close to the selected threshold.

**Business Impact**

Small threshold changes could affect classification.

---

### FN Case #378

**Customer Profile**

* Low Spend
* Low Frequency
* Predicted Churn Probability: 46.2%

**Observation**

Customer behaviour was borderline and difficult to classify correctly.

**Business Impact**

Early churn warning signs may have been missed.

---

## Key Learnings

A large number of false positives involved customers who looked inactive but eventually returned.

False negatives were often customers that appeared healthy based on past behaviour but later churned unexpectedly.

This suggests that churn behaviour is not always visible through traditional historical features alone.

---

## Possible Improvements

Some ideas that could improve future model performance:

* More detailed engagement metrics
* Session trend analysis
* Campaign response history
* Time based behavioural features
* Better probability calibration

---

## Conclusion

The model achieves a good balance between precision and recall and provides useful business value for retention planning.

While some prediction errors still exist the analysis shows that most mistakes are understandable and provide useful direction for future model improvements.
