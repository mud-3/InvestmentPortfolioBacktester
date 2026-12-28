![Streamlit](https://img.shields.io/badge/Streamlit-1.50.0-FF4B4B?logo=streamlit)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

# Investment Portfolio Backtester & Optimizer

This is a personal side project developed by a university student to experiment with **portfolio building, optimization, and financial data visualization**.  
It’s designed as a place where you can explore how different portfolio strategies perform — all inside an interactive web app.

Check it out here 👉 [Investment Portfolio Backtester](https://codingluisng-investment-portfolio-backtester.streamlit.app)

---

## 🚀 Features

### 🧮 Build Your Own Portfolio
- Add / remove tickers and assign weights easily.
- Validate that weights sum to 100%.
- Edit or delete portfolios anytime.

![Build Portfolio](assets/Screenshot_Build_Portfolio.png)

### 📊 Compare Portfolios
  - Select multiple portfolios to backtest over a custom date range.
  - Calculate and display metrics:
    - Total & Annualized Return 
    - Sharpe & Sortino Ratios
    - Max Drawdown
    - Average Volatility
  ![Compare Portfolio](assets/Screenshot_compare_portfolio.png)
  - Visualize:
    - Portfolio growth over time
    ![Portfolio Growth](assets/Screenshot_Portfolio_Value.png)
    - Asset allocation pie charts
    ![Asset Allocation](assets/Screenshot_Asset_allocation.png)
    - Risk vs Return scatter plot
    ![Risk and Reward](assets/Screenshot_risk_reward.png)
    - Correlation heatmaps
    ![Correlation Heatmaps](assets/Screenshot_correlation.png)


---

### ⚙️ Optimize Portfolios
Take your portfolio to the next level with **smart optimization**!  
Choose an objective and let the system search for the best possible combination of assets.

**Available optimization objectives:**
- **Sharpe Ratio** – maximize risk-adjusted return  
- **Sortino Ratio** – focus on downside protection  
- **Calmar Ratio** – balance return vs. drawdown  
- **Minimum Volatility** – lowest possible risk  
- **Annualized Return** – pure performance chasing  
- **Beta** – target market sensitivity  
- **Diversification Score** – maximize cross-asset independence  

Each optimization runs a **Monte Carlo simulation**, evaluates thousands of portfolios, and visualizes the results using interactive **Plotly** scatter charts.

![Optimize Portfolio 1](assets/Screenshot_optimize_portfolio1.png)
![Optimize Portfolio 2](assets/Screenshot_optimize_portfolio2.png)

---

### 🧠 Information Page
A friendly educational section that helps users understand key financial metrics — perfect for beginners.

**Currently Explained:**
- **Sharpe Ratio** – Return per unit of total risk  
- **Sortino Ratio** – Return per unit of downside risk  
- **Calmar Ratio** – Return relative to drawdowns  
- **Beta** – Sensitivity to market movements  
- **Diversification Score** – How independent your portfolio assets are

---

## How to Use

1. Go to the [web app](https://codingluisng-investment-portfolio-backtester.streamlit.app).
2. Click **Build Portfolio** to create or edit portfolios:
   - Enter a portfolio name.
   - Add tickers and assign weights.
   - Click **Save Portfolio** when ready.
3. View all saved portfolios below the input form.
4. To compare portfolios, switch to the **Compare Portfolios** tab:
   - Select portfolios you want to analyze.
   - Pick a start and end date.
   - Click **Run Backtest** to see charts and metrics.
5. Go to **Optimize Portfolio** to find the best weight allocation.
6. Explore the **Information Page** to understand metrics and financial concepts.

---

## Tech Stack

- **Python 3.11**
- **Streamlit** — fast, interactive web interface
- **Plotly** — for all visualizations and analytics charts
- **Pandas & NumPy** — portfolio math and simulation
- **yfinance** – fetch historical price data

---

## How to Run Locally

1. Clone the repo:
   ```bash
   git clone https://github.com/mud-3/InvestmentPortfolioBacktester.git
   cd InvestmentPortfolioBacktester
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the app:
   ```bash
   streamlit run main.py
   ```

---
For analytical and educational purposes only; not financial advice.
