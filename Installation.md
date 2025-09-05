# Installation
[Home](Home) | [Overview](Overview) | [Installation](Installation) | [Configuration](Configuration) | [Database Schema](DatabaseSchema) | [Usage](Usage) | [Security](Security) | [Development](Development) | [Troubleshooting](Troubleshooting)
---

1. Extract zip project ke web root (misal: htdocs/ci4-auth/)
2. Buat database `ci4_auth`
3. Import tabel `users` dan `login_attempts`
4. Salin `.env.example` menjadi `.env`
5. Sesuaikan konfigurasi database, SMTP, dan reCAPTCHA di `.env`
6. Jalankan server: `php spark serve`
7. Akses login: `http://localhost:8080/auth/login`
