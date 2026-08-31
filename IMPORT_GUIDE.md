# 📖 Panduan Import Custom Blocks ke Deriv Bot

Tutorial lengkap untuk mengimport semua custom blocks dari repository ini ke Deriv Bot Anda.

---

## 📋 Daftar Isi
1. [Persiapan](#persiapan)
2. [Langkah-Langkah Import](#langkah-langkah-import)
3. [Metode Alternatif](#metode-alternatif)
4. [Troubleshooting](#troubleshooting)
5. [Verifikasi Block Berhasil](#verifikasi-block-berhasil)

---

## ✅ Persiapan

### Syarat Minimum:
- ✅ Akun Deriv aktif
- ✅ Browser modern (Chrome, Firefox, Safari, Edge)
- ✅ Internet stabil
- ✅ Files XML dari repository ini (sudah siap di folder `blocks/`)

### Download Files:
1. Buka repository: https://github.com/hlmtrad271019-web/derivbot-custom-blocks
2. Buka folder `blocks/`
3. Download semua file XML:
   - `input_blocks.xml`
   - `logic_blocks.xml`
   - `action_blocks.xml`
   - `analysis_blocks.xml`
   - `utility_blocks.xml`

**Atau gunakan Git Clone:**
```bash
git clone https://github.com/hlmtrad271019-web/derivbot-custom-blocks.git
cd derivbot-custom-blocks/blocks
```

---

## 🚀 Langkah-Langkah Import

### **METODE 1: Import Individual Blocks (Recommended)**

#### **Step 1: Login ke Deriv Bot**
1. Buka https://bot.deriv.com/ di browser
2. Login dengan akun Deriv Anda
3. Klik tombol **"Create"** untuk membuat strategi baru

```
┌─────────────────────────────────┐
│  Deriv Bot Dashboard            │
├─────────────────────────────────┤
│ [Create New] [Recent Bots] ...  │
└─────────────────────────────────┘
```

---

#### **Step 2: Masuk ke Bot Editor**
1. Setelah klik **Create**, Anda akan masuk ke **Bot Builder**
2. Interface akan menampilkan:
   - **Toolbar kiri**: Daftar blocks
   - **Canvas tengah**: Tempat drag-drop blocks
   - **Properties kanan**: Setting block yang dipilih

```
┌──────────────────────────────────────────────────────┐
│                    BOT BUILDER                        │
├──────────┬─────────────────────┬──────────────────────┤
│ Blocks   │                     │   Block Properties   │
│ Panel    │    CANVAS AREA      │                      │
│          │   (Drag & Drop)     │   (Settings)         │
│          │                     │                      │
└──────────┴─────────────────────┴──────────────────────┘
```

---

#### **Step 3: Akses Import Menu**
1. Di panel **Blocks** sebelah kiri, cari menu **"Import"** atau **"Custom Blocks"**
2. Atau klik ikon **"+"** untuk menambah category baru
3. Pilih **"Import Local Blocks"** atau **"Upload Custom Blocks"**

```
Blocks Panel (Kiri):
├─ Control
├─ Trade
├─ Indicators
├─ Utilities
├─ [+ Import Custom] ← Klik di sini
└─ [+ New Category]
```

---

#### **Step 4: Upload File XML**
1. Dialog box akan muncul: **"Select XML file to import"**
2. Klik **"Choose File"** atau **"Browse"**
3. Navigasi ke folder tempat Anda simpan files XML

```
┌──────────────────────────────────┐
│  Import Custom Blocks            │
├──────────────────────────────────┤
│  Select XML file to import:      │
│  [Choose File] [input_blocks.xml]│
│                                  │
│         [Cancel]  [Import]       │
└──────────────────────────────────┘
```

---

#### **Step 5: Pilih dan Import File**
1. Pilih **`input_blocks.xml`** (mulai dari file ini terlebih dahulu)
2. Klik **"Import"** atau **"OK"**
3. Tunggu proses loading sampai selesai

```
File yang harus diimport (urutan):
1. ✅ input_blocks.xml        (Input/Setting)
2. ✅ logic_blocks.xml        (Kondisi)
3. ✅ action_blocks.xml       (Eksekusi Trade)
4. ✅ analysis_blocks.xml     (Indikator)
5. ✅ utility_blocks.xml      (Helper)
```

---

#### **Step 6: Verifikasi Import Berhasil**
Setelah import, blocks akan muncul di panel:

```
Blocks Panel:
├─ Control
├─ Trade
├─ Indicators
├─ Utilities
├─ INPUT BLOCKS ← Baru ditambahkan
│  ├─ Set Trading Pair
│  ├─ Set Trade Duration
│  ├─ Set Stake Amount
│  └─ ... (10 blocks)
├─ LOGIC BLOCKS ← Baru ditambahkan
│  ├─ If Price Above Level
│  ├─ If Trend Direction
│  └─ ... (11 blocks)
└─ ... (kategori lainnya)
```

---

#### **Step 7: Ulangi untuk File Lainnya**
Ulangi **Step 3-6** untuk file XML lainnya:
- `logic_blocks.xml`
- `action_blocks.xml`
- `analysis_blocks.xml`
- `utility_blocks.xml`

---

### **METODE 2: Import Semua Blocks Sekaligus (Bulk Import)**

**Jika Deriv Bot mendukung Bulk Import:**

1. Buat satu file XML master yang menggabungkan semua blocks
2. Upload file tersebut sekali
3. Semua kategori akan terimport bersamaan

**File master dapat dibuat dengan:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<blocks>
  <!-- Import input_blocks.xml -->
  <category name="INPUT BLOCKS" colour="65">
    <!-- Isi dari input_blocks.xml -->
  </category>
  
  <!-- Import logic_blocks.xml -->
  <category name="LOGIC BLOCKS" colour="210">
    <!-- Isi dari logic_blocks.xml -->
  </category>
  
  <!-- ... dan seterusnya -->
</blocks>
```

---

### **METODE 3: Manual Copy-Paste (Jika Import Tidak Tersedia)**

Jika fitur import tidak ada, Anda bisa manual membuat blocks:

1. Buka file XML dengan text editor (Notepad, VS Code, dll)
2. Copy-paste kode block satu per satu ke Deriv Bot
3. Atau gunakan **"Create Custom Block"** di interface

**Langkahnya:**
1. Di panel Blocks, klik **"Create Custom Block"**
2. Isi informasi:
   - **Block Name**: Nama block (mis: "Buy CALL")
   - **Block Type**: Output type (mis: "Action")
   - **Color**: Pilih warna kategori
   - **Description**: Deskripsi fungsi
3. Klik **"Create"**
4. Ulangi untuk setiap block

---

## 🔧 Metode Alternatif

### **Opsi A: Export Dari Repository Langsung**
1. Download file `.json` atau `.blocks` jika tersedia
2. Import langsung ke Deriv Bot

### **Opsi B: Gunakan Deriv Bot CLI (Command Line)**
Jika Deriv Bot menyediakan CLI:

```bash
# Install Deriv Bot CLI
npm install -g deriv-bot-cli

# Import blocks
dbot-cli import --file input_blocks.xml
dbot-cli import --file logic_blocks.xml
# ... dst
```

### **Opsi C: Sync dengan Deriv Bot Repository Resmi**
Jika blocks sudah terdaftar di Deriv Bot official library:

1. Cari custom block di marketplace
2. Klik **"Install"** atau **"Add to My Blocks"**
3. Blocks akan otomatis terimport

---

## ❌ Troubleshooting

### **Error 1: "File not supported" atau "Invalid XML"**
**Penyebab**: File XML mungkin rusak atau format salah

**Solusi**:
```bash
# Validasi XML dengan online validator
# https://www.xmlvalidation.com/

# Atau gunakan command line:
xmllint --noout input_blocks.xml

# Jika ada error, buka dengan text editor dan perbaiki
```

---

### **Error 2: "Blocks not appearing in toolbox"**
**Penyebab**: Import belum selesai atau cache belum refresh

**Solusi**:
1. Refresh halaman: `Ctrl+R` atau `Cmd+R`
2. Clear browser cache:
   - Chrome: `Ctrl+Shift+Delete`
   - Firefox: `Ctrl+Shift+Delete`
3. Logout dan login kembali
4. Coba dengan browser berbeda

---

### **Error 3: "Duplicate block name"**
**Penyebab**: Block dengan nama yang sama sudah ada

**Solusi**:
1. Delete block yang sudah ada
2. Atau rename block di XML sebelum import:
   ```xml
   <block type="set_trading_pair_v2">  <!-- Tambahkan _v2 -->
   ```

---

### **Error 4: "Import failed - Connection error"**
**Penyebab**: Koneksi internet terputus atau server Deriv down

**Solusi**:
1. Cek koneksi internet
2. Tunggu beberapa menit dan coba lagi
3. Cek status server: https://status.deriv.com/
4. Coba dengan VPN jika akses diblokir regional

---

### **Error 5: "Block color not recognized"**
**Penyebab**: Kode warna tidak valid

**Solusi**:
Valid color codes di Deriv Bot:
```
65   = Yellow (Input)
210  = Cyan (Logic)
290  = Red (Action)
260  = Purple (Analysis)
230  = Green (Utility)
```

Ubah di file XML jika ada warna yang tidak valid:
```xml
<colour>65</colour>  <!-- Ganti dengan kode valid -->
```

---

## ✔️ Verifikasi Block Berhasil

### **Checklist Verifikasi:**

- [ ] **Blocks Panel menampilkan category baru**
  ```
  INPUT BLOCKS ✓
  LOGIC BLOCKS ✓
  ACTION BLOCKS ✓
  ANALYSIS BLOCKS ✓
  UTILITY BLOCKS ✓
  ```

- [ ] **Bisa drag-drop block ke canvas**
  - Tarik block dari panel ke canvas
  - Block harus muncul dengan parameter yang benar

- [ ] **Properties panel menampilkan parameter**
  ```
  Block: Set Trading Pair
  - PAIR: [Dropdown] EURUSD
  - Color: Yellow
  ```

- [ ] **Block bisa dihubungkan dengan block lain**
  - Input block bisa terhubung ke Logic block
  - Logic block bisa terhubung ke Action block

- [ ] **Bisa save strategi dengan blocks baru**
  - Klik "Save" atau "Save As"
  - Nama strategi muncul di list

---

## 📝 Contoh Membuat Strategi Pertama

Setelah semua blocks terimport, coba buat strategi sederhana:

### **Strategy: RSI Trading (Beginner)**

**Step 1: Drag blocks ke canvas**
```
Canvas:
1. Set Trading Pair (Input)
   └─ Pair: EURUSD

2. Set Candle Type (Input)
   └─ Type: 5m

3. Set Stake Amount (Input)
   └─ Amount: 10 USD

4. Get RSI Value (Analysis)
   └─ Period: 14

5. If RSI Condition (Logic)
   └─ RSI > 70

6. Buy PUT (Action)

7. Wait Time (Utility)
   └─ 5 minutes

8. Close Trade (Action)
```

**Step 2: Hubungkan blocks**
- Output dari Set Trading Pair → Input dari Set Candle Type
- Output dari Get RSI → Input dari If RSI Condition
- Output dari If RSI Condition → Buy PUT
- dll

**Step 3: Test strategi**
1. Klik "Test" atau "Backtest"
2. Pilih timeframe
3. Lihat hasil di "Trade History"

**Step 4: Deploy**
1. Jika hasil bagus, klik "Deploy"
2. Strategi mulai running live
3. Monitor di "Running Bots"

---

## 🎓 Selanjutnya

Setelah berhasil import:

1. **Baca dokumentasi blocks**: Buka `BLOCK_REFERENCE.md`
2. **Pelajari contoh strategi**: Buka `EXAMPLES.md`
3. **Buat strategi pertama**: Pilih dari 8 strategi contoh
4. **Backtest**: Test minimum 6 bulan data
5. **Demo trade**: Jalankan di akun demo terlebih dahulu
6. **Live trade**: Mulai dengan lot minimal

---

## 🆘 Support

Jika ada masalah:

1. **Cek Troubleshooting** section di atas
2. **Validasi XML**: https://www.xmlvalidation.com/
3. **Baca Deriv Bot Help**: https://deriv.com/help/
4. **Hubungi Support Deriv**: https://deriv.com/support/
5. **Lapor Issue di GitHub**: https://github.com/hlmtrad271019-web/derivbot-custom-blocks/issues

---

## 📚 Referensi Berguna

- [Deriv Bot Official Docs](https://bot.deriv.com/)
- [Blockly Documentation](https://developers.google.com/blockly)
- [Deriv Platform Help Center](https://deriv.com/help-centre/)
- [Our GitHub Repository](https://github.com/hlmtrad271019-web/derivbot-custom-blocks)

---

## ✨ Pro Tips

1. **Buat backup workspace** sebelum mengimport blocks baru
2. **Test di demo account** dulu sebelum live trading
3. **Dokumentasi lengkap** di folder ini sangat membantu
4. **Join komunitas** untuk tips dan strategi terbaru
5. **Update blocks** secara berkala jika ada versi baru

---

**Happy Trading! 🚀📈**

*Jika panduan ini membantu, jangan lupa beri ⭐ di repository!*
