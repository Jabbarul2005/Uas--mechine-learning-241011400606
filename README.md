# UAS Machine Learning: K-Means, PCA, dan Q-Learning

**Nama:** M Jabbarul Haq  
**NIM:** 241011400606  
**Kelas:** Reg B  
**random_state:** 6 (dari 2 digit terakhir NIM, `06`)

Repositori ini berisi jawaban UAS Machine Learning. Seluruh model dan metrik memakai NumPy, dan scikit-learn hanya dipakai di soal bonus.

## Daftar file

| File | Isi |
|---|---|
| `tugas_UAS.ipynb` | Jawaban lengkap dengan output dan grafik |
| `Kopi_Data.csv` | Data kunjungan dan belanja 120 pelanggan |
| `Smartphone_Data.csv` | Spesifikasi 120 smartphone |
| `Maze_Map.csv` | Peta labirin 7 × 9 |

## Hasil Bagian A: K-Means

- K terpilih: **4** (elbow method dan silhouette score sepakat)
- Silhouette score: **0,633**, inertia: 23,69
- 9 dari 10 inisialisasi mencapai hasil terbaik, satu terjebak di inertia 45,33

| Cluster | Pelanggan | Kunjungan | Belanja | Porsi omzet |
|---|---|---|---|---|
| Harian Hemat | 35 | 21,8 | Rp27,9 ribu | 23,6% |
| Pengunjung Sesekali | 30 | 4,5 | Rp47,4 ribu | 7,0% |
| Reguler Menengah | 31 | 13,9 | Rp75,8 ribu | 36,0% |
| Premium | 24 | 10,3 | Rp121,8 ribu | 33,3% |

## Hasil Bagian B: PCA + K-Means

- Explained variance: PC1 44,5% + PC2 34,4% = **78,9%** (3 komponen: 85,8%)
- PC1 mewakili kelas spesifikasi, PC2 mewakili ukuran bodi
- K terpilih: **4**, silhouette score: **0,709**
- 3 dari 120 ponsel (2,5%) dikelompokkan berbeda dibanding tanpa PCA

| Segmen | Ponsel | Harga | Kamera | Baterai | Berat |
|---|---|---|---|---|---|
| Entry-level | 30 | Rp1,56 juta | 10,5 MP | 5.622 mAh | 200 g |
| Mid-range Ringkas | 33 | Rp5,27 juta | 84 MP | 4.636 mAh | 179 g |
| Gaming / Baterai Jumbo | 30 | Rp7,92 juta | 57 MP | 6.228 mAh | 234 g |
| Flagship | 27 | Rp14,81 juta | 133 MP | 4.543 mAh | 203 g |

## Hasil Bagian C: Q-Learning

- Jalur yang dipelajari: **10 langkah, total reward 11**, tidak melewati lumpur

  `(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)`

- Rata-rata reward: −44,70 (50 episode pertama) menjadi 9,90 (50 episode terakhir), random agent −52,99
- Agent lewat lumpur jika reward lumpur −1 atau −2, dan memutar jika −5 atau −10. Titik impas total reward: −3
- `alpha = 0.01` gagal dalam 500 episode, sedangkan 0,1 dan 0,5 berhasil
- `epsilon_decay = 0.999` tetap menemukan jalur terbaik walaupun reward saat training −21,50

## Bonus: scikit-learn

Scaling, PCA, silhouette score, dan cluster data kopi identik. Inertia data smartphone berbeda kurang dari 0,05%.

## Menjalankan notebook

```bash
pip install numpy pandas matplotlib scikit-learn notebook
jupyter notebook tugas_UAS.ipynb
```

Letakkan CSV satu folder dengan notebook, lalu **Run All**.
