# Tugas UAS: K-Means, PCA, & Q-Learning
**Mata Kuliah:** Machine Learning

## Identitas Mahasiswa
* **Nama:** Muhammad Syafryan Rahmadhani
* **NIM:** 241011400008
* **Kelas:** Reg B
* **Random State:** `08` *(2 digit terakhir NIM)*

---

## Struktur Repositori
```text
uas-machine-learning-241011400008/
├── README.md            # Identitas mahasiswa dan ringkasan hasil evaluasi
├── tugas_UAS.ipynb      # Notebook utama (sudah dijalankan lengkap dengan seluruh output & grafik)
├── Kopi_Data.csv        # Dataset segmentasi pelanggan kedai kopi (120 data, 2 fitur)
├── Smartphone_Data.csv  # Dataset spesifikasi smartphone (120 data, 7 fitur)
└── Maze_Map.csv         # Peta labirin 7x9 untuk eksperimen Q-Learning
```

---

## Ringkasan Hasil Eksperimen

### 1. Bagian A – K-Means Clustering (`Kopi_Data.csv`)
* **Jumlah Cluster Terpilih ($K$):** **4**
* **Metrik Evaluasi ($K = 4$):**
  * **Inertia:** `23.6910`
  * **Silhouette Score:** `0.6325` *(tertinggi di antara $K = 2 \dots 8$)*
* **Profil Segmen Pelanggan:**
  1. **Cluster 0 – Pelanggan Harian Hemat:** Rata-rata kunjungan `21.80` kali/bulan, belanja `27.91` ribu Rp (35 pelanggan).
  2. **Cluster 1 – Pelanggan Menengah Rutin:** Rata-rata kunjungan `13.87` kali/bulan, belanja `75.81` ribu Rp (31 pelanggan).
  3. **Cluster 2 – Pelanggan Jarang Hemat:** Rata-rata kunjungan `4.47` kali/bulan, belanja `47.37` ribu Rp (30 pelanggan).
  4. **Cluster 3 – Pelanggan Sultan / High-Spender:** Rata-rata kunjungan `10.33` kali/bulan, belanja `121.79` ribu Rp (24 pelanggan).
* **Prediksi Pelanggan Baru:** `P1 → Cluster 0`, `P2 → Cluster 2`, `P3 → Cluster 3`, `P4 → Cluster 1`, `P5 → Cluster 3` *(posisi perbatasan/paling meragukan karena jarak ke Cluster 3 `0.8330` berdekatan dengan Cluster 1 `1.0019`)*.

---

### 2. Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
* **Explained Variance Ratio:**
  * **PC1:** `44.52%` *(dominan pada fitur performa & harga: `Harga`, `RAM`, `Storage`, `Kamera`)*
  * **PC2:** `34.43%` *(dominan pada dimensi fisik & daya: `Berat`, `Baterai`, `Layar`)*
  * **Kumulatif 2 Komponen:** `78.95%` *(untuk mencapai minimal `80%` dibutuhkan **3 komponen** dengan kumulatif `85.81%`)*
* **Clustering pada Ruang PCA ($K = 4$):**
  * **Inertia:** `57.99`
  * **Silhouette Score:** `0.7091`
  * **Perbandingan PCA vs 7 Fitur Scaled:** Hanya **3 smartphone** yang berbeda penempatan cluster antara ruang PCA 2D dan ruang 7 fitur asli.
* **Profil Segmen Smartphone:**
  * **Cluster 0:** *Mid-Range Ringkas* (33 unit)
  * **Cluster 1:** *Big Screen & Endurance* (30 unit)
  * **Cluster 2:** *Flagship / Camera-High* (27 unit)
  * **Cluster 3:** *Entry-Level* (30 unit)
* **Prediksi Smartphone Baru:** `H1 → Cluster 3`, `H2 → Cluster 2`, `H3 → Cluster 1`, `H4 → Cluster 0`.

---

### 3. Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map.csv`)
* **Konfigurasi Lingkungan & Agent:** Labirin ukuran `7 × 9`, Start `(0, 0)`, Goal `(6, 0)`, Lumpur `(3, 1)` dengan reward `-10`, `alpha=0.1`, `gamma=0.9`, `epsilon_decay=0.99`, `n_episodes=500`.
* **Jalur Optimal yang Dipelajari (`agent.play`):**
  * **Rute:** `(0, 0) → (0, 1) → (0, 2) → (0, 3) → (1, 3) → (2, 3) → (2, 2) → (2, 1) → (3, 1)[M] → (4, 1) → (4, 0) → (5, 0) → (6, 0)[G]`
  * **Jumlah Langkah:** `12` langkah
  * **Total Reward:** `-1.0` *(melewati sel lumpur `(3, 1)`, lebih optimal dibandingkan rute memutar `28` langkah dengan total reward `-7.0`)*
* **Titik Impas Reward Lumpur:** Pada `mud_reward = -16.0`, kedua rute (lewat lumpur maupun memutar) menghasilkan total reward yang sama (`-7.0`).

---

## Cara Menjalankan
1. Pastikan seluruh file dataset (`Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`) berada di direktori yang sama dengan `tugas_UAS.ipynb`.
2. Buka `tugas_UAS.ipynb` menggunakan Jupyter Notebook / JupyterLab / VS Code, lalu jalankan **Kernel → Restart & Run All**.