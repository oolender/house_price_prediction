# House Price Prediction - King County, USA 🏠

A comprehensive data science project focused on predicting residential property prices in King County, Washington (including Seattle). This analysis covers the full pipeline from data wrangling to advanced regression modeling.

## Visualizations
![Price vs Sqft](regplot.png)

*Figure 1: Correlation between living area square footage and house price.*

![Waterfront vs Price](boxplot.png)

*Figure 2: Distribution of house prices based on waterfront view availability.*

## Features
- **Exploratory Data Analysis (EDA):** Identifying key price drivers using `seaborn` boxplots and regression plots.
- **Data Wrangling:** Comprehensive data cleaning, including handling missing values for bedrooms and bathrooms.
- **Model Development:** 
  - Simple and Multivariate Linear Regression.
  - Polynomial Features transformation for non-linear relationships.
  - **Ridge Regression** with Alpha regularization to prevent overfitting.
- **Pipeline Integration:** Streamlining the process using `scikit-learn` Pipelines (StandardScaler + PolynomialFeatures + LinearRegression).

## Getting Started
1. **Clone the repository:**
   git clone https://github.com/oolender/house_price_prediction/
2. Install dependencies:
   pip install -r requirements.txt
3. Run the notebook:
   jupyter notebook House_Sales_in_King_Count_USA.ipynb

## Technologies
Language: Python
Libraries: Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib

## Certification & Acknowledgements
This project was completed as part of the **"Data Analysis with Python"** course by **IBM** on **Coursera**. 

- **Final Project Grade:** 88% 
- **Certificate of Completion:** [View Certificate](https://www.coursera.org/account/accomplishments/verify/W5N1SOWHCSIY)

*Special thanks to the IBM Skills Network for providing the datasets and project framework.*
