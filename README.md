# 🪙 Cryptocurrency Price Tracker  

A Selenium-powered Python tool that scrapes **real-time cryptocurrency market data** (Top 10 coins) from [CoinMarketCap](https://coinmarketcap.com/) and saves timestamped results into a CSV file for **historical logging and trend analysis**.  

This tool is useful for **analysts, investors, researchers, and developers** who want reliable real-time data without manually visiting the site.  

---

## 🚀 Features  
- Scrapes **Top 10 cryptocurrencies** (Name, Price, 24h Change, Market Cap).  
- **Saves results with timestamps** to `crypto_prices.csv`.  
- Appends new entries (keeps historical logs for analysis).  
- Supports **headless mode** (run without opening Chrome).  
- Handles **JavaScript-rendered content** with Selenium.  
- Cross-platform: Works on **Windows / macOS / Linux**.  

---

## 🛠️ Prerequisites  

### Software  
- **OS**: Windows / macOS / Linux  
- **Editor**: [VS Code](https://code.visualstudio.com/) (recommended)  
- **Browser**: Google Chrome (latest stable)  
- **Python**: 3.8 or newer  

### Python Packages  
Create a virtual environment and install dependencies:  

```bash
# Create & activate venv (Linux / macOS)
python -m venv venv
source venv/bin/activate

# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1

# Install required packages
pip install selenium webdriver-manager pandas

---

### CSV File Output (`crypto_prices.csv`)  
Each run **adds new rows** with a timestamp, so you can build a **historical dataset**.  

Name,Price,24h Change,Market Cap,Timestamp
Bitcoin,"$120,189.74",0.32%,4.37%,2025-08-11 20:13:56
Ethereum,"$4,287.51",1.09%,17.60%,2025-08-11 20:13:57
XRP,$3.22,0.53%,5.50%,2025-08-11 20:13:57
Tether,$0.9997,0.02%,0.05%,2025-08-11 20:13:57
BNB,$803.99,0.67%,5.23%,2025-08-11 20:13:58
Solana,$180.09,0.86%,8.34%,2025-08-11 20:13:58
USDC,$0.9997,0.02%,0.03%,2025-08-11 20:13:58
Dogecoin,$0.2304,0.94%,12.36%,2025-08-11 20:13:58
TRON,$0.3428,0.73%,3.29%,2025-08-11 20:13:59
Cardano,$0.7977,0.73%,6.20%,2025-08-11 20:13:59

