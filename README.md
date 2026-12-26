# Used Car Price Prediction

Predicts the selling price of a used car with linear regression, from its showroom price, year, kilometres driven, fuel type, seller type, transmission and number of past owners.

## Data

`car data.xlsx` has 301 cars. Prices are in lakh rupees.

## Steps

1. Explore the data: missing values, categories and correlations
2. Turn the text columns into numbers
3. Split into 70% training and 30% test data, then scale the features to 0 to 1
4. Train a linear regression model and check it on the test data
5. Tune Ridge and Lasso with 5-fold cross-validation

## Results

| Data | R² | Mean absolute error |
|---|---|---|
| Training, 210 cars | 0.876 | 1.16 lakh |
| Test, 91 cars | 0.877 | 1.26 lakh |

The training and test scores are close, so the model does not overfit. Its weak point is cheap vehicles, where it sometimes predicts a price below zero. Predicting the log of the price is a good next step.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open `Linear Regression on Original car data set.ipynb`.
