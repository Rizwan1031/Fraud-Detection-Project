1. Which transactions are likely fraudulent?

Finding: Fraudulent transactions account for only 1.92% of the dataset (1,484 out of 77,431 valid records). The correlation analysis showed near-zero linear relationship between is_fraud and both amount (-0.00) and balance_after (0.00). Furthermore, two modeling approaches (XGBoost with class weighting, and XGBoost with SMOTE oversampling) both produced ROC-AUC scores of approximately 0.50–0.54, indicating performance no better than random guessing.
So What? Fraud cannot be reliably identified using transaction amount, account balance, or the engineered behavioral features (transaction velocity, rolling spend, merchant frequency, amount-to-balance ratio) available in this dataset.

Recommendation: The business should invest in collecting richer data signals — such as device fingerprinting, IP/geolocation, login behavior, and time-of-day patterns — to build a fraud detection model with meaningful predictive power.

2. What are customers' top spending categories?

Finding: Spending is fairly evenly distributed across five genuine categories — Food ($13.54M), Entertainment ($13.32M), Travel ($13.32M), Shopping ($13.25M), and Bills ($13.24M) — with the "Unknown" category ($25.13M) reflecting imputed missing values rather than a real spending pattern.
So What? No single spending category dominates customer behavior, indicating a balanced and diverse customer base.

Recommendation: Marketing and rewards budgets should be allocated evenly across these five categories rather than concentrated on any one segment.

3. How does spend behavior change over time?

Finding: The average account balance remained relatively stable over the observed period (roughly $4.5K–$5.5K), with a small number of sharp spikes and dips occurring on specific dates.
So What? There is no strong overall seasonal trend in customer balances, but the isolated spikes stand out as anomalies worth investigating further.

Recommendation: The business should flag and audit the specific dates and accounts associated with these balance spikes to determine whether they represent legitimate high-value activity or potential anomalies.

4. Does transaction type influence fraud risk?

Finding: Fraud rates are nearly identical across all transaction types — Debit (2.08%), Credit (1.91%), Transfer (1.88%), and Withdrawal (1.86%).
So What? Fraudulent activity is not concentrated in any particular transaction type; it is spread uniformly across the board.

Recommendation: Fraud monitoring efforts should apply equal scrutiny to all transaction types rather than prioritizing one category over another.

5. Which currency segment represents the greatest business exposure?

Finding: USD accounts for the majority of transaction volume at 58.3% (45,146 transactions), followed by EUR at 20.85% (16,143), GBP at 10.53% (8,150), and INR at 10.32% (7,992).
So What? The business's transaction activity is heavily concentrated in USD and EUR, which together represent close to 79% of total volume.

Recommendation: Currency-conversion fee structures, compliance checks, and cross-border transaction monitoring should be prioritized for the USD-EUR corridor, given its disproportionate share of overall activity.