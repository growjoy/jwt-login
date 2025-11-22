# JWT Login – Laravel 12

Project ini adalah implementasi **JWT Authentication** pada Laravel 12 menggunakan package:

```
PHPOpenSourceSaver/jwt-auth
```

Fitur yang tersedia:

* Register user
* Login user + generate JWT token
* Logout (invalidate token)
* Get user (me)
* Refresh token

---

## 🚀 Instalasi Project

### 1. Clone atau download project

```
git clone https://github.com/username/jwt-login.git
```

### 2. Masuk ke folder project

```
cd jwt-login
```

### 3. Install dependency Laravel

```
composer install
```

### 4. Copy file environment

```
cp .env.example .env
```

### 5. Generate key Laravel

```
php artisan key:generate
```

### 6. Setting koneksi database di file `.env`

Contoh:

```
DB_DATABASE=jwtlogin
DB_USERNAME=root
DB_PASSWORD=
```

### 7. Jalankan migration

```
php artisan migrate
```

### 8. Install JWT Auth

```
composer require phpopensourcesaver/jwt-auth
```

### 9. Publish konfigurasi JWT

```
php artisan vendor:publish --provider="PHPOpenSourceSaver\JWTAuth\Providers\LaravelServiceProvider"
```

### 10. Generate JWT Secret

```
php artisan jwt:secret
```

---

## 🔥 Route API

Semua route berada dalam `routes/api.php`.

| Method | Endpoint      | Keterangan         |
| ------ | ------------- | ------------------ |
| POST   | /api/register | Register user      |
| POST   | /api/login    | Login user + token |

---

## 📌 Cara Testing Menggunakan Postman

Berikut step-by-step melakukan **Register** dan **Login** menggunakan Postman.

---

# 1️⃣ Testing Register

### **Method: POST**

```
http://localhost:8000/api/register
```

### **Body (JSON):**

```
{
  "name": "User Baru",
  "email": "user@gmail.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

### **Expected Response:**

```
{
  "success": true,
  "message": "Registrasi berhasil",
  "user": {
    "id": 1,
    "name": "User Baru",
    "email": "user@gmail.com"
  }
}
```

---

# 2️⃣ Testing Login

### **Method: POST**

```
http://localhost:8000/api/login
```

### **Body (JSON):**

```
{
  "email": "user@gmail.com",
  "password": "password123"
}
```

### **Expected Response:**

```
{
  "success": true,
  "message": "Login berhasil",
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOi...",
  "token_type": "bearer"
}
```

→ Copy token tersebut untuk dipakai pada endpoint lain yang membutuhkan authorization.

---

## ✔ Tips Postman

* Gunakan **Content-Type: application/json**
* Jika response `Unauthorized`, pastikan token benar dan belum expire
* Jika ada error “Route [login] not defined”, pastikan isi `Handler.php` sudah diperbarui untuk API JWT.

---


