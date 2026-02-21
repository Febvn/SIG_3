# Laporan Praktikum Sistem Informasi Geografis - Pertemuan 3
## Sistem Referensi Koordinat: Transformasi, Jarak, dan Luas

### Informasi Mahasiswa
- **Nama:** Febrian Valentino Nugroho
- **NIM:** 123140034
- **Program Studi:** Informatika
- **Mata Kuliah:** Sistem Informasi Geografis (SIG)

---

### I. Tujuan Praktikum
1. Memahami konsep Sistem Referensi Koordinat (CRS) dan pentingnya transformasi data spasial dalam analisis geografis.
2. Melakukan transformasi koordinat antar sistem proyeksi menggunakan fungsi `ST_Transform()` pada PostGIS.
3. Melakukan perhitungan jarak antar titik menggunakan tiga pendekatan: derajat geometri, geografi, dan metrik UTM.
4. Menghitung luas wilayah geometri poligon dalam satuan meter persegi dan hektar.
5. Memvisualisasikan dan menyesuaikan proyeksi koordinat proyek pada QGIS ke dalam EPSG:32748 (UTM Zone 48S).

### II. Alat dan Bahan
1. **PostgreSQL** dengan ekstensi **PostGIS** sebagai basis data spasial.
2. **pgAdmin 4** sebagai antarmuka manajemen basis data.
3. **QGIS** sebagai perangkat lunak untuk visualisasi dan analisis data spasial.
4. **Dataset Spasial**: Data titik (`fasilitas_publik`) dan data area (`wilayah`).

### III. Langkah Kerja dan SQL Query

#### 3.1. Menghitung Jarak Antar Fasilitas (3 Pendekatan)
Analisis dilakukan untuk membandingkan jarak spasial antara 'Masjid Al-Ikhlas' dan 'Puskesmas Kedaton' menggunakan satuan derajat, tipe data geography, dan transformasi UTM 48S (EPSG:32748).

```sql
SELECT
    a.nama AS lokasi_1,
    b.nama AS lokasi_2,
    -- 1. Tanpa Konversi (Satuan Derajat)
    ST_Distance(a.geom, b.geom) AS jarak_derajat,
    -- 2. Konversi ke Tipe Geography (Satuan Meter)
    ST_Distance(a.geom::geography, b.geom::geography) AS jarak_geography_m,
    -- 3. Transformasi ke EPSG:32748 / UTM 48S (Satuan Meter)
    ST_Distance(ST_Transform(a.geom, 32748), ST_Transform(b.geom, 32748)) AS jarak_utm_m
FROM fasilitas_publik a, fasilitas_publik b
WHERE a.nama = 'Masjid Al-Ikhlas' AND b.nama = 'Puskesmas Kedaton';
```

![Analisis Jarak](Photo/Analisis%20jarak%20dilakukan%20untuk%20membandingkan%20jarak%20spasial.JPG)

#### 3.2. Menghitung Luas Wilayah Menggunakan UTM
Analisis ini bertujuan untuk mendapatkan luas area yang akurat dengan mengonversi proyeksi dasar WGS 84 (derajat) menjadi bidang datar UTM 48S (meter).

```sql
SELECT
    nama AS nama_kelurahan,
    -- Menghitung luas asli tanpa konversi (Derajat Persegi)
    ST_Area(geom) AS luas_derajat_persegi,
    -- Menghitung luas setelah ditransformasi ke UTM 48S (Meter Persegi)
    ST_Area(ST_Transform(geom, 32748)) AS luas_m2,
    -- Mengkonversi meter persegi ke Hektar
    ST_Area(ST_Transform(geom, 32748)) / 10000 AS luas_hektar
FROM wilayah;
```

![Analisis Luas](Photo/Analisis%20ini%20bertujuan%20untuk%20mendapatkan%20luas%20area%20wilayah%20yang%20relevan%20di%20dunia%20nyata.JPG)

---

### IV. Hasil dan Pembahasan

#### 4.1. Analisis Jarak
Metode "Tanpa Konversi" tidak relevan untuk pengukuran fisik karena mengembalikan nilai dalam satuan derajat (0.0049 derajat). Perhitungan menggunakan tipe **Geography** dan proyeksi **UTM 48S** menghasilkan angka yang presisi (sekitar 553 meter). Selisih kecil (~20 cm) antara keduanya disebabkan oleh perbedaan kalkulasi pada permukaan elipsoid bumi (3D) dibandingkan pada permukaan datar (2D).

#### 4.2. Analisis Luas Wilayah
Kalkulasi `ST_Area` langsung pada data SRID 4326 menghasilkan satuan derajat persegi yang tidak informatif untuk analisis luas lahan. Setelah transformasi ke UTM 48S, diperoleh data valid: Kelurahan A seluas 1.224.584,36 m² (~122,45 Ha) dan Kelurahan B seluas 1.224.586,29 m² (~122,45 Ha).

#### 4.3. Visualisasi Transformasi QGIS
Visualisasi dilakukan dengan mengatur Project Coordinate Reference System (CRS) dari WGS 84 (EPSG:4326) ke UTM Zone 48S (EPSG:32748), yang sesuai dengan zona geografis Provinsi Lampung.

![Visualisasi QGIS](Photo/Visualisasi%20Transformasi%20QGIS.JPG)

---

### V. Kesimpulan
Sistem Referensi Koordinat (CRS) adalah elemen fundamental dalam GIS. Meskipun WGS 84 efisien untuk penyimpanan titik koordinat global, analisis metrik seperti jarak dan luas memerlukan sistem proyeksi planar. Untuk wilayah Bandar Lampung, penggunaan EPSG:32748 (UTM Zone 48S) sangat direkomendasikan untuk mendapatkan hasil pengukuran yang presisi dan rasional.
