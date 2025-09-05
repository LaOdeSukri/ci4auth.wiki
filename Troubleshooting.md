# Troubleshooting
[Home](Home) | [Overview](Overview) | [Installation](Installation) | [Configuration](Configuration) | [Database Schema](DatabaseSchema) | [Usage](Usage) | [Security](Security) | [Development](Development) | [Troubleshooting](Troubleshooting)
---

1. **Error koneksi database** → cek `.env` database
2. **OTP tidak dikirim** → cek SMTP config
3. **Brute-force lockout** → tunggu sesuai `AUTH_BRUTE_LOCK_TIME`
4. **CSRF token error** → pastikan form memanggil `csrf_field()`
5. **Login gagal berulang** → pastikan password sesuai hash dan OTP valid
