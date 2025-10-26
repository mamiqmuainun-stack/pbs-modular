# PBS Bot (Modular)

Refactor modular dari file monolitik Anda. Struktur ini menjaga fitur asli: daftar produk/promo dari CSV, pembelian `#buynow` via Midtrans (QRIS/Snap), webhook, Apps Script stok/log, dan smart intent (opsional).

## Menjalankan
1. Salin `.env.example` menjadi `.env` dan isi variabel.
2. `npm install`
3. `npm run start`

## Struktur
- `src/config/` – parsing ENV
- `src/utils/` – helper umum
- `src/data/` – loader Produk/Promo
- `src/services/` – integrasi Apps Script stok & notifikasi admin
- `src/payments/` – Midtrans API
- `src/formatters/` – card/box WhatsApp
- `src/intent/` – smart intent helper
- `src/whatsapp/` – inisialisasi client, state
- `src/handlers/` – handler Express & command WhatsApp
- `src/index.js` – entry point

## Catatan
- Proyek menggunakan ESM (`type: module`).
- Pastikan `PUBLIC_BASE_URL` mengarah ke domain/tunnel yang online untuk menerima webhook Midtrans.
- Set `QUIET_MODE=false` jika ingin smart intent (user mengetik nama produk tanpa `#`).