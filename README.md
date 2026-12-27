# Praktikum PM: Clustering DBSCAN pada Moon Shaped Dataset

**Nama:** Khalil Amin Adillah  
**NIM:** 202431059

Repositori ini berisi praktikum analisis klaster (*clustering*) menggunakan **DBSCAN** (*Density-Based Spatial Clustering of Applications with Noise*) pada data sintetis berbentuk dua bulan sabit. Nilai `eps` ditinjau melalui grafik *k-distance*, lalu hasil klaster dan titik *noise* divisualisasikan.

Kode mengikuti materi yang dipandu asisten praktikum.

## Isi Repositori

| File | Deskripsi |
| --- | --- |
| `DBSCAN.ipynb` | Notebook utama: dataset, grafik k-distance, dan hasil klaster |
| `images/` | Grafik keluaran notebook |
| `requirements.txt` | Daftar pustaka Python yang dibutuhkan |
| `.gitignore` | Mengabaikan `.ipynb_checkpoints/` dan virtual environment |

## Dataset

Data dibuat langsung di notebook dengan `make_moons` dari scikit-learn, sehingga tidak memerlukan file tambahan.

| Parameter | Nilai |
| --- | --- |
| `n_samples` | 200 |
| `noise` | 0.05 |
| `random_state` | 42 |

![Sebaran dataset](images/dataset.png)

## Metode

1. **Membuat dataset** dua bulan sabit dengan `make_moons`.
2. **Membuat grafik k-distance** (`k = 5`) dengan `NearestNeighbors` untuk membantu memilih `eps`.
3. **Menjalankan DBSCAN** dengan `eps = 0.15` dan `min_samples = 5`.
4. **Memvisualisasikan hasil** dan menghitung jumlah klaster serta titik *noise*.

### Pemilihan `eps`

Grafik mulai menanjak tajam di sekitar jarak 0,15, sesuai dengan nilai `eps` yang digunakan.

![Grafik k-distance](images/k-distance.png)

## Hasil

| Kelompok | Label | Jumlah titik |
| --- | --- | --- |
| Klaster 1 (bulan sabit atas) | `0` | 100 |
| Klaster 2 (bulan sabit bawah) | `1` | 95 |
| *Noise* | `-1` | 5 |

![Hasil clustering DBSCAN](images/hasil-dbscan.png)

DBSCAN menemukan **2 klaster** yang sesuai dengan kedua bulan sabit, tanpa titik yang masuk ke klaster yang salah. Lima titik di ujung bulan sabit bawah dianggap *noise* karena kepadatan di sekitarnya terlalu rendah.

## Cara Menjalankan

```bash
git clone https://github.com/Kaizaki-NZ/Khalil_Amin_Adillah_DBSCAN_Pemsin_B.git
cd Khalil_Amin_Adillah_DBSCAN_Pemsin_B
pip install -r requirements.txt
jupyter notebook DBSCAN.ipynb
```

Jalankan semua sel secara berurutan dari atas ke bawah.
