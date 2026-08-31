# 🔧 Block Reference Guide

Dokumentasi lengkap setiap block dengan parameter, output, dan contoh penggunaan.

---

## INPUT BLOCKS (Warna: Kuning)

### Set Trading Pair
**ID**: `set_trading_pair`
**Fungsi**: Memilih pasangan mata uang untuk trading

**Parameters**:
- `PAIR` (dropdown): EURUSD, GBPUSD, AUDUSD, USDJPY, USDCAD, NZDUSD, EURGBP, EURJPY, dll

**Output**: None (setting global)

**Usage Example**:
```
Set Trading Pair: EURUSD
```

---

### Set Trade Duration
**ID**: `set_trade_duration`
**Fungsi**: Menentukan durasi waktu setiap trade

**Parameters**:
- `DURATION` (number): 1-60 (range)
- `UNIT` (dropdown): second, minute, hour

**Output**: None

**Usage Example**:
```
Set Trade Duration: 5 minute
```

---

### Set Stake Amount
**ID**: `set_stake_amount`
**Fungsi**: Menentukan jumlah uang untuk setiap trade

**Parameters**:
- `AMOUNT` (number): 1-10000 USD

**Output**: None

**Usage Example**:
```
Set Stake Amount: 10 USD
```

---

### Set Stop Loss
**ID**: `set_stop_loss`
**Fungsi**: Menetapkan persentase stop loss

**Parameters**:
- `PERCENTAGE` (number): 0.5-50 %

**Output**: None

**Usage Example**:
```
Set Stop Loss: 5 %
```

---

### Set Take Profit
**ID**: `set_take_profit`
**Fungsi**: Menetapkan persentase take profit

**Parameters**:
- `PERCENTAGE` (number): 0.5-100 %

**Output**: None

**Usage Example**:
```
Set Take Profit: 10 %
```

---

### Get Current Balance
**ID**: `get_current_balance`
**Fungsi**: Mengambil saldo akun saat ini

**Parameters**: None

**Output**: `number` (USD)

**Usage Example**:
```
Current Balance = Get Current Balance
If Current Balance < 500
  Stop Bot
```

---

## LOGIC BLOCKS (Warna: Biru Muda)

### If Price Above Level
**ID**: `if_price_above`
**Fungsi**: Mengecek apakah harga saat ini di atas level tertentu

**Parameters**:
- `LEVEL` (number): harga dalam format 4 desimal

**Output**: Boolean (true/false)

**Usage Example**:
```
If Price > 1.1000
  Buy CALL
else
  Do nothing
```

---

### If Trend Direction
**ID**: `if_trend_direction`
**Fungsi**: Mengecek arah trend pasar

**Parameters**:
- `DIRECTION` (dropdown): UP, DOWN, SIDEWAYS

**Output**: Boolean

**Usage Example**:
```
If Trend = UP
  Buy CALL
else If Trend = DOWN
  Buy PUT
```

---

### If RSI Condition
**ID**: `if_rsi_condition`
**Fungsi**: Mengecek kondisi RSI

**Parameters**:
- `OPERATOR` (dropdown): >, <, >=, <=, ==, !=
- `VALUE` (number): 0-100

**Output**: Boolean

**Usage Example**:
```
If RSI > 70
  Buy PUT (Overbought)
```

---

## ACTION BLOCKS (Warna: Merah)

### Buy Call
**ID**: `buy_call`
**Fungsi**: Membuka posisi CALL (prediksi harga naik)

**Parameters**: None (menggunakan setting global)

**Output**: `trade_id` (string)

**Usage Example**:
```
Buy CALL
```

---

### Buy Put
**ID**: `buy_put`
**Fungsi**: Membuka posisi PUT (prediksi harga turun)

**Parameters**: None

**Output**: `trade_id` (string)

**Usage Example**:
```
Buy PUT
```

---

### Close Trade
**ID**: `close_trade`
**Fungsi**: Menutup trade yang sedang berjalan

**Parameters**: None

**Output**: `result` (WIN/LOSS)

**Usage Example**:
```
Wait 5 minutes
Close Trade
```

---

### Stop Bot
**ID**: `stop_bot`
**Fungsi**: Menghentikan eksekusi bot sepenuhnya

**Parameters**: None

**Output**: None

**Usage Example**:
```
If Daily Loss > 100 USD
  Stop Bot
```

---

### Send Alert
**ID**: `send_alert`
**Fungsi**: Mengirim notifikasi ke user

**Parameters**:
- `MESSAGE` (text): Pesan yang akan dikirim

**Output**: None

**Usage Example**:
```
Send Alert: "Strong BUY signal detected on EURUSD!"
```

---

## ANALYSIS BLOCKS (Warna: Ungu)

### Get RSI Value
**ID**: `get_rsi`
**Fungsi**: Menghitung nilai Relative Strength Index

**Parameters**:
- `PERIOD` (number): 5-50 (default: 14)

**Output**: `number` (0-100)

**Usage Example**:
```
RSI = Get RSI (14)
If RSI > 70
  Signal = Overbought
```

**Interpretasi**:
- RSI > 70: Overbought (kemungkinan pullback)
- RSI < 30: Oversold (kemungkinan bounce)
- 30-70: Neutral zone

---

### Get MACD Values
**ID**: `get_macd`
**Fungsi**: Menghitung MACD dan signal line

**Parameters**:
- `FAST` (number): default 12
- `SLOW` (number): default 26
- `SIGNAL` (number): default 9

**Output**: `object` {macd, signal, histogram}

**Usage Example**:
```
MACD = Get MACD (12, 26, 9)
If MACD.histogram > 0
  Trend = Bullish
```

---

### Get Moving Average
**ID**: `get_moving_average`
**Fungsi**: Menghitung moving average

**Parameters**:
- `TYPE` (dropdown): SMA, EMA, WMA
- `PERIOD` (number): 5-200

**Output**: `number` (harga dalam 4 desimal)

**Usage Example**:
```
MA20 = Get MA SMA (20)
MA50 = Get MA SMA (50)
If MA20 > MA50
  Trend = Uptrend
```

---

### Get Bollinger Bands
**ID**: `get_bollinger_bands`
**Fungsi**: Menghitung Bollinger Bands

**Parameters**:
- `PERIOD` (number): default 20
- `STDDEV` (number): default 2

**Output**: `object` {upper, middle, lower}

**Usage Example**:
```
BB = Get Bollinger Bands (20, 2)
If Price < BB.lower
  Signal = Buy (bounce)
```

---

### Get Volatility
**ID**: `get_volatility`
**Fungsi**: Menghitung level volatilitas pasar

**Parameters**:
- `PERIOD` (number): default 20

**Output**: `number` (0-100)

**Usage Example**:
```
Vol = Get Volatility (20)
If Vol > 60
  Risk = High, reduce stake
```

---

## UTILITY BLOCKS (Warna: Hijau)

### Calculate Risk/Reward Ratio
**ID**: `calc_risk_reward`
**Fungsi**: Menghitung rasio risk/reward dari setup trade

**Parameters**:
- `ENTRY` (number): harga entry
- `STOP_LOSS` (number): level stop loss
- `TAKE_PROFIT` (number): level take profit

**Output**: `number` (ratio)

**Usage Example**:
```
RR = Calculate Risk/Reward: 1.1000, 1.0950, 1.1100
If RR > 2
  Trade is good
```

---

### Calculate Position Size
**ID**: `calc_position_size`
**Fungsi**: Menghitung ukuran posisi berdasarkan money management

**Parameters**:
- `CAPITAL` (number): total modal
- `RISK` (number): persentase risiko per trade
- `ENTRY` (number): harga entry
- `STOP_LOSS` (number): level stop loss

**Output**: `number` (ukuran posisi)

**Usage Example**:
```
Size = Calculate Position Size: 1000, 2, 1.1000, 1.0950
```

---

### Wait for Candle Close
**ID**: `wait_candle_close`
**Fungsi**: Menunda eksekusi sampai candle berikutnya tertutup

**Parameters**: None

**Output**: None

**Usage Example**:
```
Wait for Candle Close
Get RSI Value
If RSI > 70: Buy PUT
```

---

### Get Win Rate Percentage
**ID**: `get_win_rate`
**Fungsi**: Menghitung persentase win rate dari semua trades

**Parameters**: None

**Output**: `number` (0-100 %)

**Usage Example**:
```
WR = Get Win Rate %
If WR < 50
  Log Message: "Strategy not profitable"
```

---

### Math Operation
**ID**: `math_operation`
**Fungsi**: Melakukan operasi matematika

**Parameters**:
- `A` (number): nilai pertama
- `OP` (dropdown): +, -, *, /, %, ^
- `B` (number): nilai kedua

**Output**: `number` (hasil)

**Usage Example**:
```
Profit = Previous Balance - Current Balance
```

---

## Block Colors & Categories

| Color | ID | Category |
|-------|----|---------|
| 65 (Yellow) | input_* | Input/Setting Blocks |
| 210 (Cyan) | if_* | Logic/Condition Blocks |
| 290 (Red) | buy_*, close_*, stop_* | Action/Trade Blocks |
| 260 (Purple) | get_* | Analysis/Indicator Blocks |
| 230 (Green) | calc_*, wait_*, *_operation | Utility/Helper Blocks |

---

## Common Block Combinations

### Example 1: RSI Trading Setup
```
Set Trading Pair: EURUSD
Set Candle Type: 5m
Set Stake Amount: 10

Loop:
  Wait for Candle Close
  RSI = Get RSI (14)
  If RSI > 70:
    Buy PUT
  Else If RSI < 30:
    Buy CALL
  Wait 5 minutes
  Close Trade
```

### Example 2: Multi-Signal Confirmation
```
MA10 = Get MA SMA (10)
MA20 = Get MA SMA (20)
RSI = Get RSI (14)

If MA10 > MA20 AND RSI > 50:
  Buy CALL
Else If MA10 < MA20 AND RSI < 50:
  Buy PUT
```

---

**Last Updated**: 2024
**Version**: 1.0
