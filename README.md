# VECM Statistical Arbitrage Engine

A modular implementation of a statistical arbitrage strategy using Vector Error Correction Models (VECM), Johansen Cointegration, and ZeroMQ message passing.

This project was developed as a college project to demonstrate the application of econometrics, quantitative finance, and distributed systems in algorithmic trading.

---

## Project Overview

The strategy identifies long-run equilibrium relationships between multiple assets using the Johansen Cointegration Test. A VECM is then fitted to estimate adjustment speeds and generate a stationary spread. Trading signals are produced using the spread's Z-score, followed by backtesting and performance evaluation.

The project also demonstrates a simple distributed architecture where market data is streamed using ZeroMQ Publisher/Subscriber sockets.

---

## Features

- Historical market data download using Yahoo Finance
- Data preprocessing and log return computation
- Augmented Dickey-Fuller (ADF) stationarity testing
- Johansen Cointegration Test
- Vector Error Correction Model (VECM)
- Spread construction
- Z-score based trading signals
- Event-driven message passing using ZeroMQ
- Portfolio backtesting
- Performance evaluation
- Capacity analysis

---

## Project Structure

```
.
├── analysis/
│   ├── adf_test.py
│   ├── data_analysis.py
│   └── johansen.py
│
├── backtester/
│   ├── engine.py
│   ├── metrics.py
│   └── equity_curve.py
│
├── data/
│   ├── download_data.py
│   └── raw/
│
├── reports/
│   ├── figures/
│   └── tables/
│
├── services/
│   ├── publisher.py
│   └── subscriber.py
│
├── vecm/
│   ├── fit_vecm.py
│   └── signals.py
│
├── requirements.txt
└── README.md
```

---

## Methodology

### 1. Data Collection

Daily historical prices and trading volumes are downloaded using the Yahoo Finance API.

---

### 2. Data Cleaning

- Missing values are forward filled
- Remaining missing values are backward filled
- Daily log returns are computed

---

### 3. Stationarity Testing

The Augmented Dickey-Fuller (ADF) Test is applied to:

- Price series
- Log return series

Results show that price series are non-stationary while returns are stationary.

---

### 4. Johansen Cointegration

The Johansen Cointegration Test is performed on the non-stationary price series.

The estimated cointegrating vector is used to construct a stationary spread.

---

### 5. Vector Error Correction Model

A VECM is fitted to estimate:

- Cointegrating vectors (β)
- Adjustment coefficients (α)

These parameters model how assets return toward long-run equilibrium after deviations.

---

### 6. Signal Generation

Trading signals are generated using the spread's rolling Z-score.

Rules:

- Z-score > +2 → Short spread
- Z-score < -2 → Long spread
- Exit when Z-score approaches zero

---

### 7. Backtesting

The generated signals are evaluated using a simple portfolio simulator.

The backtester computes:

- Portfolio value
- Daily returns
- Trade count
- Equity curve

---

### 8. Performance Metrics

The following metrics are reported:

- Total Return
- CAGR
- Annual Volatility
- Sharpe Ratio
- Maximum Drawdown
- Win Rate
- Capacity Analysis

---

## Distributed Architecture

Market data is streamed using ZeroMQ.

```
Publisher
      │
      ▼
 ZeroMQ PUB Socket
      │
      ▼
 Subscriber
      │
      ▼
 Strategy Engine
```

This demonstrates an event-driven architecture similar to those used in quantitative trading systems.

---

## Outputs

The project generates:

### Figures

- Cointegrated Spread
- Z-score
- Normalized Prices
- Return Distribution
- Equity Curve

### Tables

- ADF Results
- Johansen Results
- Alpha Coefficients
- Beta Vectors
- Trading Signals
- Backtest Results
- Performance Metrics
- Capacity Analysis

---

## Technologies Used

- Python
- Pandas
- NumPy
- Statsmodels
- Matplotlib
- yfinance
- ZeroMQ

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/vecm-statistical-arbitrage.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Download market data:

```bash
python data/download_data.py
```

Run stationarity tests:

```bash
python analysis/adf_test.py
```

Run Johansen Cointegration:

```bash
python analysis/johansen.py
```

Fit the VECM:

```bash
python vecm/fit_vecm.py
```

Generate signals:

```bash
python vecm/signals.py
```

Run the backtester:

```bash
python backtester/engine.py
```

Generate performance metrics:

```bash
python backtester/metrics.py
```

Start the publisher:

```bash
python services/publisher.py
```

Start the subscriber:

```bash
python services/subscriber.py
```

---

## Sample Results

| Metric | Value |
|---------|------:|
| Initial Portfolio | $100,000 |
| Final Portfolio | $110,109 |
| Total Return | 10.11% |
| CAGR | 1.41% |
| Annual Volatility | 20.22% |
| Sharpe Ratio | 0.072 |
| Maximum Drawdown | -34.23% |
| Number of Trades | 98 |

---

## Disclaimer

This project is intended for educational purposes only and does not constitute financial or investment advice.