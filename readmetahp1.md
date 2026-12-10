# WA Gateway: Backend Tahap 1 (Laravel API)

Backend untuk platform gateway WhatsApp ala Fonnte berbasis **WAHA** (engine GOWS). Pengguna daftar,
hubungkan nomor lewat QR, lalu kirim pesan dengan **token device**. Frontend (Vue) menyusul di tahap berikutnya.

> **Status verifikasi:** semua 20 file PHP lolos `php -l` (syntax check, PHP 8.3). **Belum dijalankan** di aplikasi
> Laravel dan belum diuji ke server WAHA Anda. Anggap ini kode awal yang perlu Anda uji (langkah uji ada di bawah).

## 1. Isi paket

| Path | Fungsi |
|---|---|
| `database/migrations/..._create_gateway_tables.php` | Tabel `plans`, `devices`, `messages` + kolom `role/plan_id/plan_expires_at/is_suspended` di `users` |
| `database/seeders/PlanSeeder.php` | Paket Free/Starter/Pro (angka = placeholder) |
| `config/gateway.php` | Pengaturan WAHA, jeda kirim, batas |
| `app/Models/*` | `User` (ganti file bawaan), `Plan`, `Device`, `Message` |
| `app/Services/Waha/WahaClient.php` | Klien WAHA (session, QR, timelock, capping, kirim) |
| `app/Services/Gateway/SendGate.php` | Kuota paket + pemeriksaan timelock/capping |
| `app/Jobs/SendWhatsAppMessage.php` | Pipeline kirim: seen → typing → jeda acak → kirim, 1 pesan per device (lock) |
| `app/Console/Commands/RefreshDeviceLimits.php` | `gateway:refresh-limits` (dijadwalkan tiap 10 menit) |
| `app/Http/Middleware/AuthenticateDevice.php` | Auth API publik dengan token device |
| `app/Http/Controllers/Api/*` | Auth, Device (QR), Message log untuk dashboard |
| `app/Http/Controllers/Gateway/SendController.php` | `POST /api/v1/send`, dll. |
| `app/Http/Controllers/Webhook/WahaWebhookController.php` | Terima `session.status` dan `message` dari WAHA |
| `app/Providers/GatewayServiceProvider.php` | Binding, alias middleware, rate limiter, scheduler |
| `routes/api.php` | Semua route |

## 2. Instalasi (Laravel 11/12)

```bash
composer create-project laravel/laravel wa-gateway && cd wa-gateway
php artisan install:api              # memasang Sanctum + routes/api.php
# salin semua file paket ini ke root proyek (timpa app/Models/User.php, routes/api.php, Controller.php)
cat .env.example.gateway >> .env     # lalu isi nilainya
```

1. Daftarkan provider di `bootstrap/providers.php`:
   ```php
   return [
       App\Providers\AppServiceProvider::class,
       App\Providers\GatewayServiceProvider::class,
   ];
   ```
2. `php artisan migrate && php artisan db:seed --class=PlanSeeder`
3. Jalankan worker: `php artisan queue:work redis --queue=whatsapp --tries=0`
   (di produksi pakai Supervisor; **jalankan lebih dari satu worker boleh**, urutan per device dijaga lock).
4. Scheduler: cron `* * * * * php /path/artisan schedule:run`
5. CORS untuk frontend terpisah: `php artisan config:publish cors`, lalu isi `allowed_origins` dengan domain dashboard.
   Auth memakai token Bearer (Sanctum personal access token), jadi tidak perlu cookie/CSRF.

**Syarat jaringan:** Laravel harus bisa menjangkau `WAHA_BASE_URL`; WAHA harus bisa menjangkau `WAHA_WEBHOOK_URL`
(jika satu Docker network, pakai nama service internal). Jangan membuka port WAHA ke publik.

## 3. Alur "Hubungkan nomor"

```
POST /api/devices {name}          → buat session WAHA + token device (tampil SEKALI)
GET  /api/devices/{id}/qr  (±3 dtk) → {status, qr:{mimetype,data(base64)}, needs_passkey}
   STOPPED → otomatis start · FAILED → otomatis restart · SCAN_QR_CODE → kirim QR
   WORKING → selesai (phone & push_name terisi)
```

Frontend menampilkan `data:{mimetype};base64,{data}` sebagai gambar. Status juga diperbarui lewat webhook `session.status`.
Batas dari dokumen WAHA: QR pertama 60 detik, berikutnya 20 detik, maks. 6 QR lalu `FAILED` (ditangani dengan auto-restart).

> **Passkey (GOWS):** bila status `PASSKEY_REQUIRED` / `PASSKEY_CONFIRMATION_REQUIRED`, backend hanya mengirim flag
> `needs_passkey`. Penyelesaiannya harus di browser pada `web.whatsapp.com` (lewat dashboard WAHA). Rancang halaman bantuan.

## 4. Referensi API

### Gateway publik: header `Authorization: wgw_xxx` (atau `Bearer wgw_xxx`)

| Method | Path | Body | Keterangan |
|---|---|---|---|
| POST | `/api/v1/send` | `target` (koma = banyak), `message`, `schedule?` | `schedule` = unix timestamp / tanggal-waktu, maks. 30 hari |
| GET | `/api/v1/device` | , | Status koneksi, timelock, capping, paket |
| GET | `/api/v1/messages/{id}` | , | Status pesan (`queued/sending/sent/failed/blocked`) |

```bash
curl -X POST https://api.example.com/api/v1/send \
  -H "Authorization: wgw_TOKEN_DEVICE" -H "Accept: application/json" \
  -d "target=081234567890,081298765432" -d "message=Halo dari gateway"
# → {"status":true,"process":"pending","id":[1,2],"target":["6281...@c.us", ...]}
```

Kode error: `device_not_connected` (409), `daily_limit_exceeded` / `monthly_limit_exceeded` (429),
`account_suspended` (403), `invalid_number` / `invalid_schedule` (422).

### Dashboard: header `Authorization: Bearer <token sanctum>`

`POST /api/auth/register` · `POST /api/auth/login` · `GET /api/auth/me` · `POST /api/auth/logout`
`GET|POST /api/devices` · `GET|PATCH|DELETE /api/devices/{id}` · `GET /api/devices/{id}/qr`
`POST /api/devices/{id}/restart|logout|rotate-token` · `GET /api/messages?device_id=&direction=&status=&chat_id=`

## 5. Uji manual (urutan)

1. Daftar (`/api/auth/register`) → simpan token Sanctum.
2. `POST /api/devices` → simpan `token` device. Cek di WAHA: session `dev_xxx` muncul dengan `metadata` dan webhook.
3. Poll `/api/devices/{id}/qr`, scan QR → status `WORKING`, `phone` terisi.
4. Kirim lewat `/api/v1/send` ke nomor Anda sendiri; jalankan worker, pesan harus terkirim (`state: sent`).
5. Balas dari HP → baris `direction=in` muncul di `/api/messages`.
6. Ulangi kirim cepat 3 kali → pesan diberi jeda acak (lihat `next_send_at`).

**Hal yang wajib Anda cek karena belum terverifikasi:**
- Payload event `message` (field `from`, `body`, `id`, `timestamp`, `_data.Info.SenderAlt`): lihat log/`raw` di tabel `messages`.
- Respons `GET /api/{session}/auth/qr?format=image` dengan `Accept: application/json` (dokumen Sessions: `{mimetype,data}`).
- Endpoint `sendSeen`, `startTyping`, `stopTyping` (route ada di server Anda; bentuk body dari praktik umum: `session` + `chatId`).
Jika ada beda, cukup ubah di `WahaClient` / `WahaWebhookController` (semua terpusat).

## 6. Keputusan desain penting

- **Token device disimpan sebagai hash SHA-256**; token asli hanya tampil sekali (rotate bila hilang).
- **Tidak ada retry otomatis untuk request kirim**: timeout ditandai `failed: unknown_state` agar tidak ada pesan dobel.
- **Satu pesan per device pada satu waktu** (Cache lock) + jeda acak `GATEWAY_DELAY_MIN..MAX`. Naikkan ke 30-60 detik untuk pengiriman massal (saran dokumen anti-blocking WAHA).
- **Timelock (463) / Capping (475)** hanya menahan **kontak baru**; kontak yang pernah chat tetap boleh. Pesan yang ditahan berstatus `blocked` dengan alasan jelas. Jangan menyuruh pengguna restart/logout untuk ini.
- **Kuota:** harian per device, bulanan per pengguna; paket berbayar kedaluwarsa otomatis turun ke paket default.
- **Tahap 1 hanya chat personal** (`ignore` grup/status/channel/broadcast diaktifkan di session).
- `role` dan `is_suspended` tidak bisa di-mass-assign.

## 7. Roadmap (sesuai cakupan "lengkap" yang Anda pilih)

| Tahap | Isi | Catatan |
|---|---|---|
| **1 (paket ini)** | Auth, device + QR, API kirim, antrean aman, pesan masuk, kuota, timelock/capping | Siap Anda uji |
| **2** | **Auto-reply** (keyword/regex, jam kerja), **jadwal pesan** (UI + batalkan), **broadcast** (CSV, variabel `{name}`, jeda 30-60 dtk, kampanye + progres), forward pesan masuk ke `webhook_url` pelanggan (HMAC + retry) | Hook sudah ditandai `TAHAP 2` di webhook controller |
| **3** | **Panel admin** (kelola user/device/paket, suspend, statistik, deteksi abuse), **billing** (Midtrans/Xendit/Tripay, invoice, perpanjangan otomatis) | Butuh keputusan payment gateway |
| **4** | **Frontend Vue 3 + Vite + Tailwind** (asumsi; bisa diganti React): landing, daftar/login, halaman QR, dashboard, log, API docs, admin | Tinggal memakai API di atas |

## 8. Sebelum dipakai publik

- Syarat layanan & kebijakan anti-spam (nomor bisa dibanned; WAHA tidak resmi; dokumen WAHA sendiri menyarankan bot hanya membalas).
- Kebijakan privasi & retensi log (UU PDP); batasi umur `messages.raw`.
- Cek lisensi WAHA untuk kasus menjual layanan ke pihak ketiga (belum diverifikasi).
- HTTPS, firewall (WAHA internal saja), backup DB + volume session WAHA, monitoring.
