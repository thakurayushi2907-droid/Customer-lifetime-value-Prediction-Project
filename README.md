# Customer Lifetime Value (LTV) Prediction Project

## Project Title
Customer Lifetime Value (LTV) Prediction and Customer Segmentation

---

# Business Problem:-
Businesses need to identify valuable customers, predict future customer spending, and improve customer retention strategies. Without proper analysis, companies may spend marketing budgets inefficiently and fail to retain high-value customers.

This project aims to:
- Predict customer future spending using machine learning models
- Segment customers into meaningful groups
- Identify high-value and at-risk customers
- Provide business recommendations to improve Customer Lifetime Value (LTV)

---

# Dataset Description:-
The dataset contains customer-related information such as:

- Customer ID
- Demographic details
- Purchase history
- Engagement score
- Recency
- Spending behavior
- Future spending values

The target variable used for prediction is:

**FutureSpending**

The dataset was used for:
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Customer Segmentation
- Machine Learning Regression Models

---

# Data Cleaning and Feature Engineering Summary:-

## Data Cleaning
- Checked for missing values
- Removed duplicate records
- Verified data types
- Handled outliers in FutureSpending using visualization techniques

## Feature Engineering
New features and business-related metrics were created to improve analysis and model performance.

Features used in the project include:
- Engagement Score
- Spending Growth
- Recency
- Purchase-related metrics
- Behavioral features

Customer segmentation labels were also created based on spending and engagement patterns.

---

# Exploratory Data Analysis (EDA) Insights:-

## Key Insights
- Customer future spending contains several high-value outliers.
- Most customers belong to low-value and medium-value categories.
- High-value customers contribute significantly to overall revenue.
- Customer engagement has a strong relationship with future spending.
- Some customers show low engagement despite high spending potential.

## Visualizations Created
- Distribution plots
- Correlation heatmaps
- Boxplots for outlier detection
- Customer segment distribution charts
- Model performance comparison graphs

---

# Customer Segmentation Summary:-

Customers were segmented into different business categories using spending behavior, engagement score, and recency.

## Customer Segments

### 1. High-Value Customers
Customers with:
- High future spending
- Strong engagement
- Frequent purchases

These customers are highly valuable for the business.

---

### 2. Medium-Value Customers
Customers with moderate spending and engagement levels.

These customers have growth potential and can be converted into high-value customers through targeted marketing.

---

### 3. Low-Value Customers
Customers with low spending and low engagement.

These customers generate limited revenue and may require low-cost retention strategies.

---

### 4. High-Potential Customers
Customers with good engagement but moderate current spending.

These customers can be targeted for upselling and premium recommendations.

---

### 5. Low-Engagement Customers
Customers who interact less with the platform or business.

These customers need re-engagement campaigns and personalized communication.

---

### 6. At-Risk Valuable Customers
Customers who previously had strong value but currently show reduced engagement.

These customers require retention campaigns to prevent churn.

---

# Segmentation Logic

Customer segmentation was performed using business rules based on:

- Future spending
- Engagement score
- Recency
- Purchase behavior

Examples:
- Customers with high spending and high engagement were classified as High-Value Customers.
- Customers with high potential but lower current spending were classified as High-Potential Customers.
- Customers with low engagement and long inactivity periods were categorized as Low-Engagement or At-Risk Customers.

---

# Regression Model Summary:-

Machine learning regression models were built to predict customer future spending.

## Models Used

### 1. Linear Regression
A simple regression model used as a baseline model.

### 2. Decision Tree Regressor
A tree-based model capable of capturing non-linear relationships.

### 3. Random Forest Regressor
An ensemble model that improves prediction performance using multiple decision trees.

---

# Train-Test Split

The dataset was divided into:
- 80% Training Data
- 20% Testing Data

Training Shape:
- X_train: (1120, 18)

Testing Shape:
- X_test: (280, 18)

---

# Model Evaluation Results:-

The models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Linear Regression Results
- MAE: 375.29
- MSE: 256299.99
- RMSE: 506.26
- R² Score: 0.9878

## Decision Tree Regressor Results
- MAE: 704.86
- MSE: 1170807.57
- RMSE: 1082.04
- R² Score: 0.9441

## Random Forest Regressor Results
- MAE: 511.31
- MSE: 620193.68
- RMSE: 787.52
- R² Score: 0.9704

---

# Best Performing Model

Linear Regression performed best among all models.

Reasons:
- Lowest MAE
- Lowest RMSE
- Lowest MSE
- Highest R² Score

The model achieved an R² Score of approximately 0.99, indicating excellent prediction accuracy.

---

# Model Performance in Business Terms

The machine learning models can help businesses:

- Predict future customer spending accurately
- Identify high-value customers
- Improve customer retention strategies
- Optimize marketing budgets
- Personalize customer offers
- Increase customer lifetime value

Since the Linear Regression model achieved the best performance, it can be effectively used for future spending prediction and strategic business decision-making.

---

# Business Recommendations:-

## Customers Who Should Receive Premium Offers
High-Value Customers should receive premium memberships, exclusive deals, and loyalty rewards.

## Customers Who Should Receive Discounts
Low-Value Customers and At-Risk Valuable Customers should receive personalized discounts and promotional offers.

## Customers Who Should Be Targeted for Upselling
High-Potential Customers should be targeted for upselling and product recommendations.

## Customers Who Need Re-Engagement
Low-Engagement Customers should receive:
- Email campaigns
- Push notifications
- Personalized recommendations
- Seasonal offers

## Customers Who Should Not Receive Expensive Offers
Customers with low engagement and low purchase activity should not receive expensive marketing offers because the expected return is low.

---

# Final LTV Growth Strategy:-

The company can increase Customer Lifetime Value (LTV) by:

- Retaining high-value customers
- Improving customer engagement
- Using personalized recommendations
- Providing loyalty programs
- Running targeted marketing campaigns
- Identifying at-risk customers early
- Using predictive models for customer behavior analysis

Machine learning and customer segmentation can help businesses make data-driven decisions and improve overall profitability.

---

# Project Structure

```bash
project-folder/
│
├── customer_LTV_prediction.ipynb
├── customer_segmentation.csv
├── requirements.txt
├── dataset_source.md
├── README.md
├── images/
└── outputs/

```



### How to run the project :-

### Step 1: clone the Repository

```bash
git clone <repository-link>
```

## Step 2: Open the Project Folder

```bash
cd project-folder
```

## Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

## Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open:
`customer_LTV_prediction.ipynb`

and run all cells.

---

# Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Conclusion

This project successfully analyzed customer behavior, segmented customers into meaningful business groups, and predicted future spending using machine learning models.

The project demonstrates how data analytics and predictive modeling can help businesses improve customer retention, optimize marketing strategies, and increase Customer Lifetime Value (LTV).