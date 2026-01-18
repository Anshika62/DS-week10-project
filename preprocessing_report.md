**Submitted by**\- Anshika Vishwakarma  
**Submitted to**\- The Developers Arena  
**Date**\- 18-01-2025

# **Preprocessing Report \- Churn Prediction Project**

This report describes the preprocessing techniques and methods used in the customer churn prediction project. The main objective of preprocessing was to transform raw customer data into a structured and machine-learning-ready format while preserving meaningful business information.

The dataset contains customer demographic, billing, and service usage information such as tenure, monthly charges, total charges, contract type, payment method, and billing preferences. The target variable, churn, indicates whether a customer has discontinued the service

# **Preprocessing Steps and their Techniques**

1. **Data Inspection Techniques**  
* Data type checking using dataframe info to understand feature types.  
* Missing value analysis using null value checks to ensure data completeness.  
* Basic statistical analysis to understand numerical feature distribution.  
2. **Encoding Techniques**  
*  Label Encoding

    \- Used for binary categorical variables such as PaperlessBilling.

    \- Converts Yes/No values into numeric format (0 and 1). 

* One-Hot Encoding

     \- Applied to the Contract feature.

     \- Converts each contract category into separate binary   

          columns.

      \-  Prevents false ordinal relationships between categories.

* Frequency Encoding

      \- Applied to the PaymentMethod feature.

      \- Each payment method was replaced with its relative 

           frequency in the dataset.

      \- Helps capture importance without increasing dimensionality 

          too much.

3. **Feature Scaling Methods**  
* Standard Scaling (StandardScaler)

  \- Applied to numerical features such as Tenure, MonthlyCharges,  

    and TotalCharges.

  \-Transforms data to have zero mean and unit variance.

  \- Helps improve model stability and convergence.

* Min-Max Scaling (MinMaxScaler)

  – Applied to numerical features to scale values between 0 and 1\.

  – Preserves the relative distribution of the data.

  – Useful for comparing normalization effects on the model.


  


  

  