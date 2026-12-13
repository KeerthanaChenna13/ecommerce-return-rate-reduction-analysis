# E-Commerce Return Rate Reduction Analysis
## Project Overview
This project uses data analysis and machine learning to study e-commerce
product returns, identify patterns associated with returned orders, and
classify orders into return-risk categories. A Power BI dashboard
presents important findings to support business decisions aimed at
reducing returns.
### Objectives
- Analyze order and product return patterns.
- Identify product categories and return reasons associated with
  higher return rates.
- Train a machine learning model to estimate the likelihood of an
  order being returned.
- Classify orders into Low, Medium, and High return-risk groups.
- Present key metrics and findings in a Power BI dashboard.
## Tools and Technologies
- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- Matplotlib / Seaborn (where used in the notebook)
- Power BI
- CSV files
## Dataset
The project dataset contains 5,000 order records and 27 columns,
including product details, order information, customer attributes,
return information, and sustainability-related fields.

The target column is returned: - True: the order was returned. -
False: the order was not returned.

The dataset contains 1,450 returned orders and 3,550 non-returned
orders, giving an overall return rate of 29%.

The two supplied dataset files, returns_sustainability_dataset.csv and
cleaned_returns_dataset.csv, were found to contain identical data. No
missing values or duplicate rows were found in the inspected dataset.
The notebook should not be described as having removed missing or
duplicate records unless additional cleaning steps are added and
documented.
## Project Workflow
1. Load and inspect the dataset.
2. Explore return patterns by product category, return reason, payment
   method, and shipping method.
3. Select input features and the target variable.
4. Preprocess numerical and categorical features.
5. Split the data into training and testing sets using a stratified
   80:20 split.
6. Train and evaluate Logistic Regression models.
7. Generate return-risk categories.
8. Build a Power BI dashboard to present the results.
## Machine Learning
The target variable is returned. The selected input features include
product category, product price, order quantity, discount, shipping
method, payment method, customer age, gender, location, order value, CO2
emissions, packaging waste, order month, order year, and discount bin.

Numerical features were processed using median imputation and
standardization. Categorical features were processed using most-frequent
imputation and one-hot encoding.

Two Logistic Regression models were evaluated:

  Metric        Logistic Regression   Balanced Logistic Regression
  Accuracy                   70.10%                         58.20%
Precision                  40.82%                         35.59%
Recall                      6.90%                         54.48%
F1-score                   11.80%                         43.05%
ROC-AUC                    0.5728                         0.5734

The balanced model detects a larger proportion of returned orders and
has a higher F1-score, but it also produces more false positives. Its
ROC-AUC remains modest, so the model is a baseline and requires further
improvement before operational use.
## Return-Risk Classification
The balanced model's predicted probabilities were grouped using these
thresholds:
- High: probability of return is 60% or higher.
- Medium: probability is 30% or higher and below 60%.
- Low: probability is below 30%.
Risk-category counts across the 5,000 records:

  Risk category     Number of orders
  High                         1,069
Medium                       3,446
Low                            485

The high_risk_orders.csv output contains the 1,069 orders classified
as High risk.

## Validation note: These risk probabilities were generated for the
full dataset, including records used during model training. They should
be treated as a demonstration/screening output, not as independent
future-order performance. A production workflow should score unseen
orders and validate performance on held-out or future data.
## Power BI Dashboard
The dashboard presents: - Total Orders - Total Returns - Return Rate -
Total Return Cost - Average Order Value - Return rate by product
category - Return reasons - Returns by shipping method - Returns by
customer location - High-risk order details - Slicers for product
category, shipping method, payment method, and customer location
## Suggested Repository Structure
ecommerce-return-rate-reduction-analysis/
├── EDA.ipynb
├── returns_sustainability_dataset.csv
├── cleaned_returns_dataset.csv
├── high_risk_orders.csv
├── Ecommerce_Return_Rate_Reduction_Project_Report.pdf
├── Ecommerce_Return_Analysis.pbix
└── README.md
Include only files that are actually present in your repository. If the
two dataset CSVs are identical, you may choose to keep just one to avoid
duplication. Use your actual notebook and Power BI file names if they
differ from the examples above.
## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the dataset CSV file when prompted, or update the file path
   in the notebook to match the uploaded filename.
3. Run the notebook cells in order.
4. Review the model evaluation results and generated risk-category
   output.
5. Open the .pbix file in Power BI Desktop to explore the dashboard.
## Limitations and Future Improvements
- The dataset's original commercial source has not been independently
  verified.
- The model's ROC-AUC is modest and its predictions need further
  validation.
- Check that every selected feature is available at the time a new
  order is scored. In particular, co2_emissions and
  packaging_waste should be excluded if they are calculated only
  after the order or return event.
- Improve model performance through additional feature analysis, model
  comparison, hyperparameter tuning, and threshold selection.
- Validate the model on unseen or time-based test data before using it
  for real business decisions.
- Add a complete, project-specific EDA section to the notebook and
  remove unrelated Titanic analysis cells before publishing.
## Conclusion
This project demonstrates an end-to-end workflow for exploring
e-commerce returns, building a baseline return-risk prediction model,
and communicating results through a Power BI dashboard. The findings can
help identify areas for further investigation and support future efforts
to reduce product returns.
