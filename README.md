# Basic Regression Demo

A linear regression model that predicts house prices from three features,
built one cell at a time from the instructor live-build guide.

## How to run it

```bash
python -m pip install -r requirements.txt
```

Open `BasicRegressionDemo.ipynb` in the same folder as `housing_demo.csv`
and run it from the top. The data is a small deterministic classroom dataset,
not real house sales.

## What it does

1. Loads `housing_demo.csv` (240 rows: square feet, bedrooms, age, distance to
   the city, price) and inspects it.
2. Uses square feet, bedrooms, and age as features and price as the target.
3. Splits 192 rows for training and 48 rows for testing (random_state 42).
4. Fits a `LinearRegression` model and prints its intercept and coefficients.
5. Predicts the price of one new house.
6. Measures error on the 48 hidden test rows and plots actual vs predicted.
7. Student exercise: adds distance to the city as a fourth feature and
   compares the test RMSE.

## Results

- Split: 192 training rows, 48 test rows.
- Fitted model: intercept -7,789.493; square feet 159.079; bedrooms 5,467.411;
  age -897.874.
- Example prediction: an 1,800 sq ft, 3-bedroom, 20-year-old house is
  predicted at $276,997.
- Test results (3 features): MAE $33,562, RMSE $41,080, R squared 0.914.
  RMSE is larger than MAE, as expected, because RMSE penalizes large misses
  more.
- Student exercise: adding distance to the city as a fourth feature lowered
  the test RMSE from $41,080 to $26,429, so the extra feature improved the
  model on this data.

## Limitations

- The data is synthetic and small (240 rows), so the numbers say nothing
  about real house prices.
- A lower test RMSE on 48 houses does not prove the model is ready for
  deployment. The test set comes from the same small dataset, so a small
  improvement could be luck, and the model knows nothing about houses in
  other areas or at other times.
- The coefficients are hard to compare directly because the features use
  different units, and square feet and bedrooms move together.
