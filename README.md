# Penjejak hafazan

Penjejak harian untuk hafazan al-Quran mengikut 604 muka Mushaf Madinah.

- Tanda muka yang dihafal dan dimurajaah setiap hari
- **Tasmik wajib:** muka hanya boleh ditanda dihafal selepas rakaman bacaan dari ingatan (sekurang-kurangnya 30 saat) disimpan
- Peratus ke arah khatam, baki muka dan anggaran tarikh khatam
- Peta mushaf 30 juz
- Graf 14 hari lepas
- Catatan ayat sukar

## Cara guna

Buka `index.html` dalam pelayar. Tiada pemasangan atau pelayan diperlukan.
Tanda disimpan dalam `localStorage`, dan rakaman tasmik dalam IndexedDB, pada peranti itu sahaja.

## Terbitkan dengan GitHub Pages

1. Muat naik semua fail ke repositori GitHub.
2. Pergi ke **Settings > Pages**.
3. Di bawah **Source**, pilih cabang `main` dan folder `/ (root)`, kemudian **Save**.
4. Selepas seminit, app akan ada di `https://<nama-pengguna>.github.io/<nama-repo>/`.

Di iPhone, buka pautan itu dalam Safari, ketik Share, kemudian **Add to Home Screen**
supaya ia dibuka seperti app.

## Fail

- `index.html` – app penuh (HTML, CSS, JavaScript)
- `manifest.json` – maklumat untuk dipasang ke Home Screen
- `sw.js` – service worker supaya app boleh dibuka tanpa internet (sentiasa ambil versi terbaru bila ada internet)
- `icon-*.png` – ikon app untuk Home Screen
