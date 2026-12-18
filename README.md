# NewChiLa-ChiLo

Proyek pengembangan aplikasi web berbasis **PHP Laravel** dengan pembagian kolaborasi tim untuk 4 anggota (**Frontend**, **Database Architect**, **Backend Core Developer**, dan **DevOps**).

---

## 👥 Pembagian Peran, Penanggung Jawab & Area Folder Kerja

Agar meminimalkan konflik kode (*merge conflict*) dan memperjelas akuntabilitas, setiap anggota tim memiliki tanggung jawab utama serta area folder kerja masing-masing:

### 1. Frontend
- **Penanggung Jawab:** `@username-frontend` *(ganti dengan username GitHub anggota FE)*
- **Tanggung Jawab Utama:** Membangun tampilan antarmuka pengguna (*UI/UX*), *layout*, komponen visual, *styling*, dan integrasi aset *frontend* dengan respons dari API/Blade.
- **Area Folder Kerja:**
  - `resources/views/` — Seluruh template Blade (halaman, *layout*, komponen UI, *partial*).
  - `resources/css/` & `resources/js/` — File CSS (Tailwind/CSS kustom) dan skrip JavaScript/Vite.
  - `public/assets/` (atau `public/images/`, `public/css/`, `public/js/`) — Aset statis publik (gambar, ikon, font).
  - `vite.config.js` — Konfigurasi *bundling* aset frontend.

### 2. Backend — Database Architect
- **Penanggung Jawab:** `@username-db-architect` *(ganti dengan username GitHub anggota DB)*
- **Tanggung Jawab Utama:** Merancang skema basis data, relasi antar tabel, *migration*, *seeder*, *factory*, optimasi *query*/indeks, serta menjaga konsistensi model Eloquent.
- **Area Folder Kerja:**
  - `database/migrations/` — Skema tabel database dan perubahan struktur kolom/indeks.
  - `database/seeders/` & `database/factories/` — Data awal (*master*/*dummy*) untuk pengujian dan pengembangan.
  - `app/Models/` — Model Eloquent, relasi tabel, *accessor*/*mutator*, dan *scope*.

### 3. Backend — Backend Core Developer
- **Penanggung Jawab:** `@username-backend-core` *(ganti dengan username GitHub anggota BE)*
- **Tanggung Jawab Utama:** Mengimplementasikan logika bisnis, *endpoint* REST/web *routes*, *controller*, validasi *request*, autentikasi/otorisasi, *service layer*, dan pengujian fitur/unit.
- **Area Folder Kerja:**
  - `app/Http/Controllers/` — Logika pemrosesan *request* dan *response*.
  - `app/Http/Requests/` & `app/Http/Middleware/` — Validasi input form dan filter akses.
  - `app/Services/` — Logika bisnis kompleks (jika dipisah dari *Controller*).
  - `routes/web.php` & `routes/api.php` — Definisi *routing* halaman maupun *endpoint* API.
  - `tests/Feature/` & `tests/Unit/` — Pengujian otomatis fitur dan unit.

### 4. DevOps
- **Penanggung Jawab:** `@errin-2413020136` *(sesuaikan bila ada perubahan)*
- **Tanggung Jawab Utama:** Mengelola repositori, *branch protection*, otomatisasi CI/CD (GitHub Actions), standar *issue/PR template*, konfigurasi *environment*, dan proses *deployment*.
- **Area Folder Kerja:**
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
2. **Instal dependensi PHP dan JavaScript:**
   ```bash
   composer install
   npm install
3. **Salin file konfigurasi lingkungan (.env) dan buat Application Key:**
   ```bash
   cp .env.example .env
    php artisan key:generate
4. **Konfigurasi database lokal:**
   - Buat database baru di MySQL/phpMyAdmin (contoh: db_chilachilo).
   - Buka file .env dan sesuaikan pengaturan database berikut:
       ```bash
       DB_CONNECTION=mysql
       DB_HOST=127.0.0.1
       DB_PORT=3306
       DB_DATABASE=db_chilachilo
       DB_USERNAME=root
       DB_PASSWORD=
5. **Jalankan migrasi database (dan seeder jika tersedia):**
   ```bash
   php artisan migrate --seed
6. **Jalankan server pengembangan lokal:**
   Buka dua terminal di folder proyek:
   - Terminal 1 (Server Laravel):
     ```bash
     php artisan serve
   - Terminal 2 (Compiler Aset Frontend - Vite):
     ```bash
     npm run dev
7. **Akses aplikasi:**
   Buka browser dan kunjungi http://127.0.0.1:8000.
   
## 🔄 Panduan Update & Upload Kode ke GitHub

Agar kode antar anggota tim tetap sinkron dan terhindar dari konflik (merge conflict), ikuti alur kerja berikut setiap kali mulai dan selesai mengerjakan tugas.

### ⚠️ Aturan Kolaborasi Git (Pencegahan Konflik)
- Dilarang push langsung ke `main`, kerjakan fitur di branch masing-masing (contoh: `feat/auth, feat/dashboard-ui`).
- Jika Frontend membutuhkan variabel/data baru dari Backend, koordinasikan nama variabel terlebih dahulu sebelum mengubah file di `Controllers/`.
- Jika Database Architect mengubah struktur tabel, anggota lain wajib menjalankan `php artisan migrate:fresh --seed` setelah melakukan `git pull`.

1. **Cara Update Kode Terbaru dari GitHub (Sebelum Mulai Kerja)**
   ```bash
   git checkout develop
   git pull origin develop
   composer install
   npm install
   php artisan migrate:fresh --seed
2. **Cara Upload (Push) Hasil Pekerjaan ke GitHub**
   ```bash
   git checkout -b feat/nama-fitur-anda
   git status
   git add .
   git commit -m "feat: deskripsi singkat fitur yang dikerjakan"
   git push -u origin feat/nama-fitur-anda
Lalu buka Pull Request di GitHub dengan target base: develop <- compare: feat/nama-fitur-anda, minta minimal 1 reviewer, dan merge setelah status check hijau.

3. **Format Penulisan Pesan Commit**
   Setiap commit wajib menggunakan format berikut agar riwayat Git rapi, mudah ditelusuri saat code review, dan memudahkan      proses rilis/deployment:
   ```bash
   <tipe>(<cakupan/opsional>): <deskripsi singkat dalam kalimat aktif>
**Daftar Tipe (<tipe>) yang Digunakan Tim**
- `feat`: — Menambahkan fitur atau endpoint baru
- `fix`: — Memperbaiki bug atau error
- `style`: — Perubahan tampilan UI/Blade/CSS/Tailwind tanpa mengubah logika
- `db`: — Perubahan skema database, migration, seeder, atau factory
- `test`: — Menambahkan atau memperbarui unit test / feature test
- `refactor`: — Merapikan atau menyusun ulang kode tanpa menambah fitur maupun memperbaiki bug
- `docs`: — Perubahan dokumentasi seperti` README.md` atau komentar teknis
- `chore`: — Perubahan konfigurasi, `.env.example`, package, atau GitHub Actions/CI-CD
**Contoh Penulisan Commit Berdasarkan Peran Tim**
- Frontend:
  - `style(navbar): rapikan tampilan menu navigasi di layar mobile`
  - `feat(dashboard): buat halaman daftar pesanan dengan Blade dan Tailwind`
- Database Architect:
  - `db(orders): buat migration dan seeder tabel orders`
  - `db(users): tambah relasi hasMany orders pada model User`
- Backend Core Developer:
  - `feat(auth): tambah endpoint login dan register API`
  - `fix(checkout): perbaiki validasi stok saat jumlah pesanan melebihi batas`
  - `test(order): tambah feature test pembuatan pesanan`
- DevOps:
  - `chore(ci): tambahkan workflow laravel-tests pada GitHub Actions`
  - `chore(env): tambahkan variabel MIDTRANS_SERVER_KEY ke .env.example`
  - `docs(readme): lengkapi panduan setup lokal dan format commit`

**Aturan Singkat Penulisan Commit**
- Gunakan huruf kecil pada <tipe> dan awal <deskripsi> (contoh: feat: tambah halaman profil, bukan FEAT: Tambah halaman profil.).
- Tulis deskripsi secara singkat, jelas, dan spesifik (sekitar 50–72 karakter), hindari pesan ambigu seperti update, fix error, atau revisi.
- Kelompokkan commit per perubahan yang logis—pisahkan antara perubahan migration (db:), logika backend (feat:/fix:), dan tampilan frontend (style:/feat:) bila memungkinkan.
