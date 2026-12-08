# Praktikum Database Multimedia: CBIR dengan Laravel dan Python

Aplikasi pencarian gambar berbasis konten (CBIR). Gambar diubah menjadi 512 fitur
histogram warna HSV oleh Python (Flask + OpenCV), disimpan di MySQL melalui Laravel,
lalu dicari dengan Cosine Similarity.

## Struktur Folder
- `laravel-cbir/` : aplikasi web (CRUD gambar, reindex fitur, pencarian gambar)
- `python-cbir/`  : server Flask untuk ekstraksi fitur gambar
- `laravel-cbir/db_SQL_Yosafat/SQL_db_cbir.sql` : database `db_cbir`

## Cara Menjalankan
1. Nyalakan MySQL (XAMPP), lalu impor `SQL_db_cbir.sql` ke database `db_cbir`.
2. Jalankan Laravel:

~~~
cd laravel-cbir
composer install
copy .env.example .env
php artisan key:generate
php artisan storage:link
php artisan serve
~~~

   Atur koneksi database `db_cbir` dan isi `CBIR_SERVICE_URL=http://127.0.0.1:5001` di file `.env`.

3. Jalankan Python (terminal baru):

~~~
cd python-cbir
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
~~~

4. Buka `http://127.0.0.1:8000` di browser.

Dibuat oleh Yosafat Ben Zion Simanullang (NIM 2405191023), TRMG 5-C.