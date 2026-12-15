# PPTQ Al Ihsan Terpadu - REPO BARU BERSIH

Repo ini bersih, isinya cuma 6 file. Jangan upload file lain (jangan OneSignalSDKWorker, capacitor, workflows).

## File
- index.html, style.css, app.js, config.js, supabase.sql, README.md

## Cara buat repo baru (di HP)
1. GitHub > + (kanan atas) > New repository
2. Repository name: Al-Ihsan-Baru (atau Al-Ihsan-Terpadu-Baru)
3. Public, centang Add README, Create repository
4. Di dalam repo baru > Add file > Upload files > upload 6 file dari ZIP ini
5. Commit
6. Settings > Pages > Branch: main, Folder: / (root) > Save
7. Tunggu 1-2 menit, buka link: https://pptqalihsanklaten-ui.github.io/Al-Ihsan-Baru/
8. Buka config.js di repo baru, isi SUPABASE_ANON_KEY dengan key sb_publishable_... full, Save
9. Buka link baru itu, Masuk Sebagai ADMIN, CEK KONEKSI, harusnya HTTP 200 + Santri 4

## Kalau mau bikin APK Niotron dari repo baru
Ganti HomeUrl WebViewer di Niotron jadi link baru di atas (yang /Al-Ihsan-Baru/), bukan yang lama.
