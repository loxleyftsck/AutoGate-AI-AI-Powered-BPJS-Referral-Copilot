# AutoGate AI — AI-Powered BPJS Referral Copilot 🏥

> **Implementasi Multi-Stage LLM Pipeline untuk Otomasi Validasi Rujukan Berjenjang BPJS Kesehatan Berdasarkan Kriteria TACC**
>
> Memvalidasi kepatuhan rujukan dokter FKTP terhadap kriteria TACC (Time, Age, Complication, Comorbidity) menggunakan pipeline LLM multi-tahap di [Langflow](https://langflow.org).

[![Langflow](https://img.shields.io/badge/Langflow-1.9.2-blue?logo=data:image/svg+xml;base64,PHN2Zz48L3N2Zz4=)](https://langflow.org)
[![Ollama](https://img.shields.io/badge/Ollama-qwen2.5%3A7b--instruct-green)](https://ollama.com)
[![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-purple)](https://openai.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🎯 Apa Itu AutoGate AI?

AutoGate AI adalah **copilot validasi rujukan** yang membantu petugas verifikasi BPJS dan FKTP (Puskesmas) mengecek apakah rujukan pasien ke Rumah Sakit sudah sesuai dengan kebijakan BPJS Kesehatan.

### Fitur Utama

- ✅ **Ekstraksi Data Terstruktur** — Mengekstrak informasi pasien dari catatan rujukan dokter secara otomatis
- ✅ **Validasi Kriteria TACC** — Mengevaluasi 4 kriteria rujukan: Time, Age, Complication, Comorbidity
- ✅ **Cek Kompetensi FKTP** — Mencocokkan diagnosis dengan 144 diagnosa kompetensi Puskesmas
- ✅ **Skor Risiko RRNS** — Menghitung Rasio Rujukan Non-Spesialistik secara deterministik
- ✅ **Laporan Audit** — Menghasilkan laporan standar healthcare yang siap cetak

### Bukan Alat Diagnostik

> ⚠️ **DISCLAIMER**: AutoGate AI adalah alat validasi kebijakan. Sistem ini **BUKAN** alat diagnostik dan **TIDAK** menggantikan penilaian klinis dokter. Keputusan medis sepenuhnya berada pada dokter yang merawat.

---

## 📁 Struktur Proyek

```
healthcare-ai/
├── README.md                  # Dokumentasi ini
├── LICENSE                    # MIT License
├── .gitignore                 # Git ignore rules
│
├── workflows/                 # Langflow workflow files
│   ├── autogate_openai.json               # Versi OpenAI (gpt-4o-mini)
│   └── autogate_ollama_qwen2.5_7b.json    # Versi Ollama (qwen2.5:7b-instruct)
│
├── docs/                      # Dokumentasi teknis
│   ├── ARCHITECTURE.md        # Arsitektur pipeline
│   ├── TACC_CRITERIA.md       # Referensi kriteria TACC
│   └── FKTP_144.md            # Daftar 144 diagnosa FKTP
│
└── examples/                  # Contoh kasus
    └── sample_cases.md        # Contoh catatan rujukan dokter
```

---

## 🚀 Quick Start

### Prasyarat

- [Langflow](https://langflow.org) versi **1.9.2** atau lebih baru
- Pilih salah satu LLM backend:
  - **OpenAI API** — Butuh API key dari [platform.openai.com](https://platform.openai.com)
  - **Ollama** (lokal, gratis) — Butuh [Ollama](https://ollama.com) + model `qwen2.5:7b-instruct`

### Instalasi

#### Opsi A: Ollama (Lokal, Gratis)

```bash
# 1. Install Ollama
# Download dari https://ollama.com

# 2. Pull model yang direkomendasikan
ollama pull qwen2.5:7b-instruct-q4_K_M

# 3. Install Langflow
pip install langflow==1.9.2

# 4. Jalankan Langflow
langflow run

# 5. Import workflow
# Buka browser → http://localhost:7860
# Import file: workflows/autogate_ollama_qwen2.5_7b.json
```

#### Opsi B: OpenAI API

```bash
# 1. Install Langflow
pip install langflow==1.9.2

# 2. Jalankan Langflow
langflow run

# 3. Import workflow
# Buka browser → http://localhost:7860
# Import file: workflows/autogate_openai.json

# 4. Masukkan OpenAI API Key di setiap node OpenAI
```

### Rekomendasi Hardware (Ollama)

| GPU VRAM | Model | Performa |
|----------|-------|----------|
| 4 GB | `qwen2.5:3b` | ⭐⭐ Minimal |
| **6 GB** | **`qwen2.5:7b-instruct`** | **⭐⭐⭐⭐ Recommended** |
| 8 GB | `gemma2:9b` | ⭐⭐⭐⭐ |
| 12+ GB | `phi4:14b` | ⭐⭐⭐⭐⭐ Best |

---

## 🏗️ Arsitektur Pipeline

```
[Input Rujukan Dokter]
        │
        ▼
[Layer 1: Ekstraksi Data] ── LLM mengekstrak data terstruktur (JSON)
        │
        ▼
[Layer 2: Policy Validation] ── LLM mengevaluasi TACC + FKTP compliance
        │
        ▼
[Layer 3: Risk Scoring] ── LLM menghasilkan laporan audit + skor RRNS
        │
        ▼
[Output: Laporan Audit BPJS]
```

### Detail Node

| No | Node | Tipe | Fungsi |
|----|------|------|--------|
| 1 | Catatan Rujukan Dokter | TextInput | Input teks rujukan |
| 2 | Prompt Ekstraksi Data | Prompt | Template ekstraksi JSON |
| 3 | LLM Ekstraksi | OpenAI/Ollama | Menghasilkan JSON terstruktur |
| 4 | Prompt Policy Validation | Prompt | Template validasi TACC |
| 5 | LLM Policy Engine | OpenAI/Ollama | Evaluasi TACC + status rujukan |
| 6 | Prompt Risk Scoring | Prompt | Template laporan audit |
| 7 | LLM Risk Scoring | OpenAI/Ollama | Menghitung RRNS + laporan akhir |
| 8 | Chat Output | ChatOutput | Menampilkan hasil |

---

## 📋 Contoh Output

```
AUTOGATE AI - Laporan Validasi Rujukan BPJS

[1] RINGKASAN KEPUTUSAN
Status Rujukan    : VALID
Tingkat Risiko    : RENDAH
Skor RRNS         : 0%
Probabilitas Fraud: LOW

[3] PENILAIAN KRITERIA TACC
No  Kriteria        Status              Bukti Klinis
1   Time (T)        TERPENUHI           SpO2 91%, TD 180/110, perlu ICU
2   Age (A)         TERPENUHI           Usia 67 tahun, penyakit kompleks
3   Complication    TERPENUHI           CHF NYHA III-IV, AF RVR
4   Comorbidity     TERPENUHI           CHF + DM + Hipertensi (3 penyakit)
Total Terpenuhi: 4 dari 4

[5] PERHITUNGAN SKOR RISIKO
Langkah 1: 0 TIDAK_TERPENUHI × 25% = 0%
Langkah 2: TIDAK masuk FKTP → 0%
Langkah 3: YA terdokumentasi → 0%
TOTAL = 0% + 0% + 0% = 0%
```

---

## 📚 Referensi Kebijakan

- **Peraturan BPJS Kesehatan No. 2 Tahun 2024** — Kriteria TACC untuk rujukan berjenjang
- **Permenkes No. 5 Tahun 2014** — 144 diagnosa kompetensi FKTP (Puskesmas)
- **PMK No. 28 Tahun 2014** — Pedoman Pelaksanaan Program JKN

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b fitur/fitur-baru`)
3. Commit perubahan (`git commit -m 'Tambah fitur baru'`)
4. Push ke branch (`git push origin fitur/fitur-baru`)
5. Buat Pull Request

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

---

<p align="center">
  <strong>AutoGate AI v1.0</strong> — AI-Powered BPJS Referral Copilot<br>
  Implementasi Multi-Stage LLM Pipeline untuk Otomasi Validasi Rujukan Berjenjang BPJS Kesehatan
</p>
