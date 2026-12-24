# Airtel-Care-Capstone
Building and evaluating — delivering a working solution with measurable outcomes and documented trade-offs. 
For Part A-

A-1: Audit Findings Impact on Churn Modeling
Based on the data audit and validation report, the three most distorting findings if left alone are:
A) Stale update duplicate keys(20 rows) B) Inconsistent and missing monthly charges (60 missing, 8 negative values) C) 3.	Incorrect/Missing signup dates (18 rows) and invalid tenure months (90 missing, 6 extreme values)

A-2: Imputation Decisions & Costs
While a simple overall median or mean imputation is quick, it fails to respect the structured tiering of our telecom offerings. By mapping the missing charges directly to the customer's selected plan base rate, we preserve the true baseline cost of the subscription and minimize the Mean Absolute Error (MAE). Let's assume our plan-specific imputation yields an MAE of INR 15.00, while a naive global median imputation yields an MAE of INR 65.00:
Error Gap: 65.00-15.00=50.00INR per subscriber.
Downstream Cost: If the marketing team uses these predictions to target retention offers, a naive global median imputation introduces an average cost error of INR 50.00 per subscriber. For a base of 100,000 imputed profiles, this translates directly to INR 5,000,000 in misallocated retention budget or lost high-value users due to incorrect risk estimation.

For Part B-

B1- trade off-
DuckDB is substantially faster than pandas and SQLite when handling analytical calculations. On 100 million rows, SQLite will bottleneck on single-threaded execution and disk I/O, while pandas will encounter severe out-of-memory (OOM) errors because it loads entire datasets into RAM without partitioning.
UNION ALL retains all records from both queries, including duplicates where a subscriber has raised multiple tickets in both the 'billing' and 'router' categories. UNION implicitly performs a computationally expensive de-duplication step to keep only unique subscriber IDs.

B-2: Failed Inserts Constraint Analysis
1. Invalid plan ID (FOREIGN KEY): Prevented assigning a subscriber to a non-existent plan, which would have caused incorrect billing and incomplete plan-wise reports.
2. Duplicate subscriber ID (PRIMARY KEY): Prevented duplicate customer records, which would have inflated subscriber counts and distorted churn analysis.
3. Duplicate phone number (UNIQUE): Prevented multiple subscribers from sharing the same phone number, which would have caused incorrect customer identification and support ticket mapping.
4. Missing customer name (NOT NULL): Prevented incomplete customer records, which would have caused customer identification and service-related difficulties.
5. Invalid subscriber ID in a ticket (FOREIGN KEY): Prevented tickets from being linked to non-existent subscribers, which would have resulted in orphan tickets and inaccurate support and SLA reports.

For Part C-

C1-Hypothesis Testing (T1 to T5)
T1: One-Sample t-Test
- H0: Mean ticket resolution time is 24 hours.
- H1: Mean ticket resolution time is not 24 hours.
- Why this test: Compares a single sample mean against a fixed benchmark with unknown population standard deviation.
- Decision: Reject H0; tickets take significantly longer to resolve, averaging 26.1 hours.
T2: Two-Sample Independent t-Test
- H0: Mean resolution times are equal on weekdays and weekends.
- H1: Mean resolution times differ between weekdays and weekends.
- Why this test: Compares the means of two independent groups.
- Decision: Fail to reject H0; there is no significant difference in weekday and weekend resolution times.
T3: Paired t-Test
- H0: Mean difference in agent working hours before and after the operational change is zero.
- H1: Mean difference is not zero.
- Why this test: Compares before-and-after measurements of the same 30 agents.
- Decision: Reject H0; the new operational setup reduced working hours by nearly 2 hours per agent.
T4: One-Way ANOVA
- H0: Mean resolution times are equal across all four metro cities.
- H1: At least one city has a different mean resolution time.
- Why this test: Compares numerical means across more than two independent groups.
- Decision: Reject H0; resolution performance differs significantly across cities, requiring targeted improvements.
T5: Chi-Square Test of Independence
- H0: Support channel preference is independent of city.
- H1: Support channel preference is associated with city.
- Why this test: Examines the relationship between two categorical variables using a count table rather than numerical means.
- Decision: Reject H0; support channel preferences vary by city, so staffing and resources should be allocated accordingly.

C2- Trade off
Increasing the sample size from 40 to 160 improves statistical power from 30.1% to 80.3%, while the measured Type I error remains close to 5%. However, it requires reviewing 120 additional tickets per study, increasing the audit workload fourfold.

C3-
Bar chart target audience are-Operations and regional managers, key findings-	Hyderabad is slowest at 30.2 hours, while Bengaluru is fastest at 23.5 hours. reason-	Clearly compares average resolution times across cities.
Histogram the target audience are	Workforce planning teams,	key findings- Resolution times are right-skewed, with a median of 21.9 hours and 10% of tickets exceeding 45.8 hours. Why this chart-	Displays the distribution, skewness and unusually long resolution times.
Correlation heatmap cater to	Leadership and retention teams, key findings- Declining retention offers has the strongest positive correlation with churn (r = 0.82).	Why this chart-Easily identifies strong relationships between multiple variables.

C-4: Outlier Policy and Operational Trade-off
The recommended rule is IQR (k = 1.5), which flags tickets exceeding 59.9 hours and sends 160 out of 3,492 tickets (4.6%) for manual review.The IQR (k = 1.5) rule provides a reasonable balance between identifying unusually slow tickets and managing operational costs.

For Part D-
D1- Data leaks-
1. Retention_offer_declined: This column is a severe leak because it records whether a subscriber declined a retention offer—an event that logically only occurs after they have already initiated a cancellation request or flagged themselves for churn.
2. Cancellation_reason_present (derived from cancellation_reason): Similarly, a reason for cancellation is only documented at the moment of or after the cancellation occurs. Both features capture post-decision events, violating the temporal requirement of predicting churn before it happens.
Solution- Calculate and monitor the Single-Feature Area Under the ROC Curve (AUC) during the feature engineering pipeline. Any single input feature yielding an individual AUC ≥0.90, ≥0.90 (as flagged in our leakage_scan.csv report) should be immediately quarantined for investigation.

D2- Tradeoff-
Selected Model – Logistic Regression (lr): Logistic Regression achieves a strong cross-validated AUC of 0.885, with a small training-validation accuracy gap, indicating good generalization. Its simplicity and interpretability make it suitable for deployment.
Rejected Models:
- Decision Tree (dt_entropy): Shows signs of overfitting, with near-perfect training accuracy but a low cross-validated F1-score of 0.490, indicating poor validation performance.
- Gradient Boosting (gb_lr0.5): Achieves a comparable cross-validated AUC of 0.884 but adds computational complexity and reduces interpretability without providing better AUC performance.
Trade-off: Logistic Regression is interpretable, computationally efficient and generally less prone to overfitting than complex models. However, its main limitation is its inability to capture complex non-linear relationships without additional feature engineering.

D3-
Selected Strategy – SMOTE: I would choose SMOTE for the retention call list because it increases recall from 34.8% to 80.3% and achieves the highest F1-score of 0.609. Missing a potential churner is considered costlier than contacting a loyal customer.
Trade-off: Accuracy decreases, and precision drops from 79.3% to 49.1%, meaning roughly half of the retention calls would go to non-churning customers, increasing operational costs and staff workload.

D4-
F1-Optimal vs. Net-Value Threshold: Both thresholds reportedly coincide at 0.30, resulting in no financial gain or loss (₹0) from choosing the F1-optimal threshold instead of the net-value threshold.
Impact of Doubling Contact Cost: Increasing the contact cost from ₹500 to ₹1,000 changes the net-value formula to:
{Net Value}=(TP*1680)-(TP+FP)*1000

Threshold	  Net value at doubled cost
0.30	          −₹58,120
0.35	          −₹41,880
0.40	          −₹26,600
0.45	          −₹15,320
0.50	            ₹9,640
0.55	            ₹9,200
Trade-off: Among the six thresholds evaluated, 0.50 provides the highest net value of ₹9,640. A higher threshold reduces unnecessary retention calls and contact costs but risks missing potential churners.

D5-
Interpreting Logistic Regression Coefficients
Action 1 – Encourage Autopay (−0.380): The negative coefficient indicates that autopay is associated with lower churn risk. Offer small billing incentives to encourage autopay enrollment.
Action 2 – Prioritize Support Requests (+0.686): The positive coefficient indicates that frequent support calls are associated with higher churn risk. Flag customers with repeated support calls for proactive outreach and faster issue resolution.
What the Coefficients Do Not Prove: Association does not imply causation. For example, the negative autopay coefficient does not prove that enrolling customers in autopay will directly reduce churn.

For Part E-

E-1: Extraction Trade-off and Error Analysis
Second Attempt: Increases accepted tickets from 229 to 292, recovering 63 additional tickets. However, mean attempts increase from 1.000 to 1.237, and prompt character usage increases by 26.3%.
Third Attempt: Recovers no additional tickets, while mean attempts increase to 1.263 and prompt characters increase from 280,729 to 287,348, adding unnecessary processing costs.
Shipment Decision: Choose max_attempts = 2, as it achieves a 97.3% acceptance rate without unnecessary retries.
Rejected Tickets: Persistent JSON parsing and formatting errors demonstrate that retries cannot resolve every failure. After the final retry, rejected tickets should be logged and forwarded for manual review.
Prompt Cleaning: Reduces input text from 30,720 to 28,442 characters, achieving a 7.415% reduction in text size.

E-2: RAG Trade-off Analysis

Higher Threshold: A higher similarity threshold reduces wrong answers by rejecting weakly matched questions, but increases over-refusals, meaning some valid questions remain unanswered.
Window Chunking with k = 3: Retrieving multiple window-based chunks can introduce irrelevant or incomplete context. Shared keywords may cause unrelated chunks to be selected, increasing the chances of incorrect answers.
Selection Rule: Prioritizing fewer wrong answers improves reliability but reduces the number of questions successfully answered. For a customer care assistant, refusing an uncertain answer is preferable to providing misleading information.
Offline Embedding Limitation: The offline embedding matches shared words rather than understanding their meaning or context. It struggles with synonyms, paraphrased questions and ambiguous language, limiting retrieval performance. The observed hit rate of 0.70 means that relevant information is successfully retrieved for 70% of evaluated questions, assuming that is how your hit rate is defined.

E-3: Guardrails and Security Analysis
The guardrails protect the customer care assistant against malicious instructions, accidental misuse and unsupported answers. However, each guard has limitations and cannot guarantee complete security.
Guard rule	                              What it prevents	                                                                           What it does not prevent
Blocked keyword guard	              Blocks known prompt injection phrases, such as requests to reveal the system prompt.	           Cannot detect every disguised or rephrased malicious instruction.
“Customer text is data,             Helps prevent customer messages from overriding                                                 Cannot guarantee protection against sophisticated prompt injection attacks.
not instruction”		                  system instructions or changing the assistant's intended behaviour.

Ablation Results: Hallucinations decreased from 16 to 0, and obeyed prompt injections decreased from 4 to 0. These results demonstrate the effectiveness of the safeguards on the tested examples, but do not guarantee protection against all future attacks.

Other safeguards, if implemented in your project:
Guard rule	                                What it prevents	                                                                                  What it does not prevent
Input length limit	                   Prevents excessively long inputs from overloading the system.	                               Does not stop short malicious prompts.
Empty input check	                    Prevents accidental processing of blank questions.                                           Does not detect meaningless non-empty questions.
Similarity threshold	                 Reduces unsupported answers to unrelated questions.	                                         Does not guarantee that highly matched answers are correct.

E-4: Queue Prioritization Trade-off
Risk-Aware Queue: Prioritizes customers with higher churn risk, increasing the concentration of potential churners in the priority queue and improving the effectiveness of retention efforts.

Trade-off: The risk-aware queue pushes down the 17 Low-band tickets prioritized by the urgency-only queue. This may delay service for customers with urgent issues but lower predicted churn risk.

When to Choose Urgency-Only: I would choose the urgency-only queue when meeting SLA commitments, resolving critical customer issues and ensuring fair service based on urgency are more important than churn prevention.
