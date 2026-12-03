# HIMATKN — Website Himpunan Mahasiswa Teknik Nuklir

Kode sumber situs [www.himatknuklir.web.id](https://www.himatknuklir.web.id): halaman publik untuk profil himpunan, program kerja, publikasi, dan struktur kepengurusan, ditambah panel admin untuk mengelola semua isinya.

- **Frontend:** Next.js 16, React 19, Tailwind CSS v4, TypeScript
- **Backend:** FastAPI (Python 3.13), SQLAlchemy, Alembic
- **Database:** TiDB (kompatibel MySQL)
- **Hosting:** Vercel (frontend dan backend sebagai dua project terpisah)

## Fitur

**Halaman publik**

| Halaman | Isi |
|---|---|
| `/` | Beranda: hero, tentang, program kerja, publikasi terbaru, kepengurusan |
| `/program`, `/program/[slug]` | Daftar dan detail program kerja (filter status, pencarian) |
| `/publikasi`, `/publikasi/[slug]` | Daftar dan detail publikasi (pencarian, galeri foto) |
| `/struktur` | Susunan kepengurusan per divisi |
| `/dokumen` | Tautan dokumen resmi dan Bank Soal (Google Drive) |

**Panel admin** (`/login` → `/admin/...`)

| Menu | Isi |
|---|---|
| Dashboard | Ringkasan jumlah konten |
| Publikasi | Tulis/ubah publikasi (Markdown), tag, galeri foto, status draft/terbit/arsip |
| Program Kerja | Kelola program kerja per periode dan divisi |
| Struktur | Periode kepengurusan, divisi (urutan ↑↓), jabatan, anggota |
| Administrator | Akun admin dan izin per akun (khusus superadmin) |
| Akun Saya | Profil dan ganti kata sandi |
| Log Aktivitas | Catatan perubahan data dan login admin |
| Pengaturan Situs | Teks, kontak, tautan, dan gambar yang tampil di situs publik |

Setiap menu dijaga izin (`news.view`, `programs.manage`, dan seterusnya). Akun superadmin (maksimal 2) memiliki semua izin.

## Arsitektur

```
Browser
  │
  ▼
Frontend — Next.js di Vercel (region hnd1 / Tokyo)
  │   Halaman publik dirender di server; halaman admin di browser.
  ▼
Backend — FastAPI di Vercel (region hnd1)  /api/v1/...
  ├── TiDB Serverless (ap-northeast-1)   data utama
  ├── Upstash Redis                      rate limit
  └── Vercel Blob                        gambar (publikasi, anggota, hero)
```

- Login admin memakai cookie sesi `httpOnly` + token CSRF untuk setiap permintaan yang mengubah data.
- Semua waktu disimpan dalam UTC; frontend menampilkannya dalam WIB.
- Gambar yang diunggah dikonversi ulang ke JPEG dan disajikan lewat `/api/v1/media/images/...`.

## Struktur repo

```
.
├── Backend/            FastAPI: app/ (core, models, routers, services, ...), alembic/, tests/
├── frontend/           Next.js: app/ (route), features/ (per domain), components/, lib/
├── Design/             Prototipe HTML statis (acuan tampilan publik dan admin/)
├── docs/               Catatan arsitektur, konvensi, dan riwayat pengerjaan
└── README.md
```

Dokumentasi lebih rinci:
- [`Backend/README.md`](Backend/README.md): daftar endpoint, penyimpanan, seed, keamanan, pengujian.
- [`frontend/STRUCTURE.md`](frontend/STRUCTURE.md): pembagian folder frontend.
- [`Design/README.md`](Design/README.md) dan [`Design/admin/README.md`](Design/admin/README.md): prototipe desain.

## Menjalankan di komputer sendiri

Butuh **Python 3.13** dan **Node.js 20.9 atau lebih baru** (disarankan 22). Contoh perintah memakai PowerShell (Windows).

### 1. Backend

```powershell
cd Backend
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Isi `.env` minimal seperti ini. Untuk lokal cukup SQLite, tidak perlu TiDB:

```env
APP_ENV=development
DATABASE_URL=sqlite:///./local.db
JWT_SECRET_KEY=isi-dengan-teks-acak-minimal-32-karakter
CORS_ORIGINS=["http://localhost:3000"]
STORAGE_BACKEND=local
ADMIN_DEFAULT_USERNAME=admin
ADMIN_DEFAULT_PASSWORD=kata-sandi-lokal-minimal-12-karakter
```

Lalu buat tabel, akun admin awal, dan jalankan server:

```powershell
alembic upgrade head
python -m app.seed
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Cek: `http://localhost:8000/api/v1/health` harus membalas `{"status":"ok","database":"ok"}`. Dokumentasi API (Swagger) ada di `http://localhost:8000/docs` (hanya aktif di luar production).

### 2. Frontend

```powershell
cd frontend
npm install
Set-Content .env.local "NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1"
npm run dev
```

Buka `http://localhost:3000`. Panel admin: `http://localhost:3000/login`, masuk dengan akun dari langkah seed.

## Pengujian

```powershell
# Backend (dari folder Backend, venv aktif)
python -m pytest -q

# Frontend (dari folder frontend)
npx tsc --noEmit
npm run lint
npm run build
```

Jalankan semuanya sebelum membuka PR; build yang gagal di Vercel membuat preview tidak bisa dicek.

## Deploy

- Dua project Vercel: satu untuk `frontend/`, satu untuk `Backend/` (entry `Backend/api/index.py`). Keduanya memakai region **hnd1** agar dekat dengan TiDB.
- **Setiap merge ke `main` langsung tampil di situs resmi.** Setiap PR mendapat preview deployment; cek preview dulu sebelum merge.
- Domain: `himatknuklir.web.id` dialihkan permanen (308) ke `www.himatknuklir.web.id`.
- Migrasi database (`alembic upgrade head`) ke production hanya dijalankan saat rilis yang memang mengubah skema.

**Environment variable** (isi di Vercel → Settings → Environment Variables, jangan di repo):

| Project | Variabel |
|---|---|
| Frontend | `NEXT_PUBLIC_API_URL` |
| Backend | `APP_ENV=production`, `DATABASE_URL`, `JWT_SECRET_KEY`, `CORS_ORIGINS`, `CLIENT_IP_SOURCE=vercel`, `RATE_LIMIT_BACKEND=redis`, `REDIS_URL`, `STORAGE_BACKEND=vercel_blob`, `BLOB_READ_WRITE_TOKEN`, `BLOB_PUBLIC_BASE_URL` |

Daftar lengkap dan penjelasan setiap variabel ada di `Backend/.env.example`.

## Alur kerja Git

1. Kerjakan di branch `feat/admin-ui-foundation` (atau branch fitur lain), bukan langsung di `main`.
2. Tambahkan file satu per satu (`git add <path>`), cek `git status` sebelum commit. Hindari `git add .`.
3. Buka PR ke `main`, tunggu preview Vercel berhasil, cek tampilannya.
4. Merge dengan **Create a merge commit**, dan jangan hapus branch-nya.

## Hal penting

- **Repo ini publik.** Jangan commit `.env`, dump database (`.sql`), atau file berisi data pribadi anggota. `.gitignore` sudah mengecualikan `.env`.
- **Jangan hapus `frontend/public/googlec7a70e594e8e62fe.html`.** File itu verifikasi kepemilikan Google Search Console.
- **Storage gambar:** Vercel Blob gratis sampai 1 GB; Vercel mengirim email saat mendekati batas. Bila perlu pindah ke Cloudflare R2, salin semua file dengan nama yang sama sebelum mengganti `STORAGE_BACKEND=s3`, supaya foto lama tidak rusak.
- Aktifkan 2FA pada akun GitHub dan Vercel yang memegang repo dan project ini.