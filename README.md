# AIS Trajectory — Boom Baru, Palembang

Visualisasi lintasan kapal AIS di Sungai Musi, Pelabuhan Boom Baru, Palembang.
Berdasarkan AISFormer — Yu et al. (2025) Ocean Engineering 340, 122098.

---

## Cara Menjalankan

### 1. Generate Data (sekali saja)
```bash
python generate_data.py
```
Output: `data/processed/vessels.json` + `data/processed/summary.json`

### 2. Buka di Browser (via Laragon)
Pastikan Laragon berjalan, lalu buka:
```
http://localhost/ais-trajectory/
```

---

## Struktur Project
```
ais-trajectory/
├── index.html              ← Halaman utama
├── generate_data.py        ← Script Python generate data simulasi
├── assets/
│   ├── style.css           ← Dark maritime stylesheet
│   └── app.js              ← Logika peta dan interaksi
├── api/
│   ├── vessels.php         ← GET daftar kapal
│   ├── trajectory.php      ← GET lintasan per MMSI (?mmsi=...)
│   └── summary.php         ← GET statistik dataset
└── data/
    └── processed/
        ├── vessels.json    ← Data lintasan (setelah generate)
        └── summary.json    ← Statistik ringkasan
```

---

## Fitur
- 🗺️ Peta interaktif dark mode (CartoDB Dark Matter)
- 🚢 Daftar kapal dengan filter per jenis
- 📍 Klik kapal → tampilkan lintasan di peta
- 🔵 Titik interaktif (klik → popup info: waktu, SOG, COG)
- ▶️ Playback animasi kapal bergerak sepanjang lintasan
- 📊 Statistik dataset (jumlah kapal, titik, area)

---

## Data
Data simulasi: 11 kapal (Cargo, Tanker, Passenger, Tug) di Sungai Musi
dengan lintasan realistis mengikuti jalur sungai. Interval 10 menit / titik.

Referensi: Yu, Q. et al. (2025). AISFormer for long-term vessel trajectory prediction.
Ocean Engineering, 340, 122098. https://doi.org/10.1016/j.oceaneng.2025.122098
