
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

### Status per 28 Desember 2026

Halaman sudah diunggah ke `kdsmedia/ALTO-PRINT-OTA` folder `legal/` dan
GitHub Pages sudah diaktifkan (branch main, root). URL privacy sudah diuji
HTTP 200. Halaman masih dapat diubah dengan commit baru; setelah commit,
tunggu build Pages selesai lalu uji ulang. Jangan mengubah canonical tanpa
memperbarui sitemap/robots/Play Console.

### Alternatif Blogger

Halaman HTML bersifat mandiri (CSS inline). Untuk Blogger:
1. Buat halaman baru.
2. Buka mode HTML.
3. Salin isi `<article>...</article>` atau seluruh `<body>` bila tema
   mengizinkan; jangan menyalin `<script>` schema jika tema sudah punya
   schema sendiri.
4. Simpan dan lihat pratinjau di ponsel.
5. Gunakan URL Blogger yang final di Play Console bila memilih jalur ini.
