# Kriteria TACC — Referensi

Berdasarkan Peraturan BPJS Kesehatan No. 2 Tahun 2024 tentang Sistem Rujukan Berjenjang.

## T — Time (Waktu)

Kriteria terpenuhi jika **salah satu** kondisi berikut:

- Kondisi yang memerlukan penanganan **SEGERA/EMERGENSI**
- SpO2 < 95%, TD > 180/110, syok
- Kasus yang telah ditangani di FKTP > 3 hari **tanpa perbaikan klinis**
- Kasus akut yang membutuhkan **intervensi spesialistik dalam < 24 jam**
- Kasus yang memerlukan pemeriksaan penunjang **tidak tersedia di FKTP**
- Kondisi yang memerlukan **monitoring intensif** (ICU/ICCU/HCU)

**Contoh**: Serangan jantung akut, stroke akut, trauma berat, status epileptikus, krisis hipertensi dengan kerusakan organ target.

## A — Age (Usia)

Kriteria terpenuhi jika **salah satu** kondisi berikut:

- **Neonatus** (0-28 hari) dengan komplikasi
- Bayi prematur atau BBLR yang memerlukan perawatan khusus
- **Pasien geriatri** (≥ 60 tahun) dengan kondisi kompleks/multi-organ
- Usia ekstrem yang mempengaruhi prognosis dan tatalaksana
- Ibu hamil **risiko tinggi** berdasarkan skor Poedji Rochjati ≥ 6

## C1 — Complication (Komplikasi)

Kriteria terpenuhi jika **salah satu** kondisi berikut:

- Komplikasi yang **TIDAK dapat ditangani** dengan fasilitas di FKTP
- Komplikasi yang **mengancam nyawa** (life-threatening)
- Komplikasi yang memerlukan **tindakan/prosedur spesialistik**
- Perburukan kondisi meskipun sudah diterapi adekuat di FKTP
- Diagnosis utama sendiri merupakan kondisi berat di luar kompetensi FKTP

**Contoh**: CHF NYHA III-IV, AF RVR, edema paru, ketoasidosis diabetikum, sepsis, stroke.

## C2 — Comorbidity (Komorbiditas)

Kriteria terpenuhi jika:

- Pasien dengan **≥ 2 penyakit penyerta aktif**
- Komorbiditas yang mempersulit/memperburuk penatalaksanaan diagnosis utama
- Interaksi antar penyakit yang memerlukan penanganan **terintegrasi multi-spesialis**

**Contoh**: CHF + DM tipe 2 + Hipertensi = 3 penyakit aktif → TERPENUHI.

## Aturan Penentuan Status

| Kondisi | Status |
|---------|--------|
| ≥ 1 TACC terpenuhi + tindakan FKTP terdokumentasi | **VALID** |
| 0 TACC terpenuhi + diagnosis masuk 144 FKTP | **BLOCKED** |
| 0 TACC terpenuhi + diagnosis TIDAK masuk 144 | **MANUAL_REVIEW** |
| Data klinis tidak lengkap | **MANUAL_REVIEW** |
