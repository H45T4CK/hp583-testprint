# HP Smart Tank 583 — Multi-Week Test Print & Calibration Log

Aplikasi web statis satu file (`index.html`, tanpa CDN/library eksternal) untuk mencetak **lembar tes cetak & kalibrasi HP Smart Tank 583** secara berulang pada **satu kertas A4 yang sama** (4, 5, atau 6 siklus per lembar).

## Fitur Utama
- **Multi-Minggu di 1 Kertas A4 (Auto-Advance):** Slot `#01` dicetak di baris paling atas. Setelah dicetak dan dikonfirmasi, sistem menyimpan log ke `localStorage` lalu otomatis bergeser ke Slot `#02` di bawahnya. Slot sebelumnya dikosongkan (`visibility: hidden`) supaya kertas bekas yang dimasukkan ulang tidak tertimpa.
- **Diagnostik Vector SVG (Skala 1:1 mm):**
  - **Warna Solid & Sekunder:** `C, M, Y, K, R, G, B, 50%` + patch referensi (`25%`, `75%`, Oranye, Teal, Ungu, *skin tone*).
  - **Gradasi Tinta:** 6 langkah (`100% → 5%`) + strip gradasi mulus kontinyu untuk mengecek *banding*.
  - **Cek Nozzle Lanjutan:** Pola tangga `C, M, Y, K` + garis dasar tipis + *comb* alignment dua arah (`BI`) pada mode 4/5 slot.
  - **Presisi & Skala `40 mm (1:1)`:** Lingkaran target konsentris CMYK, kotak registrasi diagonal, checkerboard ganda (`1.0 mm` & `0.5 mm`), bintang sudut radial, dan penggaris fisik `0–40 mm`.
  - **Ketajaman & Micro-Text:** `Aa BbCc 123`, teks mikro `4pt`, garis tebal `0.1–1.0 mm`, serta kotak negatif hitam bersilang putih.
- **QR Code Repo di Pojok Kanan Atas:** Encoder lokal pure-JS (ISO/IEC 18004, *Byte mode*, ECC Level M, Versions 1–10) berformat vektor SVG. Otomatis mengarah ke URL deploy live GitHub Pages (`https://h45t4ck.github.io/hp583-testprint/`). Header & QR otomatis hanya aktif saat mencetak **Slot `#01`**.
- **Backup & Sinkron:** Export/Import **JSON** serta Export **CSV** untuk Google Sheets/Excel.
- **Mode Hemat Tinta**, **Panduan Arah Feeder**, dan **Tanda Sudut Registrasi**.

## Deploy ke GitHub Pages
1. Pastikan file `index.html` dan `README.md` berada di root branch `main` pada repository [`H45T4CK/hp583-testprint`](https://github.com/H45T4CK/hp583-testprint).
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · Folder: `/ (root)`
4. Klik **Save**, lalu buka `https://h45t4ck.github.io/hp583-testprint/`.

## Setelan Cetak (Wajib Akurat)
- **Paper Size:** `A4` (Plain Paper)
- **Scale:** `100%` / `Actual Size` (ukur penggaris `40 mm` dengan penggaris asli pada cetakan pertama)
- **Margins:** `None`
- **Background graphics:** `ON` (dicentang)
- **Headers and footers:** `OFF`