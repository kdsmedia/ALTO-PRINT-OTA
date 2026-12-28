
# Hosting Halaman Legal/Website AltoPrint

## Pilihan yang direkomendasikan: GitHub Pages repo OTA

Repo: `kdsmedia/ALTO-PRINT-OTA` (publik).
URL yang dituju:

- Landing: `https://kdsmedia.github.io/ALTO-PRINT-OTA/legal/index.html`
- Privacy: `https://kdsmedia.github.io/ALTO-PRINT-OTA/legal/privacy-policy.html`

### Langkah

1. Salin seluruh isi folder `10_WEBSITE_PAGES` ke folder `legal/` di repo
   OTA. Pastikan `assets/` ikut tersalin.
2. Jangan menyalin folder signing, keystore, token, atau file source privat.
3. Commit dan push:

```bash
cd ALTO-PRINT-OTA
mkdir -p legal
cp -r "/path/PAKET RILIS APLIKASI/10_WEBSITE_PAGES/." legal/
git add legal
git commit -m "Add AltoPrint legal and website pages"
git push origin main
```

4. Buka GitHub repo → Settings → Pages.
5. Source: Deploy from a branch; Branch: `main`; Folder: `/ (root)`.
6. Simpan, tunggu deployment, lalu buka URL di atas tanpa login.
7. Periksa:
   - privacy-policy.html dapat dibuka,
   - semua link nav bekerja,
   - tidak ada mixed content,
   - halaman tampil di ponsel,
   - URL bukan raw.githubusercontent.com.
8. Masukkan URL privacy ke Play Console dan `07_PLAY_CONSOLE/PRIVACY_POLICY_URL.txt`.

### Jika memakai domain sendiri

Ganti semua canonical/OG/sitemap/robots ke domain final, aktifkan HTTPS,
lalu uji redirect `http` → `https`. Jangan memakai dua URL canonical berbeda.

### Status saat paket dibuat

Halaman sudah dibuat dan siap diunggah, tetapi **belum live** karena push ke
repo OTA ditolak (token/akses tidak tersedia di lingkungan build). Jangan
mengisi URL Play Console sebelum URL benar-benar dapat dibuka. Tidak ada
halaman yang boleh mengaku "live" sebelum deployment berhasil.

### Alternatif Blogger

Halaman HTML bersifat mandiri (CSS inline). Untuk Blogger:
1. Buat halaman baru.
2. Buka mode HTML.
3. Salin isi `<article>...</article>` atau seluruh `<body>` bila tema
   mengizinkan; jangan menyalin `<script>` schema jika tema sudah punya
   schema sendiri.
4. Simpan dan lihat pratinjau di ponsel.
5. Gunakan URL Blogger yang final di Play Console bila memilih jalur ini.
