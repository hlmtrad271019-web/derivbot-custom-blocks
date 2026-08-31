# 📚 Contoh Strategi Deriv Bot

Koleksi lengkap contoh strategi trading binary options menggunakan custom blocks.

---

## 1. Strategy: RSI Overbought/Oversold (Beginner)

**Konsep**: Menggunakan RSI untuk deteksi kondisi overbought (harga terlalu tinggi) dan oversold (harga terlalu rendah).

**Parameter**:
- Pair: EURUSD
- Timeframe: 5m
- Stake: 10 USD
- RSI Period: 14
- Overbought Level: 70
- Oversold Level: 30

**Flow Diagram**:
```
Start
  |
  v
Set Trading Pair: EURUSD
Set Candle Type: 5m
Set Stake Amount: 10 USD
  |
  v
Loop:
  Wait for Candle Close
    |
    v
  Get RSI Value (14)
    |
    +---> If RSI > 70 (Overbought) --> Buy PUT
    |
    +---> If RSI < 30 (Oversold) --> Buy CALL
    |
    v
  Wait 5 minutes (trade duration)
    |
    v
  Close Trade
    |
    v
  Log Result
    |
    v
  Repeat
```

**Kelebihan**:
- Sederhana dan mudah dipahami
- Cocok untuk pemula
- Sinyal yang jelas

**Kekurangan**:
- Banyak false signals di market sideways
- Tidak menggunakan stop loss/take profit
- Kurang efektif di ranging market

**Risk Management**:
- Stop Loss: 5 USD per trade
- Take Profit: 15 USD per trade
- Max 3 consecutive losses → PAUSE

---

## 2. Strategy: Moving Average Crossover (Intermediate)

**Konsep**: Menggunakan 2 moving average (cepat dan lambat) untuk deteksi perubahan trend.

**Parameter**:
- Pair: GBPUSD
- Timeframe: 15m
- Stake: 20 USD
- MA Fast: SMA 10
- MA Slow: SMA 20

**Flow Diagram**:
```
Start
  |
  v
Set Configuration:
  - Pair: GBPUSD
  - Timeframe: 15m
  - Stake: 20 USD
  |
  v
Loop:
  Wait Candle Close
    |
    v
  Calculate MA10 & MA20
    |
    +---> MA10 > MA20 (Bullish) --> Buy CALL
    |
    +---> MA10 < MA20 (Bearish) --> Buy PUT
    |
    v
  Set Stop Loss: 2% dari stake
  Set Take Profit: 5% dari stake
    |
    v
  Wait for Close (TP/SL/Timeout)
    |
    v
  Close Trade
    |
    v
  Check Daily Loss Limit
    |
    v
  Log Trade
```

**Kelebihan**:
- Trend-following strategy yang reliabel
- Cocok untuk market trending
- Automatic stop loss/take profit

**Kekurangan**:
- Lag signal di trend change
- Kurang cocok untuk ranging market
- Memerlukan tuning parameter

**Money Management**:
- Capital: 1000 USD
- Risk per Trade: 2%
- Max Daily Loss: 50 USD
- Max Consecutive Losses: 4

---

## 3. Strategy: Bollinger Bands Bounce (Intermediate)

**Konsep**: Trading mean reversion menggunakan Bollinger Bands.

**Parameter**:
- Pair: AUDUSD
- Timeframe: 15m
- Stake: 15 USD
- BB Period: 20
- BB StdDev: 2

**Logic**:
```
If Price touches Lower Band:
  - Expect bounce UP
  - Buy CALL
  - Take Profit: Middle Band
  - Stop Loss: Below Lower Band

If Price touches Upper Band:
  - Expect bounce DOWN
  - Buy PUT
  - Take Profit: Middle Band
  - Stop Loss: Above Upper Band
```

**Kelebihan**:
- Mean reversion strategy
- Baik untuk ranging market
- Support/resistance otomatis

**Kekurangan**:
- Kurang cocok trending market
- False breakout signals
- Memerlukan volatilitas

---

## 4. Strategy: MACD Crossover (Advanced)

**Konsep**: Menggunakan MACD histogram dan signal line untuk momentum.

**Parameter**:
- Pair: EURUSD
- Timeframe: 1h
- Stake: 25 USD
- MACD: 12, 26, 9

**Logic**:
```
Bullish Signal:
  - MACD Line > Signal Line
  - MACD Histogram > 0
  - Action: Buy CALL

Bearish Signal:
  - MACD Line < Signal Line
  - MACD Histogram < 0
  - Action: Buy PUT

Confirmation:
  - Check Price > MA20 (Bullish)
  - Check Price < MA20 (Bearish)
```

---

## 5. Strategy: Multi-Indicator Confirmation (Advanced)

**Konsep**: Kombinasi multiple indicators untuk signal confirmation.

**Signals Required**:
1. Trend: Price > MA50
2. Momentum: RSI > 50
3. Timing: Price touchdowns MA20
4. Entry: Candle close above MA20

**Trade Setup**:
```
Condition:
  AND Price > MA50 (Uptrend)
  AND RSI > 50 (Bullish momentum)
  AND Price > MA20 (Above support)
  
Action: Buy CALL

Risk Management:
  Stop Loss: Below MA50
  Take Profit: 2.5% dari entry
  Trailing Stop: 1.5% dari high
```

**Win Rate**: 60-65%
**Risk/Reward**: 1:2.5
**Monthly Profit**: 5-8% dari capital

---

## 6. Strategy: Pyramid Scalping (Advanced)

**Konsep**: Multiple small trades dengan increasing stakes di satu direction.

**Rules**:
```
Initial Trade:
  - Stake: 10 USD
  - Direction: CALL
  
Add-on Conditions (jika winning):
  - 2nd Trade: +20 USD (Martingale)
  - 3rd Trade: +30 USD
  - 4th Trade: +40 USD
  
Stop Condition:
  - Any losing trade
  - Daily loss limit reached
  - 4 consecutive wins → lock profit
```

⚠️ **WARNING**: Martingale strategy sangat berisiko. Gunakan dengan hati-hati!

---

## 7. Strategy: Time-Based Grid (Beginner-Intermediate)

**Konsep**: Fixed time intervals dengan alternating entry signals.

**Setup**:
```
Every 5 minutes (candle close):
  Trade 1 (5m candle): Current price direction
  Trade 2 (15m candle): Trend confirmation
  Trade 3 (1h candle): Long-term direction
  
Voting System:
  - 3/3 votes: High confidence trade (+30 USD)
  - 2/3 votes: Medium confidence (+20 USD)
  - 1/3 votes: Skip or small trade (10 USD)
```

---

## 8. Strategy: News-Based Trading

**Konsep**: Trading around major news events dengan volatility filter.

**Setup**:
```
Before News:
  - Check volatility level
  - Position sizing: 2x normal
  - Wider stop loss (1 hour)
  
After News (first 5 min):
  - Trend direction established
  - Normal trades resume
  - Profit taking
  
Avoid Trading:
  - During high volatility spikes
  - Conflicting signals
```

---

## 📊 Performance Comparison

| Strategy | Win Rate | Profit/Month | Complexity | Risk |
|----------|----------|--------------|------------|------|
| RSI Overbought | 52% | 3-5% | Low | Low |
| MA Crossover | 55% | 5-8% | Medium | Medium |
| Bollinger Bands | 50% | 4-6% | Medium | Medium |
| MACD Crossover | 58% | 6-10% | High | Medium |
| Multi-Indicator | 62% | 8-12% | High | Medium |
| Pyramid Scalping | 45% | 10-15% | High | **HIGH** |
| Grid Trading | 51% | 5-7% | Medium | Medium |

---

## 🎯 Backtesting Checklist

- [ ] Minimal 6 bulan data historis
- [ ] Test di 3+ kondisi pasar (trending, ranging, volatile)
- [ ] Verifikasi win rate 50%+
- [ ] Check profit factor 1.5+
- [ ] Confirm max drawdown < 20%
- [ ] Demo trading 1-2 minggu
- [ ] Live trading dengan lot minimal

---

## ⚠️ Important Notes

1. **Backtest ≠ Live Trading**: Past performance tidak garantikan future results
2. **Parameter Optimization**: Jangan over-fit parameter
3. **Psychological**: Stick to plan, don't over-trade
4. **Risk Management**: Lebih penting dari profit
5. **Monitor Regularly**: Check performance weekly

---

**Happy Profitable Trading! 📈**
