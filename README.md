# ShopeePay Category Fix

Tolong baca dan teruskan aplikasi dari repository GitHub ini:

https://github.com/dianchris213/shopeepay-fixer

dan lakukan perintah ini:

1.Lakukan verifikasi agar picker kategori, Add Transaction (Income/Expense), dan Settings tetap benar-benar kosong saat tidak ada data seed, serta tidak menyuntik kategori bawaan lagi setelah refresh.

2.Tambahkan empty-state yang lebih profesional (ikon, deskripsi singkat, dan tombol CTA ke Settings) untuk saat Manage Categories dan picker kategori tidak memiliki kategori.

3.Implementasikan pencarian, filter berdasarkan wallet/tipe, dan pengurutan yang konsisten di CategoryManagerSheet supaya daftar rapi dan mudah dikelola.

4.Tambahkan dialog konfirmasi dengan undo toast saat menghapus kategori, termasuk pembaruan real-time tanpa flicker pada daftar manager dan picker.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/04fbc7d7-3289-48cd-94fd-08a1d2bc3794).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
