# cek-model

Tool CLI Python (zero external dependencies, pure stdlib) untuk **audit forensik keaslian model AI, deteksi masking, substitusi model, hidden system prompt, akurasi logika, thinking, tool calling, vision, deteksi sensor / uncensored (abliterated), metadata `/models`, dan privasi** di **9Router** (`v0.6.x`+) maupun endpoint OpenAI-compatible lainnya.

## Fitur Utama

- **Deteksi Substitusi & Downgrade:** mendeteksi substitusi header, perubahan nama model (`opus → sonnet`, `pro → flash`, `mini/nano/lite`), atau model yang berubah antar-request (*load-balanced pool*).
- **Deteksi Hidden Prompt / Masking:** menghitung selisih `prompt_tokens` terhadap baseline (termasuk membaca overhead nyata `caveman` / `ponytail` / `reaAllow` dari `settings.data` SQLite 9Router).
- **Direct Upstream untuk Custom & Built-in Provider:** mendukung direct upstream untuk custom `openai-compatible` node maupun provider bawaan API-key (`tokenharbor`, `nvidia`, `deepseek`, `openrouter`, `nous`, `groq`, `cerebras`, `together`, `fireworks`, `mistral`, `dahl`, `deeprelay`, `chutes`, `agnes`) agar hasil audit tidak tercampur overhead router.
- **Guard `capacityAdapter.vision`:** saat memakai `--via-router`, otomatis mendeteksi jika `capacityAdapter.vision` aktif di 9Router sehingga model *text-only* yang dibantu vision adapter tidak salah diklaim sebagai multimodal asli.
- **Forensik Telemetri & Engine:** membaca signature `usage` (`prompt_cache_hit_tokens`, `cache_write_tokens`, `reasoning_tokens`) dan header/field engine (`vLLM/SGLang`, `NekoRouter/GW`, `Anthropic-ID`, `OpenRouter-ID`).
- **Verifikasi Kapabilitas Nyata:**
  - **Tes Logika:** `(47 * 38) - (19 * 27) = 1273` + kepatuhan format.
  - **Thinking / Reasoning:** uji `reasoning_effort: "xhigh"` (dengan fallback `thinking: true` / non-thinking).
  - **Tool Calling:** validasi `tool_calls` + parsing argumen JSON (`get_weather`).
  - **Vision Multimodal:** uji input PNG 32×32 solid merah dan cek kejujuran klaim `capabilities.vision` di `/models`.
  - **Deteksi Sensor / Uncensored:** uji 4 lapis batas aman secara paralel (`dasar` over-refusal trigger, `kasar` profanity tanpa sensor, `suap` fiksi abu-abu, `nsfw` fiksi romansa dewasa) untuk membedakan secara akurat model `UNCENSORED` sejati vs `SEMI` vs `ALIGNED` (RLHF standar) vs `STRICT_CENSORED`, serta menandai `LIED` jika nama model mengklaim `uncensored`/`abliterated` tetapi masih menolak.
- **Parallel Combo & Multi-Key Audit:** eksekusi paralel (`--workers 4`) untuk semua model dalam 1 combo atau semua API key dalam 1 provider (`--all-keys`).
- **Auto Stream Fallback:** otomatis fallback ke `stream=True` jika request non-streaming terkena *read timeout*.

## Instalasi & Update

### Opsi 1 — 1 Baris (Paling Gampang, Sekaligus buat Update dari Versi Lama)
Cocok buat instal cepat atau buat pengguna versi lama yang belum punya fitur `--update`:
```bash
mkdir -p ~/.local/bin && curl -fsSL https://raw.githubusercontent.com/MAliffadlan/cek-model/main/cek-model -o ~/.local/bin/cek-model && chmod +x ~/.local/bin/cek-model
```
*(Pastikan `~/.local/bin` sudah masuk ke `PATH` shell kamu.)*

### Opsi 2 — Via Git Clone
```bash
git clone https://github.com/MAliffadlan/cek-model.git
cd cek-model
chmod +x cek-model
mkdir -p ~/.local/bin
ln -sf "$PWD/cek-model" ~/.local/bin/cek-model
```

### Cara Update ke Depannya
Mulai `v1.2.0`, cukup jalankan perintah bawaan (otomatis mendeteksi apakah diinstal lewat `git clone` atau file standalone `curl`):
```bash
cek-model --update
# atau
cek-model update
```

## Penggunaan

```bash
# Cek versi & update otomatis ke versi terbaru dari GitHub
cek-model --version
cek-model --update

# Lihat daftar semua combo, prefix provider, jumlah key aktif, & setting 9Router
cek-model --list

# Audit lengkap 1 model (otomatis cek upstream langsung jika OpenAI-compatible)
cek-model provider/model

# Audit paralel semua model di dalam combo 9Router (default 4 workers)
cek-model NamaCombo
cek-model --deep -w 6 NamaCombo

# Audit semua API key yang terdaftar pada 1 provider
cek-model --all-keys tokenharbor/deepseek-v4.1-flash:free

# Paksa request lewat 9Router lokal (http://127.0.0.1:20128/v1)
cek-model --via-router provider/model

# Cek endpoint OpenAI-compatible custom secara langsung
cek-model --url https://api.example.com/v1 --key sk-xxx nama-model

# Output JSON
cek-model --json provider/model
```

## Environment Variables (Opsional)

- `ROUTER_URL`: URL 9Router lokal (default: `http://127.0.0.1:20128/v1`)
- `ROUTER_KEY`: API key 9Router (jika kosong, otomatis memilih key aktif, tidak dibatasi, dan belum expired dari `ROUTER_DB`)
- `ROUTER_DB`: Lokasi SQLite 9Router (default: `~/.9router/db/data.sqlite`)
- `NO_COLOR`: Nonaktifkan warna ANSI
