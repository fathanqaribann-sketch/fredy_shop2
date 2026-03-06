# Fredy Shop - Aplikasi Belanja Modern

## Ringkasan

Fredy Shop adalah aplikasi belanja seluler yang dirancang dengan indah, dibangun dengan Flutter. Aplikasi ini bertujuan untuk memberikan pengalaman pengguna yang modern, intuitif, dan menarik secara visual, mulai dari login hingga checkout. Aplikasi ini memiliki animasi yang halus, tipografi yang bersih, dan arsitektur yang kuat.

## Gaya, Desain, dan Fitur (Versi Saat Ini)

*   **Struktur Proyek & Arsitektur:**
    *   Kode diatur berdasarkan fitur (`/lib/src/features`).
    *   Navigasi deklaratif yang kuat menggunakan `go_router`.
    *   Manajemen state terpusat dengan `Provider` (untuk Tema dan Keranjang Belanja).

*   **Pengalaman Pengguna & UI:**
    *   **Tema:** Tema Terpusat dengan `google_fonts` untuk mode Terang dan Gelap, dapat diganti oleh pengguna.
    *   **Layar Login:** Antarmuka yang bersih dengan animasi *fade-in* yang stabil.
    *   **Layar Beranda:** Menampilkan daftar produk dalam `GridView` yang responsif.
    *   **Kartu Produk:** Desain kartu yang modern dan menarik secara visual dengan efek bayangan, gambar latar, dan overlay gradien untuk keterbacaan teks yang lebih baik.

*   **Fungsionalitas E-Commerce Inti:**
    *   **Detail Produk:** Pengguna dapat mengetuk produk untuk menavigasi ke layar detail khusus, yang menampilkan gambar, deskripsi, dan harga produk yang lebih besar.
    *   **Keranjang Belanja:** Fungsionalitas penuh untuk menambahkan item ke keranjang belanja dari layar beranda dan layar detail produk.
    *   **Layar Keranjang Belanja:** Layar khusus untuk melihat item yang telah ditambahkan ke keranjang.

---

## Visi & Langkah Selanjutnya

Aplikasi ini sekarang memiliki fondasi yang kuat. Berikut adalah beberapa arah yang menarik untuk pengembangan di masa depan:

1.  **Integrasi Backend Penuh:**
    *   Ganti data produk dummy dengan data nyata dari database backend seperti **Cloud Firestore**.
    *   Terapkan **Firebase Authentication** untuk login pengguna yang aman dan nyata.

2.  **Penyempurnaan Pengalaman Pengguna:**
    *   **Pencarian & Filter:** Tambahkan bilah pencarian di layar beranda untuk memungkinkan pengguna menemukan produk dengan mudah.
    *   **Animasi Lanjutan:** Perkenalkan animasi yang lebih kompleks (misalnya, animasi "tambahkan ke keranjang" atau transisi layar yang disesuaikan) menggunakan `flutter_animate` setelah stabilitas terbukti.

3.  **Alur Checkout Lengkap:**
    *   Buat alur checkout multi-langkah: alamat pengiriman, metode pembayaran, dan ringkasan pesanan.
    *   Integrasikan dengan gateway pembayaran.

4.  **Fitur Pengguna:**
    *   Buat halaman profil pengguna untuk melihat riwayat pesanan, mengelola alamat, dan memperbarui informasi pribadi.
