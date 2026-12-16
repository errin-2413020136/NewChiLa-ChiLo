# NewChiLa-ChiLo

Proyek pengembangan aplikasi web berbasis **PHP Laravel** dengan pembagian kolaborasi tim untuk 4 anggota (1 Frontend, 2 Backend, dan 1 DevOps).

---

## 👥 Pembagian Peran & Area Folder Kerja

Agar meminimalkan konflik kode (*merge conflict*), setiap anggota tim berfokus pada direktorinya masing-masing sesuai peran berikut:

### 1. Frontend (1 Orang)
Fokus pada tampilan antarmuka pengguna (*UI/UX*), *layout*, komponen visual, dan aset *styling*/interaktivitas:
- `resources/views/` — Seluruh template Blade (halaman, *layout*, komponen UI, *partial*).
- `resources/css/` & `resources/js/` — File CSS (Tailwind/CSS kustom) dan skrip JavaScript/Vite.
- `public/assets/` (atau `public/images/`, `public/css/`, `public/js/`) — Aset statis publik (gambar, ikon, font).
- `vite.config.js` — Konfigurasi *bundling* aset frontend.

### 2. Backend 1 & Backend 2 (2 Orang)
Fokus pada logika bisnis, struktur basis data, *endpoint*, validasi, dan pengujian sistem:
- `app/Http/Controllers/` — Logika pemrosesan *request* dan *response*.
- `app/Models/` — Model Eloquent dan relasi antar tabel.
- `app/Http/Requests/` & `app/Http/Middleware/` — Validasi input form dan filter akses.
- `app/Services/` — Logika bisnis kompleks (jika dipisah dari *Controller*).
- `routes/web.php` & `routes/api.php` — Definisi *routing* halaman maupun *endpoint* API.
- `database/migrations/`, `database/seeders/`, `database/factories/` — Skema tabel database dan data awal (*dummy*/*master*).
- `tests/Feature/` & `tests/Unit/` — Pengujian otomatis fitur dan unit.

### 3. DevOps (1 Orang)
Fokus pada konfigurasi repositori, otomatisasi CI/CD, lingkungan *server*, dan *deployment*:
- `.github/workflows/` — Konfigurasi GitHub Actions untuk *automated testing* dan *deployment*.
- `.github/ISSUE_TEMPLATE/` & `.github/pull_request_template.md` — Template standar kolaborasi tim.
- `.env.example` & `.gitignore` — Template variabel lingkungan dan aturan pengecualian file Git.
- `config/` & `docker/` *(jika menggunakan Docker)* — Konfigurasi aplikasi dan infrastruktur *deployment*.

---

## 💻 Cara Menjalankan Proyek di Lokal (Local Setup)

### Prasyarat Sistem
Pastikan perangkat lokal Anda sudah terpasang:
- **PHP** (versi sesuai `composer.json`, dengan ekstensi `mbstring`, `openssl`, `pdo`, `pdo_mysql`, `xml`, `ctype`, `json`, `fileinfo`, `curl`, `zip` aktif)
- **Composer**
- **Node.js & npm** (untuk mengelola aset frontend Vite)
- **MySQL / MariaDB** (misalnya melalui XAMPP, Laragon, atau instalasi mandiri)
- **Git**

### Langkah Instalasi

1. **Clone repositori dan pindah ke branch `develop`:**
   ```bash
   git clone [https://github.com/errin-2413020136/NewChiLa-ChiLo.git](https://github.com/errin-2413020136/NewChiLa-ChiLo.git)
   cd NewChiLa-ChiLo
   git checkout develop
