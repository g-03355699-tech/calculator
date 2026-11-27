# Kalkulator

Kalkulator ringkas gaya iOS yang berfungsi sebagai web app (PWA) di iPhone, iPad dan Android.

**Buka:** https://g-03355699-tech.github.io/calculator/

## Pasang di iPhone
1. Buka pautan di atas dalam **Safari**.
2. Tekan butang **Share** → **Add to Home Screen**.
3. Buka dari ikon di skrin utama. App dibuka dalam mod skrin penuh tanpa bar Safari.

## Ciri
- Tambah, tolak, darab, bahagi, %, +/−, dan kiraan berantai
- Tekan `=` berulang kali untuk mengulang operasi terakhir
- Leret pada paparan untuk memadam satu digit
- Ketik pada hasil untuk menyalinnya
- Sejarah 50 kiraan terakhir (disimpan dalam peranti)
- Boleh digunakan tanpa internet selepas dibuka sekali
- Sokongan papan kekunci di komputer (0–9, + − * /, Enter, Backspace, Esc)

## Fail
| Fail | Fungsi |
|---|---|
| `index.html` | Keseluruhan app (HTML, CSS, JS) |
| `manifest.webmanifest` | Nama, ikon dan mod paparan app |
| `sw.js` | Service worker untuk kegunaan luar talian |
| `icons/` | Ikon app (180, 192, 512 px) |

Bila mengemas kini app, tukar `VERSION` dalam `sw.js` supaya pengguna menerima versi baharu.
