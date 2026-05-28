# Social Media Content Analyzer

Aplikasi web untuk menganalisis teks media sosial menggunakan 11 pisau analisis dari Ilmu Komunikasi, Sosiologi, dan Filsafat — didukung Gemini AI.

---

## Struktur Folder

```
social-media-analyzer/
├── app.py                  ← Backend Flask + Gemini API
├── requirements.txt        ← Dependencies Python
├── .env.example            ← Template environment variable
├── .env                    ← API Key kamu (JANGAN di-commit ke Git!)
├── templates/
│   └── index.html          ← Frontend HTML + JavaScript
└── static/
    └── style.css           ← Stylesheet
```

---

## Cara Setup & Menjalankan

### 1. Clone / Download project ini
Pastikan semua file sudah ada sesuai struktur di atas.

### 2. Buat virtual environment
```bash
python -m venv venv
```

Aktifkan virtual environment:
- **Windows:**  `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Dapatkan Gemini API Key
1. Buka https://aistudio.google.com/app/apikey
2. Klik **"Create API Key"**
3. Copy API key yang dihasilkan

### 5. Buat file .env
Buat file baru bernama `.env` di root folder project (sejajar dengan `app.py`):
```
GEMINI_API_KEY=masukkan_api_key_kamu_di_sini
```

### 6. Jalankan server Flask
```bash
python app.py
```

### 7. Buka di browser
Buka: **http://127.0.0.1:5000**

---

## Cara Pakai

1. Paste teks / caption / narasi di textarea
2. Pilih salah satu dari 11 pisau analisis
3. Klik **"Analisis Sekarang"**
4. Baca hasil analisis mendalam dari AI
5. Klik **"Salin Hasil"** untuk menyalin output

---

## 11 Pisau Analisis

| # | Metode | Tokoh |
|---|--------|-------|
| 1 | Analisis Wacana Kritis | Fairclough, van Dijk |
| 2 | Analisis Wacana Digital | Ahli Media Baru |
| 3 | Semiotika | Roland Barthes, C.S. Peirce |
| 4 | Analisis Framing | Robert N. Entman |
| 5 | Retorika Klasik | Aristoteles |
| 6 | Teori Hegemoni | Antonio Gramsci |
| 7 | Logika Dialektika | Hegel, Marx |
| 8 | Genealogi Wacana | Michel Foucault |
| 9 | Dekonstruksi | Jacques Derrida |
| 10 | Analisis Naratif | Propp, Todorov |
| 11 | Agenda Setting & Priming | McCombs, Shaw |

---

## Catatan Keamanan
- File `.env` **jangan pernah** di-upload ke GitHub
- Tambahkan `.env` ke file `.gitignore`
