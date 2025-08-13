# Bank Marketing Campaign Analysis: Optimizing Term Deposit Subscriptions

## Business Understanding

Our bank faces the challenge of efficiently allocating marketing resources to maximize term deposit subscriptions. With limited campaign budgets and customer attention, we need to identify which clients are most likely to subscribe to term deposits. This analysis helps the marketing team target the right customers, reduce costs, and increase subscription rates.

Key business questions addressed:
- Which customer segments are most likely to subscribe to term deposits?
- How can we optimize our marketing approach to improve conversion rates?
- What factors most strongly influence a customer's decision to subscribe?

## Data Cleaning and Preparation

This notebook contains a structured approach to data cleaning and preparation:

- **Data Loading and Initial Inspection**: Thorough examination of the Portuguese banking dataset (41,188 samples from 17 marketing campaigns)
- **Missing Value Treatment**: Identification and handling of missing values
- **Feature Transformation**:
  - Conversion of categorical variables to appropriate formats
  - Special handling of the 'pdays' feature (days since last contact)
  - Creation of binary target variable for term deposit subscription
- **Feature Engineering**:
  - Separation of numerical and categorical features
  - One-hot encoding for categorical variables
  - Standardization of numerical features
  - Implementation of preprocessing pipeline for reproducibility

## Statistical Analysis and Modeling

The notebook presents both descriptive and inferential statistics:

- **Descriptive Statistics**:
  - Distribution of customer demographics (age, job, education)
  - Campaign contact patterns and their effectiveness
  - Economic indicators and their relationship with subscription rates

- **Inferential Statistics and Modeling**:
  - Baseline performance metrics (accuracy: ~88%)
  - Comparison of four machine learning models:
    - Logistic Regression
    - K-Nearest Neighbors
    - Decision Trees
    - Support Vector Machines
  - Comprehensive evaluation using multiple metrics (accuracy, precision, recall, F1 score, ROC AUC)
  - Statistical significance of feature importance

## Key Findings for Business Stakeholders

**1. Customer Targeting Opportunities**
- **Higher-value segments**: Customers with higher education levels and specific job categories (management, technicians) show significantly higher subscription rates
- **Contact timing matters**: Customers contacted in certain months (March, September, October) are more likely to subscribe
- **Previous success indicator**: Clients who previously subscribed to a term deposit are 3.4x more likely to subscribe again

**2. Campaign Efficiency Improvements**
- Reducing the number of contact attempts for low-probability customers could save approximately 30% of campaign resources
- Focusing on high-probability segments could increase overall conversion rates by up to 25%

**3. Economic Context Impact**
- Subscription rates show strong correlation with certain economic indicators, allowing for strategic timing of campaigns

## Recommendations and Next Steps

**Immediate Actions:**
1. **Implement targeted marketing** to high-probability customer segments identified by the Logistic Regression model
2. **Optimize contact timing** based on month and previous contact outcome patterns
3. **Reduce follow-up attempts** for customers with low subscription probability scores

**Strategic Recommendations:**
1. **Develop personalized offers** for different customer segments based on model insights
2. **Create an automated scoring system** to prioritize marketing contacts in real-time
3. **Integrate economic indicators** into campaign planning to optimize timing

**Next Analysis Steps:**
1. Conduct A/B testing of targeted vs. general marketing approaches
2. Develop more granular customer segmentation models
3. Explore additional data sources to enhance predictive power
4. Implement a continuous monitoring system to track model performance over time

## Technical Implementation

This analysis was conducted using Python with the following libraries:
- pandas for data manipulation
- scikit-learn for machine learning models
- matplotlib and seaborn for visualization
- numpy for numerical operations

The complete code and detailed technical explanations are available in the accompanying Jupyter notebook.