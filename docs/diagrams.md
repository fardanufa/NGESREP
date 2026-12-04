# Diagram Sistem NGESREP

Gambar PNG siap disisipkan ke makalah. Tautan **Sumber** membuka berkas Mermaid atau
PlantUML yang dapat diedit dan dirender ulang.

## 1. Flowchart alur penggunaan

Pengunjung dapat membuka katalog tanpa akun. Jika koneksi gagal, katalog hanya bisa
ditampilkan dari data yang sudah tersimpan. Favorit tamu disimpan di perangkat; perubahan
favorit akun memerlukan koneksi. Formulir masuk sama untuk pembaca dan admin.

![Flowchart penggunaan NGESREP](diagrams/01-flowchart-alur-penggunaan.png)

[Sumber Mermaid](diagrams/01-flowchart-alur-penggunaan.mmd)

## 2. Use case diagram

Pengunjung dan pengguna terdaftar sama-sama bisa menjelajahi katalog dan mengelola favorit.
Pengguna terdaftar juga bisa mengedit profil. Admin memperoleh akses pengelolaan resep di
Beranda; pengelolaan kategori dan tips tersedia lewat API.

![Use case NGESREP untuk pengunjung, pengguna terdaftar, dan admin](diagrams/02-use-case.png)

[Sumber PlantUML](diagrams/02-use-case.puml)

## 3. Arsitektur sistem

PWA dan API Express adalah dua proyek Vercel. Permintaan baca katalog menuju API publik,
sedangkan `/api/auth/*` diteruskan dari origin PWA melalui rewrite. API menggunakan Supabase
Auth untuk sesi serta service role di server untuk query PostgreSQL dan unggahan Storage.
Browser menyimpan sesi dalam cookie `HttpOnly` dan dapat membuka foto katalog melalui URL publik.

![Arsitektur PWA, Vercel, API Express, dan Supabase](diagrams/03-arsitektur-sistem.png)

[Sumber Mermaid](diagrams/03-arsitektur-sistem.mmd)

## 4. Entity Relationship Diagram (ERD)

Sesuai [skema basis data](../api/sql/schema.sql), satu akun memiliki nol atau satu profil.
`favorites` menghubungkan akun dan resep lewat PK gabungan `(user_id, recipe_id)`; entri
favorit ikut terhapus jika akun atau resep dihapus. Resep bisa tanpa kategori, dan
menghapus kategori mengosongkan FK `category_id`. `tips` berdiri sendiri.
Diagram hanya menampilkan kolom `auth.users` yang relevan bagi aplikasi.

![ERD basis data NGESREP beserta kunci dan kardinalitas](diagrams/04-erd.png)

[Sumber Mermaid](diagrams/04-erd.mmd)

## 5. Sequence diagram masuk dan sinkronisasi favorit

Setelah sesi tersedia, browser menerima cookie `HttpOnly` dan memuat favorit akun.
Favorit tamu diimpor setelah pengguna masuk. Jika pendaftaran membutuhkan konfirmasi
email, pengguna mengikuti tautan konfirmasi sebelum masuk. Profil dimuat saat tab Profil dibuka.

![Sequence masuk, daftar, sinkronisasi favorit, dan muat profil](diagrams/05-sequence-login-favorit.png)

[Sumber Mermaid](diagrams/05-sequence-login-favorit.mmd)

## 6. Sequence diagram pengelolaan resep oleh admin

Beranda menampilkan tombol pengelolaan setelah API memverifikasi sesi dan role admin.
API mengulangi pemeriksaan pada setiap operasi. Unggahan foto bersifat opsional untuk
tambah atau ubah resep. Saat sesi kedaluwarsa, PWA mencoba menyegarkan sesi sekali; jika
harus masuk ulang, draf resep tetap tersedia selama formulirnya terbuka.

![Sequence tambah, ubah, hapus resep, dan unggah foto](diagrams/06-sequence-admin-resep.png)

[Sumber Mermaid](diagrams/06-sequence-admin-resep.mmd)
