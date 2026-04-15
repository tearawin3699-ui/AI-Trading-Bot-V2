import ccxt.async_support as ccxt 
import pandas as pd
import pandas_ta as ta
import asyncio
import numpy as np
import os  
import logging  
from datetime import datetime

# Setup logging
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

class AdvancedTradingBot:
    def __init__(self, symbol='BTC/USDT', timeframe='1h'):
        """Initialize the trading bot with exchange configuration"""
        try:
            self.exchange = ccxt.async_binance({
                'apiKey': os.getenv('BINANCE_API_KEY'),
                'secret': os.getenv('BINANCE_API_SECRET'),
                'enableRateLimit': True
            })
        except Exception as e:
            logger.error(f"Failed to initialize exchange: {e}")
            raise
        
        self.symbol = symbol
        self.timeframe = timeframe
        self.is_position_open = False
        self.entry_price = 0
        self.trade_amount = 0.001  # ✅ Define once at class level

    async def fetch_and_clean_data(self):
        """Fetch and clean OHLCV data with NaN handling"""
        try:
            bars = await self.exchange.fetch_ohlcv(self.symbol, self.timeframe, limit=250)
            
            if not bars or len(bars) == 0:
                logger.warning("No data received from exchange")
                return None
            
            df = pd.DataFrame(bars, columns=['timestamp', 'open', 'high', 'low', 'close', 'volume'])
            df['timestamp'] = pd.to_datetime(df['timestamp'], unit='ms')
            
            # Handle missing data
            if df.isnull().values.any():
                df = df.ffill()
                logger.info("Filled NaN values with forward fill")
            
            return df
        except Exception as e:
            logger.error(f"Data Integrity Error: {e}")
            return None

    def calculate_indicators(self, df):
        """Calculate technical indicators"""
        try:
            if len(df) < 200:
                logger.warning("Not enough data for indicators")
                return False
            
            # ✅ Calculate RSI and EMA
            df.ta.rsi(length=14, append=True)
            df.ta.ema(length=200, append=True)
            
            # Check if columns were added
            if 'RSI_14' not in df.columns or 'EMA_200' not in df.columns:
                logger.error("Failed to calculate indicators")
                return False
            
            return True
        except Exception as e:
            logger.error(f"Indicator calculation error: {e}")
            return False

    def analyze_sentiment(self):
        """Sentiment Analysis (mock for now)"""
        # TODO: Replace with real sentiment analysis from news API
        mock_score = 0.45
        return mock_score

    def rl_decision_model(self, state_features):
        """Reinforcement Learning decision model"""
        rsi = state_features['rsi']
        sentiment = state_features['sentiment']
        
        # Buy signal: RSI oversold + positive sentiment
        if rsi < 30 and sentiment > 0.2:
            return 1  # BUY
        
        # Sell signal: RSI overbought
        if rsi > 70:
            return -1  # SELL
        
        return 0  # HOLD

    async def execute_order_mev_protected(self, side, price, amount):
        """Execute order with MEV protection (Limit Order)"""
        try:
            print(f"⚡ [EXECUTION] ยิงคำสั่ง {side} แบบ Limit Order")
            print(f"   - จำนวน: {amount} | ราคา: {price:,.2f} BTC ป้องกันโดนลากราคา")
            self.log_trade(f"{side} {amount} units at {price:,.2f} (MEV Protected)")
            
            # TODO: Uncomment when ready for live trading
            # order = await self.exchange.create_limit_order(
            #     self.symbol, side.lower(), amount, price
            # )
            # logger.info(f"Order executed: {order}")
            
        except Exception as e:
            logger.error(f"Order execution error: {e}")

    def log_trade(self, text):
        """Log trades to file"""
        try:
            with open("bot_status.txt", "a", encoding="utf-8") as file:
                file.write(f"[{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}] {text}\n")
        except Exception as e:
            logger.error(f"Logging error: {e}")

    async def run(self):
        """Main bot loop"""
        print("🚀 Advanced Bot เริ่มทำงาน...")
        
        while True:
            try:
                # ✅ Fetch data
                df = await self.fetch_and_clean_data()
                if df is None:
                    await asyncio.sleep(5)
                    continue

                # ✅ Calculate indicators
                if not self.calculate_indicators(df):
                    await asyncio.sleep(5)
                    continue

                # ✅ Get latest candle
                latest = df.iloc[-1]
                
                # ✅ Prepare state features with REAL indicators
                state_features = {
                    'price': latest['close'],
                    'rsi': latest.get('RSI_14', 50),
                    'ema_200': latest.get('EMA_200', 0),
                    'sentiment': self.analyze_sentiment()
                }

                print(f"📊 ราคา: {state_features['price']:,.2f} | RSI: {state_features['rsi']:.2f} | AI Sentiment: {state_features['sentiment']}")

                # ✅ Get trading decision
                action = self.rl_decision_model(state_features)

                # ✅ Execute trades with consistent amount
                if not self.is_position_open and action == 1:
                    await self.execute_order_mev_protected('BUY', state_features['price'], self.trade_amount)
                    self.entry_price = state_features['price']
                    self.is_position_open = True

                elif self.is_position_open:
                    # Exit: Take profit (5%) or Stop loss (2%)
                    if state_features['price'] >= self.entry_price * 1.05:
                        print("📈 Take Profit triggered!")
                        await self.execute_order_mev_protected('SELL', state_features['price'], self.trade_amount)
                        self.is_position_open = False
                    elif state_features['price'] <= self.entry_price * 0.98:
                        print("📉 Stop Loss triggered!")
                        await self.execute_order_mev_protected('SELL', state_features['price'], self.trade_amount)
                        self.is_position_open = False

                await asyncio.sleep(1) 

            except Exception as e:
                logger.error(f"System Error: {e}")
                await asyncio.sleep(5)

if __name__ == "__main__":
    bot = AdvancedTradingBot()
    
    try:
        asyncio.run(bot.run())
    except KeyboardInterrupt:
        print("\n🛑 ปิดการทำงานบอท")
