# QC_MATH_342: Final Project
# Queens Housing Price Prediction

This project was completed for **MATH 342: Data Science Fundamentals and Machine Learning** (Spring 2025) at Queens College.  
It models apartment sale prices in Queens, NY using housing data from 2016–2017, with the goal of predicting sale prices more accurately than Zillow’s Zestimate.

## Contents
- **Written report**: a full analysis of the problem, methodology, and results.  
- **R code**: scripts for data cleaning, feature engineering, modeling, and visualization.  

## Dataset
- MLSI housing dataset (Queens apartments under $1M, 2016–2017).  
- Cleaned and standardized using R (`data.table`).  
- Final dataset included ~21 features after preprocessing.  

## Methods
- Models: OLS regression, regression trees, random forest.  
- Preprocessing: missing data imputation (`missForest`), categorical encoding, outlier removal.  
- Feature engineering: ZIP code parsing, combining maintenance and common charges.  

## Results
- Random forest achieved the lowest RMSE, outperforming OLS and regression trees.  
- Feature importance showed location and apartment size as the strongest predictors.  

## Tools
- **R**: `data.table`, `ggplot2`, `missForest`, `randomForest`, `YARF`.  
- **Git/GitHub**: version control and documentation.  

## Notes
- Current scope limited to Queens under $1M.  
- Future work: expand to the full NYC housing market and explore time-series modeling. 