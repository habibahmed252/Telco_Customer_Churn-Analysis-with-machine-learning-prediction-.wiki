## Overview

The project extends the descriptive analytics into predictive analytics by developing a machine learning model for customer churn prediction.

The model is deployed through a Streamlit application.

## Machine Learning Objective

The objective is to predict whether a customer is likely to churn based on customer characteristics and service-related information.

This supports proactive retention decisions by helping identify customers who may require additional attention.

## Prediction Workflow

```text
Customer Data
      ↓
Data Preparation
      ↓
Feature Preparation
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Churn Prediction
      ↓
Streamlit Deployment
```

## Data Preparation for Modeling

The modeling dataset is prepared using customer demographics, contract information, internet service, additional services, payment methods, billing type, tenure, and monthly charges.

**Source code:** The machine learning files are available in the project repository.

## Model Development

| Item | Details |
|---|---|
| Target Variable | Customer Churn |
| Model Type | See the machine learning source code |
| Input Features | See the final feature preparation code |
| Training Method | See the model training code |
| Evaluation Metrics | See the model evaluation results |

## Model Evaluation

The model should be evaluated using appropriate classification metrics.

| Metric | Result |
|---|---|
| Accuracy | See model evaluation results |
| Precision | See model evaluation results |
| Recall | See model evaluation results |
| F1-Score | See model evaluation results |
| ROC-AUC | See model evaluation results |

## Prediction Workflow

1. Enter customer information.
2. Submit the input.
3. The application processes the features.
4. The model generates a prediction.
5. The result is displayed in the Streamlit interface.

## Streamlit Application

The machine learning model is deployed through a Streamlit application.

### Live Application

[Open the Live Streamlit App](https://txdtvfy3auggwjzd8g5iqb.streamlit.app/)

### Application Screenshot

<img width="1858" height="1063" alt="04 09 2026_22 47 36_REC" src="https://github.com/user-attachments/assets/81fdbc05-243f-4883-8749-53b499caf7ae" />
<img width="1866" height="1057" alt="04 09 2026_22 48 25_REC" src="https://github.com/user-attachments/assets/879c2c10-b496-4d97-85b5-844b13e8adc6" />
<img width="1834" height="990" alt="04 09 2026_22 48 51_REC" src="https://github.com/user-attachments/assets/12be5e95-b68e-4407-9aab-04ec661e3354" />
<img width="1257" height="832" alt="04 09 2026_22 58 08_REC" src="https://github.com/user-attachments/assets/ed1697a2-6b53-4c09-8bfa-a3ebe54b124d" />


## Deployment Resources

| Resource | Link |
|---|---|
| Live Application | [Open the Streamlit App](https://txdtvfy3auggwjzd8g5iqb.streamlit.app/) |
| Source Code | [View the GitHub Repository](https://github.com/habibahmed252/Telco_Customer_Churn-Analysis-with-machine-learning-prediction-.git) |
| Full Project Walkthrough | [Watch the video](https://youtu.be/CguUTpJv0KQ?si=GODAch5CEnWETh9b) |

## How to Run Locally

Use the actual file names and commands from the repository.

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Machine Learning Limitations

The predictive model should be interpreted as a decision-support tool rather than a guarantee of customer behavior.

Model performance depends on the quality of the available data and the features used during training.

## Conclusion

The machine learning component extends the project from understanding customer churn to supporting proactive churn prediction.

The Streamlit deployment makes the model accessible through an interactive application.
