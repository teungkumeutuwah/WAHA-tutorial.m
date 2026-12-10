# 📘 Panduan Pengguna WA Gateway

Panduan lengkap untuk menghubungkan nomor WhatsApp Anda dan mengirim pesan lewat API.

> **Catatan:** ganti `https://api.example.com` pada semua contoh dengan alamat API platform Anda.

## Daftar isi

1. [Mulai cepat (5 langkah)](#1-mulai-cepat-5-langkah)
2. [Daftar dan masuk](#2-daftar-dan-masuk)
3. [Menambah device](#3-menambah-device)
4. [Menghubungkan nomor lewat QR](#4-menghubungkan-nomor-lewat-qr)
5. [Token API](#5-token-api)
6. [Mengirim pesan](#6-mengirim-pesan)
7. [Menjadwalkan pesan](#7-menjadwalkan-pesan)
8. [Memeriksa status pesan dan device](#8-memeriksa-status-pesan-dan-device)
9. [Pesan masuk dan riwayat](#9-pesan-masuk-dan-riwayat)
10. [Mengelola device](#10-mengelola-device)
11. [Paket dan batas pengiriman](#11-paket-dan-batas-pengiriman)
12. [Aturan agar nomor aman](#12-aturan-agar-nomor-aman)
13. [Daftar kode error](#13-daftar-kode-error)
14. [Pemecahan masalah](#14-pemecahan-masalah)
15. [Fitur yang akan datang](#15-fitur-yang-akan-datang)

---

## 1. Mulai cepat (5 langkah)

| # | Langkah | Hasil |
|---|---|---|
| 1 | Daftar akun | Anda mendapat paket Free |
| 2 | Klik **Tambah device** dan beri nama | Device dibuat, token API tampil **sekali** |
| 3 | Scan **kode QR** dari WhatsApp di HP | Status berubah menjadi `WORKING` |
| 4 | Simpan token API | Dipakai untuk mengirim pesan |
| 5 | Kirim pesan pertama ke nomor Anda sendiri | Pesan masuk ke WhatsApp |

```bash
curl -X POST https://api.example.com/api/v1/send \
  -H "Authorization: wgw_TOKEN_ANDA" \
  -H "Accept: application/json" \
  -d "target=081234567890" \
  -d "message=Halo, ini pesan pertama saya"
```

---

## 2. Daftar dan masuk

1. Buka halaman **Daftar**, isi nama, email, dan kata sandi (minimal 8 karakter), lalu konfirmasi kata sandi.
2. Setelah berhasil, Anda langsung masuk ke dashboard dengan paket **Free**.
3. Untuk masuk kembali, gunakan email dan kata sandi yang sama.

Jika muncul pesan **"Akun ditangguhkan"**, akun Anda dinonaktifkan oleh admin, misalnya karena pelanggaran kebijakan. Hubungi dukungan.

---

## 3. Menambah device

**Device** = satu nomor WhatsApp yang terhubung ke platform. Tiap device punya token API sendiri.

1. Buka menu **Device** → **Tambah device**.
2. Isi **nama** (misalnya `Toko Online` atau `CS 1`, maksimal 60 karakter).
3. Klik **Simpan**.

> ⚠️ **Token API hanya tampil satu kali** setelah device dibuat. Salin dan simpan di tempat aman (password manager atau variabel lingkungan server Anda). Jika hilang, buat token baru lewat **Ganti token** (lihat [bagian 5](#5-token-api)).

Jumlah device dibatasi oleh paket Anda. Jika batas tercapai, muncul pesan *"Batas device paket ... tercapai"*. Hapus device yang tidak dipakai atau tingkatkan paket.

---

## 4. Menghubungkan nomor lewat QR

Setelah device dibuat, halaman **Hubungkan nomor** menampilkan kode QR.

### Langkah di HP

1. Buka **WhatsApp** di HP yang nomornya ingin dihubungkan.
2. Buka menu perangkat tertaut:
   - **Android:** titik tiga di kanan atas → **Perangkat tertaut**
   - **iPhone:** tab **Pengaturan** → **Perangkat tertaut**
3. Ketuk **Tautkan perangkat**. Jika diminta, masukkan sidik jari, wajah, atau PIN HP.
4. Arahkan kamera ke QR di layar dashboard.
5. Tunggu beberapa detik sampai status di dashboard menjadi **WORKING** dan nomor Anda tampil.

### Arti status

| Status | Artinya | Yang perlu dilakukan |
|---|---|---|
| `STARTING` | Sistem sedang menyiapkan sesi | Tunggu beberapa detik |
| `SCAN_QR_CODE` | QR siap discan | Scan segera |
| `WORKING` | Terhubung, siap kirim pesan | Selesai ✅ |
| `FAILED` | QR kedaluwarsa atau koneksi gagal | Sistem akan memulai ulang otomatis; scan QR yang baru |
| `STOPPED` | Sesi berhenti | Sistem akan memulai otomatis saat halaman QR dibuka |
| `PASSKEY_REQUIRED` / `PASSKEY_CONFIRMATION_REQUIRED` | WhatsApp meminta verifikasi tambahan | Lihat bagian "Verifikasi passkey" di bawah |

### Tips agar scan berhasil

- **QR cepat kedaluwarsa.** QR pertama berlaku sekitar 60 detik, QR berikutnya sekitar 20 detik, dan setelah beberapa kali sesi menjadi `FAILED`. Halaman memuat ulang QR otomatis. Jika gagal berkali-kali, klik **Muat ulang QR**.
- Pastikan HP **menyala dan terhubung internet** saat scan.
- Naikkan kecerahan layar komputer dan jangan perkecil (zoom out) halaman, supaya QR mudah terbaca.
- **Satu nomor untuk satu device.** Jangan menghubungkan nomor yang sama ke dua device sekaligus.

### Verifikasi passkey (jika diminta)

Pada beberapa akun, WhatsApp meminta verifikasi passkey. Scan QR saja tidak cukup untuk kasus ini, dan langkah ini harus diselesaikan lewat browser di `web.whatsapp.com`. Jika status Anda `PASSKEY_REQUIRED` atau `PASSKEY_CONFIRMATION_REQUIRED`, hubungi admin untuk dipandu menyelesaikannya.

---

## 5. Token API

- Format: `wgw_` diikuti karakter acak.
- Berlaku **per device**: token device A tidak bisa dipakai untuk device B.
- Sistem hanya menyimpan versi terenkripsi (hash), jadi **kami tidak bisa menampilkan token lama**.

**Mengganti token:** buka device → **Ganti token**. Token lama langsung tidak berlaku, jadi perbarui semua aplikasi yang memakainya.

**Praktik aman:**
- Simpan di server (variabel lingkungan), **jangan** di aplikasi mobile, JavaScript browser, atau repositori publik.
- Jika token bocor, segera ganti.

**Cara mengirim token:**

```http
Authorization: wgw_TOKEN_ANDA
```
atau
```http
Authorization: Bearer wgw_TOKEN_ANDA
```

---

## 6. Mengirim pesan

**Endpoint:** `POST /api/v1/send`

| Parameter | Wajib | Keterangan |
|---|---|---|
| `target` | Ya | Satu nomor, atau banyak nomor dipisah koma (maksimal 50 per permintaan) |
| `message` | Ya | Isi pesan teks, maksimal 4096 karakter |
| `schedule` | Tidak | Waktu kirim (lihat [bagian 7](#7-menjadwalkan-pesan)) |

**Format nomor yang diterima:** `081234567890`, `6281234567890`, atau `+6281234567890`. Spasi dan tanda hubung diabaikan. Saat ini hanya **nomor pribadi**; grup belum didukung.

### cURL

```bash
curl -X POST https://api.example.com/api/v1/send \
  -H "Authorization: wgw_TOKEN_ANDA" \
  -H "Accept: application/json" \
  -d "target=081234567890,081298765432" \
  -d "message=Pesanan Anda sudah dikirim. Terima kasih!"
```

### PHP

```php
<?php
$ch = curl_init('https://api.example.com/api/v1/send');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST           => true,
    CURLOPT_HTTPHEADER     => [
        'Authorization: ' . getenv('WGW_TOKEN'),
        'Accept: application/json',
    ],
    CURLOPT_POSTFIELDS     => http_build_query([
        'target'  => '081234567890',
        'message' => 'Halo dari PHP',
    ]),
]);
$res = curl_exec($ch);
echo $res;
```

### JavaScript (Node.js)

```js
const res = await fetch('https://api.example.com/api/v1/send', {
  method: 'POST',
  headers: {
    Authorization: process.env.WGW_TOKEN,
    'Content-Type': 'application/json',
    Accept: 'application/json',
  },
  body: JSON.stringify({ target: '081234567890', message: 'Halo dari Node.js' }),
});
console.log(await res.json());
```

### Respons berhasil

```json
{
  "status": true,
  "process": "pending",
  "id": [101, 102],
  "target": ["6281234567890@c.us", "6281298765432@c.us"],
  "scheduled_at": null
}
```

`id` adalah ID pesan di platform (bukan ID WhatsApp). Simpan untuk [mengecek status](#8-memeriksa-status-pesan-dan-device).

### Penting: pesan dikirim berurutan, bukan seketika

Respons `pending` berarti pesan **diterima dan masuk antrean**. Pengiriman sebenarnya dilakukan satu per satu dengan **jeda acak beberapa detik** antar pesan, untuk menjaga nomor Anda tetap aman. Jangan menganggap pesan sudah sampai sebelum statusnya `sent`.

---

## 7. Menjadwalkan pesan

Tambahkan parameter `schedule` untuk mengirim di waktu tertentu.

| Format | Contoh |
|---|---|
| Unix timestamp (detik) | `1796900000` |
| Tanggal dan waktu | `2026-12-25 08:00:00` |

Aturan: waktu harus **di masa depan** dan **maksimal 30 hari** dari sekarang. Zona waktu mengikuti server platform (default `Asia/Jakarta`).

```bash
curl -X POST https://api.example.com/api/v1/send \
  -H "Authorization: wgw_TOKEN_ANDA" \
  -d "target=081234567890" \
  -d "message=Selamat Natal!" \
  -d "schedule=2026-12-25 08:00:00"
```

Respons memuat `"process": "scheduled"` dan `scheduled_at`. Device harus berstatus `WORKING` **saat pesan dijadwalkan** dan saat dikirim.

---

## 8. Memeriksa status pesan dan device

### Status pesan

`GET /api/v1/messages/{id}`

```bash
curl https://api.example.com/api/v1/messages/101 -H "Authorization: wgw_TOKEN_ANDA"
```

```json
{ "status": true, "id": 101, "direction": "out", "target": "6281234567890@c.us",
  "state": "sent", "error": null, "scheduled_at": null, "sent_at": "2026-12-10 10:15:02" }
```

| `state` | Artinya |
|---|---|
| `queued` | Menunggu giliran dikirim |
| `sending` | Sedang diproses |
| `sent` | Berhasil dikirim ke WhatsApp |
| `failed` | Gagal; lihat field `error` |
| `blocked` | Ditahan oleh pengaman (misalnya pembatasan WhatsApp); lihat `error` |

> `sent` berarti pesan diterima server WhatsApp. Status dibaca atau tidaknya oleh penerima belum tersedia di versi ini.

### Status device

`GET /api/v1/device`

```json
{ "status": true, "device": "Toko Online", "phone": "6281234567890", "connection": "WORKING",
  "timelock_until": null, "capping_status": "NONE",
  "plan": { "name": "Free", "daily_limit": 50, "monthly_limit": 500 } }
```

Gunakan ini sebelum mengirim jumlah besar untuk memastikan `connection` adalah `WORKING`.

---

## 9. Pesan masuk dan riwayat

Balasan dari penerima dicatat otomatis. Lihat di dashboard menu **Pesan** dengan filter:

- **Device**: pilih nomor tertentu
- **Arah**: masuk (`in`) atau keluar (`out`)
- **Status**: `sent`, `failed`, `blocked`, dan seterusnya
- **Nomor**: cari berdasarkan awalan nomor

Informasi yang tersimpan: isi pesan, waktu, status, dan keterangan error. Saat ini **pesan masuk hanya dicatat dan ditampilkan** di dashboard. Pengiriman otomatis ke aplikasi Anda (webhook) dan balasan otomatis menyusul di tahap berikutnya.

---

## 10. Mengelola device

| Aksi | Kapan dipakai | Dampak |
|---|---|---|
| **Ubah nama / pengaturan** | Mengganti nama atau URL webhook (mulai berfungsi di tahap berikutnya) | Tidak memengaruhi koneksi |
| **Muat ulang (restart)** | Status `FAILED` atau koneksi tersendat | Sesi dimulai ulang; biasanya tetap terhubung |
| **Putuskan nomor (logout)** | Ingin mengganti nomor di device yang sama | Nomor terputus; QR baru muncul. Pengaturan device tetap |
| **Ganti token** | Token bocor atau hilang | Token lama langsung tidak berlaku |
| **Hapus device** | Tidak dipakai lagi | Sesi dan data device dihapus permanen |

> Jangan menekan **Muat ulang** atau **Putuskan nomor** hanya karena pesan ditahan (`blocked`) oleh pembatasan WhatsApp. Itu tidak membantu dan bisa memperlama proses. Lihat [bagian 14](#14-pemecahan-masalah).

---

## 11. Paket dan batas pengiriman

Setiap paket punya tiga batas:

| Batas | Berlaku pada | Jika terlampaui |
|---|---|---|
| Jumlah device | Akun | Tidak bisa menambah device |
| Pesan per hari | Per device | Error `daily_limit_exceeded` (429) |
| Pesan per bulan | Seluruh device akun | Error `monthly_limit_exceeded` (429) |

Pesan berstatus `failed` atau `blocked` **tidak** dihitung ke kuota. Hari dihitung mulai pukul 00.00 waktu server, dan bulan mulai tanggal 1.

Jika paket berbayar Anda berakhir, akun otomatis kembali ke paket **Free**. Cek batas aktif Anda di `GET /api/v1/device` atau halaman profil.

---

## 12. Aturan agar nomor aman

WhatsApp dapat membatasi atau memblokir nomor yang dianggap spam. Platform ini memberi jeda dan pengaman otomatis, tetapi **kebiasaan Anda yang paling menentukan**.

**Lakukan:**
- ✅ Kirim hanya ke orang yang **mengenal Anda** atau **meminta** pesan tersebut (pelanggan, pemesan, pendaftar).
- ✅ Utamakan **membalas** pesan yang masuk daripada memulai percakapan ke banyak nomor baru.
- ✅ Lengkapi profil WhatsApp (foto, nama, status) dan pakai nomor yang sudah dipakai wajar beberapa waktu.
- ✅ Variasikan isi pesan; sertakan nama penerima bila memungkinkan.
- ✅ Naikkan volume **bertahap** pada nomor baru.
- ✅ Gunakan tautan HTTPS yang tepercaya.

**Hindari:**
- ❌ Mengirim pesan identik ke ratusan nomor yang tidak pernah berinteraksi dengan Anda.
- ❌ Mengirim terus-menerus tanpa jeda atau pada jam tidak wajar.
- ❌ Menyebar tautan mencurigakan atau konten yang dilarang.
- ❌ Terus mengirim ke orang yang meminta berhenti atau memblokir Anda.

**Pembatasan dari WhatsApp**

Jika terlalu banyak pesan ke **kontak baru**, WhatsApp bisa menerapkan:
- **Reachout Timelock**: pengiriman ke kontak baru ditahan sementara.
- **Message Capping**: kuota pesan ke kontak baru per periode habis.

Pada kondisi ini, pesan ke kontak baru berstatus `blocked` dengan `error` `reachout_timelock` atau `message_capping`. Percakapan dengan kontak yang sudah pernah berinteraksi umumnya tetap bisa. **Cara terbaik: tunggu.** Pembatasan lepas sendiri; `GET /api/v1/device` menampilkan `timelock_until` dan `capping_status`.

> ⚠️ Layanan ini memakai WhatsApp secara **tidak resmi**. Nomor tetap berisiko dibatasi atau diblokir WhatsApp, terutama jika dipakai untuk pesan massal ke kontak baru. Untuk komunikasi bisnis yang sangat penting, pertimbangkan juga WhatsApp Business Platform resmi. Dengan memakai layanan ini Anda setuju mematuhi kebijakan penggunaan dan bertanggung jawab atas isi pesan Anda.

---

## 13. Daftar kode error

Semua error dari `/api/v1/send` berbentuk:

```json
{ "status": false, "reason": "kode_error" }
```

| HTTP | `reason` | Penyebab | Solusi |
|---|---|---|---|
| 401 | `token_required` | Header `Authorization` tidak ada | Sertakan token |
| 401 | `invalid_token` | Token salah atau sudah diganti | Periksa token; ganti bila perlu |
| 403 | `account_suspended` | Akun ditangguhkan | Hubungi dukungan |
| 409 | `device_not_connected` | Device bukan `WORKING` | Hubungkan ulang lewat QR |
| 422 | `invalid_target_count` | `target` kosong atau lebih dari batas per permintaan | Kurangi jumlah target |
| 422 | `invalid_number` | Format nomor tidak valid | Gunakan format `08…`, `628…`, atau `+628…` |
| 422 | `only_personal_numbers_supported` | Target berupa grup atau ID lain | Gunakan nomor pribadi |
| 422 | `invalid_schedule` | Format `schedule` tidak dikenali | Pakai unix timestamp atau `YYYY-MM-DD HH:MM:SS` |
| 422 | `schedule_must_be_within_30_days` | Waktu di masa lalu atau lebih dari 30 hari | Pilih waktu yang valid |
| 429 | `daily_limit_exceeded` | Kuota harian device habis | Tunggu besok atau naikkan paket |
| 429 | `monthly_limit_exceeded` | Kuota bulanan habis | Tunggu bulan depan atau naikkan paket |
| 429 | (throttle) | Terlalu banyak permintaan per menit | Perlambat permintaan |

**Nilai `error` pada pesan (lewat `GET /api/v1/messages/{id}`):**

| `error` | Artinya |
|---|---|
| `device_not_connected` | Saat giliran kirim, device terputus |
| `reachout_timelock` / `message_capping` | Ditahan oleh pembatasan WhatsApp (status `blocked`) |
| `unknown_state: …` | Koneksi terputus saat mengirim, **status tidak pasti**. Cek di HP sebelum mengirim ulang agar tidak dobel |
| `HTTP …` | Penolakan dari mesin WhatsApp; lampirkan teks ini saat menghubungi dukungan |

---

## 14. Pemecahan masalah

**QR tidak muncul / terus memuat**
Tunggu beberapa detik; status `STARTING` normal. Jika lebih dari 1 menit, klik **Muat ulang**. Jika tetap gagal, hapus device lalu buat ulang.

**Scan QR tapi tidak terhubung**
Pastikan QR yang discan masih baru (cepat kedaluwarsa), HP online, dan WhatsApp versi terbaru. Muat ulang QR lalu coba lagi.

**Status `FAILED` berulang**
Klik **Muat ulang**. Jika tetap, **Putuskan nomor** lalu scan ulang. Periksa juga apakah device masih terdaftar di *Perangkat tertaut* di HP (jika dikeluarkan dari HP, harus discan ulang).

**Status berubah dari `WORKING` ke tidak terhubung sendiri**
Penyebab umum: perangkat dikeluarkan dari HP, HP lama tidak online, atau nomor dibatasi WhatsApp. Hubungkan ulang lewat QR.

**Respons `409 device_not_connected`**
Device tidak berstatus `WORKING`. Cek `GET /api/v1/device` dan hubungkan ulang.

**Pesan lama di status `queued`**
Pesan dikirim berurutan dengan jeda acak, jadi antrean panjang butuh waktu. Jika tidak bergerak lama, pastikan device `WORKING` dan hubungi dukungan.

**Pesan `blocked` (`reachout_timelock` / `message_capping`)**
Tunggu hingga pembatasan berakhir (lihat `timelock_until` di `/api/v1/device`). Kurangi pesan ke kontak baru. Jangan restart atau logout.

**Pesan `failed` dengan `unknown_state`**
Koneksi terputus saat mengirim, jadi pesan mungkin sudah terkirim. Periksa riwayat chat di HP sebelum mengirim ulang.

**Pesan masuk tidak muncul di dashboard**
Pastikan device `WORKING`. Hanya chat pribadi yang dicatat (grup, status, dan channel diabaikan). Jika tetap tidak muncul, hubungi dukungan.

**Lupa token**
Token lama tidak bisa ditampilkan lagi. Pakai **Ganti token**, lalu perbarui aplikasi Anda.

---

## 15. Fitur yang akan datang

Belum tersedia di versi ini, direncanakan di tahap berikutnya:

- 🔜 Balasan otomatis berdasarkan kata kunci dan jam kerja
- 🔜 Broadcast dari file CSV dengan variabel `{name}`
- 🔜 Penjadwalan lewat dashboard (dengan opsi batalkan)
- 🔜 Teruskan pesan masuk ke URL aplikasi Anda (webhook)
- 🔜 Panel admin, pembayaran, dan perpanjangan paket otomatis
- 🔜 Kirim gambar, dokumen, dan jenis pesan lain

---

*Butuh bantuan? Sertakan ID pesan, waktu kejadian, dan teks `error` saat menghubungi dukungan.*
