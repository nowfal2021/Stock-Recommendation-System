# Stock-Recommendation-System
AI-powered Stock Recommendation System built with Flask. Recommends stocks based on user inputs (capital, risk, sector, dividends, duration) using fundamental metrics (P/E, P/B, ROE, ROCE, debt-to-equity) and a LightGBM model. Features Bootstrap UI, charts, and user authentication.

🔗 **Download Model File (stock_model.pkl)**: [Google Drive Link](https://drive.google.com/file/d/1cRbWVcEMBP6hvPqa8wpopre4OMSZgHGF/view?usp=sharing)

---

## 🚀 Features
- User inputs: **capital, risk tolerance, sector, dividend preference, investment duration**
- Stock scoring using **fundamental metrics**:
  - P/E Ratio  
  - P/B Ratio  
  - ROE  
  - ROCE  
  - Debt-to-Equity  
- **LightGBM-based ML model** for suitability scoring
- **Flask web interface** with Bootstrap for a clean UI
- **User authentication** (sign-up, login, forgot password)
- **Interactive charts** and stock insights
- Optional **real-time stock data** via `yfinance`
