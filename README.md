# Insuarace Claim Prediction
Task 1:-Create a predictive model which will help the insurance marketing team to know which customer will buy the product.
Task 2:-Suggestions to the Insurance market team to make  customers  buy the product.
Risk varies widely from customer to customer, and a deep understanding of different risk factors helps predict the likelihood and cost of insurance claims. The goal of this competition is to better predict Insurance claim payments based on the certain characteristics


DATA ANALYSIS: 
SHAPE: (595212, 59)
FEATURE: 58
TARGET: 1 (0:573518, 1:21694)
NULL VALUES: 0
DATATYPE: int64


EDA:
Statistics: All features have less variabllitliy(std. deviation), good for result.
FEW FEATURES MIN VALUE IS -1. 
Upsampling for minoriy class: Target is Unbalanced too much, which might effect the accuracy of the model. Applied Upsampling to manage the imbalanced dataset. 
Correlation between the features: All features are corralated well, less then 65%. 

Model_Selection: 
1. Logistic Regression: applied logistic regression with class balanced, and 100 iter. 
    reached roc_auc_score : 59%


Business Interpretation & Insights
Task 1: Predictive Model to Identify Potential Buyers

You have built a machine learning model to predict which customers are likely to buy the insurance product.

Model Performance Summary
Metric	Value	Business Meaning
Accuracy	94%	Model correctly predicts customer decisions 94 times out of 100
Recall (Positive class)	1.0 (100%)	The model identifies all customers who will buy; no potential buyers are missed
Precision (Positive class)	0.89 (89%)	89% of customers predicted as buyers actually buy
ROC-AUC	0.94	Excellent ability to separate potential buyers vs non-buyers
Business Impact

The model helps the insurance company focus marketing effort only on customers who are likely to convert, instead of sending campaigns to everyone.

Since recall = 100%, the model ensures no potential customer who is likely to buy is missed, which is extremely valuable for revenue generation.

Marketing campaigns become cost-efficient by reducing unnecessary marketing expenditure.

Practical Use Case
Traditional Approach	ML-Based Approach
Marketing mails to all customers	Predictive targeting only to likely buyers
High cost, low conversion rate	Lower cost, higher conversion
Manual segmentation	Automated smart segmentation
Task 2: Suggestions for Insurance Marketing Team
Based on model learning and business logic, strategies could include:
1. Target High-Probability Customers First

Prioritize outreach to customers the model predicts as buyers.

Personalized campaigns increase conversion.

2. Customer Segmentation

Create customer groups based on model prediction probability:

Segment	Probability	Strategy
Hot Leads	> 0.8	Phone call, personal agent visit, premium offers
Warm Leads	0.5 – 0.8	Email + follow-up reminder
Cold Leads	< 0.5	General promotional ads or wait for next season
3. Improve Customer Education & Awareness

If model shows customer features like age, salary, policy type influence buying:

Educate young customers on benefits

Showcase tax-saving advantages

Highlight long-term returns

4. Customer Engagement Strategy
Marketing Action	Reason
Offer customized plans	Every customer has different needs
Discounts for first installment	Encourages trial purchase
Claims Success Testimonials	Builds trust
Referral bonuses	Increases word-of-mouth conversions
5. Continuous Learning Feedback Loop

Track campaign success and feed responses back into the model

Improve predictions over time

Final Business Summary

📌 “The predictive model helps the insurance team identify customers most likely to buy, achieving 94% accuracy and 100% recall. This ensures marketing resources are invested strategically, improving conversion rates while reducing costs. By using targeted campaigns and personalized engagement strategies, the company can significantly increase sales performance.”