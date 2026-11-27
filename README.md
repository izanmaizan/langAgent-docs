# Lang Stack — Studi Kasus Agent AI Lokal

> Agent AI lokal berbasis LangChain + LangGraph dengan UI Angular 22, berjalan di Docker Compose dan satu pintu di port `5000`. Semua panggilan LLM lewat 9router (smart proxy dengan fallback 12 model).

| | |
|---|---|
| Peran saya | Developer: arsitektur, backend FastAPI, UI Angular, harness & eval |
| Platform | Web (Angular 22 + Tailwind v4 + daisyUI 5), API (FastAPI), Docker Compose |
| Status | Lokal, aktif dikembangkan |

![Chat dengan contoh RAG](docs/langagent-2-rag.png)

## Masalah yang diselesaikan

Satu tempat untuk mencoba tiga pola agent tanpa menulis ulang UI setiap kali: chat biasa, agent dengan tools (search, Wikipedia, Python REPL, baca file), dan riset multi-agent yang menghasilkan artikel dengan siklus review.

## Fitur utama

- **Chat**: percakapan langsung dengan model, riwayat tersimpan di browser dan bisa dilanjutkan.
- **Tools Agent**: loop tool-calling dengan batas iterasi, deteksi pemanggilan berulang, dan alasan berhenti yang eksplisit.
- **Research**: graf LangGraph (planner → researcher → writer → reviewer ⇄ reviser → finalizer), revisi dibatasi jumlah putaran.
- **Riwayat & konteks**: budget token, kompaksi riwayat lama, dan konteks eksternal dibungkus sebagai data, bukan instruksi.
- **Observability**: trace ke Langfuse, log JSON per request, dan `meta` (versi prompt, token, latensi, alasan berhenti) di setiap respons.
- **UI**: light/dark, markdown + syntax highlight, salin dan ulangi jawaban, responsif (drawer di mobile, rail di tablet).

## Arsitektur

```
localhost:5000
├── /              → Angular 22 UI   (lang-frontend)
├── /api/          → FastAPI + LangChain/LangGraph (lang)
├── /api/docs      → Swagger UI
localhost:7860     → LangFlow        (langflow)
localhost:3000     → Langfuse        (langfuse)
```

Endpoint: `POST /api/chat`, `POST /api/tools`, `POST /api/research`, `GET /api/health`.

## Hasil eval (golden set)

Golden set 12 kasus (4 per mode), dijalankan terhadap API hidup:

| Mode | Lolos | Catatan |
|---|---|---|
| Chat | 4/4 | termasuk kasus penolakan untuk pertanyaan tanpa data |
| Tools | 4/4 | termasuk perhitungan Python (`15^4 = 50625`) |
| Research | 4/4 | bergantung pada pencarian web; kegagalan pencarian ditandai, bukan dikarang |

Penilaian otomatis hanya memeriksa isi wajib dan panjang. Rubrik manual belum diisi.

## Pelajaran

- Pencarian web gagal (sertifikat kedaluwarsa, timeout) lalu model menulis dari pesan error. Solusi: error pencarian dicatat dan writer dipaksa menyatakan data tidak tersedia.
- `truncate` harus menghitung penanda di dalam budget; sebelumnya hasil melewati batas.
- Test harness harus mencocokkan peran prompt secara eksplisit. Pencocokan kata kunci gagal karena prompt saling memuat kata yang sama.

## Keputusan yang belum final

- RAG fase 1 (BM25 via SQLite FTS5, tanpa embedding) masih rencana. Embedding lokal ditunda.
- Kompaksi riwayat masih ekstraktif, belum berbasis LLM.
