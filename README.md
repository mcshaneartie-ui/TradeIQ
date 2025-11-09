# TradeIQ - Intelligent Stock Analytics Desktop App

A modern desktop application for tracking stock portfolios with AI-powered trend predictions. Built with Electron, React, and Node.js. Perfect for new investors learning about the stock market.

## 🎯 Features

- 📈 **Real-Time Stock Quotes** - Get live stock prices from Alpha Vantage API
- 🤖 **AI-Powered Predictions** - Simple algorithm trained on historical data for short-term trend analysis
- 💼 **Portfolio Management** - Track your holdings with automatic gain/loss calculations
- 🌓 **Light/Dark Mode** - Beautiful UI with theme switching
- 📊 **Stock Overview Screen** - Detailed view with predictions and key metrics
- 💾 **Local Storage** - SQLite database for portfolio data and user settings
- ⚠️ **Educational Disclaimer** - Clear notice that this is for educational purposes only
- 🎨 **Modern UI** - Beautiful, responsive design with gradient themes

## 🛠️ Tech Stack

- **Frontend/UI**: Electron + React
- **Backend/Server**: Node.js (Express)
- **Data API**: Alpha Vantage API for real-time stock quotes and historical data
- **Storage**: SQLite for local portfolio data and user settings
- **Styling**: Modern CSS with gradient themes and dark mode support

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Alpha Vantage API key (get one free at [https://www.alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key))

## 🚀 Installation

1. **Clone or navigate to the project directory**

2. **Install all dependencies** (root, frontend, and backend):
   ```bash
   npm run install:all
   ```

   Or install manually:
   ```bash
   npm install
   cd frontend && npm install
   cd ../backend && npm install
   ```

3. **Set up environment variables**:
   
   Create a `.env` file in the `backend` directory:
   ```
   PORT=3001
   ALPHA_VANTAGE_API_KEY=your-api-key-here
   ```
   
   **Note**: The API key is already configured in `backend/server.js` for development (key: `JYCU6SRDYY6Z104E`). For production, use your own API key in the `.env` file.

## 🏃 Running the Application

### Development Mode

1. **Start the backend server** (in one terminal):
   ```bash
   cd backend
   npm run dev
   ```
   The backend will run on `http://localhost:3001`

2. **Start the frontend** (in another terminal):
   ```bash
   cd frontend
   npm run dev
   ```
   This starts the Vite dev server on `http://localhost:5173`

3. **Start Electron** (in a third terminal):
   ```bash
   cd frontend
   npm run electron
   ```
   
   Or use the combined command:
   ```bash
   cd frontend
   npm run electron:dev
   ```

### Production Build

1. **Build the frontend**:
   ```bash
   cd frontend
   npm run build
   ```

2. **Start Electron**:
   ```bash
   cd frontend
   npm run electron
   ```

## 📁 Project Structure

```
.
├── frontend/          # Electron + React frontend
│   ├── src/          # React source code
│   │   ├── components/  # React components
│   │   │   ├── Landing.jsx      # Landing screen with email registration
│   │   │   ├── StockQuote.jsx   # Stock overview with predictions
│   │   │   ├── Portfolio.jsx    # Portfolio viewer
│   │   │   ├── AddHolding.jsx   # Add holdings form
│   │   │   ├── Disclaimer.jsx   # Educational disclaimer
│   │   │   └── ThemeToggle.jsx  # Dark/light mode toggle
│   │   ├── App.jsx   # Main app component
│   │   └── main.jsx  # React entry point
│   ├── main.js       # Electron main process
│   ├── preload.js    # Electron preload script
│   └── vite.config.js # Vite configuration
├── backend/          # Node.js backend API
│   ├── server.js     # Express server with AI prediction logic
│   └── package.json  # Backend dependencies
├── database/         # SQLite database files (created automatically)
└── package.json      # Root package.json with scripts
```

## 🎮 Usage

### First Time Setup

1. **Launch the app** - You'll see the landing screen
2. **Enter your email** - This is a mock registration (stored in localStorage)
3. **Click "Get Started"** - You'll be taken to the main dashboard

### Using the App

1. **Stock Overview Tab**:
   - Enter a stock symbol (e.g., AAPL, MSFT) or use quick buttons
   - View real-time price, change, volume, and other metrics
   - See AI-powered predictions with confidence levels and reasoning
   - View key factors like moving averages, momentum, and volatility

2. **Portfolio Tab**:
   - View all your holdings with current prices
   - See total portfolio value, cost, and gain/loss
   - Delete holdings you no longer want to track
   - Refresh to get latest prices

3. **Add Holding Tab**:
   - Add stocks to your portfolio
   - Enter symbol, quantity, purchase price, and purchase date
   - Holdings are automatically tracked with real-time prices

### Dark Mode

- Click the 🌙/☀️ button in the header to toggle dark/light mode
- Your preference is saved in localStorage

## 🔌 API Endpoints

### Stock Quotes
- `GET /api/quote/:symbol` - Get quote for a single stock
- `GET /api/quote-with-prediction/:symbol` - Get quote with AI prediction
- `POST /api/quotes` - Get quotes for multiple stocks
- `GET /api/predict/:symbol` - Get AI prediction for a stock

### Portfolio
- `GET /api/portfolio` - Get all holdings
- `GET /api/portfolio/with-prices` - Get holdings with current prices
- `POST /api/portfolio` - Add a new holding
- `PUT /api/portfolio/:id` - Update a holding
- `DELETE /api/portfolio/:id` - Delete a holding

### Settings
- `GET /api/settings` - Get all settings
- `GET /api/settings/:key` - Get a specific setting
- `POST /api/settings` - Set a setting

## 🤖 AI Prediction Algorithm

The prediction algorithm uses:
- **Moving Averages** - Short-term (5-day) vs Long-term (10-day) trends
- **Momentum** - Recent price changes over 5 days
- **Volume Analysis** - Trading volume trends
- **Volatility** - Historical price volatility
- **Current Price Position** - Relationship to moving averages

Predictions are categorized as:
- **BULLISH** - Expected to go up
- **BEARISH** - Expected to go down
- **NEUTRAL** - No clear direction

Each prediction includes:
- Confidence level (50-85%)
- Predicted percentage change
- Predicted price
- Reasoning with key factors

**Note**: This is a simple algorithm for educational purposes. It should not be used as the sole basis for investment decisions.

## 🗄️ Database Schema

### portfolio
- `id` (INTEGER, PRIMARY KEY)
- `symbol` (TEXT)
- `quantity` (REAL)
- `purchase_price` (REAL)
- `purchase_date` (TEXT)
- `created_at` (TEXT)

### user_settings
- `id` (INTEGER, PRIMARY KEY)
- `key` (TEXT, UNIQUE)
- `value` (TEXT)

### price_cache
- `id` (INTEGER, PRIMARY KEY)
- `symbol` (TEXT)
- `price` (REAL)
- `timestamp` (TEXT)

### historical_data
- `id` (INTEGER, PRIMARY KEY)
- `symbol` (TEXT)
- `date` (TEXT)
- `open` (REAL)
- `high` (REAL)
- `low` (REAL)
- `close` (REAL)
- `volume` (INTEGER)
- `timestamp` (TEXT)

## ⚠️ Alpha Vantage API Limits

The free tier of Alpha Vantage API has the following limits:
- **5 API calls per minute**
- **500 API calls per day**

Please be mindful of these limits when using the application. The app includes error handling for rate limits and will display appropriate messages.

## 🔍 Error Handling & Logging

The backend includes comprehensive error handling and logging:
- Request logging for all API endpoints
- Error logging with timestamps
- Graceful error handling for API failures
- Database error handling
- Unhandled rejection and exception handling

Logs are displayed in the console with timestamps for easy debugging.

## ⚖️ Disclaimer

**This application is for educational purposes only and does not constitute financial advice.**

The predictions and analyses provided are based on simple algorithms and historical data patterns. They should not be used as the sole basis for making investment decisions. Always consult with a qualified financial advisor before making any investment decisions.

Stock market investments involve risk, and past performance does not guarantee future results.

## 🐛 Troubleshooting

### Backend won't start
- Make sure port 3001 is available
- Check that Node.js is installed correctly
- Verify your API key is correct (or use the default one)

### Frontend won't connect to backend
- Ensure the backend server is running on port 3001
- Check that CORS is enabled (it should be by default)
- Verify the API_BASE_URL in frontend components

### Database errors
- The database is created automatically on first run
- Make sure the `database` directory exists and is writable
- Check file permissions

### API rate limit errors
- You've exceeded the free tier limits (5 calls/min, 500/day)
- Wait a minute before making more requests
- Consider upgrading to a paid Alpha Vantage plan

### Predictions not showing
- Ensure historical data is available for the stock
- Check that the API key has access to historical data
- Some stocks may not have sufficient historical data

## 📝 License

MIT

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 🙏 Acknowledgments

- Alpha Vantage for providing free stock market data API
- Electron team for the amazing desktop app framework
- React team for the powerful UI library

---

**TradeIQ** - Making stock market analysis accessible and educational for everyone.
