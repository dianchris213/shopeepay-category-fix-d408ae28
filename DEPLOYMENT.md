# Deployment produksi — C2H KEUANGAN

## 1. Variabel environment

Frontend (di-bundle ke browser, aman bersifat publik):

| Variabel                        | Keterangan                                |
| ------------------------------- | ----------------------------------------- |
| `VITE_SUPABASE_URL`             | URL project backend                       |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Kunci publik (anon/publishable)           |
| `VITE_SUPABASE_PROJECT_ID`      | ID project, dipakai util internal         |

Server (hanya dibaca di dalam server function / server route, tidak pernah dikirim ke browser):

| Variabel                    | Keterangan                                        |
| --------------------------- | ------------------------------------------------- |
| `SUPABASE_URL`              | URL project untuk sisi server                      |
| `SUPABASE_PUBLISHABLE_KEY`  | Kunci publik untuk klien server (RLS tetap aktif)  |
| `SUPABASE_SERVICE_ROLE_KEY` | Hanya untuk operasi admin (hapus akun)             |
| `LOVABLE_API_KEY`           | Gateway (AI/konektor), disediakan otomatis         |
| `TELEGRAM_API_KEY`          | Opsional, hanya jika webhook Telegram dipakai      |

Semua nilai di atas sudah tersedia otomatis di lingkungan produksi Lovable Cloud —
tidak perlu file `.env` yang di-commit. Rahasia baru ditambahkan lewat pengaturan
rahasia project, bukan lewat repo.

Aturan yang wajib dijaga saat menambah kode:

- `process.env.*` hanya dibaca **di dalam** handler (`createServerFn().handler`
  atau handler server route), tidak di module scope.
- Browser hanya boleh memakai `import.meta.env.VITE_*`.
- `SUPABASE_SERVICE_ROLE_KEY` tidak boleh diimpor dari komponen/route module scope.

## 2. Perintah rilis

```bash
npm run test        # 204 unit test
npm run build       # build produksi (client + worker SSR)
```

Build menghasilkan `dist/client` (aset statis) dan `dist/server` (worker SSR).
Rilis dilakukan lewat tombol **Publish** di Lovable; perubahan backend
(migrasi database, server function) aktif langsung, perubahan frontend aktif
setelah publish.

## 3. Checklist sebelum rilis

- [ ] `npm run test` dan `npm run build` hijau
- [ ] RLS aktif di semua tabel `public` dan kebijakan menyaring `auth.uid()`
- [ ] Login email + Google berfungsi di preview
- [ ] Metadata `head()` tiap route sudah spesifik (judul, deskripsi, OG)
- [ ] Audit kategori dan aturan wajib kategori tercatat (Pengaturan → Audit kategori)

## 4. Setelah rilis

- Domain kustom dihubungkan dari Project settings → Domains.
- Log runtime server function bisa dibaca dari panel backend untuk memantau
  penolakan aturan kategori (`[tx-guard] rejected submit`).
