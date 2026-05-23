# Arsitektur AutoGate AI Pipeline

## Overview

AutoGate AI menggunakan arsitektur **multi-stage LLM pipeline** di Langflow. Setiap tahap memiliki tanggung jawab spesifik dan menghasilkan output terstruktur yang menjadi input tahap berikutnya.

## Pipeline Flow

```mermaid
graph LR
    A[Text Input<br>Catatan Rujukan] --> B[Prompt<br>Ekstraksi Data]
    B --> C[LLM<br>Extraction]
    C --> D[Prompt<br>Policy Validation]
    D --> E[LLM<br>Policy Engine]
    E --> F[Prompt<br>Risk Scoring]
    F --> G[LLM<br>Risk Scoring]
    G --> H[Chat Output<br>Laporan Audit]
```

## Layer 1: Ekstraksi Data

**Input**: Teks bebas catatan rujukan dokter

**Output**: JSON terstruktur berisi:
```json
{
  "usia": "67",
  "diagnosis_utama": "CHF ec HHD NYHA III-IV",
  "diagnosis_sekunder": "DM Tipe 2 tidak terkontrol, Hipertensi grade II",
  "komplikasi": "AF RVR, edema paru",
  "komorbiditas": "CHF, DM Tipe 2, Hipertensi",
  "jumlah_penyakit_aktif": "4",
  "tanda_vital": "TD 180/110, Nadi 110x, RR 28x, SpO2 91%, GDS 385",
  "tindakan_di_fktp": "O2 nasal kanul, Furosemide IV, Captopril SL, Insulin RA",
  "hasil_penunjang": "EKG: AF RVR",
  "kondisi_membaik": "TIDAK",
  "tingkat_urgensi": "EMERGENSI"
}
```

**Prinsip desain**: LLM hanya mengekstrak, tidak menginterpretasi. Istilah medis disalin persis dari catatan dokter.

## Layer 2: Policy Validation

**Input**: JSON terstruktur dari Layer 1

**System Message berisi**:
- Kriteria TACC (Time, Age, Complication, Comorbidity)
- Ringkasan 144 diagnosa kompetensi FKTP
- Aturan penentuan status (VALID/BLOCKED/MANUAL_REVIEW)

**Output**: Evaluasi TACC terstruktur + status rujukan

**Prinsip desain**: Semua reference knowledge ada di system message (LLM tidak echo system message), bukan di prompt template.

## Layer 3: Risk Scoring

**Input**: Hasil validasi dari Layer 2

**System Message berisi**: Aturan perhitungan RRNS

**Output**: Laporan audit lengkap 9 bagian dengan perhitungan skor RRNS step-by-step

**Prinsip desain**: Perhitungan menggunakan format **worksheet langkah-demi-langkah** untuk memaksa LLM mengevaluasi kondisi sebelum menulis angka.

## Keputusan Desain Kunci

### 1. Policy di System Message, Bukan Prompt
Memasukkan teks kebijakan (3000+ chars) ke dalam prompt template menyebabkan LLM mengecho-nya ke output. System message tidak di-echo oleh LLM.

### 2. Worksheet Calculation
Model 7B tidak bisa melakukan perhitungan kondisional secara langsung. Format worksheet memaksa reasoning step-by-step.

### 3. Preservasi Istilah Medis
Extraction LLM diinstruksikan menyalin istilah medis persis seperti ditulis dokter untuk menghindari halusinasi (contoh: "HHD" menjadi "Hidropi Depresif").
