# Monopoli Kota (frontend)

Frontend game **Monopoli Kota**: monopoli multiplayer real-time yang dirancang untuk dimainkan dari HP, langsung dari browser tanpa install.

Seluruh frontend adalah satu file `index.html` (HTML/CSS/JavaScript, tanpa build step). Logika permainan berjalan di server terpisah: [monopoli-backend](https://github.com/andreputrawan/monopoli-backend) (Node.js + Socket.IO).

## Fitur

- Layar home, lobby dengan kode room besar, dan papan permainan
- Pilihan avatar emoji dan warna pemain
- Tampilan responsif untuk HP, mendukung mode gelap
- Bahasa antarmuka: Indonesia

## Menjalankan

Tidak perlu build. Sajikan file ini dengan static server apa pun, misalnya:

```bash
npx serve .
```

atau unggah `index.html` ke hosting statis (Netlify, GitHub Pages, dsb.), lalu arahkan koneksi Socket.IO di dalam file ke URL backend yang berjalan, dan daftarkan origin frontend ini di `FRONTEND_ORIGIN` pada backend.

## Lisensi

MIT
