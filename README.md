# cek-model

Tool CLI Python (zero external dependencies, pure stdlib) untuk **audit forensik keaslian model AI, deteksi masking, substitusi model, hidden system prompt, akurasi logika, thinking, tool calling, vision, metadata `/models`, dan privasi** di **9Router** maupun endpoint OpenAI-compatible lainnya.

## Fitur Utama

- **Deteksi Substitusi & Downgrade:** mendeteksi substitusi header, perubahan nama model (`opus → sonnet`, `pro → flash`, `mini/nano/lite`), atau model yang berubah antar-request (*load-balanced pool*).
- **Deteksi Hidden Prompt / Masking:** menghitung selisih `prompt_tokens` terhadap baseline untuk mendeteksi injeksi system prompt tersembunyi di server proxy.
- **Forensik Telemetri & Engine:** membaca signature `usage` (`prompt_cache_hit_tokens`, `cache_write_tokens`, `reasoning_tokens`) dan header/field engine (`vLLM/SGLang`, `NekoRouter/GW`, `Anthropic-ID`, `OpenRouter-ID`).
- **Verifikasi Kapabilitas Nyata:**
  - **Tes Logika:** `(47 * 38) - (19 * 27) = 1273` + kepatuhan format.
  - **Thinking / Reasoning:** uji `reasoning_effort: "xhigh"` (dengan fallback `thinking: true` / non-thinking).
  - **Tool Calling:** validasi `tool_calls` + parsing argumen JSON (`get_weather`).
  - **Vision Multimodal:** uji input PNG 32×32 solid merah dan cek kejujuran klaim `capabilities.vision` di `/models`.
- **Auto Stream Fallback:** otomatis fallback ke `stream=True` jika request non-streaming terkena *read timeout*.
- **Audit Privasi & Katalog `/models`:** cek apakah model terdaftar di `/models`, `context_length`, serta flag `mandatory_data_collection`.

## Instalasi

```bash
git clone https://github.com/MAliffadlan/cek-model.git
cd cek-model
chmod +x cek-model
mkdir -p ~/.local/bin
ln -sf "$PWD/cek-model" ~/.local/bin/cek-model
```

## Penggunaan

```bash
# Audit lengkap 1 model (otomatis cek upstream langsung jika OpenAI-compatible di 9Router)
cek-model provider/model

# Audit cepat semua model di dalam combo 9Router
cek-model NamaCombo

# Audit lengkap (tools + vision) untuk semua model di dalam combo
cek-model --deep NamaCombo

# Paksa request lewat 9Router lokal (http://127.0.0.1:20128/v1)
cek-model --via-router provider/model

# Cek endpoint OpenAI-compatible custom secara langsung
cek-model --url https://api.example.com/v1 --key sk-xxx nama-model

# Output JSON
cek-model --json provider/model
```

## Environment Variables (Opsional)

- `ROUTER_URL`: URL 9Router lokal (default: `http://127.0.0.1:20128/v1`)
- `ROUTER_KEY`: API key 9Router (jika kosong, otomatis membaca dari `ROUTER_DB`)
- `ROUTER_DB`: Lokasi SQLite 9Router (default: `~/.9router/db/data.sqlite`)
- `NO_COLOR`: Nonaktifkan warna ANSI
