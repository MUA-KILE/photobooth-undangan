# Photobooth Farid & Wita

Photobooth wedding via QR. Tamu scan QR, pilih 1–4 foto, isi nama dan
pesan, lalu kirim. Foto ber-frame emerald/gold tersimpan di Google Drive
dan tampil di galeri.

## Alamat

- Situs: https://mua-kile.github.io/photobooth-undangan/
- QR code mengarah ke alamat di atas. Tamu berkode unik bisa memakai
  `?k=KODE` agar namanya terisi otomatis, contoh:
  https://mua-kile.github.io/photobooth-undangan/?k=B6N1

## Cara kerja

- Frontend statis di GitHub Pages (repo ini, `index.html` saja).
- Frame digambar di canvas browser menjadi satu gambar 1200×1500,
  lalu diunggah sebagai JPEG.
- Backend: Google Apps Script **Makeup Kile** (file `Photobooth.js`,
  routing di `Api.js`). Foto disimpan di Google Drive
  (anyone-with-link), data di spreadsheet **UNDANGAN DIGITAL**
  tab **PHOTOBOOTH**.
- Galeri publik: lihat foto, suka (♥), unduh.
- Slideshow operator: wajib PIN, ganti foto tiap 5 detik,
  foto baru masuk otomatis tiap 1 menit, bisa sembunyikan foto.

## Pengaturan wajib sebelum dipakai

1. Di Apps Script Makeup Kile, atur Script Property:
   - `PHOTOBOOTH_PIN` = PIN operator slideshow (bebas, contoh `1234`
     — ganti dengan PIN sendiri).
   - `UNDANGAN_SPREADSHEET_ID` harus sudah diatur (sudah, untuk undangan).
2. Deploy ulang Apps Script setelah file `Photobooth.js` masuk.
3. Tab PHOTOBOOTH dibuat otomatis saat foto pertama masuk, atau
   jalankan `setupPhotobooth()` sekali di editor Apps Script.
4. Aktifkan GitHub Pages untuk repo ini (branch `main`, folder root).

## API

- `GET ?api=photobooth_list&limit=60` — galeri publik.
- `POST photobooth_upload` — `{ nama, pesan, layout, kode?, base64, mime_type }`
- `POST photobooth_like` — `{ id }`
- `POST photobooth_slideshow` — `{ pin }`
- `POST photobooth_hide` — `{ pin, id }` (moderasi operator)

Kata-kata di tampilan dibuat simple saja.
