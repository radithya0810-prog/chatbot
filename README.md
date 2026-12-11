# Chatbot — JAWA AI

Chatbot web ringan berbasis Node.js dengan **streaming respons real-time**, render **Markdown**, dan **rumus KaTeX**. API key OpenRouter disimpan di sisi server, tidak pernah dikirim ke browser.

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)
![Tanpa dependency](https://img.shields.io/badge/dependencies-0-blue)
![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-6E56CF)

---

## Fitur

- **Streaming**: jawaban muncul bertahap token demi token (SSE), seperti aplikasi chat modern.
- **Markdown + KaTeX**: judul, daftar, tabel, blok kode, dan rumus matematika dirender rapi.
- **Tema otomatis**: terang/gelap mengikuti pengaturan sistem (`prefers-color-scheme`).
- **Tanpa `npm install`**: hanya memakai modul bawaan Node.js (`http`, `fs`, `path`).
- **Retry otomatis**: mengulang permintaan hingga 3× saat OpenRouter membalas 429/502/503.
- **Launcher Windows** (opsional): jendela aplikasi Chrome + ikon tray, server ikut mati saat jendela ditutup.

## Arsitektur

```
Browser (public/) ──POST /api/chat──▶ server.js ──▶ OpenRouter API
        ◀──────── SSE stream ────────┘
```

Server berperan sebagai proxy: API key tetap di server, browser hanya menerima teks respons.

## Prasyarat

- [Node.js](https://nodejs.org) **18+** (butuh `fetch` bawaan)
- API key dari [OpenRouter](https://openrouter.ai/keys)

## Menjalankan

**Windows PowerShell**

```powershell
$env:OPENROUTER_API_KEY="sk-or-..."
node server.js
```

**Linux / macOS**

```bash
OPENROUTER_API_KEY="sk-or-..." node server.js
```

Buka <http://localhost:3000>.

Menyimpan API key secara permanen di Windows:

```powershell
setx OPENROUTER_API_KEY "sk-or-..."
```

## Konfigurasi

| Variabel | Default | Keterangan |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | — | **Wajib.** API key OpenRouter. |
| `PORT` | `3000` | Port server lokal. |
| `MODEL` | `openrouter/free` | ID model OpenRouter, mis. `openai/gpt-4o-mini`. |

Contoh memakai model lain:

```powershell
$env:MODEL="openai/gpt-4o-mini"; node server.js
```

## Mode jendela + tray (Windows)

| File | Fungsi |
| --- | --- |
| `run.bat` | Menjalankan server lalu membuka Chrome dalam mode aplikasi (420×650). |
| `run_tray.vbs` | Menjalankan `tray.ps1` tanpa jendela konsol. |
| `tray.ps1` | Membuka jendela chat + ikon tray; server dimatikan otomatis saat jendela ditutup. |

Keduanya membutuhkan **Google Chrome** di `PATH`.

## Struktur proyek

```
.
├── server.js          Server HTTP + proxy streaming OpenRouter
├── public/
│   ├── index.html     Kerangka UI
│   ├── modif.css      Tema terang/gelap dan tata letak
│   └── Tampilan.js    Logika chat, SSE, render Markdown
├── run.bat            Launcher Windows
├── run_tray.vbs       Launcher tray tanpa konsol
└── tray.ps1           Ikon tray + manajemen server
```

## API

`POST /api/chat`

```json
{ "messages": [{ "role": "user", "content": "Halo" }] }
```

Respons: `text/event-stream`

```
data: {"type":"content_block_delta","delta":{"type":"text_delta","text":"Halo"}}
```

Error validasi mengembalikan `400`, error upstream diteruskan sesuai status OpenRouter.

## Keamanan

- API key hanya dibaca dari environment server dan **tidak pernah** dikirim ke browser.
- `.env`, `node_modules/`, dan `*.log` sudah diabaikan oleh Git.
- Jangan menulis API key di kode atau commit. Jika key bocor, segera revoke di dashboard OpenRouter.

## Batasan

- Riwayat chat hilang saat tab ditutup (belum ada penyimpanan).
- Model gratis OpenRouter memiliki kuota dan rate limit.
- Markdown dan KaTeX dimuat dari CDN, sehingga UI butuh koneksi internet.

## Lisensi

Belum ditetapkan. Hubungi pemilik repositori untuk penggunaan ulang.

## Pemberitahuan

- Proyek ini bersifat uji coba dan mungkin akan ada bug dan masalah.
