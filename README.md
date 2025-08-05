# 🛋️ BAF - Web Application

## 📌 Deskripsi Proyek
BAF adalah aplikasi web berbasis **PHP** dan **MySQL** yang dirancang untuk mempermudah pengelolaan data produk, transaksi pembayaran, pesanan penjualan, pelanggan, hingga laporan keuangan pada sebuah perusahaan.  
Proyek ini dibuat sebagai **Tugas Akhir** untuk membangun sistem manajemen berbasis web yang modern, responsif, dan mudah digunakan.

---

## 🎯 Fitur Utama

### 1. Dashboard
- Menampilkan ringkasan penjualan, jumlah pesanan, dan jumlah pelanggan.
- Grafik **Trend Penjualan** berdasarkan periode yang dipilih (bulanan, kuartalan, tahunan).
- Widget **Reminder** untuk mencatat pengingat deadline.
- Daftar **Project** yang sedang berjalan beserta tanggal mulai & selesai.

### 2. Payment
- Input pembayaran pesanan dari pelanggan.
- Mendukung pembayaran **cicilan** maupun **pelunasan**.
- Menampilkan riwayat pembayaran per pesanan.
- Dilengkapi cetak **bukti pembayaran** dalam format PDF.

### 3. Sales Order
- Pencatatan pesanan penjualan dari pelanggan.
- Detail pesanan termasuk jumlah, harga, dan status pembayaran.
- Mendukung pencatatan **DP** (uang muka) dan pelunasan.
- Status berubah sesuai pembayaran.

### 4. Customers
- Tambah, edit, dan hapus data pelanggan.
- Menyimpan data pelanggan lengkap (nama, kontak, alamat dll).

### 5. Products
- Tambah, edit, dan hapus data produk.
- Menyimpan harga jual, harga modal, stok, kategori, dan **serial produk**.
- Upload dan tampilkan gambar produk.
- Filter stok: **Tersedia** atau **Habis**.

### 6. Add Akun (User Role Management)
- Menambah akun karyawan sesuai departement.
- Mengatur dan menghapus hak akses pengguna.
- Sistem login berbasis session.

### 7. Financial Reports
- Laporan keuangan otomatis dari data penjualan & pembayaran.
- Menampilkan **Total Balance, Income, Expense, Unpaid Customers, Total Unpaid**.
- Visualisasi data dengan **Chart.js** (Line, Bar, Pie).

### 8. Help
- Halaman panduan penggunaan sistem.
- Penjelasan fitur dan cara melakukan setiap proses.

---

## 🛠️ Teknologi yang Digunakan
- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP Native
- **Database**: MySQL
- **Library Tambahan**: Chart.js, Google Fonts
