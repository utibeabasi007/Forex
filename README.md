# Forex AI Trading Platform

An AI-powered forex trading platform with real-time technical analysis, machine learning signal generation, automated backtesting, and MetaTrader 5 integration.

## Project Structure

```
forex-ai/
├── backend/                 # FastAPI backend
│   ├── app/
│   │   ├── main.py         # FastAPI app entry point
│   │   ├── routes/
│   │   │   ├── auth.py     # Authentication routes
│   │   │   ├── mt5.py      # MT5 integration routes
│   │   │   ├── analysis.py # Technical analysis
│   │   │   ├── signals.py  # Trading signals
│   │   │   └── backtesting.py # Backtest engine
│   │   ├── analysis/       # Analysis module
│   │   └── models/         # ML models
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/               # Next.js React frontend
│   ├── src/
│   │   ├── pages/
│   │   │   ├── index.tsx       # Home page
│   │   │   ├── login.tsx       # Login page
│   │   │   ├── register.tsx    # Registration
│   │   │   ├── mt5-login.tsx   # MT5 credentials
│   │   │   └── dashboard.tsx   # Main dashboard
│   │   ├── components/
│   │   ├── lib/
│   │   │   ├── api.ts          # API client
│   │   │   └── store.ts        # Zustand state management
│   │   └── globals.css
│   ├── package.json
│   ├── next.config.js
│   └── tailwind.config.ts
│
└── README.md
```

## Features

### ✅ Current Implementation
- **Authentication**: User registration & login
- **MT5 Integration**: Connect MetaTrader 5 accounts
- **Technical Indicators**: RSI, MACD, Bollinger Bands, Moving Averages, ATR
- **Trading Signals**: ML-based buy/sell signal generation
- **Price History**: Historical data visualization
- **Dashboard**: Real-time analysis & charting

### 🔄 In Development
- Full backtesting engine
- Advanced ML models (neural networks, LSTM)
- Portfolio risk management
- Real-time alerts & notifications
- Mobile app support

## Setup Instructions

### Backend Setup

1. **Create Python virtual environment**
   ```bash
   cd backend
   python -m venv venv
   source venv/Scripts/activate  # Windows: venv\Scripts\activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create .env file**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Run FastAPI server**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend Setup

1. **Install Node dependencies**
   ```bash
   cd frontend
   npm install
   ```

2. **Create .env.local**
   ```
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

3. **Run development server**
   ```bash
   npm run dev
   ```

4. **Open browser**
   - Navigate to `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### MT5 Integration
- `POST /api/mt5/login` - Connect MT5 account
- `GET /api/mt5/account/{session_id}` - Get account info
- `POST /api/mt5/logout/{session_id}` - Disconnect MT5
- `GET /api/mt5/symbols/{session_id}` - List available symbols

### Technical Analysis
- `POST /api/analysis/indicators` - Get technical indicators
- `GET /api/analysis/price-history/{session_id}/{symbol}` - Get price history

### Trading Signals
- `POST /api/signals/generate` - Generate trading signal
- `GET /api/signals/signals-history/{session_id}/{symbol}` - Signal history

### Backtesting
- `POST /api/backtesting/run` - Run backtest strategy

## Security Notes

⚠️ **Important**: 
- MT5 credentials are stored in memory (use encrypted database in production)
- Implement proper password hashing with bcrypt
- Add HTTPS/SSL in production
- Implement rate limiting on API endpoints
- Use environment variables for all secrets
- Add comprehensive input validation

## Technologies Used

- **Backend**: FastAPI, Python, MetaTrader5, scikit-learn, pandas, numpy
- **Frontend**: Next.js, React, TypeScript, Tailwind CSS, Recharts
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Database**: PostgreSQL (optional, currently in-memory)

## Performance Expectations

⚠️ **Accuracy Disclaimer**:
- No trading system can guarantee 99% accuracy
- Forex market is affected by news, geopolitics, liquidity
- This system generates probability-based signals
- Always use proper risk management and stop losses
- Backtest thoroughly before live trading

## Next Steps

1. Add database persistence (PostgreSQL)
2. Implement advanced ML models (LSTM, ensemble methods)
3. Add real-time market streaming
4. Enhance risk management module
5. Create mobile app
6. Add automated trade execution
7. Implement proper error handling & logging

## License

MIT License

## Support

For issues or questions, open an issue on the repository.
