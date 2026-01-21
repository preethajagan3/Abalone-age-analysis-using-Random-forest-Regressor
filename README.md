**Abalone Age Prediction using Random Forest Regression
Overview**

This project predicts the age of abalone using physical measurements with a Random Forest Regressor.
It avoids the traditional method of cutting shells, providing a non-destructive and efficient solution.

**Objective**

To predict the number of rings (age indicator) of abalone using machine learning.

**Dataset**

Abalone Dataset

**Input Features**

Sex

Length, Diameter, Height

Whole weight, Shucked weight

Viscera weight, Shell weight

**Target**

Rings (age)

**Execution Environment**

Executed using Google Colab

Dataset loaded directly into the Colab notebook

**Tools Used**

Python

Pandas, NumPy

Scikit-learn

Matplotlib

**Method**

Load dataset in Google Colab

Encode categorical feature (Sex)

Split data into training and testing sets

Train Random Forest Regressor

Evaluate using R², MAE, RMSE

Visualize predictions and errors

**Results**

The model predicts abalone age with good accuracy

Size and weight features have the strongest impact

Errors are reasonably low and stable

**Conclusion**

Random Forest Regression effectively captures non-linear relationships in biological data and provides reliable age predictions for abalone.
