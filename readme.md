# Praktikum Interoperabilitas – Implementasi RBAC dengan JWT

Disusun Oleh:\
Dino Febiyan (362458302043)\
2D Teknologi Rekayasa Perangkat Lunak

---

## 1. Latar Belakang

Pada modul ini, saya mempelajari bagaimana mengembangkan sistem keamanan API yang tidak hanya mampu mengenali identitas pengguna (autentikasi), tetapi juga dapat mengatur apa saja yang boleh dilakukan oleh setiap pengguna (otorisasi).

Pada modul sebelumnya, saya sudah berhasil membuat sistem login menggunakan JWT. Namun, saya menyadari bahwa seluruh pengguna yang login memiliki kemampuan yang sama, termasuk melakukan tindakan sensitif seperti menghapus film atau mengubah data sutradara. Hal ini tentu tidak aman dan berpotensi menimbulkan masalah pada keamanan aplikasi.

Karena itu, pada praktikum ini saya mengimplementasikan **Role-Based Access Control (RBAC)**, di mana setiap pengguna memiliki peran tertentu seperti `admin` atau `user`. Peran inilah yang menentukan operasi apa saja yang boleh dilakukan oleh pengguna tersebut.

---

## 2. Tujuan Praktikum

Setelah menyelesaikan praktikum ini, saya berharap mampu:

- Menjelaskan perbedaan antara autentikasi dan otorisasi.
- Memahami konsep RBAC dan bagaimana penerapannya pada API.
- Menambahkan kolom `role` pada basis data SQLite.
- Menambahkan peran ke dalam token JWT saat login.
- Membuat middleware autorisasi yang memeriksa apakah pengguna memiliki peran yang sesuai.
- Menerapkan perlindungan berlapis pada rute API (autentikasi + autorisasi).

---

# 3. Landasan Teori

## 3.1 Autentikasi vs Autorisasi

Saya memahami bahwa autentikasi menjawab pertanyaan _"Siapa saya?"_, sedangkan otorisasi menjawab pertanyaan _"Apa yang boleh saya lakukan?"_.
Meskipun saya sudah memiliki autentikasi dengan JWT, tanpa otorisasi pengguna biasa dapat melakukan tindakan admin, sehingga saya perlu menambahkan lapisan keamanan baru agar API menjadi aman.

---

## 3.2 Model RBAC (Role-Based Access Control)

RBAC bekerja dengan beberapa konsep:

- **Permission** → aksi spesifik (misal: delete movie)
- **Role** → gabungan dari beberapa permission
- **User** → pemilik role

Dalam proyek ini saya menggunakan dua peran utama:

- `admin`
- `user`

Peran `admin` dapat melakukan operasi sensitif seperti PUT dan DELETE, sedangkan `user` hanya dapat mengakses endpoint non-privilege.

---

## 3.3 Menyimpan Peran di JWT

Saya menyertakan informasi peran pengguna ke dalam payload JWT saat login. Hal ini bertujuan agar API bisa langsung mengetahui peran pengguna tanpa perlu query ulang ke database setiap kali request diterima.

Contoh payload:

```json
{
  "user": {
    "id": 1,
    "username": "dino",
    "role": "admin"
  },
  "iat": 12345678,
  "exp": 12349999
}
```

---

## 3.4 Middleware Berlapis

Saya membuat dua middleware penting dalam proses keamanan:

1. **authenticateToken()** — memeriksa apakah token valid
2. **authorizeRole('role')** — memastikan peran yang mengakses endpoint sesuai

Alurnya:

- Token dicek → payload ditaruh ke `req.user`
- Middleware role mengecek peran → jika sesuai, lanjut ke route handler

---

# 4. Sesi Praktikum

## 4.1 Langkah 1: Memodifikasi Skema Basis Data

Saya menambahkan kolom `role` pada tabel `users` agar setiap pengguna memiliki informasi peran.

File: `database.js`

```javascript
db.run(`CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'user'
  )`);
```

Saya juga menghapus database lama agar skema baru bisa dibuat otomatis.

---

## 4.2 Langkah 2: Memperbarui Endpoint Registrasi

Saya memperbarui endpoint `POST /auth/register` agar pengguna otomatis memiliki peran `user`.

File: `server.js`

```javascript
const sql = "INSERT INTO users (username, password, role) VALUES (?, ?, ?)";
const params = [username.toLowerCase(), hashedPassword, "user"];
```

Untuk kebutuhan pengujian, saya juga membuat endpoint khusus untuk membuat akun admin:

```javascript
  app.post('/auth/register-admin', ...)
```

---

## 4.3 Langkah 3: Menyertakan Role dalam Token JWT

Saya menambahkan informasi role ke dalam payload token ketika pengguna login.

File: `server.js`

```javascript
const payload = {
  user: {
    id: user.id,
    username: user.username,
    role: user.role,
  },
};
```

Dengan cara ini, API dapat mengetahui level akses pengguna hanya dengan membaca token.

---

## 4.4 Langkah 4: Membuat Middleware Autorisasi

Saya membuat dua middleware di file `middleware/auth.js`.

File: `middleware/auth.js`

```javascript
function authenticateToken(req, res, next) {
  const authHeader = req.headers["authorization"];
  const token = authHeader && authHeader.split(" ")[1];

  if (!token) return res.status(401).json({ error: "Token tidak ditemukan" });

  jwt.verify(token, JWT_SECRET, (err, decoded) => {
    if (err) return res.status(403).json({ error: "Token tidak valid" });
    req.user = decoded.user;
    next();
  });
}

function authorizeRole(role) {
  return (req, res, next) => {
    if (req.user && req.user.role === role) {
      next();
    } else {
      return res
        .status(403)
        .json({ error: "Akses Dilarang: Peran tidak memadai" });
    }
  };
}
```

---

## 4.5 Langkah 5: Menerapkan Perlindungan pada Rute

Saya menerapkan kedua middleware tersebut pada rute sensitif:

File: `server.js`

```javascript
app.put("/movies/:id", [authenticateToken, authorizeRole("admin")], handler);
app.delete("/movies/:id", [authenticateToken, authorizeRole("admin")], handler);
```

Rute POST hanya perlu autentikasi, sedangkan rute GET tetap terbuka untuk publik.

---

# 5. Hasil Akhir

Dari seluruh proses praktikum, saya berhasil:

- Menambahkan dan mengelola peran `user` dan `admin` di database.
- Menyertakan peran pengguna dalam JWT secara aman.
- Membuat middleware autentikasi dan autorisasi.
- Mengamankan endpoint sensitif seperti PUT dan DELETE agar hanya admin yang bisa mengaksesnya.

Pengujian dengan Postman:

- Login dengan `user` → DELETE gagal (403 Forbidden)
  ![user delete](image.png)
- Login dengan `admin` → DELETE berhasil
  ![admin delete](image-1.png)
  Semua fungsi berjalan sesuai modul.

---

# 6. Pengerjaan Tugas Praktikum (Bab 3)

## 6.1 Tujuan Tugas

Pada bagian tugas, saya diminta untuk menerapkan middleware autentikasi dan autorisasi pada endpoint `/directors`, dengan aturan sebagai berikut:

- GET → terbuka untuk semua pengguna (tanpa token)
- POST → hanya pengguna yang sudah login (role apa pun)
- PUT dan DELETE → hanya pengguna dengan role `admin`

## 6.2 Implementasi Tugas

Saya menerapkan aturan keamanan tersebut di file `server.js` sebagai berikut:

```javascript
// Endpoint GET: publik
app.get("/directors", handler);
app.get("/directors/:id", handler);

// Endpoint POST: hanya pengguna yang login
app.post("/directors", authenticateToken, handler);

// Endpoint PUT dan DELETE: hanya admin
app.put("/directors/:id", [authenticateToken, authorizeRole("admin")], handler);
app.delete(
  "/directors/:id",
  [authenticateToken, authorizeRole("admin")],
  handler
);
```

Dengan konfigurasi ini, saya memastikan bahwa pengguna biasa tidak bisa mengubah atau menghapus data sutradara.

## 6.3 Pengujian Tugas

Saya melakukan tiga pengujian penting menggunakan Postman:

1. **Tanpa login** → GET _berhasil_, POST/PUT/DELETE _gagal_
   ![get](image-2.png)
2. **Login sebagai user** → hanya POST _berhasil_, PUT/DELETE _403 Forbidden_
   ![user delete directors](image-3.png)
3. **Login sebagai admin** → semua operasi berhasil
   ![admin delete](image-4.png)
   Pengujian ini menunjukkan bahwa middleware saya bekerja sesuai dengan skenario modul.

---

# 7. Kesimpulan

Melalui praktikum ini, saya memahami bahwa autentikasi saja tidak cukup untuk mengamankan API. RBAC memberikan kendali penuh terhadap hak akses pengguna sehingga API dapat bekerja secara aman dan terstruktur.

Saya menambahkan kolom role ke database, menyertakan role pada payload JWT, membuat middleware autorisasi, dan mengamankan endpoint sesuai peran pengguna. Sistem ini memastikan bahwa hanya admin yang dapat melakukan tindakan kritis.

Dengan demikian, saya berhasil membangun API yang memiliki sistem keamanan berlapis dan siap digunakan dalam lingkungan produksi.

---
