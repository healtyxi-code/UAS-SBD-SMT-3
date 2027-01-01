# UAS-SBD-SMT-3
# UAS Sistem Basis Data – Database Penjualan Petasan

## Informasi Proyek

| Keterangan | Detail |
|---|---|
| Nama | Muhammad Risky |
| NIM | [Isi NIM] |
| Program Studi | Teknik Informatika |
| Kelas | Pagi |
| Semester | III |
| Mata Kuliah | Sistem Basis Data |
| Dosen Pengampu | Ir. Abadi Nugroho, S.Kom., M.Kom. |
| Institusi | STITEK Bontang |
| Tahun Akademik | 2026/2027 |

## Deskripsi Proyek

Proyek ini merupakan tugas Ujian Akhir Semester (UAS) mata kuliah Sistem Basis Data yang berfokus pada perancangan dan implementasi database relasional menggunakan MySQL.

Studi kasus yang digunakan adalah sistem database penjualan petasan berdasarkan studi kasus usaha nyata.

Database ini dirancang untuk mengelola informasi pemasok, kategori barang, data barang, transaksi pembelian, serta detail pembelian secara terstruktur dan saling berelasi.

Nama database yang digunakan adalah `db_uas_petasan`.

## Tujuan Proyek

1. Menerapkan konsep basis data relasional menggunakan MySQL.
2. Merancang Entity Relationship Diagram (ERD).
3. Menerapkan normalisasi database hingga Third Normal Form (3NF).
4. Mengimplementasikan DDL dan DML.
5. Menerapkan Primary Key, Foreign Key, dan berbagai constraint.
6. Mengolah data menggunakan query SQL.
7. Menghasilkan informasi melalui query laporan.

## Struktur Database

Database `db_uas_petasan` memiliki lima tabel utama:

| No. | Nama Tabel | Fungsi |
|---|---|---|
| 1 | pemasok | Menyimpan informasi pemasok |
| 2 | kategori_barang | Menyimpan kategori barang |
| 3 | barang | Menyimpan informasi barang |
| 4 | pembelian | Menyimpan data transaksi pembelian |
| 5 | detail_pembelian | Menyimpan rincian barang dalam transaksi |

### Relasi Antar Tabel

- `pemasok` berelasi dengan `pembelian`.
- `kategori_barang` berelasi dengan `barang`.
- `pembelian` berelasi dengan `detail_pembelian`.
- `barang` berelasi dengan `detail_pembelian`.

Tabel `detail_pembelian` berfungsi sebagai tabel penghubung antara tabel `pembelian` dan `barang` untuk merepresentasikan relasi Many-to-Many (M:N).

## Teknologi yang Digunakan

- Database Management System: MySQL / MariaDB
- Bahasa Query: SQL
- Implementasi: MySQL CLI / Terminal
- Version Control: Git dan GitHub
- Perancangan ERD: [Isi aplikasi yang digunakan]

## Struktur Repository

```text
UAS-Sistem-Basis-Data/
│
├── ERD/
│   └── ERD_db_uas_petasan.png
│
├── db_uas_petasan.sql
│
└── README.md
```

## Cara Menjalankan Database

1. Pastikan MySQL atau MariaDB sudah terinstal.
2. Buka MySQL CLI atau Terminal.
3. Jalankan perintah berikut:

```sql
SOURCE db_uas_petasan.sql;
```

4. Periksa database:

```sql
SHOW DATABASES;
USE db_uas_petasan;
SHOW TABLES;
```

5. Periksa struktur masing-masing tabel menggunakan:

```sql
DESC pemasok;
DESC kategori_barang;
DESC barang;
DESC pembelian;
DESC detail_pembelian;
```

## Implementasi SQL

Proyek ini menerapkan beberapa komponen SQL, antara lain:

- DDL (Data Definition Language)
- DML (Data Manipulation Language)
- DQL (Data Query Language)
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- UNIQUE
- CHECK
- DEFAULT
- JOIN
- GROUP BY
- HAVING
- SUBQUERY / VIEW

## Dokumentasi ERD

Diagram Entity Relationship Diagram (ERD) digunakan untuk menggambarkan entitas, atribut, Primary Key, Foreign Key, serta hubungan antar tabel dalam database.

File ERD dapat dilihat pada folder `ERD`.

## Video Demonstrasi

Video demonstrasi proyek UAS dapat diakses melalui tautan berikut:

**Link YouTube:** [Masukkan link video YouTube di sini]

## Penutup

Demikian proyek Ujian Akhir Semester mata kuliah Sistem Basis Data ini dibuat sebagai bentuk penerapan materi perkuliahan dalam perancangan dan implementasi database relasional menggunakan MySQL.

Semoga proyek ini dapat memberikan pemahaman mengenai pengelolaan basis data yang terstruktur, terintegrasi, dan menjaga konsistensi data.

---

**Muhammad Risky**  
Program Studi Teknik Informatika  
STITEK Bontang  
Tahun Akademik 2026/2027
