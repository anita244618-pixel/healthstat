# HEALTHSTAT Indonesia

**Sistem Informasi Statistik Kesehatan Nasional**

HEALTHSTAT Indonesia adalah website untuk menampilkan dan membantu
menjelajahi data statistik kesehatan berdasarkan tahun, provinsi,
kategori, dan indikator.

## Fitur

-   Dashboard ringkasan statistik kesehatan.
-   Filter berdasarkan tahun, provinsi, dan kategori.
-   Halaman kategori penyakit, fasilitas kesehatan, dan gizi.
-   Tampilan tabel dan visualisasi data.
-   Integrasi Supabase (memerlukan konfigurasi).
-   Halaman admin (memerlukan autentikasi dan kebijakan akses yang
    benar).

## Teknologi

-   HTML, CSS, dan JavaScript
-   Supabase
-   GitHub
-   GitHub Pages atau Vercel

## Menjalankan secara lokal

1.  Unduh atau clone repository.
2.  Pastikan file utama bernama `index.html` berada di folder utama
    repository.
3.  Buka `index.html` menggunakan browser.

## Konfigurasi Supabase

1.  Buat project di [Supabase](https://supabase.com/).
2.  Siapkan tabel dan kolom yang sesuai dengan kode website.
3.  Ambil **Project URL** dan **Publishable Key** dari pengaturan API
    project.
4.  Masukkan keduanya melalui bagian konfigurasi Supabase pada halaman
    Admin, jika tersedia.
5.  Pastikan Row Level Security (RLS) dan policies sudah dikonfigurasi
    dengan benar.

**Keamanan:** Jangan pernah menaruh `service_role` key, Secret Key,
password database, atau kredensial admin di kode frontend atau
repository publik. Publishable Key boleh digunakan di browser hanya jika
RLS dan policies sudah dikonfigurasi dengan benar.

## Struktur data

Data statistik dapat memuat: - Provinsi - Kategori - Nama indikator -
Nilai - Satuan - Tahun - Nama sumber - URL sumber

Pastikan nama kolom, tipe data, dan constraint kategori di Supabase
sesuai dengan kode aplikasi sebelum mengimpor CSV.

## Sumber data

Gunakan sumber resmi, misalnya: - [Badan Pusat Statistik
(BPS)](https://www.bps.go.id/) - [Kementerian Kesehatan Republik
Indonesia](https://www.kemkes.go.id/) - [SATUSEHAT
Data](https://satusehat.kemkes.go.id/data/)

Cantumkan sumber, tahun, definisi indikator, satuan, dan cakupan wilayah
untuk setiap dataset. Jangan menganggap data contoh atau data uji
sebagai statistik resmi sebelum diverifikasi dengan dokumen sumber.

## Publikasi dengan GitHub Pages

1.  Unggah `index.html` dan aset yang diperlukan ke repository.
2.  Buka **Settings → Pages**.
3.  Pada **Build and deployment**, pilih **Deploy from a branch**.
4.  Pilih branch `main` dan folder `/ (root)`, lalu simpan.
5.  Tunggu deployment selesai dan buka URL yang diberikan GitHub Pages.

## Status proyek

Perbarui status integrasi database, validasi data, pengujian, dan
publikasi setelah masing-masing proses benar-benar selesai. Jangan
menyatakan website sudah online atau database sudah terhubung sebelum
diuji.

## Tim

Kelompok 3 --- Statistika A 2025 - Anita - Nurhaliza - Merianti Kasemba
