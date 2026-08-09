# 📊 Customer Retention Analysis

A Python-based **Customer Retention Analysis** project that uses **RFM (Recency, Frequency, Monetary) Analysis, Customer Segmentation, Cohort Analysis, and Machine Learning** to understand customer behavior and identify customers at risk of churn.

The project analyzes customer transaction data and uses a **Random Forest Classifier** to predict customer churn based on purchasing behavior.

---

## 🚀 Project Overview

Customer retention is an important business metric because retaining existing customers can help improve long-term revenue and customer lifetime value.

This project analyzes customer transaction history to:

* Calculate customer **Recency, Frequency, and Monetary Value**
* Assign RFM scores
* Segment customers into different groups
* Perform cohort-based retention analysis
* Identify customers at risk of churn
* Analyze relationships between RFM variables
* Build a Random Forest churn prediction model
* Identify the most important factors affecting churn
* Export customer-level analysis results to CSV

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Machine learning and model evaluation
* **Microsoft Excel** – Input transaction dataset
* **CSV** – Exported analysis report

---

## 📂 Project Structure

```text id="2n4j8f"
Customer-Retention-Analysis/
│
├── customer_retention_dataset.xlsx
├── customer_retention_analysis.py
├── Customer_Retention_Report.csv
└── README.md
```

---

# 📋 Dataset

The input dataset contains customer transaction information.

### Expected Columns

| Column        | Description                  |
| ------------- | ---------------------------- |
| `CustomerID`  | Unique customer identifier   |
| `InvoiceDate` | Date of customer transaction |
| `Amount`      | Transaction amount           |

The dataset is converted into customer-level RFM metrics for further analysis.

---

# 🔄 RFM Analysis

RFM analysis is used to evaluate customer purchasing behavior using three key metrics.

### Recency

Measures how recently a customer made a purchase.

```text
Recency = Snapshot Date - Last Purchase Date
```

A lower Recency value indicates that the customer purchased more recently.

### Frequency

Measures how frequently a customer made purchases.

```text
Frequency = Number of Transactions
```

### Monetary

Measures the total amount spent by the customer.

```text
Monetary = Total Customer Spending
```

---

## 📊 Example RFM Results

| Customer ID | Recency | Frequency |  Monetary | RFM Score |
| ----------- | ------: | --------: | --------: | --------: |
| 1001        |     147 |         5 | 13,813.54 |       223 |
| 1002        |     261 |         6 | 14,694.29 |       133 |
| 1003        |      36 |         5 | 12,684.66 |       423 |
| 1004        |      25 |         6 |  6,969.11 |       431 |
| 1005        |      21 |         9 | 21,331.98 |       444 |

---

# ⭐ RFM Scoring

Customers are assigned scores from **1 to 4** based on their Recency, Frequency, and Monetary values.

The combined score is stored as:

```text
RFM_Score
```

For example:

```text
444 → High-value and highly engaged customer
```

A higher RFM score generally represents stronger customer engagement and value.

---

# 👥 Customer Segmentation

Customers are divided into three segments based on their purchasing behavior.

### Segmentation Rules

```python
if Recency <= 30 and Frequency >= 5:
    Loyal

elif Recency > 90:
    Churn Risk

else:
    Regular
```

### Customer Segments

| Segment    | Customers |
| ---------- | --------: |
| Churn Risk |        99 |
| Regular    |        68 |
| Loyal      |        33 |
| **Total**  |   **200** |

### Key Observation

The **Churn Risk** segment contains the largest number of customers, with **99 customers**.

This indicates that customer re-engagement strategies could be important for improving retention.

---

# 📈 Cohort Analysis

Cohort analysis tracks customer retention based on the month in which customers first made a purchase.

The project:

1. Identifies each customer's first purchase month.
2. Assigns customers to a cohort.
3. Calculates the number of months since the first purchase.
4. Calculates retention percentages.
5. Creates a retention heatmap.

The resulting heatmap helps identify how customer retention changes over time.

```text
Cohort Month → First Purchase Month
Cohort Index → Months Since First Purchase
Retention → Percentage of customers retained
```

---

# 🔥 RFM Correlation Analysis

The project calculates correlations between:

* Recency
* Frequency
* Monetary

A heatmap is generated using Seaborn to visualize the relationships between these variables.

```python
corr = rfm[
    ['Recency', 'Frequency', 'Monetary']
].corr()
```

---

# 🤖 Churn Prediction

A customer is classified as **Churned** when:

```text
Recency > 90 days
```

The churn target is created as:

```python
rfm['Churn'] = np.where(
    rfm['Recency'] > 90,
    1,
    0
)
```

Where:

```text
0 → Active / Not Churned
1 → Churned / At Risk
```

---

# 🌲 Machine Learning Model

A **Random Forest Classifier** is used to predict customer churn.

### Features Used

```text
Recency
Frequency
Monetary
```

### Model Configuration

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
```

The dataset is divided into:

```text
80% → Training Data
20% → Testing Data
```

---

# 📊 Model Performance

The Random Forest model achieved:

```text
Accuracy: 100%
```

### Classification Report

| Class | Precision | Recall | F1-Score |
| ----- | --------: | -----: | -------: |
| 0     |      1.00 |   1.00 |     1.00 |
| 1     |      1.00 |   1.00 |     1.00 |

```text
Overall Accuracy: 1.00
Test Samples: 40
```

### ⚠️ Important Note

The perfect accuracy should be interpreted carefully because the churn label is **directly defined using Recency**, and Recency is also included as a model feature.

Therefore, the model can effectively learn the rule used to create the target. This is useful as a demonstration of the workflow, but it should **not be interpreted as evidence of real-world 100% churn prediction performance**.

For a more realistic predictive model, future versions could define churn using a future observation window and train the model only on historical information.

---

# 📌 Feature Importance

The Random Forest model identified the following feature importance values:

| Feature   | Importance |
| --------- | ---------: |
| Recency   |   0.794517 |
| Monetary  |   0.109744 |
| Frequency |   0.095739 |

### Key Insight

**Recency** is by far the most important feature in the model, accounting for approximately **79.45%** of the model's feature importance.

This is expected because the churn definition is based directly on customer inactivity exceeding 90 days.

---

# 📊 Visualizations

The project generates several visualizations, including:

1. 📈 Customer Retention Cohort Heatmap
2. 🔥 RFM Correlation Matrix
3. 📊 Churn Feature Importance Chart

These visualizations help understand customer behavior and the factors associated with churn.

---

# 💡 Key Business Insights

Based on the analysis:

* There are **200 customers** represented in the RFM analysis.
* **99 customers** are classified as Churn Risk.
* **68 customers** are classified as Regular.
* **33 customers** are classified as Loyal.
* Churn Risk is the largest customer segment.
* Recency is the strongest feature associated with the churn classification.
* Monetary value and purchase frequency provide additional information about customer value.
* Cohort analysis can help identify customer retention patterns over time.
* Customers with long periods of inactivity can be targeted with personalized re-engagement campaigns.

---

# 🎯 Business Recommendations

Based on the results, businesses could:

### 1. Target Churn-Risk Customers

Create targeted campaigns for customers who have not purchased for more than 90 days.

### 2. Reward Loyal Customers

Offer loyalty benefits, discounts, or exclusive products to high-value customers.

### 3. Increase Purchase Frequency

Use personalized recommendations and promotional campaigns to encourage repeat purchases.

### 4. Improve Customer Retention

Use cohort analysis to identify periods where customer engagement drops significantly.

### 5. Focus on High-Value Customers

Customers with high Monetary values should receive personalized retention strategies because they contribute significantly to revenue.

---

# ▶️ How to Run the Project

## 1. Clone the Repository

```bash id="g2j0c1"
git clone https://github.com/your-username/Customer-Retention-Analysis.git
```

## 2. Navigate to the Project

```bash id="9oh7st"
cd Customer-Retention-Analysis
```

## 3. Install Required Libraries

```bash id="m5m6gz"
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

## 4. Run the Python Script

```bash id="q4v2k6"
python customer_retention_analysis.py
```

The program will:

* Load the Excel dataset
* Perform RFM analysis
* Generate RFM scores
* Segment customers
* Perform cohort analysis
* Calculate correlations
* Build a Random Forest model
* Evaluate churn prediction
* Calculate feature importance
* Export the final customer retention report

---

# 📁 Output

The analysis generates:

```text id="bqgrj5"
Customer_Retention_Report.csv
```

The CSV report contains customer-level RFM information, scores, segmentation, and churn classification.

---

# 🔮 Future Improvements

The project can be enhanced by adding:

* Interactive **Power BI Customer Retention Dashboard**
* **Streamlit Customer Analytics Dashboard**
* Customer Lifetime Value (CLV) analysis
* Advanced churn prediction
* XGBoost classification
* Hyperparameter tuning
* Cross-validation
* Customer recommendation system
* Automated retention campaigns
* Customer-level churn probability
* Interactive cohort analysis
* RFM-based marketing recommendations

---

# 🎓 Learning Outcomes

This project helped practice:

* RFM analysis
* Customer segmentation
* Cohort analysis
* Customer retention analytics
* Exploratory Data Analysis
* Pandas data manipulation
* Data visualization
* Correlation analysis
* Machine learning classification
* Random Forest
* Model evaluation
* Feature importance analysis
* Business insight generation
* CSV report generation

---

# 👨‍💻 Author

**Saksham Srivastava**

**BCA Student | Data Analyst | Frontend Developer**

---

## ⭐ Support

If you found this project useful, consider giving the repository a **⭐ Star** on GitHub.
