# 🤖 Chat with Codebase — AI Agent (Langflow)

Agent berbasis Langflow untuk **menganalisis kode dan menjawab pertanyaan tentang repository GitHub** secara interaktif.

## 🧠 Arsitektur Flow

```
TextInput (GitHub URL)
        │
        ▼
    Prompt ──────────────────────────────────┐
  (System Prompt: dev assistant)             │
        │                                    │
  ChatInput (pertanyaan user)                │
        │                                    │
        ▼                                    ▼
     Agent (OpenAI) ◄── Tools: URL Fetcher + Composio GitHub API
        │
        ▼
   ChatOutput
```

### Komponen dalam Flow

| Komponen | Fungsi |
|---|---|
| **Text Input** | Input URL repository GitHub (contoh: `https://github.com/owner/repo.git`) |
| **Prompt** | System prompt: *"You are a dev assistant... answer questions about repo logic"* |
| **Chat Input** | Pertanyaan user tentang kode |
| **Agent (OpenAI)** | LLM utama yang memproses dan menjawab (model: OpenAI, temp: 0.1) |
| **URL Component** | Tool untuk fetch konten dari URL GitHub secara remote |
| **Composio GitHub API** | Tool untuk query GitHub: baca file, list direktori, search code, baca README |
| **Chat Output** | Menampilkan jawaban di Playground |

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/YOUR_USERNAME/langflow-ai-agent.git
cd langflow-ai-agent
```

### 2. Install & Jalankan Langflow
```bash
# Via Docker (recommended)
docker compose up -d

# Atau via pip
pip install -r requirements.txt
langflow run
```

### 3. Setup API Keys

Buat file `.env`:
```env
OPENAI_API_KEY=sk-...
COMPOSIO_API_KEY=...   # dari https://platform.composio.dev/auth
```

### 4. Import Flow
- Buka Langflow di `http://localhost:7860`
- Klik **Import** → pilih `flows/chat-with-codebase.json`

### 5. Konfigurasi (⚠️ Wajib)

1. **Text Input** → Isi URL repo GitHub kamu (format: `https://github.com/owner/repo.git`)
2. **Composio GitHub API** → Masukkan Composio API key, pastikan **GitHub Toolkit** sudah diaktifkan
3. **Agent** → Masukkan OpenAI API key

### 6. Aktifkan GitHub Actions di Composio

Buka [platform.composio.dev](https://platform.composio.dev/auth) dan aktifkan actions berikut:
- `Get Repository Content`
- `List Repository Files And Directories`
- `Search Code`
- `Get A Repository Readme`
- `Get A Repository Readme For A Directory`

## 💬 Contoh Pertanyaan

Setelah flow berjalan, kamu bisa tanya:

- *"Jelaskan struktur folder repository ini"*
- *"Bagaimana cara authentication bekerja di codebase ini?"*
- *"Cari semua file yang menggunakan database connection"*
- *"Apa fungsi dari file `main.py`?"*
- *"Apakah ada unit test di repo ini?"*

## 📁 Struktur Repository

```
langflow-ai-agent/
├── flows/
│   └── chat-with-codebase.json   # ← Flow utama
├── components/                    # Custom components (opsional)
├── docs/
│   └── deployment.md
├── scripts/
│   └── setup.sh
├── .github/workflows/
│   └── ci.yml
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## 🔧 Kustomisasi System Prompt

System prompt saat ini:
```
You are a dev assistance and your mission is answer questions about repo logic.
Use {git_source} to query the repository. if this variable is a URL, query remotely
using the URL tool. if it is a path, query locally using Git tool.
```

Kamu bisa ubah prompt ini langsung di node **Prompt** di Langflow untuk menyesuaikan gaya jawaban agent.

## 📄 License

MIT
