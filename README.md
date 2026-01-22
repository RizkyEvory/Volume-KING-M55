<p align="center">
  <img src="https://img.shields.io/badge/MetaTrader%205-Indicator-blue?style=for-the-badge&logo=meta&logoColor=white" alt="MT5">
  <img src="https://img.shields.io/badge/Version-8.00-success?style=for-the-badge" alt="Version 8.00">
  <img src="https://img.shields.io/badge/Volume%20Profile-Auction%20Market-orange?style=for-the-badge" alt="Volume Profile & Auction Market">
</p>

<h1 align="center">M4DI~UciH4 Volume King v8.0</h1>

<p align="center">
  <strong>Advanced Scalping & Day Trading Indicator</strong><br>
  based on Volume Profile • Auction Market Theory • Volume Delta • HVN/LVN • Poor Highs/Lows
</p>

<p align="center">
  <a href="https://github.com/RizkyEvory/M4DI_UciH4_Volume_King">🌐 Repository</a> •
  <a href="#features">✨ Features</a> •
  <a href="#installation">📥 Installation</a> •
  <a href="#settings">⚙️ Settings</a> •
  <a href="#how-to-use">🎯 How to Use</a>
</p>

<hr>

## ✨ Features

- **Fixed-range Volume Profile** (configurable period)
- **POC, Value Area High (VAH), Value Area Low (VAL)** visualization
- **High Volume Nodes (HVN)** & **Low Volume Nodes (LVN)** detection
- **Poor High / Poor Low** identification (potential reversal zones)
- **Auction Market Theory** analysis  
  → Initial Balance (IB), Extension, Rejection, Acceptance phases
- **Volume Delta** estimation + cumulative delta
- **Volume Spike** detection with configurable threshold
- **Smart Entry Signals** based on:
  - Value Area bounce
  - POC retest
  - Poor High/Low rejection
  - Volume confirmation + delta filter
- Modern **dashboard** showing real-time analysis
- Visual histogram, markers, lines, shaded zones
- **Alert system** (popup, push, email)

## 📸 Preview

*(tambahkan screenshot di sini nanti — sangat disarankan 3–5 gambar)*

- Volume Profile + POC/VAH/VAL + HVN/LVN markers
- Dashboard lengkap dengan signal & quality score
- Auction Market phase indicator
- Volume delta arrows di bawah candle

## 📥 Installation

1. Download file → `M4DI_UciH4_Volume_King_v8.mq5`
2. Buka MetaTrader 5 → **File → Open Data Folder**
3. Masuk ke folder → `MQL5/Indicators`
4. Paste file `.mq5` ke dalam folder tersebut
5. Restart MetaTrader 5 atau refresh Navigator (klik kanan → Refresh)
6. Drag indikator ke chart → atur setting sesuai kebutuhan

## ⚙️ Recommended Settings (Scalping)

| Group                        | Parameter                     | Suggested Value       | Keterangan                              |
|------------------------------|-------------------------------|------------------------|------------------------------------------|
| Volume Profile               | Profile Period                | 50 – 120              | 50 ≈ 4–5 jam di M5                       |
|                              | Price Levels                  | 40 – 80               | Lebih banyak = lebih presisi            |
|                              | Value Area %                  | 68 – 70               | Standar Market Profile                   |
| Volume Node Detection        | HVN Threshold                 | 1.4 – 1.8             | Semakin tinggi semakin selektif         |
|                              | LVN Threshold                 | 0.35 – 0.5            | —                                        |
|                              | Poor Level Threshold          | 0.25 – 0.4            | —                                        |
| Auction Market               | Initial Balance Hours         | 1 – 3                 | Biasanya 2 jam pertama sesi              |
| Volume Delta                 | Delta Lookback                | 15 – 30               | —                                        |
|                              | Min Delta Ratio               | 1.15 – 1.4            | Kekuatan pressure                        |
| Entry Signal                 | VA Bounce Distance            | 10 – 20 points        | Jarak bounce valid                       |
|                              | POC Retest Distance           | 6 – 12 points         | —                                        |
|                              | Min Volume Confidence         | 65 – 80%              | Filter sinyal lemah                      |
|                              | Require Volume Delta          | true                  | Tambah konfirmasi delta                  |
|                              | Stop Loss Points              | 80 – 200              | Sesuaikan pair & timeframe               |
|                              | Take Profit R:R               | 1.8 – 3.0             | —                                        |
| Visual                       | Show Dashboard                | true                  | Sangat direkomendasikan                  |
| Alert                        | Enable Alerts                 | true                  | —                                        |
|                              | Alert on Signal               | true                  | —                                        |
|                              | Alert on Volume Spike         | true / false          | Opsional                                 |

## 🎯 Cara Membaca & Menggunakan Indikator

### 1. Zona Utama yang Harus Diperhatikan

- **VAH – VAL** → area nilai wajar (value area) → harga cenderung kembali ke sini
- **POC** → level harga dengan volume terbanyak → magnet harga kuat
- **HVN** → support/resistance kuat (volume tinggi)
- **LVN** → zona lemah → harga biasanya cepat melewati
- **Poor High / Poor Low** → potensi reversal kuat (low volume di ekstrem)

### 2. Sinyal Entry Utama

| Sinyal            | Kondisi Utama                                 | Biasanya diikuti dengan                     | Konfirmasi Tambahan          |
|-------------------|-----------------------------------------------|---------------------------------------------|-------------------------------|
| VA Bounce Buy     | Harga menyentuh/masuk VAL + naik              | Volume meningkat + delta positif            | Delta buying pressure         |
| VA Bounce Sell    | Harga menyentuh/masuk VAH + turun             | Volume meningkat + delta negatif            | —                             |
| POC Retest Buy    | Harga mendekati POC dari bawah + naik         | Volume spike di sekitar POC                 | —                             |
| Poor Low Rejection| Harga di dekat Poor Low + rejection candle    | Volume meningkat saat rejection             | Delta positif kuat            |
| Volume Spike      | Volume > 2–3× rata-rata + konteks price action| Break structure / absorption                | —                             |

### 3. Dashboard Reading (singkat)

- **Phase** → EXTENSION_UP / DOWN → ikut arah  
  REJECTION → potensi balik  
  ACCEPTANCE → tren kuat
- **Quality Rating** → EXCELLENT / GOOD → lebih percaya diri entry
- **Cumulative Delta** → tren arah volume
- **Pressure** → BUYING / SELLING → konfirmasi bias

## ⚠️ Penting

- Indikator ini **bukan holy grail** — tetap gunakan price action & manajemen risiko
- Volume di forex adalah **tick volume** (bukan real volume)
- Performa terbaik biasanya di pair likuid: EURUSD, GBPUSD, XAUUSD, NAS100
- Timeframe rekomendasi: **M5 – M15** untuk scalping, **M30 – H1** untuk swing

## 📜 Lisensi

Distributed under **MIT License**  
Copyright © 2024 M4DI~UciH4 (RizkyEvory)

## 📬 Kontak & Dukungan

GitHub: https://github.com/RizkyEvory  
Silakan buka **Issue** jika menemukan bug atau punya saran fitur baru.

---

⭐ **Jika indikator ini membantu trading Anda, beri star di repository ini!** ⭐

Happy trading & consistent profit!  
M4DI~UciH4 Volume King Team
