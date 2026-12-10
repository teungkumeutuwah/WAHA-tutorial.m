# 📚 ARCHITECTURE.md — Asisten WhatsApp Kampus USK

> **Versi:** 2.1 (Desember 2026) — selaras dengan backend Laravel baru dan dashboard frontend terpisah
> **Status:** Dokumen hidup. Setiap bagian punya badge status implementasi.

## 📖 Cara Membaca Badge

| Badge | Arti |
|:---:|---|
| 🟢 | **Terbukti jalan** — sudah dijalankan/diuji (tes otomatis lulus atau uji manual berhasil) |
| 🧪 | **Kode ada, belum dijalankan** — sudah ditulis, belum pernah dieksekusi atau diuji. Ubah ke 🟢 setelah `php artisan test` dan uji manual lulus |
| 🔵 | **Sebagian** |
| 🟡 | **Rencana** — desain ada, kode belum ditulis |
| 🔴 | **Ditolak/ditunda** (dengan alasan) |

## 🕘 Riwayat Perubahan

| Versi | Perubahan utama |
|---|---|
| 2.0 | Dokumen awal: webhook Fonnte, engine agen, lapisan keselamatan, tiket |
| 2.1 | Backend baru (Router + profil agen + AgentRunner), adapter WhatsApp (Fonnte/Cloud API/WAHA), format draft tiket, riwayat interaksi, laporan dan Smart Insight, peran dan dashboard (Rektor, pimpinan unit, PIC), tinjauan kode (temuan di Lampiran E) |

> ⚠️ **Catatan penting:** semua kode pada v2.1 ditulis tanpa dijalankan. Satu-satunya bagian yang terbukti jalan adalah pengiriman pesan lewat WAHA (diuji dengan skrip terpisah). Dokumen v2.0 merujuk "engine existing" (`AgentEngine`, `Orchestrator`, dll.); backend v2.1 **tidak bergantung** padanya (lihat ADR-15).

<details>
<summary><strong>📑 Daftar Isi</strong></summary>

1. Ringkasan & Tujuan · 2. Lingkup · 3. Arsitektur · 4. Komponen · 5. Alur Pesan · 6. Orkestrasi AI & MCP · 7. RAG · 8. Tiket · 9. Keselamatan · 10. Model Data · 11. Keamanan & Privasi · 12. Reliabilitas · 13. Pelaporan & Observability · 14. Deployment · 15. ADR · 16. Roadmap · 17. Risiko · 18. Asumsi · 19. Struktur Repositori · Lampiran A–E
</details>

---

## 1. Ringkasan & Tujuan 🧪

Asisten AI di **WhatsApp** untuk mahasiswa USK:

- 💬 **Tanya jawab** dari dokumen resmi, selalu dengan sumber.
- 🎫 **Keluhan fasilitas** sebagai tiket yang dirutekan ke unit.
- 🛡️ **Rujukan kasus sensitif** ke Satgas PPKPT tanpa menyimpan isi cerita.
- 📊 **Dashboard** untuk Rektor, pimpinan unit (dekan/kepala pustaka), PIC unit, dan administrator.

### Prinsip Desain

| Prinsip | Arti Praktis |
|---|---|
| Webhook ringan, kerja berat di queue | Controller hanya validasi, deteksi keselamatan, simpan, dispatch. LLM tidak dipanggil di request webhook. |
| Grounded answers | Jawaban faktual hanya dari hasil `search_knowledge`; tanpa sumber → "belum tahu" + arahkan ke unit. |
| Keselamatan deterministik dan **sebelum penyimpanan** | Deteksi darurat berjalan di webhook, sebelum pesan masuk database, antrean, atau LLM. |
| Routing berbasis data | Unit, alias, kategori, dan profil agen ada di database, bukan di kode. |
| Least privilege untuk AI | Tiap profil agen punya allowlist tool; tool di luar daftar ditolak kode. |
| Aksi menulis = draft + konfirmasi di kode | LLM hanya membuat draft; tiket final dibuat kode setelah mahasiswa membalas `YA`. |
| Idempoten di semua titik masuk | Webhook bisa terkirim ganda; efek samping tidak boleh ganda. |
| Privasi by default | Isi percakapan dihapus setelah 90 hari; metrik disimpan. Pengirim hanya berupa hash (pseudonim). |

---

## 2. Lingkup & Non-Lingkup 🧪

### Dalam lingkup (uji coba 8–11 minggu)

- Pesan teks WhatsApp 1:1. Tanya jawab dan rujukan sensitif untuk **seluruh mahasiswa**.
- **Tiket hanya untuk unit uji coba** (`units.is_pilot`): Fakultas Teknik dan Layanan Perpustakaan. Keluhan unit lain dicatat dan diteruskan manual.
- Perintah: `LAPOR <UNIT> <isi>`, `YA`, `STATUS <kode>`, `STOP`/`MULAI`, `1`/`2` (penilaian).
- Rate limit, deduplikasi, audit status tiket, riwayat interaksi, laporan.

### Di luar lingkup

| Status | Item |
|:---:|---|
| 🔴 | Data pribadi akademik (nilai, KRS, tagihan) → diarahkan ke SIAKAD |
| 🔴 | Grup WhatsApp, transaksi, konseling, voice note |
| 🟡 | RAG dengan embedding (§7) |
| 🟡 | Notifikasi otomatis ke Satgas PPKPT (§9.4) |
| 🟡 | Log audit tindakan admin, MFA (§11) |

---

## 3. Arsitektur Tingkat Tinggi 🧪

```mermaid
flowchart TB
  subgraph Gateway["Penyedia WhatsApp (pilih lewat WA_PROVIDER)"]
    FT[Fonnte]
    CL[Cloud API Meta]
    WH[WAHA self-hosted]
  end
  subgraph App["Laravel Backend"]
    WB[WebhookController] --> SF{Safety.detect}
    SF -->|sensitif| TS[Template rujukan + SensitiveEvent]
    SF -->|aman| IM[(incoming_messages)]
    IM --> Q[(Queue)]
    Q --> JB[ProcessIncomingMessage]
    JB --> BT[Bot]
    BT -->|perintah| CM[YA / STATUS / LAPOR]
    BT -->|bebas| RT[Router]
    RT --> PF[Profil agen]
    PF --> AR[AgentRunner]
    AR <--> DS[DeepSeek]
    AR --> TL[Tools: search_knowledge, find_unit_info, draft_ticket, check_ticket_status]
    JB --> SW[SendWhatsApp job]
    TS --> SW
  end
  SW --> Gateway
  Gateway --> WB
  subgraph Data
    PG[(PostgreSQL/MySQL + Redis)]
  end
  App --> PG
  subgraph Front["Frontend terpisah"]
    DB[Dashboard: Rektor, pimpinan unit, PIC, admin]
  end
  DB -->|REST + Sanctum| App
  CLD[Claude / klien MCP] -->|/mcp/campus| App
```

### Lapisan kunci

| Lapisan | Komponen | Catatan |
|---|---|---|
| Deterministik | `Safety`, `Router`, perintah `YA/STATUS/LAPOR/STOP` | Tanpa LLM |
| Agen | `AgentProfile` + `AgentRunner` + `Tools` | Loop tool maks 5 putaran |
| Data & pelaporan | Interaksi, tiket, laporan, insight berbasis aturan | Tanpa LLM, tidak ada data keluar |

---

## 4. Komponen 🧪

| Komponen | Peran | Status |
|---|---|:---:|
| `WebhookController` | Tiga endpoint (Fonnte, Cloud API, WAHA): autentikasi, dedupe, deteksi keselamatan, simpan, dispatch | 🧪 |
| `Safety` | Deteksi pola darurat + template balasan | 🧪 |
| `ProcessIncomingMessage` (job) | Lock per kontak, STOP/MULAI, rate limit, sambutan, memanggil `Bot`, mencatat interaksi | 🧪 |
| `Bot` | Perintah deterministik; selain itu `Router` → `AgentRunner` | 🧪 |
| `Router` | Memilih profil agen dengan aturan (kata fasilitas, alias unit, sesi) | 🧪 |
| `AgentProfile` | Prompt, tool yang diizinkan, model, unit; dikelola dari dashboard | 🧪 |
| `AgentRunner` | Loop tool-calling ke DeepSeek, batas 5 putaran, fallback | 🧪 |
| `Tools` | Satu sumber logika tool untuk agen dan server MCP | 🧪 |
| `Knowledge` | Pencarian dokumen berbasis kata kunci (bukan embedding) | 🧪 |
| `Wa` (adapter) | Kirim pesan: Fonnte / Cloud API (+template) / WAHA | 🧪 (kirim WAHA: 🟢 uji skrip terpisah) |
| `SendWhatsApp` (job) | Pengiriman terenkripsi dengan retry | 🧪 |
| `AdminController` | API dashboard: tiket, unit, akun, dokumen, profil agen, laporan, insight | 🧪 |
| Server MCP `/mcp/campus` | Empat tool untuk klien eksternal (mis. Claude), token Sanctum | 🧪 |
| Frontend (repo terpisah) | SPA tanpa build; menu mengikuti peran | 🧪 |

---

## 5. Alur Pemrosesan Pesan 🧪

```mermaid
sequenceDiagram
  participant G as Gateway WA
  participant W as Webhook
  participant Q as Queue
  participant B as Bot
  participant L as DeepSeek
  G->>W: pesan masuk
  W->>W: autentikasi + dedupe
  alt sensitif
    W->>G: template rujukan (tanpa simpan isi)
  else aman
    W->>Q: simpan + dispatch
    W-->>G: 200
    Q->>B: proses (lock per kontak)
    alt perintah (YA/STATUS/LAPOR)
      B->>B: kode, tanpa LLM
    else pesan bebas
      B->>L: profil agen + tool loop
      L-->>B: jawaban + sumber
    end
    B->>G: balasan
  end
```

### 5.1 Idempotensi

| Penyedia | Autentikasi webhook | Kunci dedupe |
|---|---|---|
| Fonnte | Rahasia di path + validasi `device` | hash(pengirim + pesan + bucket 10 menit) |
| Cloud API | Tanda tangan `X-Hub-Signature-256` (HMAC-SHA256, App Secret); verifikasi GET | ID pesan Meta |
| WAHA | HMAC-SHA512 `X-Webhook-Hmac` (kunci wajib diisi) | ID pesan WAHA |

- Dedupe lewat `Cache::add` + kunci unik di database; pelanggaran unik dijawab `duplicate` (bukan 500).
- Lock per kontak `Cache::lock("contact:{hash}")` menjaga urutan.
- Pesan grup, status, pesan dari nomor sendiri diabaikan. Pesan non-teks dibalas sekali: "hanya bisa membaca teks".

### 5.2 Sesi dan draft (disimpan di cache)

- `prof:{hash}` profil aktif (30 menit), `hist:{hash}` riwayat 6 pesan teks biasa (30 menit), `draft:{hash}` draft tiket (15 menit).
- **Setiap pesan selain `YA` (dan `1`/`2`) menghapus draft** — mencegah `YA` membuat tiket dari draft lama.

---

## 6. Orkestrasi AI & MCP 🧪

### 6.1 Profil agen (data, bukan kode)

Satu mesin, banyak profil. **Tidak ada agen terpisah per unit**; unit adalah parameter dan data.

| Profil | Jenis | Tool |
|---|---|---|
| `informasi` | info | search_knowledge, find_unit_info, check_ticket_status |
| `fasilitas` | facility (umum) | search_knowledge, find_unit_info, draft_ticket |
| `fasilitas-ft`, `fasilitas-perpus` | facility (per unit) | sama, dengan konteks unit |

Profil baru atau ubah prompt: `POST /api/v1/agent-profiles` (administrator).

### 6.2 Router (tanpa LLM)

1. `YA`/`STATUS`/`LAPOR` dijalankan `Bot` langsung.
2. Kata fasilitas (AC, listrik, wifi, rusak, …) atau alias unit → profil Fasilitas (spesifik unit bila alias cocok).
3. Sesi fasilitas berlanjut 30 menit selama pesan tidak berisi `?`.
4. Selain itu → profil Informasi. Tidak ada LLM router (menghindari panggilan tambahan).

### 6.3 AgentRunner

- Maks **5 putaran** tool, timeout 30 detik per panggilan LLM, tool di luar allowlist → "Tool tidak diizinkan".
- Pesan pengguna dibungkus `<pesan_mahasiswa>`, hasil tool `<hasil_tool>`; keduanya diperlakukan sebagai data.
- Angka 8+ digit disamarkan sebelum ke LLM (**belum** mencakup nomor ber-pemisah dan email).
- Riwayat hanya berisi pasangan teks user/assistant (tanpa tool message).
- Gagal/timeout → pesan fallback; perintah deterministik tetap jalan.

### 6.4 Tool (satu sumber: `Tools::run`)

| Tool | Akses | Catatan |
|---|---|---|
| `search_knowledge` | read | Dokumen berlaku saja; hasil `TIDAK_ADA_SUMBER` bila kosong |
| `find_unit_info` | read | Nama unit + apakah tiket tersedia; **tidak** mengembalikan nomor PIC |
| `draft_ticket` | draft | Menyimpan draft di cache; tidak membuat tiket |
| `check_ticket_status` | read | Hanya status; belum memeriksa pemilik (Lampiran E) |

### 6.5 Server MCP

`/mcp/campus` memakai `laravel/mcp`, token Sanctum, throttle 60/menit. Untuk klien eksternal (mis. Claude); bot WhatsApp memanggil `Tools` langsung. 🧪 *(kompatibilitas paket belum diverifikasi)*

### 6.6 Prompt

`BASE` (aturan umum, anti-halusinasi, larangan data pribadi, tidak boleh menjanjikan waktu, tidak boleh menyatakan tiket sudah dibuat) + prompt profil + konteks unit.

---

## 7. RAG (Knowledge Base) 🔵

- 🧪 Dokumen di `knowledge_documents` (judul, isi, versi, masa berlaku, `unit_id` opsional; `NULL` = berlaku untuk seluruh USK). CRUD lewat dashboard.
- 🧪 Pencarian kata kunci (`Knowledge::search`), 3 dokumen teratas. Keterbatasan: tanpa stemming, memuat semua dokumen ke memori, tidak ada skor relevansi.
- 🟡 Embedding + pgvector + ingest PDF/DOCX (fase RAG). "Bersumber" belum berarti "benar" — perlu tinjauan mutu (§13).

---

## 8. Alur Keluhan (Tiket) 🧪

### 8.1 Format draft

```
Draft laporan
Unit     : Fakultas Teknik
Kategori : AC
Lokasi   : Gedung B, ruang B2-3
Masalah  : AC tidak dingin
Sejak    : kemarin

Balas YA untuk mengirim, atau tulis bagian yang perlu diperbaiki.
```

| Kolom | Diisi oleh |
|---|---|
| Unit | Agen (dari pesan/pertanyaan); harus unit uji coba |
| Kategori | Agen, dari daftar tetap: `ac`, `listrik`, `jaringan`, `air_toilet`, `perabot`, `proyektor`, `lainnya` |
| Lokasi | Mahasiswa (ditanyakan jika kosong) |
| Masalah | Agen merangkum |
| Sejak | Mahasiswa (opsional) |
| Prioritas | **PIC** (`rendah/sedang/tinggi`), bukan model AI |

Nama dan NIM tidak diminta.

### 8.2 Alur

```mermaid
flowchart TD
  A[Pesan keluhan] --> B[Router: profil Fasilitas]
  B --> C{Unit & lokasi jelas?}
  C -->|tidak| D[Tanya SATU hal]
  D --> A
  C -->|ya| E[draft_ticket → draft di cache]
  E --> F[Tampilkan draft]
  F -->|YA| G[Kode membuat tiket + event open]
  F -->|perbaikan| E
  F -->|pesan lain| H[Draft dihapus]
  G --> I[Balas kode tiket]
  G --> J[Dashboard PIC; WA ke PIC jika routing_phone diisi]
```

### 8.3 Status & PIC

`open → triaged → in_progress ⇄ waiting_info → resolved → closed` (juga `rejected`, `duplicate`). PIC (`unit_officer`) hanya melihat dan mengubah tiket unitnya; setiap perubahan dicatat di `complaint_events`. Mahasiswa menerima kabar (label Indonesia); di luar jendela 24 jam (Cloud API) memakai template.

### 8.4 Kasus sensitif

Tidak melalui tiket. Lihat §9.

---

## 9. Lapisan Keselamatan 🧪

### 9.1 Posisi

`Safety::detect` dipanggil di **webhook, sebelum** pesan disimpan, masuk antrean, atau dilihat LLM. Terdeteksi → `SensitiveEvent` (kategori + waktu saja) + template; isi pesan **tidak ditulis** ke database, antrean, atau log.

### 9.2 Kategori

| Kategori | Contoh pola | Balasan |
|---|---|---|
| `self_harm` | bunuh diri, pengen mati, akhiri hidup | 112 / 119 ext. 8 + kontak PPKPT *(nomor layanan krisis diverifikasi sebelum produksi)* |
| `harassment` | dilecehkan, diraba, diperkosa | Keselamatan + kontak PPKPT |
| `violence` | dipukul, dianiaya, dirundung | idem |
| `threat` | diancam, mengancam | idem |

Aturan negasi sengaja **tidak dipakai** (salah rujuk lebih aman daripada terlewat). `mau mati` dihapus karena menangkap "AC mau mati".

### 9.3 Keterbatasan yang diketahui

- Cerita tanpa kata kunci (mis. "dosen sering menyentuh saya dan saya takut") lolos ke agen. Mitigasi: perluas kata kunci bersama Satgas, tambah instruksi rujukan di prompt dasar 🟡, tinjauan sampel mingguan.
- Bahasa Aceh, slang, dan ejaan lain belum tercakup.

### 9.4 Belum diimplementasikan 🟡

- Notifikasi otomatis ke petugas PPKPT (perlu persetujuan Satgas).
- Penanda "tinjauan manusia": tabel `sensitive_events` ada dan administrator bisa menandai "ditinjau", tetapi **siapa yang meninjau dan kapan belum ditetapkan**.
- Rate limit pada jalur darurat (bisa dipakai membanjiri pengiriman).

### 9.5 Prinsip

1. Keselamatan tidak bergantung pada LLM. 2. Template tidak melalui LLM. 3. Detail kasus tidak disimpan. 4. Fail-safe: bila nomor PPKPT kosong tetap kirim pesan empati dengan 112.

---

## 10. Model Data 🧪

| Tabel | Isi penting | Catatan |
|---|---|---|
| `units` | code, name, aliases, routing_phone (terenkripsi), is_pilot | Routing & ruang lingkup uji coba |
| `users` | role, unit_id | Peran §11.2 |
| `contacts` | phone_hash, opted_out | STOP/MULAI |
| `incoming_messages` | dedupe_hash (unik), sender_hash, message (terenkripsi), status | Teks dihapus setelah retensi |
| `complaints` | code, unit_id, sender (terenkripsi), sender_hash, description, **category, location, since, priority**, status | Tiket |
| `complaint_events` | complaint_id, user_id, to_status, note | Riwayat status |
| `knowledge_documents` | title, content, version, expires_at, unit_id | Basis pengetahuan |
| `agent_profiles` | code, kind, unit_id, prompt, tools (json), model, is_active | Profil agen |
| `interactions` | sender_hash, profile_code, unit_code, intent, outcome, llm_calls, tool_calls, latency_ms, question/answer (terenkripsi), rating | Riwayat untuk laporan |
| `sensitive_events` | category, reviewed_at | Tanpa isi pesan |

### Retensi

| Data | Retensi |
|---|---|
| `incoming_messages.message`, `interactions.question/answer` | `RETENSI_DAYS` (90 hari) lalu dikosongkan (terjadwal harian) |
| Metrik interaksi (`outcome`, latensi, rating, dll.) | Tanpa batas (tanpa teks) |
| Tiket dan event | Sesuai kebijakan arsip kampus (belum diputuskan) |
| Kasus sensitif | Hanya kategori + waktu |

> `sender_hash` adalah HMAC nomor dengan `APP_KEY`: **pseudonim, bukan anonim** (nomor telepon mudah ditebak bila kunci bocor). Jangan menyebutnya "anonim" di dokumen resmi.

---

## 11. Keamanan & Privasi 🔵

### 11.1 Webhook

Lihat tabel §5.1. Semua jalur fail-closed (rahasia/kunci kosong → 403). Rate limit per IP pada endpoint webhook.

### 11.2 Peran dan akses 🧪

| Peran | Akses |
|---|---|
| `super_admin` | Semua, termasuk unit, akun, profil agen, kasus sensitif, sampel percakapan |
| `moderator` | Dokumen, tinjauan mutu (sampel), laporan |
| `viewer` (Rektor) | Baca semua ringkasan, tiket, insight, CSV; **tanpa isi percakapan** |
| `unit_head` (dekan/kepala unit) | Ringkasan dan tiket unitnya, baca saja |
| `unit_officer` (PIC) | Seperti `unit_head` + ubah status dan prioritas tiket unitnya |

Pembatasan data dilakukan di backend (bukan hanya menu). Token Sanctum 8 jam; login dibatasi 5/menit.

### 11.3 Perlindungan data

- Kolom sensitif terenkripsi (nomor, pesan, pertanyaan/jawaban, nomor PIC); job pengiriman terenkripsi.
- Log tidak boleh memuat isi pesan; matikan pencatatan body/URL webhook di server.
- Pengiriman ke LLM eksternal (DeepSeek, lintas negara): tinjau kebijakan data dan UU PDP bersama UPT TIK; sebutkan di pesan sambutan. Penyamaran PII masih terbatas (§6.3).
- Pesan sambutan menyebut asisten otomatis, cakupan, larangan mengirim data sensitif, penyimpanan 90 hari untuk evaluasi mutu, dan `STOP`.

### 11.4 Kebijakan WhatsApp

| Jalur | Risiko | Catatan |
|---|---|---|
| Cloud API / BSP (resmi) | Rendah | Verifikasi bisnis, nomor khusus, template untuk pesan di luar 24 jam, biaya per pesan |
| WAHA (self-hosted) | Ada (tidak resmi) | Isi pesan hanya di server sendiri; API dan dasbor jangan dibuka ke internet; API key kuat |
| Fonnte | Ada (tidak resmi) | Isi pesan lewat pihak ketiga; hanya untuk pengembangan |

---

## 12. Reliabilitas 🔵

| Titik gagal | Perilaku | Status |
|---|---|:---:|
| Webhook ganda | Dedupe → `duplicate` | 🧪 |
| DeepSeek timeout/5xx | Fallback; perintah deterministik tetap jalan | 🧪 |
| DeepSeek mati lama | Tiap pesan menunggu hingga 30 dtk; **belum ada circuit breaker** | 🟡 |
| Job lebih lama dari batas worker | Loop agen bisa hingga ~150 dtk vs batas 60 dtk | 🟡 (perlu `$timeout`) |
| Pengiriman gagal | Retry 3×; di luar jendela 24 jam: template atau dicatat | 🧪 |
| Redis dihapus | Draft, sesi, dedupe, limit hilang | 🟡 |
| Sesi WAHA putus | Belum ada pemantauan status sesi | 🟡 |

---

## 13. Pelaporan & Observability 🧪

- `GET /api/v1/reports/summary?from&to` — interaksi, pengguna unik, hasil jawaban, belum tahu (%), membantu (%), latensi, panggilan LLM, tiket per status/unit, **median waktu tanggapan pertama**, tiket belum ditanggapi, data harian. Terbatas per unit untuk `unit_head`/`unit_officer`.
- `GET /reports/daily.csv`, `GET /reports/samples` (sampel acak tanpa nomor, hanya admin/moderator).
- **Smart Insight** (`/reports/insights`): **berbasis aturan, bukan LLM**, sehingga data tidak keluar dan hasilnya dapat diperiksa.

| Aturan | Ambang (dapat disesuaikan) |
|---|---|
| Perubahan interaksi vs periode sebelumnya | informasi |
| Belum terjawab | peringatan ≥ 5% |
| Gangguan layanan AI (error) | peringatan ≥ 3% |
| Dinilai membantu | baik ≥ 85%, peringatan < 70% |
| Tiket belum ditanggapi > 3 hari | peringatan |
| Tanggapan pertama lambat per unit | peringatan > 24 jam |
| Keluhan terbanyak (berdasarkan kategori tiket) | informasi |
| Hari puncak | informasi |

- Penilaian mahasiswa: balas `1` (membantu) atau `2` (belum) setelah jawaban faktual. Angka "membantu" hanya mewakili yang menilai — jangan disebut "kepuasan".
- 🟡 Log audit tindakan admin, alert (antrean, error LLM), golden set evaluasi.

---

## 14. Deployment & Lingkungan 🔵

- **Backend dan frontend adalah dua proyek terpisah.** Frontend statis (tanpa build); atur CORS di backend.
- Wajib: worker antrean (`queue:work`/Horizon), cron `schedule:run` (purge retensi), HTTPS, Redis (cache lock, rate limit, sesi).

```dotenv
# Penyedia WhatsApp: fonnte | cloud | waha
WA_PROVIDER=waha
FONNTE_TOKEN=
FONNTE_WEBHOOK_SECRET=
FONNTE_CHAT_DEVICE=
WA_CLOUD_TOKEN=
WA_CLOUD_PHONE_ID=
WA_CLOUD_APP_SECRET=
WA_CLOUD_VERIFY_TOKEN=
WA_CLOUD_VERSION=v23.0        # gunakan versi terbaru
WA_CLOUD_STATUS_TEMPLATE=status_tiket_diperbarui
WAHA_URL=http://127.0.0.1:3000
WAHA_API_KEY=
WAHA_SESSION=default
WAHA_HMAC_KEY=
# LLM
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL_CHAT=deepseek-v4-flash
# Lainnya
PPKPT_CONTACT_PHONE=
RATE_LIMIT_PER_HOUR=20
RETENTION_DAYS=90
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

Rahasia tidak pernah di-commit atau ditulis di dalam skrip.

---

## 15. Keputusan Arsitektur (ADR)

| # | Keputusan | Alasan | Status |
|---|---|---|:---:|
| ADR-01 | Webhook → queue | LLM lambat | 🧪 |
| ADR-02 | RAG + sumber wajib | Cegah halusinasi | 🔵 |
| ADR-03 | Abstraksi LLM | Hindari lock-in | 🧪 |
| ADR-04 | Tool lewat allowlist per profil | Batasi risiko injeksi | 🧪 |
| ADR-05 | Tool write = draft; finalisasi di kode | LLM tidak boleh mengubah data inti | 🧪 |
| ADR-07 | Deteksi darurat deterministik mendahului LLM | Keselamatan | 🧪 |
| ADR-08 | Lock per kontak | Urutan & konsistensi | 🧪 |
| ADR-10 | Routing keluhan berbasis tabel `units` | Dapat diaudit | 🧪 |
| ADR-14 | Kasus sensitif tidak membuat tiket | Hindari menyimpan detail | 🧪 |
| **ADR-15** | Backend baru memakai Router + profil agen + AgentRunner, bukan Orchestrator/Planner/Reflector | Lebih sederhana dan cepat untuk uji coba; mengurangi panggilan LLM | 🧪 |
| **ADR-16** | Agen sebagai konfigurasi (tabel `agent_profiles`), bukan kode per unit | Unit baru tanpa deploy; prompt dan pengujian tidak berlipat | 🧪 |
| **ADR-17** | Deteksi keselamatan di webhook, **sebelum** penyimpanan | Menjamin isi sensitif tidak tersimpan | 🧪 |
| **ADR-18** | Adapter penyedia WhatsApp (Fonnte/Cloud/WAHA) | Bisa pindah ke jalur resmi tanpa mengubah logika | 🧪 |
| **ADR-19** | Insight dan rekomendasi berbasis aturan, bukan LLM | Terperiksa, tanpa data keluar | 🧪 |
| **ADR-20** | Riwayat: metrik permanen, isi percakapan 90 hari | Kebutuhan laporan dan evaluasi vs privasi | 🧪 |
| **ADR-21** | PIC memakai dashboard; WA ke PIC opsional | Tanpa nomor PIC, risiko blokir lebih kecil, status tercatat | 🧪 |
| **ADR-22** | Dashboard dan backend terpisah; pembatasan data di backend | Keamanan tidak bergantung pada tampilan | 🧪 |

---

## 16. Roadmap

| Fase | Fokus | Status |
|:---:|---|:---:|
| 0 | Fondasi: skema, antrean, webhook idempoten | 🧪 |
| 1 | Percakapan + agen + draft/konfirmasi tiket | 🧪 |
| 2 | Keselamatan sebelum penyimpanan | 🧪 |
| 3 | Dashboard, peran, laporan, insight | 🧪 |
| **Gerbang** | **Pasang, `migrate`, `php artisan test`, uji WAHA/Cloud API end-to-end** | 🟡 |
| 4 | Basis pengetahuan 15–25 dokumen resmi + tinjauan mutu | 🟡 |
| 5 | Perbaikan temuan Lampiran E (audit log, circuit breaker, dll.) | 🟡 |
| 6 | Uji coba terbatas (jadwal usulan: 4 minggu persiapan, 6 operasional, 1 evaluasi) | 🟡 |
| 7 | RAG embedding, verifikasi NIM, jalur resmi WhatsApp penuh | 🟡 |

---

## 17. Risiko & Mitigasi

| Risiko | Mitigasi | Status |
|---|---|:---:|
| Jawaban salah/halusinasi | Sumber wajib, "belum tahu", tinjauan sampel, anjuran konfirmasi ke unit | 🟡 |
| Pesan sensitif tidak terdeteksi | Perluas kata kunci bersama Satgas, instruksi prompt, tinjauan mingguan | 🟡 |
| Nomor WA diblokir | Jalur resmi; bila tidak resmi: hanya membalas, throttle, nomor cadangan | 🔵 |
| Biaya pesan/LLM | Pantau jumlah balasan; kuota dan circuit breaker (belum ada) | 🟡 |
| Kebocoran data | Enkripsi, peran, retensi; tambah log audit dan MFA | 🔵 |
| PIC tidak menanggapi | Metrik waktu tanggapan dan tiket belum ditanggapi; dilaporkan apa adanya | 🧪 |
| Kunci rahasia bocor | Simpan di `.env`, ganti bila terpapar, batasi akses API WAHA | 🟡 |
| Izin institusi | Libatkan UPT TIK, Satgas PPKPT, Humas sejak awal | 🟡 |

---

## 18. Asumsi yang Harus Diverifikasi 🟡

- [ ] **Cloud API:** versi API terbaru, format payload webhook, persyaratan verifikasi bisnis dan nomor, persetujuan template, biaya pesan setelah kuota gratis, kelayakan pembebasan biaya untuk lembaga pemerintah/nirlaba.
- [ ] **WAHA:** nama field payload webhook (`id`, `from`, `fromMe`, `body`), lokasi volume sesi, perilaku sesi saat putus.
- [ ] **Fonnte:** hanya bila masih dipakai (format payload, anti-spam, retry).
- [ ] **DeepSeek:** tool calling `deepseek-v4-flash`, kebijakan data, lokasi pemrosesan, harga.
- [ ] **Laravel MCP:** kompatibilitas `laravel/mcp` dan pemuatan `routes/ai.php`.
- [ ] **Regulasi:** UU PDP, kebijakan data USK, izin penggunaan nama dan logo.
- [ ] **Nomor layanan krisis** (112, 119 ext. 8) dan **nomor PPKPT**.
- [ ] **PIC per unit** dan akun dashboard (dekan, kepala pustaka).
- [ ] **Retensi tiket** dan kebijakan arsip kampus.
- [ ] **Notifikasi PPKPT otomatis** — apakah Satgas menginginkannya.
- [ ] **Ambang Smart Insight** disesuaikan dengan kebijakan kampus.

---

## 19. Struktur Repositori

```text
backend/ (Laravel)
├── app/
│   ├── Http/Controllers/Api/{WebhookController,AdminController}.php
│   ├── Jobs/{ProcessIncomingMessage,SendWhatsApp}.php
│   ├── Mcp/{Servers/CampusServer.php,Tools/*.php}
│   ├── Models/{Unit,Contact,IncomingMessage,Complaint,ComplaintEvent,KnowledgeDocument,AgentProfile,Interaction,SensitiveEvent,User}.php
│   └── Services/{Safety,Bot,Router,AgentRunner,Tools,Knowledge}.php
│       └── Wa/Wa.php
├── config/campus.php
├── database/{migrations,seeders/CampusSeeder.php}
├── routes/{api.php,ai.php,console.php}
└── tests/Feature/AgentTest.php

frontend/ (statis, tanpa build)
├── index.html   ├── app.js   ├── config.js   └── logo.png (opsional, perlu izin USK)
```

---

## 📎 Lampiran

### A. Kontrak webhook masuk

```jsonc
// Fonnte: POST /api/v1/webhook/fonnte/{secret}
{ "device":"628…", "sender":"628…", "message":"isi" }

// Cloud API: GET /api/v1/webhook/whatsapp (verifikasi) dan POST (header X-Hub-Signature-256)
{ "entry":[{ "changes":[{ "value":{
    "metadata":{ "phone_number_id":"…" },
    "messages":[{ "id":"wamid…", "from":"628…", "type":"text", "text":{ "body":"isi" } }] } }] }] }

// WAHA: POST /api/v1/webhook/waha (header X-Webhook-Hmac, X-Webhook-Hmac-Algorithm: sha512)
{ "event":"message", "session":"default",
  "payload":{ "id":"…", "from":"628…@c.us", "fromMe":false, "body":"isi" } }
```

### B. Skema tool `draft_ticket`

```json
{ "unit_code":"FT",
  "category":"ac|listrik|jaringan|air_toilet|perabot|proyektor|lainnya",
  "location":"Gedung B, ruang B2-3",
  "problem":"AC tidak dingin",
  "since":"kemarin (opsional)" }
```

### C. Pesan standar dan template Meta

Balasan dalam jendela 24 jam (tanpa persetujuan): sambutan, draft laporan, nomor tiket, jawaban + sumber, "belum tahu", rujukan darurat.

Template untuk diajukan (kategori **Utility**, bahasa `id`):

| Nama | Isi (variabel) |
|---|---|
| `status_tiket_diperbarui` *(dipakai kode)* | Halo, status tiket {{1}} Anda kini: {{2}}. Ketik STATUS diikuti kode tiket untuk melihat rincian, atau ketik STOP untuk berhenti menerima pesan. |
| `info_tambahan_tiket` | Halo, petugas memerlukan informasi tambahan untuk tiket {{1}}. Mohon balas pesan ini dengan keterangan lokasi atau kondisi terbaru. Ketik STOP untuk berhenti menerima pesan. |
| `tiket_selesai` | Halo, tiket {{1}} telah ditandai selesai. Jika masalah belum teratasi, balas pesan ini agar kami teruskan kembali ke petugas. Ketik STOP untuk berhenti menerima pesan. |

Dua template terakhir belum terhubung ke kode (saat ini satu nama template untuk semua status).

### D. Referensi kode kunci

| File | Peran |
|---|---|
| `Http/Controllers/Api/WebhookController.php` | Tiga endpoint webhook, dedupe, keselamatan sebelum simpan |
| `Services/Safety.php` | Pola darurat + template |
| `Services/Router.php` · `AgentRunner.php` · `Tools.php` | Inti agen |
| `Services/Wa/Wa.php` | Adapter penyedia WhatsApp |
| `Http/Controllers/Api/AdminController.php` | API dashboard, laporan, insight |
| `database/seeders/CampusSeeder.php` | Unit uji coba, profil agen, akun admin |

### E. Temuan tinjauan kode (status)

**Sudah diperbaiki:** riwayat percakapan setelah tool call; `/stats` tanpa batasan peran; pola "mau mati"; dedupe yang memicu 500 berulang; draft lama yang bisa dikonfirmasi `YA`.

**Masih terbuka:**

| Prioritas | Temuan |
|:---:|---|
| Tinggi | Job tidak sepenuhnya idempoten (balasan bisa ganda jika gagal setelah kirim) dan belum punya `$timeout` yang cukup untuk loop agen |
| Tinggi | Jalur pesan darurat tanpa rate limit |
| Tinggi | Tidak ada log audit tindakan admin (termasuk membuka sampel percakapan); tidak ada MFA |
| Sedang | Penyamaran PII hanya angka 8+ digit berurutan (belum nomor ber-pemisah/email) |
| Sedang | Tidak ada pembatasan laju pengiriman WhatsApp dan tidak ada circuit breaker/kuota biaya LLM |
| Sedang | `check_ticket_status` (agen/MCP) tidak memeriksa pemilik tiket |
| Sedang | Router bergantung pada tanda "?" untuk keluar dari sesi fasilitas |
| Sedang | Draft, sesi, dedupe, dan limit bergantung pada Redis (hilang bila dihapus) |
| Sedang | Frontend: daftar Dokumen dan Kasus sensitif baru menampilkan halaman pertama |
| Rendah | `sender_hash` memakai `APP_KEY` (rotasi kunci merusak data terenkripsi); token admin di `sessionStorage` tanpa CSP |
| Rendah | Pencarian dokumen berbasis kata kunci; status sesi WAHA belum dipantau |

---

> 📌 **Dokumen ini hidup.** Setiap perubahan keputusan dicatat di §15. Ubah badge 🧪 menjadi 🟢 hanya setelah tes dan uji manual benar-benar lulus.
