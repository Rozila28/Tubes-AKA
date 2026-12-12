# Amazon Sentiment Analyzer

Aplikasi web untuk mendeteksi kata sentimen pada ulasan produk menggunakan algoritma Naive String Matching.

## Teknologi
- Python + Flask
- HTML, CSS, JavaScript
- Chart.js
- CSV

## Persiapan
1. Install Python 3.10 atau lebih baru.
2. Buka folder proyek di VS Code.
3. Buat virtual environment:
   - Windows: `py -m venv venv`
4. Aktifkan:
   - PowerShell: `.\venv\Scripts\Activate.ps1`
   - Jika PowerShell memblokir aktivasi, gunakan Command Prompt: `venv\Scripts\activate.bat`
5. Install dependensi: `pip install -r requirements.txt`
6. Jalankan: `python app.py`
7. Buka `http://127.0.0.1:5000`

## Format CSV
CSV harus memiliki header. Kolom teks yang digunakan dipilih berdasarkan prioritas berikut:
`text`, `review`, `review_text`, `content`, `body`, `review_body`, `description`, `summary`, `features`, `title`.
Untuk dataset produk tanpa ulasan, kolom seperti `description`, `summary`, atau `features` dapat digunakan sebagai teks yang dianalisis.

Contoh:
```csv
id,title,text,rating
1,Great item,"This product is great and comfortable",5
2,Not good,"The product is bad and disappointing",2
3,Average,"It works as expected",3
```

## Catatan metodologi
- Program melakukan pencocokan substring dengan Naive String Matching.
- Kompleksitas satu pencarian pattern pada satu teks adalah O(n × m).
- Klasifikasi sentimen menggunakan perbandingan jumlah kata positif dan negatif yang ditemukan.
- Pendekatan berbasis kamus kata tidak memahami konteks, negasi, sarkasme, atau makna kalimat.
- Penghitungan perbandingan karakter mengukur kerja algoritma pada pencarian pattern, bukan seluruh biaya sistem.
