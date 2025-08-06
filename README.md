
---

## ✅ **README.md for Task 2: Predict Future Stock Prices (Short-Term)**

```markdown
# 📈 Task 2: Predict Future Stock Prices

## ✅ Objective
The goal of this task is to predict the **next day's closing stock price** using historical data fetched from Yahoo Finance.

---

## 📂 Dataset
- **Source:** Yahoo Finance (via `yfinance` API)
- **Stock Example:** AAPL (Apple Inc.)
- **Features Used:** 
  - `Open`
  - `High`
  - `Low`
  - `Volume`
- **Target:** `Close` (next day)

---

## 🛠️ Steps Performed
1. **Data Collection**
   - Used `yfinance` library to fetch historical stock data.
   
2. **Data Preprocessing**
   - Selected features: `Open`, `High`, `Low`, `Volume`
   - Target: `Close` (next day)
   
3. **Model Training**
   - Algorithms used:
     - `LinearRegression`
     - `RandomForestRegressor`
   
4. **Model Evaluation**
   - Compared actual vs predicted values
   - Metrics:
     - Mean Squared Error (MSE)
     - R² Score
   
5. **Visualization**
   - Plotted actual vs predicted closing prices

---

## 📊 Results
- **Linear Regression:** Moderate performance
- **Random Forest:** Performed better due to capturing non-linear relationships
- **Visualization:** Actual vs Predicted Closing Prices

---

## 🧠 Skills Learned
- Fetching data using APIs (`yfinance`)
- Handling time-series stock market data
- Regression modeling (Linear & Random Forest)
- Visualization using `matplotlib` & `seaborn`

---

## ▶️ How to Run
```bash
# Install dependencies
pip install pandas yfinance matplotlib seaborn scikit-learn

# Run Jupyter Notebook
jupyter notebook StockPricePrediction.ipynb
