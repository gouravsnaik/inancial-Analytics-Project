 Financial Analytics Mini Project – Roll No. 19

Project Overview

This project focuses on applying financial analytics techniques to stock market data using **Snowflake SQL and Python**. The objective is to analyze historical stock prices, evaluate financial risk, study relationships between different assets, and construct optimized investment portfolios.

The project combines cloud-based data processing using Snowflake with data analysis, visualization, statistical techniques, and portfolio optimization using Python in Google Colab.

 Student Details

| Field | Details |
|---|---|
| Name | Gourav S Naik |
| USN | 1BY23CB022 |
| Roll Number | 19 |
| Institution | BMS Institute of Technology and Management |
| Department | Computer Science and Business Systems |
| Semester | VII |
| Academic Year | 2026–2027 |
| Subject | Financial Analytics |

Project Objectives

The main objectives of this project are:

1. Collect and process historical financial market data.
2. Store and manage financial datasets using Snowflake.
3. Perform data cleaning and preprocessing using SQL.
4. Calculate descriptive statistics and analyze stock price movements.
5. Study correlations between stocks and market benchmarks.
6. Visualize stock price trends and financial relationships.
7. Calculate historical and parametric Value at Risk (VaR).
8. Perform beta analysis and rolling volatility analysis.
9. Detect unusual market movements using statistical anomaly detection.
10. Calculate expected credit loss under normal and stressed conditions.
11. Construct minimum variance and maximum Sharpe ratio portfolios.
12. Analyze cryptocurrency and equity market behavior.

 Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Snowflake | Cloud data storage and SQL-based analysis |
| Python | Financial calculations and data analysis |
| Google Colab | Python coding and execution |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Correlation heatmap visualization |
| mplfinance | Candlestick chart visualization |
| SciPy | Statistical calculations and portfolio optimization |
| GitHub | Project code hosting and version control |

 Dataset Information

The project uses historical market data covering the period:

**1 November 2022 to 31 October 2025**

 Selected Stocks

The following five Indian stocks were selected for analysis:

- WIPRO.NS
- HINDALCO.NS
- HDFCLIFE.NS
- BANKBARODA.NS
- ICICIBANK.NS

 Benchmark Index

- NIFTY 50 (`^NSEI`)

 Cryptocurrency

- XRP (`XRP-USD`)

The dataset contains Open, High, Low, Close, and Volume (OHLCV) information.

The complete dataset contains 5,548 records.

 Project Implementation

Part A – Data Collection and Snowflake Setup

Historical financial market data was collected for the selected stocks, NIFTY 50 benchmark, and XRP cryptocurrency.

A Snowflake environment was configured with:

- Warehouse: `FA_WH`
- Database: `FA_DB`
- Schema: `MARKET`
- Table: `ALL_PRICES`

The market data was uploaded into Snowflake for further processing and analysis.

 Part B – Data Cleaning and Preprocessing

Data quality checks were performed using Snowflake SQL.

The following checks were conducted:

- Duplicate date and ticker combinations.
- Missing values.
- Invalid OHLC prices.
- Negative trading volume.

The dataset contained 5,548 records, with no duplicate date-ticker combinations, missing values, invalid OHLC prices, or negative volume values.

 Part C – Descriptive Statistics and Market Analysis

Descriptive statistical analysis was performed to understand stock price behavior.

The following measures were calculated:

- Mean
- Median
- Standard deviation
- Minimum and maximum prices
- Skewness
- Kurtosis
- Daily log returns
- Annualized returns
- Annualized volatility
- Correlation matrix

A `DAILY_RETURNS` view was created in Snowflake to calculate daily logarithmic returns.

**Key finding:** ICICIBANK.NS showed the highest positive correlation with NIFTY 50 among the selected stocks, with a correlation of approximately 0.6358.

XRP showed a very low correlation with NIFTY 50 of approximately 0.0535.

### Part D – Financial Data Visualization

Python was used to create financial visualizations.

The following charts were generated:

1. Normalized stock price comparison.
2. Correlation heatmap.
3. ICICIBANK candlestick chart with volume.
4. Efficient frontier visualization.

These visualizations help understand stock price movements, market relationships, volatility, and portfolio risk-return combinations.

 Part E – Risk Analysis

Different financial risk measurement techniques were implemented.

**1. Historical Value at Risk (VaR)**

Historical VaR was calculated at a 95% confidence level for a six-day holding period, using a portfolio notional value of ₹10,00,000.

**2. Parametric Value at Risk**

Parametric VaR was calculated using the normal distribution approach and a 95% confidence level.

**3. Rolling Volatility**

A 30-day rolling volatility measure was used to examine changes in market risk over time.

**4. Beta Analysis**

Beta was calculated using NIFTY 50 as the benchmark to measure the sensitivity of individual assets to market movements.

**5. Anomaly Detection**

A three-standard-deviation method was applied to identify unusually large daily return movements.

**6. Credit Risk and Expected Loss**

Expected credit loss was calculated using:

Expected Loss = Probability of Default × Loss Given Default × Exposure at Default

Assumptions:

- Probability of Default (PD): 5%
- Recovery Rate: 70%
- Loss Given Default (LGD): 30%
- Exposure at Default (EAD): ₹6,00,000

Expected Loss = ₹9,000

Under stressed conditions, with PD increased to 15%, the expected loss increased to ₹27,000.

 Part F – Portfolio Optimization

Portfolio optimization was performed using the five selected Indian stocks.

The portfolio was constructed using the following constraints:

- Long-only investment strategy.
- Minimum weight: 0%.
- Maximum weight per stock: 50%.
- Total portfolio weights: 100%.
- Risk-free rate: 6.9%.

Two portfolios were constructed.

**1. Minimum Variance Portfolio**

| Stock | Portfolio Weight |
|---|---:|
| BANKBARODA.NS | 0.69% |
| HDFCLIFE.NS | 21.45% |
| HINDALCO.NS | 8.56% |
| ICICIBANK.NS | 49.87% |
| WIPRO.NS | 19.44% |

- Annualized Return: 13.25%
- Annualized Volatility: 14.37%
- Sharpe Ratio: 0.441

**2. Maximum Sharpe Ratio Portfolio**

| Stock | Portfolio Weight |
|---|---:|
| BANKBARODA.NS | 29.54% |
| HDFCLIFE.NS | Approximately 0% |
| HINDALCO.NS | 43.27% |
| ICICIBANK.NS | 27.18% |
| WIPRO.NS | Approximately 0% |

- Annualized Return: 21.96%
- Annualized Volatility: 20.03%
- Sharpe Ratio: 0.752

The maximum Sharpe ratio portfolio achieved a higher estimated return and Sharpe ratio, while the minimum variance portfolio had lower estimated volatility.

 Part G – Advanced Financial Analytics

An advanced comparison was performed between Indian equities, NIFTY 50, and XRP cryptocurrency.

The analysis examined:

- Return and volatility differences.
- Correlation between cryptocurrency and equity markets.
- Statistical market anomalies.
- Risk characteristics of digital assets.
- Diversification opportunities.

XRP showed higher historical annualized return and substantially higher volatility than the selected equities.

**Important:** This project analyzes XRP price data and does not directly analyze blockchain transaction or on-chain activity.

 Part H – Conclusion

This project demonstrates how financial analytics can be implemented using Snowflake SQL and Python.

The analysis covered data collection, preprocessing, descriptive statistics, visualization, risk measurement, anomaly detection, credit risk estimation, and portfolio optimization.

The results show that different stocks have different risk-return characteristics. Portfolio optimization helps identify suitable investment weight combinations based on historical data and selected constraints.

The project also demonstrates the importance of combining cloud data platforms with Python-based analytics for financial decision-making.

 Repository Structure

```text
Financial-Analytics-Project/
│
├── Python/
│   ├── Financial_Analytics_Gourav_Roll19(part1).ipynb
│   └── Financial_Analytics_Project_Roll19.ipynb
│
├── Snowflake/
│   └── Financial_Analytics_Roll19.sql
│
└── README.md
```

 How to Run the Project

Python Notebooks

1. Open the required `.ipynb` notebook from the Python folder.
2. Open Google Colab.
3. Upload the notebook or open it using the GitHub integration.
4. Install the required Python libraries if they are not already available.
5. Upload the required CSV datasets when prompted.
6. Run the notebook cells sequentially to reproduce the analysis.

 Snowflake SQL

1. Log in to Snowflake.
2. Open a SQL worksheet.
3. Copy the SQL queries from the Snowflake folder.
4. Execute the queries in the appropriate database and schema.
5. Review the generated tables, views, and analytical results.

Learning Outcomes

Through this project, the following skills were developed:

- Working with cloud-based financial data warehouses.
- Writing SQL queries for financial data processing.
- Using Python for financial analysis.
- Calculating stock returns and volatility.
- Understanding market risk and Value at Risk.
- Performing beta and correlation analysis.
- Detecting statistical anomalies.
- Calculating expected credit loss.
- Applying portfolio optimization techniques.
- Creating financial charts and visualizations.
- Managing project code using GitHub.

Limitations

- The analysis is based on historical market data.
- Historical returns do not guarantee future performance.
- Parametric VaR assumes normally distributed returns.
- Statistical anomalies do not necessarily indicate data errors.
- Portfolio optimization results depend on the selected time period, assumptions, and constraints.
- The analysis is for academic purposes and is not investment advice.

 Disclaimer

This project was developed for academic and educational purposes as part of the Financial Analytics subject. The results are based on historical market data and should not be considered financial or investment recommendations.

---

**Project Developed By:** Gourav S Naik  
**USN:** 1BY23CB0219 
**Roll Number:** 19  
**Academic Year:** 2026–2027
