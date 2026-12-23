"Linear regression model predicting Brooklyn (Dumbo) house prices from house size."
# Brooklyn (Dumbo) House Price Predictor

A simple Linear Regression model built with Python, Pandas, Matplotlib, and Scikit-learn to predict house prices based on house size (`sq ft`) using sales data from Dumbo, Brooklyn.

## Dataset
- **File:** `home_dataset.csv` (59 sales records)
- **Columns:** `HouseSize` (sq ft), `HousePrice` ($)
- **Note:** Includes one nominal `$1` sale (400 sq ft) outlier.

## Results (80/20 Train/Test Split, `random_state=42`)
- **Equation:** `Price = 1,355.34 × HouseSize + 174,622.11`
- **Test R² Score:** `0.9019`
- **Test RMSE:** `$188,952.23`
- **Test MAE:** `$143,451.58`

## How to Run
1. Open `house_price_predictor.ipynb` in Google Colab (click the **Open in Colab** badge inside the notebook).
2. Upload `home_dataset.csv` when prompted in Step 2.
3. Run all cells (`Shift + Enter`).
