## Data Cleaning

The raw dataset (106,000 rows, 12 columns) had significant data quality issues 
typical of real-world financial transaction data, including ~27% missing values 
across most columns, inconsistent text formatting, and mixed date formats.

### Steps Performed

1. **Irrelevant Column Removal**
   - Dropped `random_code` (non-meaningful identifier with no business value)
   - Dropped `legacy_flag` (~50% missing, only one unique value — zero variance)

2. **Target Column Handling**
   - Dropped rows where `is_fraud` was null (target variable cannot be imputed)
   - Resulted in 77,431 valid rows for modeling

3. **Missing Value Imputation**
   - Numeric columns (`amount`, `balance_after`): imputed using median 
     (robust to outliers, unlike mean)
   - Categorical columns (`merchant`, `category`, `transaction_type`, 
     `account_id`): imputed using mode or 'Unknown' placeholder

4. **Text Standardization**
   - Fixed inconsistent casing in `currency` column 
     (e.g., 'usd', 'USD', 'Usd' → standardized to 'USD')

5. **Date Format Standardization**
   - Parsed and unified 4 different date formats found in the `date` column 
     (e.g., MM/DD/YYYY, DD-MM-YYYY, 'Thu Sep 11 2025', ISO format) 
     into a single datetime format

6. **Outlier Treatment**
   - Applied IQR method to detect outliers in `amount` and `balance_after`
   - Capped extreme values within [Q1 - 1.5×IQR, Q3 + 1.5×IQR] bounds

7. **Skewness Check**
   - Verified distribution skewness post-cleaning:
     - `amount`: 0.468 (acceptable range, no transform needed)
     - `balance_after`: -0.002 (near-symmetric, no transform needed)
   - Log transformation was not required as both columns fell within 
     the acceptable skewness range (-0.5 to 0.5)

**Final cleaned dataset**: 77,431 rows × 10 columns, ready for EDA and feature engineering.

## Exploratory Data Analysis (EDA)

After cleaning, EDA was performed to understand data distributions, 
relationships between variables, and identify patterns relevant to fraud detection.

### Key Steps & Findings

1. **Categorical Distribution (Bar Charts)**
   - Analyzed `category`, `transaction_type`, and `currency` distributions
   - `category`: "Unknown" (from imputed missing values) accounted for ~27% 
     of transactions, while the remaining 5 genuine categories 
     (Food, Bills, Entertainment, Travel, Shopping) showed a fairly 
     uniform distribution (~11,000 each)

2. **Histograms**
   - Plotted distributions for `amount` and `balance_after`
   - Both showed roughly symmetric, near-normal distributions post-cleaning 
     (consistent with low skewness values: amount = 0.468, 
     balance_after = -0.002)

3. **Correlation Matrix**
   - Computed correlation between numeric features (`amount`, `balance_after`, 
     `is_fraud`)
   - Visualized using a heatmap to identify which features show stronger 
     relationships with fraud occurrence

4. **Boxplots**
   - Visualized spread and outliers for `amount` and `balance_after`
   - Compared `amount` distribution across fraud vs non-fraud transactions 
     to check if fraudulent transactions tend to involve different 
     (typically higher) amounts

### Key Insight
- The correlation matrix revealed **near-zero linear correlation** between 
  `is_fraud` and both `amount` (-0.00) and `balance_after` (0.00). This 
  indicates fraud patterns are **not linearly related** to transaction 
  amount or balance, justifying the use of non-linear, tree-based models 
  (XGBoost) and anomaly-detection methods (Isolation Forest) over simple 
  linear classifiers like Logistic Regression.

- The dataset shows a severe class imbalance — only ~1.9% of transactions 
  are labeled fraudulent (1,484 out of 77,431 valid records). This further 
  supports the need for imbalance-handling techniques (SMOTE, 
  scale_pos_weight) during modeling.

  ## Feature Engineering

To improve the model's ability to detect fraud patterns beyond simple 
amount/balance thresholds, the following behavioral and contextual 
features were engineered from the cleaned dataset:

### Features Created

1. **Transaction Velocity per Account**
   - Counts how many transactions an account made per day
   - Calculated via `groupby(['account_id', date])` and merged back 
     using both `account_id` and date as keys (to avoid row duplication 
     from a many-to-many merge)
   - Rationale: Sudden spikes in transaction frequency for an account 
     can indicate fraudulent activity

2. **Rolling 7-Day Spend**
   - Sum of transaction amounts per account over a trailing 7-day window
   - Calculated using `groupby('account_id').apply()` with `rolling('7D')`
   - Rationale: Abnormal spending bursts relative to an account's recent 
     history are a common fraud signal

3. **Merchant Frequency**
   - Count of how often each merchant appears across all transactions
   - Rationale: Transactions with rare/unfamiliar merchants are 
     statistically riskier than those with frequently used, established 
     merchants

4. **Amount-to-Balance Ratio**
   - Calculated as `amount / balance_after`
   - Rationale: A transaction consuming a large percentage of an 
     account's balance is a stronger fraud signal than the raw amount alone

### Feature Skipped

- **Hour-of-Day**: Not created, as the `date` column in this dataset 
  contains only date information without a time component. This 
  feature was intentionally excluded rather than fabricated, since no 
  reliable time granularity exists in the source data.

### Key Lesson Learned
While merging engineered features back into the main dataframe, merging 
on `account_id` alone (without including `date` as a composite key) 
caused a many-to-many merge explosion — duplicating rows for accounts 
with multiple transaction dates. This was resolved by using a composite 
merge key of `['account_id', 'date']`, which is an important reminder 
to always validate row counts (`df.shape`) after merge operations.

## Power BI Dashboard

A Power BI dashboard was built on the feature-engineered dataset to 
provide business-facing insights into spending behavior, fraud patterns, 
and account activity.

### KPI Cards
- **Count of Account ID**: 77,431 (total valid transactions)
- **Sum of Amount**: $91.80M (total transaction volume)
- **Sum of is_fraud**: 1K (total fraudulent transactions flagged)
- **Fraud Rate**: 1.92% (confirms severe class imbalance identified during EDA)
- **Max of Merchant Frequency**: 21K (most frequently occurring merchant 
  in the dataset)

### Visuals

1. **Total Spend by Category** (Bar Chart)
   - "Unknown" category leads at $25.1M (driven by imputed missing values)
   - Remaining categories (Food, Entertainment, Travel, Shopping, Bills) 
     show a fairly even spend distribution (~$13.2M–$13.5M each)

2. **Top Merchants** (Bar Chart)
   - "Unknown" merchant dominates at $25M (from imputed missing values)
   - Real merchants (Netflix, Apple, Amazon, Starbucks, Walmart, Uber, 
     Shell) show a fairly uniform transaction volume (~9-10M each)

3. **Balance Trend** (Line Chart)
   - Tracks average account balance over time (Apr 2025 - Oct 2026)
   - Shows generally stable balance levels (~$4.5K-$5.5K) with a few 
     sharp spikes and dips, warranting further investigation into 
     specific accounts/dates

4. **Transaction by Currency** (Pie Chart)
   - USD dominates at 58.3% of transactions (45.15K)
   - Followed by EUR (20.85%), GBP (10.53%), and INR (10.32%)

### Business Insights Answered
- **Which transactions are likely fraudulent?** Only ~1.92% of transactions 
  (1,484 of 77,431) are flagged as fraud, confirming a highly imbalanced 
  classification problem that requires specialized handling (SMOTE, 
  XGBoost with scale_pos_weight, or Isolation Forest) rather than 
  standard classifiers.
- **What are customers' top spending categories?** Spend is fairly evenly 
  distributed across Food, Entertainment, Travel, Shopping, and Bills, 
  with no single category dominating customer behavior (aside from the 
  imputed "Unknown" segment).
- **How does spend behavior change over time?** Average account balance 
  remains relatively stable over the observed period, with isolated 
  spikes that may correlate with specific high-value or fraudulent 
  transactions.

  ## ML Model — Fraud Detection

### Approach 1: XGBoost with Class Weighting
- Train-test split: 80/20, stratified to preserve fraud ratio
- Categorical features one-hot encoded
- `scale_pos_weight` used to compensate for class imbalance (~1.9% fraud)

**Results:**

| Metric | Class 0 (Non-Fraud) | Class 1 (Fraud) |
|---|---|---|
| Precision | 0.98 | 0.02 |
| Recall | 0.85 | 0.19 |
| F1-Score | 0.91 | 0.04 |

- ROC-AUC: 0.540
- Confusion Matrix: 55 of 297 fraud cases correctly identified, 
  2,276 false positives

### Approach 2: XGBoost with SMOTE Oversampling
To test whether synthetic oversampling of the minority class would 
improve fraud detection, SMOTE was applied to the training data only 
(test set left untouched to avoid data leakage), balancing the fraud 
ratio to 50/50 before retraining.

**Results:**

| Metric | Class 0 (Non-Fraud) | Class 1 (Fraud) |
|---|---|---|
| Precision | 0.98 | 0.00 |
| Recall | 0.99 | 0.00 |
| F1-Score | 0.99 | 0.00 |

- ROC-AUC: 0.505
- Confusion Matrix: 0 of 297 fraud cases correctly identified

### Critical Evaluation & Conclusion
Both approaches produced ROC-AUC scores at or near 0.50 — equivalent to 
random guessing. SMOTE oversampling did not improve fraud detection; 
in fact, it slightly degraded performance, with the model failing to 
correctly identify any fraud cases in the test set.

This strongly indicates that **fraud is not predictable from the 
available features in this dataset** (`amount`, `balance_after`, 
transaction velocity, rolling spend, merchant frequency, 
amount-to-balance ratio). This is consistent with the EDA finding of 
near-zero correlation between `is_fraud` and the numeric features. 

Since this dataset was synthetically generated, the fraud labels likely 
do not follow a learnable statistical pattern tied to these features — 
a known limitation of synthetic data for fraud modeling, where labels 
may be randomly or independently assigned rather than derived from 
realistic fraud behavior.

### Key Takeaway
This project demonstrates the importance of critically evaluating model 
results rather than relying on accuracy alone. Despite testing both 
class-weighting and oversampling techniques, the model could not 
reliably distinguish fraud from non-fraud transactions — a valid and 
informative conclusion that reflects a genuine limitation of the 
dataset rather than a flaw in the modeling approach.