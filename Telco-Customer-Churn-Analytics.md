# Exploratory Data Analysis

## Overview

This section documents the data preparation and exploratory analysis performed to understand customer churn behavior.

The analysis focuses on customer demographics, contract types, internet services, additional services, payment methods, and customer lifecycle stages.

## Data Preparation

The dataset contains **7,043 customer records**.

The data preparation stage was performed using Python.

### Preparation Areas

- Data quality inspection
- Data type validation
- Missing value assessment
- Duplicate record assessment
- Feature preparation
- Dataset preparation for analysis

**Source code:** The cleaning and EDA notebooks are available in the project repository.

## Customer Overview

| Metric | Value |
|---|---:|
| Total Customers | 7,043 |
| Active Customers | 5,174 |
| Churned Customers | 1,869 |
| Overall Churn Rate | 26.54% |

## Contract Analysis

| Contract Type | Customer Share | Churn Rate |
|---|---:|---:|
| Month-to-month | 55.02% | 42.71% |
| One year | 20.91% | 11.27% |


| Two year | 24.07% | Approximately 5%–7% |

**Key insight:** Month-to-month customers represent the largest customer segment and have the highest churn rate.

## Internet Service Analysis

| Internet Service | Customer Count | Churn Rate |
|---|---:|---:|
| Fiber Optic | 3,096 | 41.89% |
| DSL | 2,421 | 18.96% |
| No Internet Service | 1,526 | 7.40% |

**Key insight:** Fiber Optic customers show the highest churn rate among the internet service segments.

## Customer Lifecycle Analysis

| Customer Segment | Customer Count | Churn Rate |
|---|---:|---:|
| New Customers | 2,186 | 47.40% |

| Early Customers | 1,024 | 28.70% |
| Growing Customers | 832 | 21.60% |
| Established Customers | 762 | 19.00% |
| Loyal Customers | 832 | 14.40% |
| Long-Term Customers | 1,407 | 6.60% |

**Key insight:** New Customers have the highest churn rate among lifecycle segments.

## Demographic Analysis

| Segment | Customer Count | Churn Rate |
|---|---:|---:|
| Senior Citizens | 1,090 | 41.68% |
| Non-Senior Citizens | 
<img width="1506" height="770" alt="04 09 2026_19 46 31_REC" src="https://github.com/user-attachments/assets/1c9997a9-1e28-43e5-ba1a-0e209b5cf0fc" />
5,953 | 23.61% |

Dependents show a negligible difference in churn:

| Segment | Churn Rate |
|---|---:|
| No Dependents | 30.04% |
| Has Dependents | 29.96% |

## Additional Services Analysis

| Digital Security Status | Churn Rate |
|---|---:|


| Without Security | 41.80% |
| With Security | 14.60% |

Digital Security is associated with a substantially lower churn rate.

## Payment and Billing Analysis

| Billing Type | Customer Share |
|---|---:|
| Paperless Billing | 40.78% |
| Printed Billing | 59.22% |

| Payment Method | Observed Churn Pattern |
|---|---|
| Mailed Check | Higher churn |
| Electronic Check | Moderate

 churn |
| Bank Transfer | Moderate churn |
| Credit Card (Automatic) | Lower churn |

## Correlation Analysis

| Relationship | Correlation |
|---|---:|
| Tenure and Total Charges | 0.83 |
| Tenure and Monthly Charges | 0.25 |

The strong relationship between Tenure and Total Charges suggests potential multicollinearity when both variables are used in predictive modeling.

## EDA Summary

- Short-term contracts are associated with higher churn.
- New customers are particularly vulne

rable.
- Fiber Optic customers represent a major retention opportunity.
- Senior Citizens show higher churn.
- Digital Security is associated with lower churn.
- Payment and billing behavior show different churn patterns.
<img width="1732" height="774" alt="04 09 2026_19 45 44_REC" src="https://github.com/user-attachments/assets/6e489872-95fe-4a2b-92a8-056eedb65c27" />
<img width="1698" height="682" alt="04 09 2026_19 45 25_REC" src="https://github.com/user-attachments/assets/c0ab8635-1a23-45c0-b633-21b68835a94a" />
<img width="1614" height="670" alt="04 09 2026_19 47 03_REC" src="https://github.com/user-attachments/assets/b798e552-76b0-4e58-a190-e11ab7b1bd6c" />
<img width="1171" height="738" alt="04 09 2026_19 47 21_REC" src="https://github.com/user-attachments/assets/245d9ca1-abc8-476f-bd64-1619fbc25fe5" />
<img width="1330" height="990" alt="04 09 2026_19 47 39_REC" src="https://github.com/user-attachments/assets/90b5c58f-6ba8-4a8b-a9ec-db3320eedc2d" />
<img width="1866" height="814" alt="04 09 2026_19 44 19_REC" src="https://github.com/user-attachments/assets/f81275d1-80bd-488e-b2d5-fa8d255c7d98" />
<img width="1910" height="696" alt="04 09 2026_19 44 49_REC" src="https://github.com/user-attachments/assets/796fe45d-de58-40fa-85ba-5d4e978de3c8" />
<img width="1182" height="966" alt="04 09 2026_19 48 20_REC" src="https://github.com/user-attachments/assets/1fabe212-30fd-4512-a2f7-61c55713b8f2" />
<img width="1634" height="816" alt="04 09 2026_19 48 36_REC" src="https://github.com/user-attachments/assets/6fe0315e-e2a0-4718-b8c1-6ed87bc4ec51" />
<img width="1012" height="966" alt="04 09 2026_19 48 02_REC" src="https://github.com/user-attachments/assets/9147fc48-4d75-4a46-a32a-ec6d7a8a30ea" />