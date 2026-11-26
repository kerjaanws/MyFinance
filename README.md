# MyFinance (PWA)

Catatan keuangan pribadi & keluarga. Data tersimpan di Supabase, tetap bisa dipakai offline.

## Isi folder
- `index.html` — aplikasi
- `manifest.webmanifest`, `sw.js`, `icons/` — PWA (install ke layar utama, offline)
- `.nojekyll` — agar GitHub Pages menyajikan file apa adanya

## Deploy ke GitHub Pages
1. Buat repo baru (public), upload SEMUA isi folder ini (termasuk folder `icons` dan file `.nojekyll`).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Buka `https://USERNAME.github.io/NAMA-REPO/`.

## Wajib setelah deploy (Supabase Dashboard → Authentication → URL Configuration)
- **Site URL**: isi dengan alamat GitHub Pages di atas (dipakai link konfirmasi email).
- Setelah akun Anda & pasangan sudah dibuat, matikan pendaftaran baru:
  Authentication → Sign In / Providers → *Allow new users to sign up* = off.

## Pasang di HP
- **iPhone (Safari)**: Bagikan → Tambah ke Layar Utama.
- **Android (Chrome / Samsung Internet)**: tombol "Pasang Sekarang" di Home, atau menu ⋮ → Instal aplikasi.

## Update aplikasi
Setiap mengubah `index.html`/ikon, naikkan `VERSION` di `sw.js` (mis. `myfinance-v1.0.1`) agar HP mengambil versi baru.
