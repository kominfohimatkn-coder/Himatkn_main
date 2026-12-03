# HIMATKN — Frontend

Next.js 16 (App Router) + React 19 + Tailwind CSS v4. Cara menjalankan seluruh proyek ada di [README utama](../README.md).

## Menjalankan

```powershell
npm install
Set-Content .env.local "NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1"
npm run dev
```

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Server pengembangan di `http://localhost:3000` |
| `npm run build` | Build production (jalankan sebelum PR) |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Cek tipe TypeScript |

Satu-satunya environment variable: `NEXT_PUBLIC_API_URL`, alamat backend sampai `/api/v1`.

## Struktur

```
app/
  (public)/        halaman publik: beranda, program, publikasi, struktur, dokumen
  (private)/       login dan panel admin (/admin/...)
features/          kode per domain: news, programs, organization, accounts, activity, settings, ...
components/
  ui/              komponen dasar (Button, SelectMenu, FormField, ...)
  admin/shell/     sidebar, topbar, daftar menu admin
  admin/shared/    komponen admin bersama (PageHead, Card, DataTable, ListControls, dialog, toast)
  public/          komponen publik bersama (header, footer, gambar, pencarian)
lib/               klien API, format tanggal, Markdown, utilitas
public/            aset statis (termasuk file verifikasi Google, jangan dihapus)
```

Rincian lengkap: [`STRUCTURE.md`](STRUCTURE.md).

## Konvensi

- **Styling:** hanya utility Tailwind v4. `app/globals.css` hanya berisi token warna/font (`@theme`) dan gaya dasar.
- **Data publik** diambil di server (`features/*/public-api.ts`); **data admin** diambil di browser lewat `lib/api/client.ts` (cookie sesi + token CSRF otomatis).
- **Izin:** bungkus halaman admin dengan `RequirePermission`, sembunyikan tombol dengan `Can`. Menu baru di sidebar harus didaftarkan di `implementedAdminRoutes` (`components/admin/shell/admin-navigation.tsx`).
- **Daftar admin:** tabel di desktop, `MobileList`/`MobileRow` di ponsel; hapus data ada di "Zona berbahaya" dalam form.
- **Dropdown:** selalu `SelectMenu` (`size="md"` di form, `SelectSm` untuk filter).
- Tampilan mengikuti prototipe di `../Design/` (publik) dan `../Design/admin/` (admin).