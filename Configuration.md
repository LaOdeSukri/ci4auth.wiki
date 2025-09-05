# Configuration
[Home](Home) | [Overview](Overview) | [Installation](Installation) | [Configuration](Configuration) | [Database Schema](DatabaseSchema) | [Usage](Usage) | [Security](Security) | [Development](Development) | [Troubleshooting](Troubleshooting)
---

Sesuaikan `.env` di root project:

```ini
app.baseURL = 'http://localhost:8080/'

# Database
database.default.hostname = localhost
database.default.database = ci4_auth
database.default.username = root
database.default.password =
database.default.DBDriver = MySQLi

# Encryption
encryption.key = base64:YOUR_GENERATED_KEY_HERE

# Session
sessionDriver = CodeIgniter\Session\Handlers\FileHandler
sessionCookieName = ci4_auth_session
sessionExpiration = 7200
sessionSavePath = writable/sessions
sessionTimeToUpdate = 300
sessionRegenerateDestroy = true

# Auth
AUTH_OTP_EXPIRE=600
AUTH_OTP_LENGTH=8
AUTH_BRUTE_MAX_ATTEMPTS=5
AUTH_BRUTE_LOCK_TIME=900
AUTH_PASSWORD_MIN_LENGTH=8

# Email SMTP OTP
EMAIL_PROTOCOL=smtp
EMAIL_SMTP_HOST=smtp.gmail.com
EMAIL_SMTP_USER=your_email@gmail.com
EMAIL_SMTP_PASS=your_email_password
EMAIL_SMTP_PORT=587
EMAIL_FROM=your_email@gmail.com
EMAIL_FROM_NAME="CI4 Auth System"

# Google reCAPTCHA v2
RECAPTCHA_SITE_KEY=your_site_key
RECAPTCHA_SECRET_KEY=your_secret_key
```
