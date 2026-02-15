# 📊 AI Stock Research Platform

A powerful, AI-powered stock analysis platform that combines real-time market data, news sentiment, fundamental analysis, technical indicators, and Claude AI reasoning to deliver professional-grade stock research — all running locally on your computer.

## What It Does

- **AI-Powered Analysis**: Claude AI reads all data (price, fundamentals, news, insider activity, macro conditions) and reasons through it like a Wall Street analyst
- **Real-Time Data**: Live stock prices, financials, volume, technicals from Yahoo Finance (free)
- **News Sentiment**: Pulls latest news for any stock, AI analyzes bullish/bearish impact
- **Insider Tracking**: Shows recent insider buying/selling activity
- **Market Scanner**: Scans 50+ major stocks and ranks by signal strength
- **Technical Indicators**: RSI, MACD, Bollinger Bands, Moving Averages, Momentum
- **Competitor Comparison**: Side-by-side fundamentals vs sector peers
- **Macro Dashboard**: S&P 500, VIX fear index, market condition
- **Paper Trading**: Practice with $100K virtual money, track P&L
- **Watchlist**: Save and monitor your favorite tickers

## Quick Start (5 minutes)

### Step 1: Get Your API Key
1. Go to **https://console.anthropic.com**
2. Create a free account (if you don't have one)
3. Go to **API Keys** → **Create Key**
4. Add **$20 credit** (this will last weeks of analysis)
5. Copy the key — it starts with `sk-ant-...`

### Step 2: Install & Run

**Mac/Linux:**
```bash
cd stock-analyst
chmod +x start.sh
./start.sh
```

**Windows:**
```
Double-click start.bat
```

**Manual Setup:**
```bash
cd stock-analyst
python3 -m venv venv
source venv/bin/activate          # Mac/Linux
# venv\Scripts\activate.bat       # Windows
pip install -r requirements.txt
```

### Step 3: Add Your API Key
Create a file called `.env` in the stock-analyst folder:
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

### Step 4: Launch
```bash
python3 app.py
```

Open your browser to: **http://localhost:8000**

## How To Use

### Analyze Any Stock
1. Type a ticker in the search bar (e.g., `NVDA`, `AAPL`, `TSLA`)
2. Press Enter or click Analyze
3. Wait 10-30 seconds for full AI analysis
4. Review the signal (BUY / HOLD / SELL), confidence %, and detailed reasoning

### Market Scanner
1. Click **Scanner** in the top nav
2. System scans 50+ major stocks across all sectors
3. Shows ranked list: strongest BUY signals at top, SELL signals highlighted
4. Click **Deep Analyze** on any stock for full AI breakdown

### Paper Trading
1. Analyze a stock you like
2. Set number of shares in the trade panel
3. Click BUY or SELL
4. Track your performance in the **Portfolio** tab
5. Starting balance: $100,000 virtual money

### Watchlist
1. Analyze any stock
2. Click the ★ Watch button
3. View all watched stocks on the home page

## What You're Getting (For ~$20/month)

| Feature | Bloomberg Terminal ($24K/yr) | This Platform (~$20/mo) |
|---------|---------------------------|----------------------|
| Stock Data | ✅ | ✅ (Yahoo Finance) |
| News Feed | ✅ | ✅ (Google News RSS) |
| Technical Analysis | ✅ | ✅ |
| Fundamental Data | ✅ | ✅ |
| AI Analysis | ❌ | ✅ (Claude AI) |
| Insider Tracking | ✅ | ✅ (SEC Data) |
| Paper Trading | ✅ | ✅ |
| Competitor Comparison | ✅ | ✅ |

## Cost Breakdown

| Component | Cost |
|-----------|------|
| All software & code | **FREE** |
| Stock data (Yahoo Finance) | **FREE** |
| News data (Google RSS) | **FREE** |
| SEC insider data | **FREE** |
| Claude API (AI brain) | **~$15-30/month** (pay as you go) |
| **Total** | **~$15-30/month** |

Each full stock analysis costs roughly $0.03-0.08 in API credits. At 10 analyses per day, that's about $0.50-0.80/day.

## File Structure

```
stock-analyst/
├── app.py              # Main server (FastAPI)
├── data_fetcher.py     # Gets stock data, news, insiders, earnings
├── ai_analyst.py       # Claude AI analysis engine
├── requirements.txt    # Python dependencies
├── .env.example        # API key template
├── .env                # Your API key (create this)
├── start.sh            # Mac/Linux launcher
├── start.bat           # Windows launcher
└── static/
    └── index.html      # Dashboard UI
```

## Troubleshooting

**"No data found for TICKER"**
- Make sure you're using valid US stock tickers (e.g., AAPL not Apple)
- Some newer IPOs or very small stocks may not have complete data

**"AI analysis not available"**
- Check that your `.env` file has a valid `ANTHROPIC_API_KEY`
- Make sure you have API credits at console.anthropic.com
- The system will fall back to technical-only analysis if AI is unavailable

**Slow analysis**
- Full AI analysis takes 10-30 seconds (it's doing a LOT of work)
- The scanner (50 stocks) takes 1-2 minutes
- This is normal — it's pulling data from multiple sources

**Port 8000 already in use**
- Change the port in `app.py` (last line): `uvicorn.run(app, host="0.0.0.0", port=8001)`

## Disclaimer

This platform is for **educational and research purposes only**. It is NOT financial advice. AI predictions are probabilistic estimates, not guarantees. Always do your own research before making investment decisions. Past performance does not guarantee future results. Paper trading results may not reflect real-world trading conditions (slippage, liquidity, emotions).
