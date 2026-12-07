# Tugas UAS Machine Learning

**Nama:** Muhammad Nur Jagat Arya Damar  
**NIM:** 241011400372  
**Kelas:** 05TPLM005 (Reg B)  
**Random state:** 72

## Deskripsi

Notebook ini mengerjakan K-Means clustering pelanggan kopi, PCA dan segmentasi smartphone, serta pencarian jalur dengan Q-Learning. Implementasi utama StandardScaler, K-Means, silhouette, PCA, GridWorld, dan QLearning dibuat dengan NumPy; Pandas mengelola data dan Matplotlib membuat visualisasi. scikit-learn hanya dipakai di bagian bonus.

## Dataset dan hasil

- `Kopi_Data.csv` — K terpilih **4**, silhouette **0,633**. Hasil digunakan untuk profil empat kelompok pelanggan dan prediksi pelanggan baru.
- `Smartphone_Data.csv` — K terpilih **4**, silhouette **0,709**. Dua komponen menyimpan **78,95%** variance; **3 komponen** mencapai minimal 80%. Perbandingan PCA dua dimensi dengan tujuh fitur menghasilkan 3 data berbeda setelah label cluster disejajarkan.
- `Maze_Map.csv` — jalur terpendek lewat lumpur: **8 langkah**, reward **4** untuk reward lumpur -10. Jalur terpendek tanpa lumpur: **10 langkah**, reward **11**. Policy Q-Learning (seed 72) mencapai goal tanpa lumpur dalam **10 langkah**, reward **11**. Pada eksperimen C5, reward lumpur -1/-2 memilih rute lumpur (reward 13/12), sedangkan -5/-10 memilih rute tanpa lumpur (reward 11/11). Kedua rute seri pada reward lumpur **-3**; pada lima seed 72–76, semuanya memilih rute bersih. Simulasi random agent memperoleh 41 goal, 931 hole, 28 timeout, dan total reward -53582. Q-Learning C3 meningkat dari rata-rata reward -50,42 pada 50 episode awal menjadi 8,58 pada 50 episode akhir.

## Menjalankan notebook

Gunakan Python pada `.venv` yang memiliki NumPy, Pandas, Matplotlib, scikit-learn, Jupyter, dan ipykernel. Dari folder proyek:

```bash
source .venv/bin/activate
jupyter notebook tugas_UAS.ipynb
```

Pilih kernel Python dari `.venv`, lalu jalankan **Run All**. scikit-learn diperlukan hanya untuk menjalankan sel bonus.

## Struktur repository

```text
uas-machine-learning-241011400372/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Validasi

Seluruh 22 cell kode telah dijalankan berurutan pada environment `.venv`, dan output tabel serta grafik disimpan di notebook. Pada sandbox audit ini, `nbconvert --execute` tidak dapat memulai kernel karena pembuatan socket diblokir (`PermissionError: Operation not permitted`); jalankan **Run All** di Jupyter di luar sandbox untuk validasi kernel langsung sebelum pengumpulan. Notebook materi praktikum yang dirujuk soal tidak tersedia di workspace, sehingga implementasi ditulis mandiri dan tidak diklaim sebagai salinan materi.
