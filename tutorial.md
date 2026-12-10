<div align="center">

# 📱 WAHA Integration Playbook

**Panduan integrasi fitur WAHA (WhatsApp HTTP API) satu per satu, siap dipakai manusia dan AI/LLM**

![WAHA](https://img.shields.io/badge/WAHA-2026.10.1-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Engine](https://img.shields.io/badge/engine-GOWS-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Tier](https://img.shields.io/badge/tier-CORE-blue?style=for-the-badge)
![Stack](https://img.shields.io/badge/example-PHP%20%2F%20Laravel-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Doc](https://img.shields.io/badge/doc-v1.0-orange?style=for-the-badge)

*Terakhir diperbarui: 2026-12-10 · Bahasa: Indonesia (istilah teknis tetap Inggris)*

</div>

---

## 📑 Daftar Isi

1. [Cara memakai dokumen ini (manusia & AI)](#1--cara-memakai-dokumen-ini)
2. [Fact Sheet lingkungan](#2--fact-sheet-lingkungan)
3. [Legenda status verifikasi](#3--legenda-status-verifikasi)
4. [Peta fitur (Feature Index)](#4--peta-fitur-feature-index)
5. [Konvensi umum](#5--konvensi-umum)
6. [Quick Start: WahaClient untuk Laravel](#6--quick-start-wahaclient-untuk-laravel)
7. [Modul fitur F-01 sampai F-24](#7--modul-fitur)
8. [Roadmap integrasi (urutan yang disarankan)](#8--roadmap-integrasi)
9. [Troubleshooting: error, penyebab, solusi](#9--troubleshooting)
10. [Glosarium](#10--glosarium)
11. [Sumber dan catatan](#11--sumber-dan-catatan)

---

## 1. 🤖 Cara memakai dokumen ini

### 1.1 LLM Quick Context (EN)

> **For AI assistants (Claude, DeepSeek, ChatGPT, Gemini, etc.):** This document is a feature-by-feature integration guide for **WAHA** (WhatsApp HTTP API), a self-hosted unofficial WhatsApp gateway. The user runs WAHA `2026.10.1`, engine `GOWS`, tier `CORE` in Docker, and integrates from **PHP/Laravel**. Every feature has a stable ID (`F-01` … `F-24`), an endpoint list, a verification status tag, pitfalls, and a checklist. **Rules:** (1) Never invent endpoints or payload fields. If a feature is tagged `🔎` or `⚠️`, say it must be verified against the user's own Swagger (`/swagger`) or `openapi.json` before use. (2) Authenticate with header `X-Api-Key`. (3) Most send endpoints need `session` plus `chatId` in the JSON body. (4) WAHA is **unofficial**; always apply the safety rules in [F-23](#f-23--lapisan-keamanan-anti-ban-timelock-capping). (5) Prefer answering with the smallest change that works, and reference feature IDs in your answer.

### 1.2 Template prompt (salin dan tempel)

Tempel **bagian 2 (Fact Sheet)** + **modul fitur yang relevan** ke AI, lalu pakai salah satu template ini:

```text
KONTEKS: [tempel Fact Sheet + modul F-xx dari WAHA_INTEGRATION_PLAYBOOK.md]

TUGAS: Integrasikan fitur F-xx ke proyek Laravel saya.
BATASAN:
- Jangan mengarang endpoint atau field yang tidak ada di dokumen. Kalau status 🔎/⚠️, minta saya cek Swagger dulu.
- Beri kode lengkap (migration, service, controller/job, route) dan langkah uji dengan cURL.
- Sertakan penanganan error dari tabel Troubleshooting.
FORMAT JAWABAN: ringkasan langkah, lalu kode per file, lalu checklist uji.
```

```text
KONTEKS: [tempel Fact Sheet + Troubleshooting]
MASALAH: [tempel respons error / log container WAHA]
TUGAS: Diagnosis penyebab paling mungkin, urutkan dari yang paling mungkin, beri langkah cek dan perbaikan.
```

> [!TIP]
> Untuk skema request/response yang **100% akurat**, unduh `openapi.json` dari server WAHA Anda sendiri (`https://<host-waha>/swagger/openapi.json`) dan tempel potongan endpoint yang relevan ke AI bersama dokumen ini. Dokumen ini adalah peta dan panduan keputusan; Swagger adalah sumber kebenaran skema.

---

## 2. 🧾 Fact Sheet lingkungan

| Item | Nilai | Sumber |
|---|---|---|
| Versi WAHA | `2026.10.1` | 🧪 log server |
| Engine | `GOWS` (Go, tanpa browser) | 🧪 log server |
| Tier | `CORE` (sejak 2026.6.1 sudah mencakup fitur eks-Plus: **session tanpa batas**, media, storage, security) | ✅ dokumen resmi |
| Deploy | Docker di Cloudra, di balik HTTPS | 🧪 dipakai pengguna |
| Auth API | Header `X-Api-Key: <key>` | 🧪 + ✅ |
| Session yang sudah terbukti jalan | `default`, status `WORKING` | 🧪 |
| Kirim teks | `POST /api/sendText` → HTTP `201` | 🧪 |
| Bahasa integrasi | PHP 8+ / Laravel | konteks pengguna |
| Format nomor ID | `08xxxx` → `628xxxx@c.us` | 🧪 |

> [!WARNING]
> **Jangan pernah** menempelkan API key, password dashboard, atau token ke chat AI atau ke repo GitHub. Pakai `.env` dan placeholder. Jika key pernah terlanjur dibagikan, **rotate** segera.

**Variabel lingkungan yang dipakai di contoh:**

```dotenv
WAHA_BASE_URL=https://waha.example.com
WAHA_API_KEY=ganti-dengan-key-rahasia
WAHA_SESSION=default
WAHA_WEBHOOK_SECRET=ganti-dengan-secret-acak-panjang
```

---

## 3. 🏷️ Legenda status verifikasi

Setiap fitur diberi tag supaya Anda dan AI tahu seberapa jauh bisa dipercaya:

| Tag | Arti | Contoh tindakan |
|---|---|---|
| ✅ **DOC** | Dikonfirmasi dari halaman dokumentasi resmi yang sudah dibaca (Introduction, WAHA Plus, How to Avoid Blocking, Sessions) | Aman dipakai langsung |
| 🧪 **TESTED** | Sudah berhasil dijalankan di server Anda | Aman dipakai langsung |
| 🔎 **ROUTE** | Route terdaftar di log server Anda, tetapi bentuk payload **belum dibaca dari dokumen**. Contoh payload ditulis dari pengetahuan umum | **Cek Swagger** sebelum dipakai |
| ⚠️ **UNVERIFIED** | Detail belum dikonfirmasi sama sekali (misalnya nama header) | Wajib diverifikasi |

---

## 4. 🗺️ Peta fitur (Feature Index)

Fase: **P0** = fondasi, **P1** = inti, **P2** = lanjutan, **P3** = opsional.

| ID | Fitur | Endpoint utama | Status | Fase |
|---|---|---|---|---|
| [F-01](#f-01--autentikasi--api-key) | Autentikasi & API Key | header `X-Api-Key`, `/api/keys` | ✅🧪🔎 | P0 |
| [F-02](#f-02--siklus-hidup-session) | Siklus hidup session | `/api/sessions/*` | ✅🧪 | P0 |
| [F-03](#f-03--login-whatsapp-qr-pairing-code-passkey) | Login: QR, pairing code, passkey | `/api/{session}/auth/*` | ✅ | P0 |
| [F-04](#f-04--konfigurasi-session) | Konfigurasi session (metadata, ignore, proxy, device name) | `PUT /api/sessions/{s}` | ✅ | P0 |
| [F-05](#f-05--webhook--events) | Webhook & events | `config.webhooks` | ✅⚠️ | P0 |
| [F-06](#f-06--kirim-teks) | Kirim teks | `POST /api/sendText` | 🧪 | P0 |
| [F-07](#f-07--kirim-media) | Kirim media (gambar, file, suara, video, stiker) | `POST /api/send{Image,File,Voice,Video,Sticker}` | 🔎 | P1 |
| [F-08](#f-08--pesan-interaktif) | Pesan interaktif (tombol, list, poll, lokasi, vCard) | `POST /api/send{Buttons,List,Poll,Location,ContactVcard}` | 🔎 | P2 |
| [F-09](#f-09--aksi-pesan) | Aksi pesan (reply, forward, reaction, star, seen, typing) | `/api/reply`, `/api/forwardMessage`, `/api/reaction`, … | 🔎✅ | P1 |
| [F-10](#f-10--terima-dan-simpan-pesan-masuk) | Terima & simpan pesan masuk | event `message` | ✅⚠️ | P0 |
| [F-11](#f-11--cek-nomor-whatsapp) | Cek nomor terdaftar WhatsApp | `GET /api/checkNumberStatus` | 🔎 | P1 |
| [F-12](#f-12--chat-dan-riwayat-pesan) | Chat & riwayat pesan | `/api/{session}/chats/*`, `/api/messages` | 🔎 | P2 |
| [F-13](#f-13--kontak-dan-lid) | Kontak & LID | `/api/contacts/*`, `/api/{session}/lids/*` | 🔎 | P2 |
| [F-14](#f-14--grup) | Grup | `/api/{session}/groups/*` | 🔎 | P2 |
| [F-15](#f-15--channels-newsletter) | Channels (newsletter) | `/api/{session}/channels/*` | 🔎 | P3 |
| [F-16](#f-16--status-story) | Status (story) | `/api/{session}/status/*` | 🔎 | P3 |
| [F-17](#f-17--labels) | Labels | `/api/{session}/labels/*` | 🔎 | P3 |
| [F-18](#f-18--presence) | Presence (online/typing) | `/api/{session}/presence/*` | 🔎 | P3 |
| [F-19](#f-19--panggilan) | Panggilan (tolak otomatis) | `/api/{session}/calls/reject` | 🔎 | P3 |
| [F-20](#f-20--profil-akun) | Profil akun | `/api/{session}/profile/*` | 🔎 | P3 |
| [F-21](#f-21--apps-dan-mcp) | Apps & MCP | `/api/apps/*`, `POST /mcp` | 🔎 | P3 |
| [F-22](#f-22--server-health-dan-observability) | Server, health, observability | `/ping`, `/health`, `/api/server/*` | 🔎 | P1 |
| [F-23](#f-23--lapisan-keamanan-anti-ban-timelock-capping) | **Keamanan anti-ban, timelock, capping** | `/api/sessions/{s}/timelock`, `/capping` | ✅ | **P0** |
| [F-24](#f-24--penyimpanan-persistensi-dan-engine) | Penyimpanan, persistensi, engine | volume `.sessions`, env | ✅ | P0 |

---

## 5. 📐 Konvensi umum

### 5.1 Base URL dan autentikasi

```http
POST {WAHA_BASE_URL}/api/sendText
X-Api-Key: {WAHA_API_KEY}
Content-Type: application/json
```

### 5.2 Format `chatId` ✅🧪

| Tipe | Format | Catatan |
|---|---|---|
| Personal | `628123456789@c.us` | 🧪 dipakai di `sendText` |
| Personal (LID) | `111111111111111@lid` | ✅ Pesan masuk sering membawa `@lid` di `from`. **Balas ke `from` yang sama**, tidak perlu mencari nomor telepon |
| Grup | `...@g.us` | 🔎 |
| Channel | `...@newsletter` | 🔎 |
| Broadcast | `...@broadcast` | ✅ (`status@broadcast` khusus Status) |

> [!NOTE]
> Pada engine **GOWS**, payload mentah (`_data.Info`) memuat field seperti `Sender` (LID) dan `SenderAlt` (JID nomor telepon) 🧪. Itu berguna untuk memetakan LID ke nomor, tetapi jangan bergantung padanya sebelum diverifikasi di payload webhook Anda sendiri.

### 5.3 Normalisasi nomor Indonesia (PHP) 🧪

```php
function toChatId(string $phone): string
{
    if (str_contains($phone, '@')) return $phone;          // sudah chatId
    $d = preg_replace('/\D/', '', $phone);                 // buang +, spasi, strip
    if (str_starts_with($d, '0'))  $d = '62' . substr($d, 1);
    if (str_starts_with($d, '8'))  $d = '62' . $d;         // 812... → 62812...
    return $d . '@c.us';
}
```

### 5.4 Bentuk respons sukses `sendText` 🧪

```jsonc
{
  "id": "true_6281234567890@c.us_3EB0CE7CF8B7DD5FA0108A",  // format: {fromMe}_{chatId}_{messageId}
  "_data": { "Info": { "Chat": "...", "IsFromMe": true, "ID": "3EB0...", "Timestamp": "..." },
             "Message": { "extendedTextMessage": { "text": "..." } } }
}
```

HTTP status yang teramati: `201` (sukses kirim), `401` (key salah/tidak ada), `404` (session tidak ditemukan saat `GET`), `422` (`Session "x" does not exist` saat kirim).

---

## 6. ⚡ Quick Start: WahaClient untuk Laravel

> [!IMPORTANT]
> **Jangan auto-retry request kirim pesan.** WAHA tidak menyediakan idempotency key yang terdokumentasi (⚠️). Jika timeout terjadi setelah WAHA menerima request, retry berisiko mengirim pesan dobel. Retry aman hanya untuk `GET`.

**`config/services.php`**

```php
'waha' => [
    'base_url' => env('WAHA_BASE_URL'),
    'api_key'  => env('WAHA_API_KEY'),
    'session'  => env('WAHA_SESSION', 'default'),
    'webhook_secret' => env('WAHA_WEBHOOK_SECRET'),
],
```

**`app/Services/Waha/WahaClient.php`**

```php
<?php

namespace App\Services\Waha;

use Illuminate\Http\Client\PendingRequest;
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;

class WahaClient
{
    public function __construct(
        private readonly string $baseUrl,
        private readonly string $apiKey,
        private readonly string $defaultSession = 'default',
    ) {}

    public static function make(): self
    {
        $c = config('services.waha');
        return new self($c['base_url'], $c['api_key'], $c['session']);
    }

    private function http(bool $retry = false): PendingRequest
    {
        $req = Http::baseUrl($this->baseUrl)
            ->withHeaders(['X-Api-Key' => $this->apiKey])
            ->acceptJson()
            ->timeout(20);

        // retry hanya untuk operasi baca (GET)
        return $retry ? $req->retry(2, 500, throw: false) : $req;
    }

    public function get(string $path, array $query = []): Response
    {
        return $this->http(retry: true)->get($path, $query);
    }

    public function post(string $path, array $body = []): Response
    {
        return $this->http()->post($path, $body);
    }

    public function put(string $path, array $body = []): Response
    {
        return $this->http()->put($path, $body);
    }

    public function delete(string $path): Response
    {
        return $this->http()->delete($path);
    }

    public function session(?string $name = null): string
    {
        return $name ?? $this->defaultSession;
    }

    public static function chatId(string $phone): string
    {
        if (str_contains($phone, '@')) return $phone;
        $d = preg_replace('/\D/', '', $phone);
        if (str_starts_with($d, '0')) $d = '62' . substr($d, 1);
        if (str_starts_with($d, '8')) $d = '62' . $d;
        return $d . '@c.us';
    }

    // ---- contoh pembungkus (F-06) ----
    public function sendText(string $phone, string $text, ?string $session = null): Response
    {
        return $this->post('/api/sendText', [
            'session' => $this->session($session),
            'chatId'  => self::chatId($phone),
            'text'    => $text,
        ]);
    }
}
```

**Uji cepat (tinker atau route sementara):**

```php
$r = \App\Services\Waha\WahaClient::make()->sendText('081234567890', 'Tes dari Laravel');
logger()->info('waha', ['status' => $r->status(), 'body' => $r->json()]);
```

Semua modul di bawah memakai `WahaClient` ini, jadi tiap fitur cukup menambah satu method pembungkus.

---

## 7. 🧩 Modul fitur

Setiap modul memakai pola yang sama: **Ringkasan → Endpoint → Request/Response → Integrasi → Pitfalls → Checklist**.

---

### F-01 · Autentikasi & API Key

| | |
|---|---|
| **Status** | ✅ header `X-Api-Key` · 🧪 terbukti (401 tanpa key) · 🔎 route `/api/keys` |
| **Tujuan** | Melindungi seluruh API WAHA |

- Semua request `/api/*` wajib membawa `X-Api-Key`. Tanpa key, WAHA membalas **401** 🧪 (di log terlihat dari health-check yang tidak membawa key).
- Dashboard (`/dashboard`) memakai kredensial terpisah (username/password dashboard) 🧪: akses tanpa login menghasilkan 401.
- 🔎 Route `POST/GET /api/keys`, `/api/keys/media`, `/api/keys/control`, `PUT/DELETE /api/keys/{id}` terdaftar di server Anda. Dugaan: manajemen key bertingkat (misalnya key khusus media/kontrol). **Cara kerjanya belum dibaca**; cek halaman *Security* dan Swagger sebelum dipakai untuk multi-tenant.

**Pitfalls**
- Jangan taruh key di frontend atau repo.
- Jangan buka port WAHA langsung ke publik tanpa reverse proxy dan key kuat.
- Request 401 berulang di log biasanya health-check atau dashboard tanpa key: tidak berbahaya, tetapi pastikan bukan percobaan akses.

**Checklist**
- [ ] Key disimpan di `.env`, bukan di kode
- [ ] Key lama yang pernah dibagikan sudah di-rotate
- [ ] WAHA hanya dapat diakses lewat HTTPS

---

### F-02 · Siklus hidup session

| | |
|---|---|
| **Status** | ✅ DOC · 🧪 create, get, kirim terbukti |
| **Konsep** | *Session* = satu akun/nomor WhatsApp yang terhubung ke WAHA. `name` bertindak sebagai ID |

```mermaid
stateDiagram-v2
    [*] --> STOPPED
    STOPPED --> STARTING: start
    STARTING --> SCAN_QR_CODE: belum login
    STARTING --> WORKING: sudah login
    SCAN_QR_CODE --> WORKING: scan berhasil
    SCAN_QR_CODE --> PASSKEY_REQUIRED: diminta passkey (GOWS)
    PASSKEY_REQUIRED --> WORKING: assertion terkirim
    SCAN_QR_CODE --> FAILED: QR habis / gagal
    WORKING --> FAILED: device terputus
    FAILED --> STARTING: restart / logout lalu start
```

*(Diagram disederhanakan dari deskripsi status di dokumen; diagram resmi ada di halaman Sessions.)*

| Aksi | Endpoint | Perilaku (✅ DOC) |
|---|---|---|
| Buat | `POST /api/sessions` body `{"name","config","start"}` | Langsung start kecuali `"start": false` → `STOPPED` 🧪 |
| Daftar | `GET /api/sessions` (`?all=true` termasuk STOPPED) | |
| Detail | `GET /api/sessions/{name}` | `404` bila tidak ada 🧪 |
| Ubah | `PUT /api/sessions/{name}` | **Config diganti penuh**; bila tidak STOPPED, session di-stop lalu di-start ulang |
| Start / Stop | `POST /api/sessions/{name}/start` · `/stop` | **Idempotent**. Stop tidak logout/hapus |
| Restart | `POST /api/sessions/{name}/restart` | Stop lalu start |
| Logout | `POST /api/sessions/{name}/logout` | Hapus data auth, **simpan config**; perangkat hilang dari "Perangkat tertaut"; lalu start dari nol |
| Hapus | `DELETE /api/sessions/{name}` | Logout + stop + hapus config. Idempotent |
| Akun terhubung | `GET /api/sessions/{name}/me` | `null` jika belum login |

**Request buat session** ✅

```json
{
  "name": "tenant_42_device_1",
  "config": {
    "metadata": { "tenant.id": "42" },
    "webhooks": [{ "url": "https://app.example.com/webhooks/waha", "events": ["message", "session.status"] }]
  }
}
```

**Integrasi Laravel (method pembungkus)**

```php
public function createSession(string $name, array $config = [], bool $start = true): Response
{
    return $this->post('/api/sessions', ['name' => $name, 'config' => $config, 'start' => $start]);
}
public function sessionInfo(string $name): Response  { return $this->get("/api/sessions/{$name}"); }
public function startSession(string $name): Response { return $this->post("/api/sessions/{$name}/start"); }
public function stopSession(string $name): Response  { return $this->post("/api/sessions/{$name}/stop"); }
public function restartSession(string $name): Response { return $this->post("/api/sessions/{$name}/restart"); }
public function logoutSession(string $name): Response  { return $this->post("/api/sessions/{$name}/logout"); }
public function deleteSession(string $name): Response  { return $this->delete("/api/sessions/{$name}"); }
```

**Pitfalls**
- `PUT` mengganti **seluruh** config: `GET` dulu, gabungkan perubahan, baru `PUT` (kalau tidak, webhook/proxy lama hilang).
- `PUT` me-restart session yang sedang jalan: jangan dipanggil saat sedang mengirim pesan.
- Status `FAILED`: coba **restart**; jika masih gagal, **logout** lalu **start** dan scan ulang.
- Error `422 Session "x" does not exist` 🧪 artinya session belum dibuat: panggil `POST /api/sessions` dulu.
- Jangan restart/logout untuk "memperbaiki" error `463`/`475` (lihat [F-23](#f-23--lapisan-keamanan-anti-ban-timelock-capping)).

**Checklist**
- [ ] Session dibuat dan mencapai `WORKING`
- [ ] Penamaan session konsisten (misalnya `tenant_{id}_{n}`)
- [ ] Script "pastikan session siap" sebelum kirim (cek `status === 'WORKING'`)

---

### F-03 · Login WhatsApp (QR, pairing code, passkey)

| | |
|---|---|
| **Status** | ✅ DOC |

**QR code**

```http
GET /api/{session}/auth/qr                    # PNG (default)
GET /api/{session}/auth/qr?format=raw         # {"value": "..."} untuk dirender sendiri
GET /api/{session}/auth/qr   + Accept: application/json   # {"mimetype","data"(base64)}
```

> [!WARNING]
> QR pertama kedaluwarsa dalam **60 detik**, QR berikutnya **20 detik**, maksimal **6 QR**; setelah itu session menjadi `FAILED` dan harus di-restart. **Setiap kali event `session.status` = `SCAN_QR_CODE` datang, ambil QR baru.**

**Pairing code (login dengan nomor telepon)**

```http
POST /api/{session}/auth/request-code     {"phoneNumber": "62812xxxxxxx"}   →   {"code": "ABCD-ABCD"}
```

Dokumen menyarankan **selalu menyediakan QR sebagai cadangan** karena pairing code tidak selalu tersedia.

**Passkey (WebAuthn): khusus GOWS, engine Anda**

| Status session | Arti | Endpoint |
|---|---|---|
| `PASSKEY_REQUIRED` | WhatsApp meminta tanda tangan passkey | `GET /api/{session}/auth/passkey/challenge` → ambil challenge; `POST /api/{session}/auth/passkey` → kirim assertion |
| `PASSKEY_CONFIRMATION_REQUIRED` | Pengguna harus mencocokkan kode di HP | `GET /api/{session}/auth/passkey/confirmation` → `{code}`; `POST /api/{session}/auth/passkey/confirm` |

Assertion **harus ditandatangani di browser pada origin `https://web.whatsapp.com`**, jadi tidak bisa diselesaikan dari backend saja. Dashboard WAHA menanganinya lewat ekstensi browser atau skrip konsol. Untuk platform multi-pengguna, rancang alur onboarding yang menangani dua status ini (misalnya arahkan admin ke dashboard WAHA).

**Pitfalls:** refresh QR di UI berdasarkan event, bukan timer tebakan; nama device kustom hanya berlaku untuk alur QR dan dapat membuat pairing code gagal (lihat [F-04](#f-04--konfigurasi-session)).

**Checklist**
- [ ] Halaman scan yang me-refresh QR otomatis saat `SCAN_QR_CODE`
- [ ] Penanganan `FAILED` (tombol "Mulai ulang")
- [ ] Penanganan `PASSKEY_REQUIRED` / `PASSKEY_CONFIRMATION_REQUIRED`

---

### F-04 · Konfigurasi session

| | |
|---|---|
| **Status** | ✅ DOC |
| **Endpoint** | dikirim lewat `config` pada `POST /api/sessions` atau `PUT /api/sessions/{name}` |

**Skema `config` lengkap** ✅

```jsonc
{
  "name": "default",
  "config": {
    "debug": false,
    "client": { "deviceName": "MyApp", "browserName": "Chrome" },
    "metadata": { "user.id": "123", "user.email": "a@b.com" },
    "ignore": { "status": true, "groups": false, "channels": true, "broadcast": true },
    "webhooks": [ /* lihat F-05 */ ],
    "proxy": { "scheme": "http", "server": "host:3128", "username": "u", "password": "p" },
    "gows": { "storage": { "messages": true, "groups": true, "chats": true,
                           "labels": true, "contacts": true, "messageSecrets": true } }
  }
}
```

| Kunci | Fungsi | Catatan penting |
|---|---|---|
| `metadata` | Simpan ID sistem Anda (tenant, user) di session | Tampil di list/get session, event webhook, dan bisa dicari di dashboard. WAHA tidak memakainya secara internal. **Ideal untuk multi-tenant** |
| `ignore` | Abaikan event dari status/grup/channel/broadcast | Menghemat resource dan HTTP request; **tidak** membatasi pengiriman pesan. Tanpa ini, dipakai nilai dari environment |
| `proxy` | Proxy per session (`http`, `https`, `socks5`) | `server` boleh URL penuh; kredensial di URL harus *percent-encoded*. Ada API cek proxy di halaman Proxy (belum dibaca) |
| `client.deviceName` / `browserName` | Nama di "Perangkat tertaut" | Pakai nama browser asli (`Chrome`, `Firefox`, `Safari`, `Edge`, `Opera`, `IE`; GOWS juga `Desktop`). Nilai lain → tampil "Other device". **GOWS: hanya via env** `WAHA_CLIENT_DEVICE_NAME` & `WAHA_CLIENT_BROWSER_NAME` |
| `gows.storage.*` | Pilih data yang disimpan lokal | Mematikan `contacts` → API kontak kosong; mematikan `messageSecrets` → vote poll & respons event tidak bisa didekripsi |
| `debug` | Log lebih detail untuk satu session | Setara `WAHA_LOG_LEVEL=debug` per session |

**Pitfalls:** `PUT` = ganti penuh (lihat F-02). Proxy dengan karakter spesial (`@ : / %`) harus di-encode.

**Checklist**
- [ ] `metadata` berisi ID tenant/user sistem Anda
- [ ] `ignore.groups`/`status`/`channels` diaktifkan bila tidak dipakai
- [ ] (opsional) proxy per nomor

---

### F-05 · Webhook & events

| | |
|---|---|
| **Status** | ✅ struktur config webhook · ⚠️ nama header HMAC dan daftar event lengkap belum diverifikasi |

**Konfigurasi webhook** ✅

```jsonc
"webhooks": [{
  "url": "https://app.example.com/webhooks/waha",
  "events": ["message", "session.status"],
  "hmac": { "key": "secret-hmac" },                                   // opsional
  "customHeaders": [{ "name": "X-My-Header", "value": "v" }],         // opsional
  "retries": { "policy": "constant", "delaySeconds": 2, "attempts": 15 }   // opsional
}]
```

**Event yang sudah terkonfirmasi**

| Event | Kapan | Sumber |
|---|---|---|
| `session.status` | Status session berubah (`STOPPED`, `STARTING`, `SCAN_QR_CODE`, `WORKING`, `FAILED`, passkey…) | ✅ |
| `message` | Pesan masuk | ✅ (dipakai di contoh dokumen) |
| `message.any` | Semua pesan, termasuk keluar | ✅ (tabel engine) |
| `message.reaction`, `message.ack`, `state.change`, `engine.event` | Reaksi, status kirim/baca, perubahan state, event mentah engine | ✅ (tabel engine, ditandai didukung GOWS) |
| `group.join`, `group.leave`, `presence.update`, `call.received`, `poll.vote`, `label.*`, … | Event lain | ⚠️ dukungan per-engine belum diverifikasi: **cek halaman Events & Engines** |

**Payload `session.status`** ✅

```jsonc
{ "event": "session.status", "session": "default",
  "me": { "id": "628...@c.us", "pushName": "..." },
  "payload": { "status": "WORKING", "data": { /* opsional: reachoutTimelock / messageCapping / challenge */ } },
  "engine": "GOWS", "environment": { "version": "2026.10.1", "tier": "CORE" } }
```

**Penerima webhook Laravel (kerangka)**

```php
// routes/api.php  → Route::post('/webhooks/waha', WahaWebhookController::class);
public function __invoke(Request $request)
{
    // ⚠️ Verifikasi HMAC: nama header & algoritma BELUM diverifikasi. Cek halaman Events.
    // Contoh umum (sesuaikan setelah verifikasi):
    // $expected = hash_hmac('sha512', $request->getContent(), config('services.waha.webhook_secret'));
    // abort_unless(hash_equals($expected, (string) $request->header('X-Webhook-Hmac')), 401);

    $event = $request->input('event');

    // Balas 200 cepat; kerjakan hal berat di queue.
    match ($event) {
        'message'        => ProcessIncomingMessage::dispatch($request->all()),
        'session.status' => HandleSessionStatus::dispatch($request->all()),
        default          => null,
    };

    return response()->json(['ok' => true]);
}
```

> [!NOTE]
> Karena WAHA punya `retries` (default perilaku belum diverifikasi), buat pemrosesan **idempotent**: simpan `message_id` dengan unique index dan abaikan duplikat.

**Pitfalls**
- URL webhook harus bisa diakses dari internet (bukan `localhost`); saat development gunakan tunnel.
- Kecualikan route webhook dari CSRF (route di `api.php` sudah bebas CSRF).
- Jangan lakukan pemanggilan LLM/HTTP lambat di dalam request webhook.

**Checklist**
- [ ] Webhook terdaftar via `config.webhooks`
- [ ] HMAC diverifikasi (setelah nama header dikonfirmasi)
- [ ] Idempotency lewat unique `message_id`
- [ ] Handler `session.status` memperbarui status device di DB

---

### F-06 · Kirim teks

| | |
|---|---|
| **Status** | 🧪 TESTED |
| **Endpoint** | `POST /api/sendText` (🔎 juga ada `GET /api/sendText` versi query) |

```json
{ "session": "default", "chatId": "628123456789@c.us", "text": "Halo dari WAHA" }
```

Respons: lihat [5.4](#54-bentuk-respons-sukses-sendtext-). Field opsional umum (⚠️ verifikasi di Swagger): `reply_to`, `linkPreview`, `mentions`.

**Integrasi:** gunakan `WahaClient::sendText()` dari [Bagian 6](#6--quick-start-wahaclient-untuk-laravel). Untuk produksi, **jangan panggil langsung dari controller**; masukkan ke antrean (lihat [F-23](#f-23--lapisan-keamanan-anti-ban-timelock-capping)).

**Pitfalls:** `422` jika session belum ada; teks identik berulang meningkatkan risiko spam (variasikan, lihat F-23).

**Checklist**
- [ ] Kirim ke nomor sendiri berhasil (`201`)
- [ ] `message_id` dari respons disimpan
- [ ] Pengiriman lewat queue dengan jeda acak

---

### F-07 · Kirim media

| | |
|---|---|
| **Status** | 🔎 ROUTE · bentuk payload dari pengetahuan umum, **verifikasi di Swagger** |
| **Endpoint** | `POST /api/sendImage`, `/api/sendFile`, `/api/sendVoice`, `/api/sendVideo`, `/api/sendSticker` |

```jsonc
// ⚠️ contoh bentuk umum, cek Swagger
{ "session": "default", "chatId": "628...@c.us",
  "file": { "mimetype": "image/jpeg", "filename": "a.jpg", "url": "https://.../a.jpg" },   // atau "data": "<base64>"
  "caption": "Keterangan" }
```

Tersedia juga 🔎 `POST /api/{session}/media/convert/voice` dan `/convert/video` (konversi format sebelum kirim) dan `POST /api/send/link-custom-preview`, `POST /api/sendLinkPreview`.

**Pitfalls:** URL file harus dapat diakses WAHA; gunakan HTTPS; batasi ukuran file di sisi Anda; link yang pernah ditandai spam menaikkan risiko (✅ dokumen anti-blocking menyarankan URL shortener dan HTTPS).

**Checklist**
- [ ] Payload `file` dicek ke Swagger
- [ ] Validasi tipe dan ukuran file sebelum kirim
- [ ] Voice/video dikonversi bila perlu

---

### F-08 · Pesan interaktif

| | |
|---|---|
| **Status** | 🔎 ROUTE |
| **Endpoint** | `POST /api/sendButtons`, `/api/sendList`, `/api/sendPoll`, `/api/sendPollVote`, `/api/sendLocation`, `/api/sendContactVcard`, `/api/send/buttons/reply` |

| Fitur | Catatan |
|---|---|
| Poll | Pada GOWS, vote poll butuh `gows.storage.messageSecrets` aktif agar bisa didekripsi (✅ dokumen Sessions) |
| Buttons / List | Perilaku di WhatsApp non-resmi bisa berubah; uji di HP nyata sebelum diandalkan |
| Location / vCard | Payload sederhana (koordinat, kontak) → verifikasi Swagger |

**Checklist:** [ ] uji tiap tipe di perangkat nyata · [ ] fallback ke teks biasa bila tidak tampil.

---

### F-09 · Aksi pesan

| | |
|---|---|
| **Status** | 🔎 ROUTE · ✅ pola `sendSeen`/`typing` dari dokumen anti-blocking |

| Aksi | Endpoint | Status |
|---|---|---|
| Balas (quote) | `POST /api/reply` | 🔎 |
| Teruskan | `POST /api/forwardMessage` | 🔎 |
| Reaksi | `PUT /api/reaction` | 🔎 |
| Bintangi | `PUT /api/star` | 🔎 |
| Tandai dibaca | `POST /api/sendSeen` | ✅ |
| Mulai/stop mengetik | `POST /api/startTyping`, `/api/stopTyping` | ✅ |
| ID pesan baru | `GET /api/{session}/new-message-id` | 🔎 |

**Pola pemrosesan pesan masuk yang direkomendasikan dokumen** ✅:

```text
1. POST /api/sendSeen      ← tandai dibaca sebelum diproses
2. POST /api/startTyping   ← lalu tunggu interval ACAK sesuai panjang pesan
3. POST /api/stopTyping
4. POST /api/sendText      ← kirim balasan
```

**Checklist:** [ ] bot auto-reply mengikuti 4 langkah di atas.

---

### F-10 · Terima dan simpan pesan masuk

| | |
|---|---|
| **Status** | ✅ konsep · ⚠️ bentuk payload `message` perlu dicek dari webhook nyata Anda |

**Alur:** WAHA → webhook `message` → controller (balas 200) → queue → simpan DB → (opsional) auto-reply / forward ke webhook pelanggan.

**Skema tabel (MySQL)**

```sql
CREATE TABLE wa_messages (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  message_id   VARCHAR(255) NOT NULL UNIQUE,   -- idempotency
  session_name VARCHAR(100) NOT NULL,
  chat_id      VARCHAR(100) NOT NULL,
  sender       VARCHAR(100) NULL,
  from_me      TINYINT(1)   NOT NULL DEFAULT 0,
  body         TEXT NULL,
  has_media    TINYINT(1)   NOT NULL DEFAULT 0,
  wa_timestamp DATETIME NULL,
  raw          JSON NULL,                       -- simpan payload utuh
  created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX (session_name, chat_id)
) CHARACTER SET utf8mb4;
```

**Pitfalls**
- `from` pada pesan masuk bisa berupa `@lid`: **balas ke `from` yang sama** (✅ dokumen).
- Pesan grup membedakan pengirim lewat field partisipan (⚠️ nama field: cek payload nyata).
- Media: payload membawa info media; file diunduh terpisah dengan `X-Api-Key` (⚠️ verifikasi).
- Gunakan `config.ignore` untuk membuang event grup/status bila tidak diperlukan.

**Checklist:** [ ] `message_id` unique · [ ] simpan `raw` JSON · [ ] auto-reply via queue.

---

### F-11 · Cek nomor WhatsApp

| | |
|---|---|
| **Status** | 🔎 ROUTE |
| **Endpoint** | `GET /api/checkNumberStatus` · `GET /api/contacts/check-exists` |

Parameter (⚠️ verifikasi nama): kemungkinan `phone` dan `session`. **Mengapa penting:** mengirim ke nomor yang tidak ada di WhatsApp termasuk praktik buruk; library komunitas menjadikan pengecekan ini langkah "safe send" (⚠️ praktik komunitas, bukan dokumen resmi). Cache hasil per nomor agar tidak memanggil berulang.

**Checklist:** [ ] validasi nomor sebelum antre kirim · [ ] cache hasil.

---

### F-12 · Chat dan riwayat pesan

| | |
|---|---|
| **Status** | 🔎 ROUTE |

| Fungsi | Endpoint |
|---|---|
| Daftar chat | `GET /api/{session}/chats`, `GET /api/{session}/chats/overview` (+`POST`) |
| Hapus chat | `DELETE /api/{session}/chats/{chatId}` |
| Foto chat | `GET /api/{session}/chats/{chatId}/picture` |
| Pesan dalam chat | `GET /api/{session}/chats/{chatId}/messages`, `…/messages/{messageId}` |
| Tandai dibaca | `POST /api/{session}/chats/{chatId}/messages/read` |
| Pin / unpin | `POST …/messages/{messageId}/pin` · `/unpin` |
| Hapus / edit pesan | `DELETE …/messages(/{messageId})`, `PUT …/messages/{messageId}` |
| Arsip / unarsip / unread | `POST …/archive` · `/unarchive` · `/unread` |
| Semua pesan | `GET /api/messages` |

**Catatan:** ketersediaan riwayat pada GOWS bergantung pada `gows.storage.messages` / `chats` (✅). Jika dimatikan, API ini kosong.

---

### F-13 · Kontak dan LID

| | |
|---|---|
| **Status** | 🔎 ROUTE |

| Fungsi | Endpoint |
|---|---|
| Semua kontak / kontak | `GET /api/contacts/all`, `GET /api/contacts` |
| Cek ada di WhatsApp | `GET /api/contacts/check-exists` |
| About / foto profil | `GET /api/contacts/about`, `GET /api/contacts/profile-picture` |
| Blokir / buka blokir | `POST /api/contacts/block` · `/unblock` |
| Detail / ubah kontak | `GET /api/{session}/contacts/{id}`, `PUT /api/{session}/contacts/{chatId}` |
| **LID ↔ nomor** | `GET /api/{session}/lids`, `/lids/count`, `/lids/{lid}`, `/lids/pn/{phoneNumber}` |

**Mengapa LID penting:** pesan masuk bisa memakai `@lid`; endpoint `lids` membantu memetakan ke nomor telepon bila Anda perlu mencocokkan dengan data pelanggan.

---

### F-14 · Grup

| | |
|---|---|
| **Status** | 🔎 ROUTE |

Buat grup (`POST /api/{session}/groups`), daftar (`GET`), detail/hapus (`/groups/{id}`), keluar (`/leave`), ganti subjek/deskripsi/gambar, pengaturan keamanan (`info-admin-only`, `messages-admin-only`, `member-add-mode`, `membership-approval`), kode undangan (`invite-code`, `revoke`), join via link (`/groups/join`, `/groups/join-info`), peserta (`participants`, `/add`, `/remove`, `/v2`), admin (`/admin/promote`, `/demote`), permintaan bergabung (`participants/join-requests`, `/approve`, `/reject`).

**Catatan:** dengan `ignore.groups=true` event grup dibuang, tetapi **pengiriman ke grup tetap bisa** (✅). Operasi massal ke grup berisiko; terapkan batas.

---

### F-15 · Channels (newsletter)

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`GET/POST /api/{session}/channels`, `GET/DELETE …/channels/{id}`, `follow`, `unfollow`, `mute`, `unmute`, `…/messages/preview`, pencarian (`search/by-view`, `search/by-text`, `search/views`, `search/countries`, `search/categories`). Format ID: `…@newsletter`. `ignore.channels` dapat membuang event-nya.

---

### F-16 · Status (story)

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`POST /api/{session}/status/text|image|voice|video`, `POST …/status/delete`, `GET …/status/new-message-id`. Pada GOWS, `gows.storage.contacts=false` membuat pengiriman status ke semua kontak tidak berfungsi (✅).

---

### F-17 · Labels

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`GET/POST /api/{session}/labels`, `PUT/DELETE …/labels/{labelId}`, `GET/PUT …/labels/chats/{chatId}`, `GET …/labels/{labelId}/chats`. Event label (`label.upsert`, dst.) dukungan per-engine: ⚠️ cek tabel Engines. Berguna untuk CRM sederhana.

---

### F-18 · Presence

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`POST /api/{session}/presence` (set online/offline/typing), `GET …/presence`, `GET …/presence/{chatId}`, `POST …/presence/{chatId}/subscribe`. Event `presence.update` perlu dilanggan lewat webhook (⚠️ dukungan engine).

---

### F-19 · Panggilan

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`POST /api/{session}/calls/reject`. Ada juga **App "Reject Calls"** (📎 halaman Apps) yang menolak panggilan otomatis dan membalas pesan; konfigurasinya terlihat di contoh `GET /api/sessions/{s}?expand=apps` ✅ (`app: "calls"`, `dm.reject`, `group.reject`, `message`).

---

### F-20 · Profil akun

| | |
|---|---|
| **Status** | 🔎 ROUTE |

`GET /api/{session}/profile`, `PUT …/profile/name`, `PUT …/profile/status`, `PUT/DELETE …/profile/picture`. **Saran anti-spam ✅:** akun tanpa foto/nama/status lebih mudah ditandai spam, jadi lengkapi profil nomor yang dipakai mengirim.

---

### F-21 · Apps dan MCP

| | |
|---|---|
| **Status** | 🔎 ROUTE · ✅ konsep `apps` pada session |

- **Apps:** `GET/POST /api/apps`, `GET/PUT/DELETE /api/apps/{id}`, `POST /api/apps/{id}/purge`, `POST /api/apps/{app}/{session}/purge`. Ambil app per session: `GET /api/sessions/{s}?expand=apps` ✅. Untuk app **Chatwoot**, gunakan `id` acak panjang ✅ (`app_` + UUID tanpa strip).
- **Normalisasi nomor:** app "Phone Numbers" (umum, Brasil, Argentina, Meksiko) dengan cache (`/api/apps/phone-numbers/{session}/cache/*`) 🔎; kemungkinan tidak relevan untuk nomor Indonesia (⚠️ halaman belum dibaca).
- **MCP:** `POST /mcp` 🔎: WAHA mengekspos antarmuka Model Context Protocol sehingga agen AI dapat memakai WhatsApp sebagai tool (⚠️ cara autentikasi dan daftar tool belum dibaca; baca halaman **Apps → MCP**).
- `logout` dapat membawa body `{"apps": {"purge": true}}` untuk membersihkan storage app ✅.

---

### F-22 · Server, health, dan observability

| | |
|---|---|
| **Status** | 🔎 ROUTE |

| Endpoint | Fungsi |
|---|---|
| `GET /ping` | Liveness sederhana |
| `GET /health` | Health check |
| `GET /api/version`, `/api/server/version` | Versi |
| `GET /api/server/environment` | Lingkungan (versi, engine, tier) |
| `GET /api/server/status` | Status server |
| `POST /api/server/stop` | **Menghentikan server**: batasi aksesnya |
| `GET /api/server/debug/cpu`, `/heapsnapshot` | Debug (jangan buka ke publik) |
| `GET /api/screenshot` | Hanya engine berbasis browser (bukan GOWS) ✅ |
| `POST /api/{session}/events` | Kirim event kustom 🔎 |

**Catatan dari log Anda 🧪:** request berulang ke `/api/version`, `/api/server/status`, `/api/sessions?all=true` yang berstatus 401 adalah klien (dashboard/health-check) tanpa key. Konfigurasikan health-check Cloudra memakai `/ping` atau `/health` bila tidak butuh auth (⚠️ cek apakah memerlukan key). Integrasi **Uptime Kuma** tersedia (📎 halaman Integrations).

**Checklist:** [ ] monitor `/health` · [ ] alert saat session `FAILED` (event `session.status`) · [ ] blokir `/api/server/stop` & `debug` dari luar.

---

### F-23 · Lapisan keamanan anti-ban, timelock, capping

| | |
|---|---|
| **Status** | ✅ DOC · **fase P0, kerjakan sebelum fitur kirim apa pun dipakai skala besar** |

> [!CAUTION]
> WAHA **tidak resmi**. Dokumen WAHA sendiri menyatakan WhatsApp tidak mengizinkan bot/klien tidak resmi dan nomor bisa diblokir kapan saja. Untuk aplikasi bisnis yang kritis, dokumen merekomendasikan API resmi (WhatsApp Business Platform). Dokumen anti-blocking juga menyatakan bot **tidak boleh memulai percakapan**: hanya membalas pesan yang masuk. Pemakaian untuk blast ke kontak baru berlawanan dengan rekomendasi tersebut dan berisiko tinggi.

**A. Aturan dari dokumen "How to Avoid Blocking" ✅**

| # | Aturan | Implementasi di sistem Anda |
|---|---|---|
| 1 | Hanya balas pesan masuk; ajak pengguna memulai chat via `wa.me/<nomor>?text=Hi` | Jadikan "balasan" jalur utama; sediakan tautan `wa.me` |
| 2 | Jangan kirim konten tidak diminta / terlalu banyak sekaligus | Batas per menit, per jam, per hari per session |
| 3 | `sendSeen` → `startTyping` (tunggu acak) → `stopTyping` → `sendText` | Pipeline pengiriman di job queue |
| 4 | Jangan memakai waktu tetap: jeda **acak 30-60 detik** antar pesan | `delay` acak per session, tidak konstan |
| 5 | Variasikan isi pesan (spasi acak, nama depan penerima) | Template + variabel + variasi kecil |
| 6 | Kelompokkan kontak per kode area | Opsional pada pengiriman massal |
| 7 | Lengkapi profil (foto, nama, status) | Lihat [F-20](#f-20--profil-akun) |
| 8 | Kirim "seen" atau matikan di WhatsApp | Lihat [F-09](#f-09--aksi-pesan) |
| 9 | Hindari tautan non-HTTPS / yang pernah ditandai spam; gunakan shortener | Validasi URL keluar |
| 10 | Jangan kirim 24/7 tanpa jeda; beri istirahat per "paket" (contoh dokumen: maks. 4 pesan per kontak yang sudah membalas per jam, lalu berhenti sejam) | Jam kerja + jeda antar-batch |
| 11 | Satu pesan pendek saat memulai percakapan | Batasi panjang pesan pertama |

Pandangan dokumen ("sistem poin"): dibalas/percakapan aktif menambah reputasi; ditandai spam atau diblokir mengurangi. 5-10 laporan spam dapat memicu blokir.

**B. Reachout Timelock (error `463`) ✅**

- WhatsApp membatasi diam-diam akun yang menghubungi terlalu banyak **kontak baru**. Pengiriman ke kontak baru gagal dengan `server returned error 463`; session tetap `WORKING`.
- Cek: `GET /api/sessions/{session}/timelock` → `{ "enforcementType", "isActive", "timeEnforcementEnds" }` (detik Unix; bisa `null`). Juga ada di `me.reachoutTimelock` dan event `session.status` (`data.reachoutTimelock`).
- **Jangan restart / logout / pair ulang**: tidak membantu; pembatasan lepas otomatis.
- Chat yang sudah ada umumnya tetap bisa. WAHA **tidak** memblokir API; **platform Anda yang harus menjeda**.

**C. Message Capping (error `475`) ✅**

- Kuota per siklus untuk kontak baru. Cek: `GET /api/sessions/{session}/capping` → `cappingStatus` (`NONE`, `FIRST_WARNING`, `SECOND_WARNING`, `CAPPED`; anggap himpunan terbuka), `totalQuota` (`-1` = tanpa batas), `usedQuota`, `cycleStart`, `cycleEnd`.
- `CAPPED` → pengiriman ke kontak baru gagal (`475`) sampai `cycleEnd`. Restart tidak mereset kuota.

**D. Kerangka kode pemantau (Laravel)**

```php
// Dipanggil dari job HandleSessionStatus & scheduler (tiap 5-10 menit per session WORKING)
public function refreshLimits(string $session): array
{
    $lock = $this->get("/api/sessions/{$session}/timelock")->json();
    $cap  = $this->get("/api/sessions/{$session}/capping")->json();

    return [
        'timelock_active' => (bool) ($lock['isActive'] ?? false),
        'timelock_ends'   => $lock['timeEnforcementEnds'] ?? null,
        'capping_status'  => $cap['cappingStatus'] ?? 'NONE',
        'quota_used'      => $cap['usedQuota'] ?? null,
        'quota_total'     => $cap['totalQuota'] ?? null,
        'cycle_end'       => $cap['cycleEnd'] ?? null,
    ];
}

// Aturan gerbang kirim (pseudo):
// jika timelock_active ATAU capping_status === 'CAPPED' → tolak/jadwalkan ulang pengiriman ke KONTAK BARU
// jika capping_status ∈ {FIRST_WARNING, SECOND_WARNING} → perlambat laju kirim
// kontak yang sudah pernah chat tetap boleh
```

**Checklist**
- [ ] Pipeline pengiriman: seen → typing → jeda acak → kirim
- [ ] Queue dengan batas laju per session (bukan global)
- [ ] Deteksi "kontak baru vs sudah pernah chat" di DB
- [ ] Pemantau timelock/capping + banner di dashboard
- [ ] Kebijakan penggunaan yang melarang spam + mekanisme suspend
- [ ] Tidak ada tombol "restart" yang dipromosikan sebagai solusi error 463/475

---

### F-24 · Penyimpanan, persistensi, dan engine

| | |
|---|---|
| **Status** | ✅ DOC (sebagian) · ⚠️ halaman *Storages*, *Config*, *Engines* belum dibaca penuh |

**Persistensi session ✅:** mount penyimpanan session ke container agar tidak scan QR ulang setiap restart (halaman Storages). Contoh volume yang umum: `./waha-sessions:/app/.sessions` (⚠️ cek path pada halaman Storages untuk versi Anda).
**Autostart ✅:** WAHA melacak session yang sedang berjalan dan menjalankannya lagi saat container restart; nonaktifkan dengan `WAHA_WORKER_RESTART_SESSIONS=False`. Log Anda 🧪 menunjukkan `STOPPED sessions have been restarted`.
**Multi-session ✅:** banyak session dalam satu container menghemat CPU/RAM; sejak 2026.6.1 tidak ada batas session pada Core.
**Engine ✅ (ringkas):** dipilih lewat env `WHATSAPP_DEFAULT_ENGINE` (`WEBJS`, `NOWEB`, `GOWS`; tersedia pula `WPP`, `VENOM` di menu). Anda memakai **GOWS** (tanpa browser, lebih ringan). Penyimpanan data GOWS diatur lewat `config.gows.storage` ✅. Kapasitas per server: ⚠️ angka dari potongan pencarian belum diverifikasi, ukur sendiri.
**Logging ✅:** `WAHA_LOG_LEVEL=debug|trace` (hati-hati di produksi) atau `config.debug` per session.

**Checklist:** [ ] volume session ter-mount · [ ] backup volume · [ ] uji restart container → session kembali `WORKING` tanpa QR.

---

## 8. 🛣️ Roadmap integrasi

Urutan yang disarankan agar tiap langkah bisa diuji sendiri:

```mermaid
flowchart LR
    A[P0 Fondasi<br/>F-01 F-02 F-03 F-24] --> B[P0 Kirim & Terima<br/>F-06 F-05 F-10]
    B --> C[P0 Keamanan<br/>F-23 F-04]
    C --> D[P1 Inti<br/>F-07 F-09 F-11 F-22]
    D --> E[P2 Lanjutan<br/>F-08 F-12 F-13 F-14]
    E --> F[P3 Opsional<br/>F-15 s/d F-21]
```

| Tahap | Fitur | Hasil yang bisa diuji |
|---|---|---|
| **1** | F-01, F-02, F-24 | Session dibuat, `WORKING`, tetap hidup setelah restart container |
| **2** | F-03 | Halaman scan QR dengan refresh otomatis; penanganan `FAILED` |
| **3** | F-06 | `WahaClient::sendText()` terkirim (`201`) |
| **4** | F-05 + F-10 | Pesan masuk tersimpan di `wa_messages` tanpa duplikat |
| **5** | **F-23** + F-04 | Queue + jeda acak + pemantau timelock/capping + `metadata` tenant |
| **6** | F-09 | Auto-reply dengan pola seen → typing → kirim |
| **7** | F-07, F-11 | Media dan validasi nomor |
| **8** | F-22 | Health check dan alert `FAILED` |
| **9+** | F-08, F-12 … F-21 | Fitur lanjutan sesuai kebutuhan produk |

---

## 9. 🩺 Troubleshooting

| Gejala | Penyebab paling mungkin | Cek | Solusi |
|---|---|---|---|
| `401` di semua request | `X-Api-Key` salah / tidak ada 🧪 | Header terkirim? key sama dengan di server? | Perbaiki header; rotate bila bocor |
| `422 Session "default" does not exist` 🧪 | Session belum dibuat | `GET /api/sessions?all=true` | `POST /api/sessions` lalu scan QR |
| `404 Session not found` 🧪 saat `GET` | Session belum ada | Nama session | Buat session |
| Session `SCAN_QR_CODE` terus | Belum discan | `GET /api/{session}/auth/qr` | Scan dari HP (Perangkat tertaut) sebelum QR habis |
| Session `FAILED` | QR habis (6x) / device terputus | Log WAHA | Restart; jika gagal: logout lalu start dan scan ulang |
| Kirim gagal `463` | Reachout Timelock ✅ | `GET …/timelock` | **Jangan restart.** Jeda kontak baru sampai `timeEnforcementEnds` |
| Kirim gagal `475` | Message Capping ✅ | `GET …/capping` | **Jangan restart.** Tunggu `cycleEnd`, perlambat |
| Webhook tidak masuk | URL tidak publik / event tidak terdaftar / session di-`PUT` tanpa webhook | `GET /api/sessions/{s}` → `config.webhooks` | Perbaiki URL; pasang tunnel saat dev; `PUT` config lengkap |
| Pesan webhook dobel | WAHA retry / respons lambat | Waktu respons webhook | Balas 200 cepat + unique `message_id` |
| `from` berisi `@lid` | Perilaku WhatsApp modern ✅ | Payload | Balas ke `from` yang sama |
| Login pairing code gagal | Nama device kustom ✅ | `client.deviceName` | Pakai QR atau hapus device name kustom |
| Status `PASSKEY_REQUIRED` | WhatsApp minta passkey (GOWS) ✅ | Event `session.status` | Selesaikan via dashboard WAHA (ekstensi/skrip) di `web.whatsapp.com` |
| Kontak/poll tidak muncul | `gows.storage.*` dimatikan ✅ | `config.gows` | Aktifkan storage yang relevan |
| Session hilang setelah restart | Volume tidak ter-mount | Mount `.sessions` | Pasang volume persisten |
| Banyak log 401 berkala | Health-check/dashboard tanpa key 🧪 | IP/klien pemanggil | Tambah key atau pakai `/ping` |

---

## 10. 📚 Glosarium

| Istilah | Arti |
|---|---|
| **WAHA** | WhatsApp HTTP API: gateway self-hosted tidak resmi berbasis protokol WhatsApp Web |
| **Session** | Satu akun/nomor WhatsApp yang terhubung ke WAHA (`name` = ID) |
| **Engine** | Mesin protokol: `WEBJS` (browser), `NOWEB` (Node websocket), `GOWS` (Go websocket), `WPP`, `VENOM` |
| **Core** | Edisi WAHA; sejak 2026.6.1 mencakup fitur eks-Plus (gratis) |
| **chatId** | Alamat tujuan: `…@c.us` (personal), `…@g.us` (grup), `…@lid`, `…@newsletter`, `…@broadcast` |
| **LID** | Identitas anonim pengganti nomor pada pesan masuk (`…@lid`) |
| **Webhook** | HTTP POST dari WAHA ke server Anda saat ada event |
| **Reachout Timelock** | Pembatasan diam-diam WhatsApp terhadap pesan ke kontak baru (error 463) |
| **Message Capping** | Kuota per siklus pesan ke kontak baru (error 475) |
| **Kontak baru ("cold")** | Kontak tanpa chat yang sudah terbentuk |
| **MCP** | Model Context Protocol: antarmuka agar agen AI memanggil tool |
| **Idempotent** | Aman dipanggil berulang tanpa efek tambahan (start/stop/delete session) |

---

## 11. 🔗 Sumber dan catatan

**Sumber yang dibaca langsung:** dokumentasi resmi WAHA (`waha.devlike.pro`): *Introduction*, *WAHA Plus*, *How to Avoid Blocking*, *Sessions*. **Bukti dari server Anda:** log container (daftar route, versi, engine, tier) dan hasil uji kirim.

**Halaman resmi yang belum dibaca (prioritas verifikasi):** *Events*, *Send messages*, *Receive messages*, *Security*, *Storages*, *Configuration*, *Engines*, *Observability*, *Install & Update*, *Proxy*, *Groups*, *Apps/MCP*.

**Tautan:**

- Dokumentasi: <https://waha.devlike.pro/docs/overview/introduction/>
- Swagger publik: <https://waha.devlike.pro/swagger> · OpenAPI JSON: <https://waha.devlike.pro/swagger/openapi.json>
- GitHub: <https://github.com/devlikeapro/waha>
- Swagger server Anda: `https://<host-waha>/swagger` (skema yang **paling akurat** untuk versi Anda)

> [!NOTE]
> **Cara memperbarui dokumen ini:** setelah membaca atau menguji sebuah fitur, ubah tag `🔎`/`⚠️` menjadi `✅`/`🧪`, tambahkan payload yang sudah terbukti, dan catat di bawah.

**Changelog dokumen**

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1.0 | 2026-12-10 | Versi awal: 24 modul fitur, legenda verifikasi, roadmap, troubleshooting |
