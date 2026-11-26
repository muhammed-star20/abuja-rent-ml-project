# Abuja Apartment Rent Predictor

My first machine learning project. I used 400 made-up Abuja apartments to
(1) predict the yearly rent and (2) label apartments as Expensive or Affordable.

## What is in this repository
- `muhammed_abuja_rent_project.ipynb`: my notebook with all the code, charts and answers
- `abuja_apartments_400.csv`: the dataset

## What I did
- Explored the data and drew charts
- Trained a Linear Regression model to predict rent (MAE: ₦171,685.32, R²: 0.8973)
- Trained a Decision Tree to classify apartments (accuracy: 90.00%)
- Compared different tree depths to understand overfitting

## What I learned (in my own words)
- The power of features: Adding relevant features (like generator availability and security) dramatically reduces model error and improves predictions compared to looking at size alone.
- The danger of overfitting: Increasing tree depth makes a model look perfect on training data, but actually degrades its accuracy on new, unseen data.
- Generalization is key: Keeping a test set completely hidden is the only reliable way to measure how well a model will perform in the real world.

## Tools
Python, pandas, matplotlib, scikit-learn, Google Colab

## Author
Muhammed Ahmed  
```
