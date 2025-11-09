# TradeIQ Quick Start Guide

## 🚀 Quick Setup (5 minutes)

### Step 1: Install Dependencies
```bash
npm run install:all
```

### Step 2: Start Backend Server
```bash
cd backend
npm run dev
```
The backend will start on `http://localhost:3001`

### Step 3: Start Frontend (in a new terminal)
```bash
cd frontend
npm run dev
```
The frontend will start on `http://localhost:5173`

### Step 4: Launch Electron (in a new terminal)
```bash
cd frontend
npm run electron
```

## 🎯 First Use

1. **Landing Screen**: Enter your email (mock registration)
2. **Stock Overview**: Try searching for "AAPL" or "MSFT"
3. **View Predictions**: See AI-powered predictions with confidence levels
4. **Add Holdings**: Go to "Add Holding" tab and add stocks to your portfolio
5. **Portfolio**: View your portfolio with real-time prices and gain/loss

## 🔑 API Key

The app is pre-configured with an API key for development. For production:
1. Get your free API key from [Alpha Vantage](https://www.alphavantage.co/support/#api-key)
2. Create `backend/.env` file:
   ```
   ALPHA_VANTAGE_API_KEY=your-key-here
   ```

## ⚠️ Important Notes

- **API Limits**: Free tier allows 5 calls/minute, 500 calls/day
- **Educational Only**: This app is for learning, not financial advice
- **Predictions**: Simple algorithm for demonstration purposes

## 🐛 Troubleshooting

**Backend won't start?**
- Check if port 3001 is available
- Verify Node.js is installed

**Frontend won't connect?**
- Ensure backend is running first
- Check console for errors

**No predictions?**
- Some stocks may not have sufficient historical data
- Check API key limits

## 📖 Full Documentation

See [README.md](README.md) for complete documentation.

