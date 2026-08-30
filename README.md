# 📊 Deriv Bot Custom Blocks Library

Perpustakaan lengkap custom blocks untuk Deriv Bot dengan sistem drag-and-drop visual. Library ini menyediakan semua tools yang diperlukan untuk membuat strategi trading binary options yang powerful dan profitable.

## 🎯 Fitur Utama

### 1. **INPUT BLOCKS** (65 Kuning) - Parameter & Setting
Blok untuk mengatur konfigurasi dasar trading:
- **Set Trading Pair** - Pilih pasangan mata uang (EURUSD, GBPUSD, AUDUSD, dll)
- **Set Trade Duration** - Durasi waktu setiap trade (1m, 5m, 15m, 1h)
- **Set Stake Amount** - Jumlah uang per trade (USD)
- **Set Stop Loss** - Persentase stop loss (%)
- **Set Take Profit** - Persentase take profit (%)
- **Set Trading Hours** - Jam operasional trading
- **Set Max Consecutive Losses** - Max kerugian berturut-turut
- **Set Daily Loss Limit** - Batas kerugian harian
- **Get Current Balance** - Cek saldo akun terkini
- **Set Candle Type** - Pilih timeframe candle

### 2. **LOGIC BLOCKS** (210 Biru Muda) - Kondisi & Keputusan
Blok untuk membuat logika trading:
- **If Price Above Level** - Jika harga di atas level tertentu
- **If Price Below Level** - Jika harga di bawah level tertentu
- **If Price Between Range** - Jika harga dalam range
- **If Candle Pattern** - Deteksi pola candle (Hammer, Engulfing, Doji, dll)
- **If Trend Direction** - Cek arah trend (UP, DOWN, SIDEWAYS)
- **If RSI Condition** - Kondisi RSI (oversold/overbought)
- **If MACD Signal** - Deteksi MACD crossover
- **If Moving Average Condition** - Harga vs MA
- **If Bollinger Band Condition** - Posisi di Bollinger Bands
- **If Volatility Level** - Level volatilitas pasar
- **If Time Window** - Cek jam trading
- **If Win Rate Condition** - Kondisi berdasarkan win rate

### 3. **ACTION BLOCKS** (290 Merah) - Eksekusi Trading
Blok untuk menjalankan trade:
- **Buy Call** - Prediksi harga naik
- **Buy Put** - Prediksi harga turun
- **Close Trade** - Tutup trade saat ini
- **Exit All Trades** - Tutup semua trade terbuka
- **Buy with Custom Stake** - Trade dengan stake custom
- **Buy with Duration** - Trade dengan durasi custom
- **Sell Position** - Jual sebelum waktu berakhir
- **Set Stop Loss on Trade** - SL untuk trade aktif
- **Set Take Profit on Trade** - TP untuk trade aktif
- **Stop Bot** - Hentikan bot
- **Pause Bot** - Pause bot sementara
- **Log Message** - Catat pesan ke log
- **Send Alert** - Kirim notifikasi/alert

### 4. **ANALYSIS BLOCKS** (260 Ungu) - Indikator Teknikal
Blok untuk analisis teknikal:
- **Get RSI Value** - Relative Strength Index
- **Get MACD Values** - MACD dan Signal Line
- **Get Moving Average** - SMA, EMA, WMA
- **Get Bollinger Bands** - Upper, Middle, Lower Band
- **Get Stochastic** - Stochastic K & D
- **Get ATR** - Average True Range (Volatilitas)
- **Get Current Price** - Harga close terkini
- **Get Highest Price** - Harga tertinggi N candle
- **Get Lowest Price** - Harga terendah N candle
- **Get Support/Resistance** - Level support & resistance
- **Get Trend Strength** - Kekuatan trend (0-100)
- **Get Volatility** - Level volatilitas
- **Get Momentum** - Nilai momentum

### 5. **UTILITY BLOCKS** (230 Hijau) - Helper Functions
Blok utility dan helper:
- **Calculate Risk/Reward Ratio** - Hitung R/R ratio
- **Calculate Position Size** - Hitung ukuran posisi
- **Calculate Pips Distance** - Hitung jarak pips
- **Get Candle Statistics** - Statistik candle (avg, min, max, std dev)
- **Count Consecutive Wins/Losses** - Hitung consecutive
- **Get Win Rate Percentage** - Persentase win rate
- **Get Profit/Loss Summary** - Ringkasan P&L
- **Get Trade History** - Riwayat trade
- **Compare Two Values** - Bandingkan nilai (=, !=, <, >, <=, >=)
- **Wait for Candle Close** - Tunggu candle tutup
- **Wait for Time** - Tunggu N detik
- **Math Operation** - Operasi matematika (+, -, *, /, %, ^)
- **String Concatenate** - Gabung text

---

## 📁 Struktur File

```
derivbot-custom-blocks/
├── blocks/
│   ├── input_blocks.xml          # Parameter & Setting
│   ├── logic_blocks.xml          # Kondisi & Keputusan
│   ├── action_blocks.xml         # Eksekusi Trading
│   ├── analysis_blocks.xml       # Indikator Teknikal
│   └── utility_blocks.xml        # Helper Functions
├── README.md                     # Dokumentasi utama
├── EXAMPLES.md                   # Contoh strategi
├── API_REFERENCE.md              # Referensi API
└── LICENSE                       # MIT License
```

---

## 🚀 Cara Menggunakan

### Step 1: Import Blocks ke Deriv Bot
1. Login ke Deriv Bot
2. Buat strategi baru atau buka strategi existing
3. Klik "Import Blocks" atau "Add Custom Blocks"
4. Upload file XML dari folder `blocks/`
5. Blocks akan muncul di panel sebelah kiri

### Step 2: Drag & Drop Blocks
1. Pilih block yang ingin digunakan
2. Drag ke canvas strategi
3. Hubungkan dengan block lain
4. Atur parameter sesuai kebutuhan

### Step 3: Test & Deploy
1. Klik "Test" untuk backtest strategi
2. Lihat hasil di tab "Backtest Results"
3. Klik "Deploy" untuk live trading
4. Monitor di tab "Trade History"

---

## 📚 Contoh Strategi Sederhana

### Strategy: RSI Overbought/Oversold
```
1. Set Trading Pair: EURUSD
2. Set Candle Type: 5m
3. Set Stake Amount: 10 USD
4. Wait for Candle Close
5. Get RSI Value (periode 14)
   ├─ If RSI > 70
   │  └─ Buy PUT (Harga akan turun)
   └─ If RSI < 30
      └─ Buy CALL (Harga akan naik)
6. Wait 5 minutes
7. Close Trade
8. Repeat
```

### Strategy: Moving Average Crossover
```
1. Set Trading Pair: GBPUSD
2. Set Candle Type: 15m
3. Get MA SMA (periode 10)
4. Get MA SMA (periode 20)
   ├─ If MA10 > MA20
   │  └─ Buy CALL
   └─ If MA10 < MA20
      └─ Buy PUT
5. Set Stop Loss: 5%
6. Set Take Profit: 10%
7. Close Trade saat TP/SL tercapai
```

---

## ⚙️ Konfigurasi Lanjutan

### Money Management
```xml
Capital: $1000
Risk per Trade: 2%
Position Size = (Capital × Risk%) / (Entry - SL) dalam pips
```

### Risk Management
- Stop Loss: Untuk membatasi kerugian maksimal
- Take Profit: Untuk mengunci keuntungan
- Max Consecutive Losses: Pause jika kerugian berturut-turut
- Daily Loss Limit: Henti trading jika rugi harian tercapai

### Technical Indicators
- **RSI**: Overbought (>70), Oversold (<30)
- **MACD**: Bullish (MACD > Signal), Bearish (MACD < Signal)
- **Moving Average**: Trend following indicator
- **Bollinger Bands**: Volatility dan support/resistance
- **Stochastic**: Momentum indicator

---

## 📊 Backtest Tips

1. **Gunakan data historis minimum 6 bulan**
2. **Test di berbagai kondisi pasar** (trending, ranging, volatile)
3. **Perhatikan win rate dan profit factor**
4. **Risk/reward ratio minimal 1:2**
5. **Jangan over-optimize parameter**

---

## 🔒 Risk Disclaimer

⚠️ **PENTING**: Trading adalah aktivitas berisiko tinggi. 
- Backtest results tidak menjamin hasil di masa depan
- Gunakan akun demo terlebih dahulu
- Jangan trade dengan uang yang tidak bisa Anda rugi
- Selalu gunakan stop loss
- Kelola risiko dengan baik

---

## 📞 Support & Community

- **GitHub Issues**: Laporkan bug atau request fitur
- **Discussions**: Diskusi strategi dan tips
- **Wiki**: Dokumentasi lebih detail
- **Telegram Community**: [Link komunitas Deriv Bot]

---

## 🎓 Learning Resources

- [Deriv Bot Official Documentation](https://bot.deriv.com/docs)
- [Technical Analysis Tutorial](https://www.investopedia.com)
- [Risk Management Guide](https://www.babypips.com)
- [Binary Options Trading](https://www.deriv.com)

---

## 📄 License

MIT License - Bebas digunakan, dimodifikasi, dan didistribusikan

---

## ✨ Kontribusi

Ingin menambahkan block baru atau memperbaiki dokumentasi?
1. Fork repository
2. Buat branch feature (`git checkout -b feature/block-baru`)
3. Commit changes (`git commit -m 'Add new block'`)
4. Push ke branch (`git push origin feature/block-baru`)
5. Buat Pull Request

---

**Happy Trading! 🚀📈**

*Dibuat dengan ❤️ untuk komunitas Deriv Bot traders*
