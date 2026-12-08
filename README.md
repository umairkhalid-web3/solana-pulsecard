# ⚡ Solana PulseCard

**Real-time Liquidity, Volume Velocity & Pulse Scoring for Emerging Solana Ecosystem Tokens.**  
Built for the **CoinGecko API Hackathon ($27.31k Long Tail Track)** by **Umair Khalid** (`umairkhalid-web3`).

## 🌐 Live Demo & Repository
- **Live Web App:** Hosted via GitHub Pages (See Repository Environment / Settings -> Pages)
- **GitHub Repository:** `umairkhalid-web3/solana-pulsecard`
- **Superteam Profile:** `yelping-emUmair-89`

## 🎯 Problem & Solution (Long Tail Track)
Emerging and long-tail Solana tokens often experience sudden liquidity surges that standard price tickers miss. **Solana PulseCard** transforms raw CoinGecko market data into an actionable **Pulse Score (1–99)** by combining **24h Volume-to-Market-Cap velocity** and **24h price momentum**, helping traders spot high-velocity Solana ecosystem tokens early.

## ✨ Key Features
- **Live CoinGecko Market Feed:** Fetches real-time prices, 24h volume, market cap, and percentage changes for Solana ecosystem tokens.
- **Proprietary Pulse Score Algorithm:** Calculates a normalized 1–99 score based on liquidity turnover (`Volume / Market Cap`) and momentum.
- **Smart Filters & Search:** Instantly filter by **High Velocity (70+ Pulse)**, **24h Gainers**, or search by token name/ticker.
- **BYOK (Bring Your Own Key) Support:** Works out-of-the-box and supports optional `x-cg-demo-api-key` input for higher rate limits.

## 🔌 CoinGecko API Integration
- **Endpoint Used:** `GET /api/v3/coins/markets`
- **Parameters:** `vs_currency=usd`, `category=solana-ecosystem`, `order=volume_desc`, `per_page=30`
- **Authentication Header:** `x-cg-demo-api-key` (optional user input)

## 🚀 How to Run
No build step required! Open `index.html` in any modern browser or visit the live GitHub Pages deployment above.
