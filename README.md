# H1D024031-PraktikumKB-Pertemuan9

Repositori ini berisi implementasi **Algoritma Genetika** untuk menyelesaikan **Knapsack Problem** pada Praktikum Kecerdasan Buatan Pertemuan 9.

## Identitas
- **Nama:** Nindya Alif Romland
- **NIM:** H1D024031
- **Mata Kuliah:** Praktikum Kecerdasan Buatan
- **Pertemuan:** 9 - Algoritma Genetika 1

---

## Deskripsi
Algoritma Genetika (AG) adalah metode pencarian dan optimasi berbasis populasi yang terinspirasi dari proses evolusi biologis. Pada praktikum ini, AG diterapkan untuk menyelesaikan **Knapsack Problem**, yaitu memilih kombinasi barang dengan nilai maksimum tanpa melebihi kapasitas tas.

---

## Struktur File

| File | Deskripsi |
|------|-----------|
| `InisiasiPopulasi.py` | Inisialisasi populasi awal secara acak |
| `EvaluasiFitness.py` | Menghitung nilai fitness setiap individu |
| `selection.py` | Proses seleksi (Roulette Wheel & Tournament Selection) |
| `crossover.py` | Proses crossover (One-Point, Two-Point, Uniform) |
| `mutation.py` | Proses mutasi (Swap, Inversion, Uniform) |
| `main.py` | Program utama yang menjalankan keseluruhan Algoritma Genetika |

---

## Cara Kerja Algoritma Genetika

1. **Inisialisasi** - Membuat populasi awal secara acak (kromosom biner)
2. **Evaluasi Fitness** - Menghitung total nilai barang yang dipilih
3. **Seleksi** - Memilih individu terbaik sebagai parent
4. **Crossover** - Menggabungkan dua parent untuk menghasilkan keturunan baru
5. **Mutasi** - Mengubah gen secara acak untuk menjaga keragaman populasi
6. **Generasi Baru** - Menggantikan populasi lama dengan generasi baru

---

## Parameter yang Digunakan

| Parameter | Nilai |
|-----------|-------|
| Jumlah Generasi | 50 |
| Jumlah Populasi | 20 |
| Probabilitas Crossover | 0.5 |
| Probabilitas Mutasi | 0.1 |
| Kapasitas Tas | 50 |

---

## Data Barang

| Barang | Nilai | Bobot |
|--------|-------|-------|
| Barang1 | 60 | 10 |
| Barang2 | 100 | 20 |
| Barang3 | 120 | 30 |
| Barang4 | 90 | 25 |
| Barang5 | 69 | 11 |
| Barang6 | 70 | 9 |
| Barang7 | 80 | 15 |
| Barang8 | 90 | 10 |
| Barang9 | 25 | 3 |

---

## Cara Menjalankan

1. Clone repositori ini
```bash
git clone https://github.com/NindyaAlifRomland/H1D024031-PraktikumKB-Pertemuan9.git
```

2. Install library yang dibutuhkan
```bash
pip install matplotlib
```

3. Jalankan program utama
```bash
python main.py
```

---

## Hasil

Program akan menampilkan:
- **Grafik** perkembangan nilai fitness (tertinggi, terendah, rata-rata) per generasi
- **Barang terpilih** dengan nilai fitness terbaik di terminal

> Catatan: Hasil setiap run berbeda-beda karena proses Algoritma Genetika bersifat acak (random).