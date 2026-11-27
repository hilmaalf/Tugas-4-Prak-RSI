TUGAS 4 - Frontend React & Integrasi Backend

---------------------------------------------------------------------------------------------------------------------------------------------------------------

# Review Kantin

Aplikasi web untuk menelusuri warung di kantin, membaca ulasannya, dan mengelola data sesuai role pengguna. Frontend dibuat dengan React dan terhubung ke REST API Express, sedangkan datanya disimpan di SQL Server.

## Teknologi

- Frontend: React 18, TypeScript, Vite, React Router, serta Axios.
- Backend: Node.js, Express 5, TypeScript, Drizzle ORM, Zod, JWT, dan Swagger UI.
- Database: Microsoft SQL Server.
- Integrasi: komunikasi lewat REST API menggunakan Axios. Pada endpoint yang butuh login, token JWT dikirim di header dengan skema `Bearer`.

## Prasyarat

- Node.js dan npm sudah terpasang.
- Microsoft SQL Server yang bisa diakses dari komputer yang dipakai untuk mengembangkan.
- Database `review_kantin` lengkap dengan tabel-tabelnya. Project ini tidak membuat schema dan tidak menjalankan migrasi sendiri, jadi database perlu disiapkan lebih dulu mengikuti database praktikum yang dipakai.

## Instalasi

Jalankan perintah berikut di folder utama `integrasi-frontend-backend`:

```cmd
npm install
npm --prefix backend install
npm --prefix frontend install
```

## Konfigurasi Environment

Salin template environment menjadi file lokal:

```cmd
copy backend\.env.example backend\.env
copy frontend\.env.example frontend\.env
```

Isi `backend/.env` menyesuaikan SQL Server di komputer masing-masing:

| Variabel | Keterangan | Default template |
|---|---|---|
| `PORT` | Port yang dipakai backend | `3001` |
| `CORS_ORIGIN` | Origin frontend yang boleh mengakses backend | `http://localhost:5173` |
| `DB_SERVER` | Alamat host SQL Server | `localhost` |
| `DB_PORT` | Port SQL Server | `1433` |
| `DB_USER` | Login SQL Server yang dipakai aplikasi | `praktikum_user` |
| `DB_PASSWORD` | Password untuk login SQL Server | Diisi sesuai pengaturan lokal |
| `DB_NAME` | Nama database aplikasi | `review_kantin` |
| `DB_ENCRYPT` | Mengaktifkan enkripsi pada koneksi | `false` |
| `DB_TRUST_SERVER_CERTIFICATE` | Mempercayai sertifikat server lokal | `true` |
| `JWT_SECRET` | Kunci untuk menandatangani JWT, minimal 32 karakter | Harus diisi sendiri |
| `JWT_EXPIRES_IN` | Lama token berlaku | `1d` |
| `BCRYPT_SALT_ROUNDS` | Tingkat cost untuk hash password | `10` |

Pastikan login SQL Server punya hak akses ke database `review_kantin`. Password dan JWT secret contoh tidak boleh dipakai untuk deployment, dan file `.env` jangan di-commit.

Isi `frontend/.env` dengan:

```env
VITE_API_BASE_URL=http://localhost:3001/api/v1
```

Kalau port backend atau frontend berubah, ubah juga `VITE_API_BASE_URL` dan `CORS_ORIGIN`. Untuk frontend, port `5173` sudah dikunci di konfigurasi Vite.

## Menjalankan Aplikasi

Dari folder utama, backend dan frontend bisa dinyalakan sekaligus dengan:

```cmd
npm run dev
```

- Frontend: <http://localhost:5173>
- Backend: <http://localhost:3001>
- Dokumentasi API (Swagger): <http://localhost:3001/docs>
- Cek koneksi backend ke database: <http://localhost:3001/health>

Kalau ingin menjalankannya terpisah, buka dua terminal lalu jalankan perintah berikut dari folder utama:

```cmd
npm run dev:backend
```

```cmd
npm run dev:frontend
```

## Build dan Pemeriksaan

```cmd
npm run build
```

Perintah ini memeriksa tipe pada backend (typecheck) dan membuat build produksi untuk frontend.

## Autentikasi

- Login memakai endpoint `POST /api/v1/auth/login`.
- Pendaftaran akun memakai endpoint `POST /api/v1/auth/register`.
- Akun yang dibuat lewat aplikasi otomatis berperan sebagai `customer`. Akun `owner` dan `admin` harus disiapkan langsung di database agar fitur sesuai role bisa diuji.
- Untuk mencoba endpoint yang dilindungi di Swagger, login dulu, salin `data.token`, klik **Authorize**, lalu isi dengan `Bearer <token>`.
