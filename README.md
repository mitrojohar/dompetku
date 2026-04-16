# DompetKu PWA 💰

Aplikasi pencatat keuangan pribadi berbasis PWA (Progressive Web App).

## Fitur
- Catat pengeluaran & pemasukan harian
- Input gaji/pemasukan tetap bulanan
- Grafik pengeluaran per kategori
- Navigasi bulan (lihat history)
- Data tersimpan di device (localStorage)
- Bisa diinstall di HP & PC layaknya aplikasi native
- Bisa dipakai offline

## Cara pakai

### 1. Buka langsung di browser
Cukup buka file `index.html` di browser. Sudah bisa dipakai!

### 2. Install sebagai PWA (biar kayak aplikasi)

**Untuk bisa di-install, file harus dihosting dulu (tidak bisa dari file://).**

#### Cara hosting gratis (paling mudah):

**A. Pakai GitHub Pages:**
1. Buat akun GitHub (gratis)
2. Buat repository baru
3. Upload semua file (index.html, manifest.json, sw.js, folder icons/)
4. Masuk Settings → Pages → pilih branch main
5. Buka link yang diberikan GitHub

**B. Pakai Netlify (drag & drop):**
1. Buka netlify.com
2. Drag folder `keuangan-pwa` ke halaman Netlify
3. Langsung dapat link, selesai!

**C. Pakai VS Code + Live Server (lokal):**
1. Install extension "Live Server" di VS Code
2. Klik kanan index.html → "Open with Live Server"
3. Buka di HP dengan IP lokal yang sama (pastikan satu WiFi)

### 3. Install di HP
Setelah dibuka di browser:
- **Android Chrome**: Muncul banner "Tambahkan ke layar utama" atau tap ⋮ → Install App
- **iPhone Safari**: Tap tombol Share → "Add to Home Screen"

### 4. Install di PC
- **Chrome/Edge**: Klik ikon install (⊕) di address bar kanan

## Struktur file
```
keuangan-pwa/
├── index.html      ← Aplikasi utama
├── manifest.json   ← Konfigurasi PWA
├── sw.js           ← Service Worker (offline support)
├── icons/          ← Icon aplikasi (isi sendiri)
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## Icon
Buat icon 192x192 dan 512x512 pixel (format PNG), simpan di folder `icons/`.
Bisa buat di Canva, atau gunakan generator PWA icon online.

## Catatan
- Data disimpan di `localStorage` browser/device
- Data TIDAK tersinkron antar device (tiap device punya data sendiri)
- Kalau mau sinkron antar device, perlu backend (bisa dikembangkan ke tahap berikutnya)
