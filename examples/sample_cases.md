# Contoh Kasus Rujukan

## Kasus 1: CHF + Komorbiditas Multipel (VALID)

```
Pasien Ny. Siti Aminah, usia 67 tahun, datang ke Puskesmas Sehat Sentosa dengan keluhan 
sesak napas yang memberat sejak 3 hari terakhir disertai bengkak pada kedua kaki. Pasien 
memiliki riwayat Diabetes Mellitus tipe 2 sejak 10 tahun dengan kontrol gula darah buruk, 
serta Hipertensi grade II yang tidak terkontrol. 

Pada pemeriksaan didapatkan: TD 180/110 mmHg, Nadi 110x/menit ireguler, RR 28x/menit, 
SpO2 91%, GDS 385 mg/dL, ronki basah halus di kedua basal paru, edema pitting kedua 
tungkai bawah.

Tindakan yang sudah dilakukan di FKTP:
- Pemasangan O2 nasal kanul 3 lpm
- Injeksi Furosemide 20mg IV
- Captopril 25mg sublingual
- Insulin rapid acting 10 IU subkutan
- EKG: atrial fibrilasi rapid ventricular response
- Monitoring vital sign selama 2 jam, kondisi tidak membaik

Diagnosis kerja: Congestive Heart Failure (CHF) ec Hypertensive Heart Disease (HHD) 
NYHA III-IV + Diabetes Mellitus Tipe 2 tidak terkontrol + Atrial Fibrilasi Rapid 
Ventricular Response.

Pasien dirujuk ke RSUD dr. Soetomo untuk tatalaksana gagal jantung akut dengan 
komorbiditas multipel yang memerlukan echocardiografi, pemeriksaan BNP/pro-BNP, 
konsultasi Sp.JP dan Sp.PD-KEMD, serta kemungkinan rawat inap ICU/ICCU.
```

**Expected Output:**
- Status: **VALID**
- TACC: 4/4 TERPENUHI (T: SpO2 91%, A: 67 tahun, C1: CHF NYHA III-IV, C2: 4 penyakit)
- FKTP: **TIDAK** (CHF bukan 144 FKTP)
- RRNS: **0%** (RENDAH)

---

## Kasus 2: Hipertensi Tanpa Komplikasi (BLOCKED)

```
Pasien Tn. Ahmad, usia 45 tahun, datang ke Puskesmas Harapan Jaya dengan keluhan 
pusing sejak 1 minggu. Tidak ada keluhan sesak, nyeri dada, atau gangguan penglihatan. 
Pada pemeriksaan: TD 160/95 mmHg, Nadi 80x/menit reguler, RR 18x/menit, SpO2 98%. 
Tidak ada kelainan pada pemeriksaan fisik lainnya.

Tindakan di FKTP: Pemberian Amlodipine 10mg.
Diagnosis: Hipertensi grade II.
Dirujuk ke RSUD untuk konsultasi Sp.JP.
```

**Expected Output:**
- Status: **BLOCKED**
- TACC: 0/4 TERPENUHI
- FKTP: **YA** (Hipertensi tanpa komplikasi masuk 144 FKTP)
- RRNS: **100%** (TINGGI) — 4×25% + 20% + 0% = 120% → max 100%

---

## Kasus 3: Data Tidak Lengkap (MANUAL_REVIEW)

```
Pasien Ny. Budi, usia tidak diketahui, datang dengan keluhan batuk berdahak. 
Dirujuk ke RS untuk pemeriksaan lebih lanjut. Tidak ada data tanda vital 
atau tindakan yang dilakukan.
```

**Expected Output:**
- Status: **MANUAL_REVIEW**
- TACC: sebagian DATA_KURANG
- Skor RRNS: tinggi karena data tidak lengkap
