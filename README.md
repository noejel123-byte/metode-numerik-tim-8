
# Analisis Kinerja Siklus Termodinamika Mesin Kalor

## Deskripsi Proyek

Proyek ini membahas analisis kinerja siklus termodinamika mesin kalor menggunakan Siklus Otto ideal dengan bantuan metode numerik dan bahasa pemrograman Python.

Analisis dilakukan untuk mengetahui hubungan antara tekanan dan volume (P-V), menghitung kerja yang dihasilkan selama satu siklus, serta menentukan efisiensi termal. Hasil perhitungan numerik kemudian dibandingkan dengan hasil teoritis Siklus Otto.

## Latar Belakang

Mesin kalor merupakan mesin yang mengubah energi panas menjadi energi mekanik melalui suatu siklus termodinamika. Salah satu siklus yang digunakan untuk menggambarkan prinsip kerja mesin pembakaran dalam berbahan bakar bensin adalah Siklus Otto.

Analisis Siklus Otto dapat dilakukan melalui hubungan tekanan, volume, dan temperatur pada setiap keadaan. Dalam proyek ini, metode numerik digunakan untuk membantu menghitung kerja siklus melalui integrasi numerik serta menganalisis hubungan tekanan dan volume menggunakan regresi dan interpolasi.

## Tujuan

- Membuat model hubungan tekanan dan volume (P-V).
- Menghitung kerja siklus secara numerik.
- Menghitung efisiensi termal.
- Membandingkan hasil numerik dengan hasil teoritis Siklus Otto.
- Menganalisis hubungan tekanan dan volume pada proses kompresi dan ekspansi.

## Asumsi dan Parameter

Model yang digunakan adalah Siklus Otto ideal dengan asumsi sebagai berikut:

1. Fluida kerja dianggap sebagai gas ideal.
2. Kalor jenis pada tekanan dan volume konstan dianggap tetap.
3. Proses kompresi dan ekspansi berlangsung secara isentropik.
4. Penambahan dan pelepasan kalor berlangsung pada volume konstan.
5. Tidak terdapat gesekan maupun kehilangan kalor ke lingkungan.
6. Fluida kerja dimodelkan menggunakan pendekatan udara standar.

Parameter yang digunakan dalam perhitungan:

| Parameter | Nilai |
|---|---:|
| Tekanan awal (P1) | 100 kPa |
| Temperatur awal (T1) | 300 K |
| Volume awal (V1) | 0,0005 m³ |
| Rasio kompresi (r) | 8,5 |
| Rasio kalor spesifik (γ) | 1,4 |
| Konstanta gas (R) | 0,287 kJ/kg.K |
| Kalor spesifik volume konstan (cv) | 0,7175 kJ/kg.K |
| Temperatur setelah penambahan kalor (T3) | 2200 K |

Parameter tersebut merupakan nilai asumsi untuk simulasi, bukan hasil pengukuran langsung dari mesin.

## Model Matematis

Siklus Otto terdiri dari empat proses utama:

1. **Proses 1–2: Kompresi isentropik**

   Gas mengalami kompresi sehingga tekanan dan temperatur meningkat.

   P2 = P1 × r^γ

   T2 = T1 × r^(γ−1)

2. **Proses 2–3: Penambahan kalor volume konstan**

   Kalor ditambahkan pada volume tetap sehingga temperatur dan tekanan meningkat.

   V2 = V3

   P3 = P2 × (T3/T2)

3. **Proses 3–4: Ekspansi isentropik**

   Gas mengalami ekspansi sehingga menghasilkan kerja.

   T4 = T3/r^(γ−1)

   P4 = P3/r^γ

4. **Proses 4–1: Pelepasan kalor volume konstan**

   Kalor dilepaskan pada volume tetap hingga sistem kembali ke keadaan awal.

   V4 = V1

Massa fluida kerja dihitung menggunakan persamaan gas ideal:

m = (P1 × V1)/(R × T1)

Kalor masuk dan kalor keluar:

qin = cv × (T3 − T2)

qout = cv × (T4 − T1)

Kerja bersih teoritis:

W = m × (qin − qout)

Efisiensi termal teoritis Siklus Otto:

η = 1 − 1/r^(γ−1)

## Metode Numerik

Metode numerik yang digunakan dalam proyek ini meliputi:

### 1. Regresi

Regresi digunakan untuk menganalisis hubungan antara tekanan dan volume pada proses kompresi dan ekspansi.

Hubungan tersebut dapat ditinjau melalui persamaan:

ln(P) = a + b ln(V)

Nilai koefisien regresi digunakan untuk melihat kecenderungan hubungan tekanan dan volume pada masing-masing proses.

### 2. Interpolasi

Interpolasi digunakan untuk memperkirakan nilai tekanan pada volume tertentu berdasarkan data tekanan dan volume yang telah diperoleh.

Metode yang digunakan adalah interpolasi linear.

### 3. Integrasi Numerik Metode Trapesium

Integrasi numerik digunakan untuk menghitung kerja siklus berdasarkan kurva tekanan-volume.

Persamaan kerja:

W = ∮ P dV

Pendekatan metode trapesium:

W ≈ Σ [(Pi + Pi+1)/2 × (Vi+1 − Vi)]

Hasil integrasi digunakan untuk memperoleh pendekatan kerja bersih selama satu siklus.

## Implementasi Program

Program dibuat menggunakan bahasa Python dengan beberapa library berikut:

- **NumPy** untuk perhitungan numerik dan pengolahan array.
- **Pandas** untuk pengolahan data.
- **Matplotlib** untuk membuat grafik hubungan tekanan dan volume.

Program melakukan tahapan berikut:

1. Menentukan parameter dan asumsi Siklus Otto.
2. Menghitung kondisi termodinamika pada setiap titik keadaan.
3. Membentuk data tekanan dan volume untuk setiap proses.
4. Melakukan regresi dan interpolasi.
5. Menghitung kerja menggunakan integrasi numerik metode trapesium.
6. Menghitung efisiensi termal.
7. Membandingkan hasil numerik dengan hasil teoritis.
8. Menampilkan grafik diagram P-V dan ringkasan hasil.

## Struktur Folder

- `data/` : Data keadaan siklus yang digunakan dalam perhitungan.
- `src/` : Program Python untuk perhitungan dan analisis numerik.
- `hasil/` : Diagram P-V dan ringkasan hasil perhitungan.
- `README.md` : Dokumentasi proyek.
- `Untitled3.ipynb` : Notebook untuk menjalankan atau mengembangkan analisis.

## Cara Menjalankan Program

### 1. Persiapan

Pastikan Python sudah terpasang pada komputer.

### 2. Instalasi Library

Jalankan perintah berikut pada terminal:

```bash
pip install numpy pandas matplotlib
```

### 3. Menjalankan Program

Buka folder proyek melalui terminal, kemudian jalankan file Python utama yang berada di dalam folder `src/`.

Contoh perintah apabila nama file utama adalah `main.py`:

```bash
python src/main.py
```

Jika analisis dijalankan melalui Jupyter Notebook, buka file `Untitled3.ipynb`, kemudian jalankan setiap cell secara berurutan.

*Catatan: Sesuaikan nama file pada perintah terminal dengan nama file Python yang benar-benar tersedia di folder `src/`.*

## Ringkasan Hasil

Berdasarkan simulasi Siklus Otto ideal dengan parameter yang telah ditentukan, diperoleh ringkasan hasil sebagai berikut:

| Besaran | Hasil |
|---|---:|
| Kerja numerik | ±0,357978 kJ/siklus |
| Kerja teoritis | ±0,358000 kJ/siklus |
| Kerja spesifik | ±616,439 kJ/kg |
| Efisiensi numerik | ±57,512% |
| Efisiensi teoritis | ±57,515% |
| Galat relatif kerja | ±0,0061% |

Hasil tersebut menunjukkan bahwa perhitungan kerja menggunakan integrasi numerik metode trapesium mendekati hasil perhitungan teoritis. Perbedaan kecil dapat terjadi karena pendekatan numerik menggunakan sejumlah titik data pada kurva tekanan-volume.

Grafik diagram P-V dan hasil perhitungan lebih lanjut dapat dilihat pada folder `hasil/`.

## Kesimpulan

Berdasarkan simulasi yang dilakukan, metode numerik dapat digunakan untuk menganalisis kinerja Siklus Otto ideal. Integrasi numerik metode trapesium memberikan hasil kerja siklus yang mendekati perhitungan teoritis. Regresi dan interpolasi juga membantu menganalisis hubungan tekanan dan volume selama proses termodinamika.

Dengan demikian, penggunaan Python dan metode numerik dapat membantu proses pemodelan serta analisis kinerja siklus termodinamika mesin kalor.

## Anggota Kelompok

**TIM 8**

1. Elyan Tyas Saputra
2. Dika Ardaniansyah Efendi
3. Muhammad Fadhli Juliansyah
4. Ariel Erlangga
Python
