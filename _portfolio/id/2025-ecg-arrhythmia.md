---
title: Klasifikasi Aritmia Menggunakan ECG Terinterpolasi
collection: portfolio
permalink: /id/projects/ecg-arrhythmia/
excerpt: Riset tesis S2 yang mengintegrasikan interpolasi numerik, penyeimbangan kelas, morfologi ECG, pembelajaran mendalam, validasi statistik, dan konteks penelitian bersumber hibah.
date: 2026-01-30
lang: id
translation_url: /projects/ecg-arrhythmia/
project_stage: S2 Informatika
project_type: Riset Tesis
status: Tesis Selesai / Pengembangan Jurnal Berjalan
---
<p class="odm-kicker">S2 · Metode Numerik × Pemrosesan Sinyal × Pembelajaran Mendalam × Riset</p>

### Pendekatan Metode Numerik untuk Interpolasi Bentuk Gelombang Elektrokardiogram dan Klasifikasi Aritmia

Ini adalah jalur riset utama S2. Pertanyaannya: apakah interpolasi yang berlandaskan matematika dapat memperbaiki beat ECG sintetis dari proses penyeimbangan kelas dan meningkatkan klasifikasi aritmia berikutnya?

<div class="odm-supervisor-note">
<strong>Pembimbing riset.</strong> <strong>Assoc. Prof. Dr. Putu Harry Gunawan, S.Si., M.Si., M.Sc. [PHN]</strong> membimbing riset tesis S2 ini.
</div>

## Konteks penelitian bersumber hibah

Jalur riset S2 terhubung dengan **Hibah Penelitian Nasional DRTPM 2025** pada skema penelitian pascasarjana/tesis magister (**PPS–PTM**):

- **Judul proyek:** *Pengembangan Model Numerik untuk Menghampiri Gelombang ECG Aritmia*.
- **Ketua peneliti:** **Assoc. Prof. Dr. Putu Harry Gunawan, S.Si., M.Si., M.Sc. [PHN]**.
- **Peran saya:** **Anggota Peneliti Mahasiswa**, dengan kontribusi pada pemodelan numerik dan analisis sinyal ECG.

## Kerangka riset

**MIT-BIH Arrhythmia Database → prapemrosesan → pembagian data terstratifikasi → SMOTE hanya pada data latih → segmentasi fisiologis P/QRS/T → interpolasi adaptif → klasifikasi pembelajaran mendalam → validasi statistik**

### Metode interpolasi

- Bernstein
- Bézier–Bernstein
- Lagrange–Chebyshev

### Pengklasifikasi

- CNN
- CNN–LSTM
- CNN–BiLSTM

Lima varian data latih dievaluasi pada tiga pengklasifikasi: **15 skenario eksperimen**.

## Hasil akhir tesis terpilih

- Skenario terbaik: **SMOTE + Lagrange–Chebyshev + CNN–BiLSTM**.
- Macro F1-score: **0,9580**.
- Macro specificity: **0,9928**.
- Balanced accuracy: **0,9563**.
- MCC / Cohen's kappa: **0,9614**.
- Validasi statistik: **uji McNemar + 5.000 paired bootstrap resamples**.

Salah satu hasil penting adalah bahwa proposal awal memperkirakan keluarga Bernstein akan mengungguli Lagrange–Chebyshev, tetapi bukti akhir justru mendukung Lagrange–Chebyshev pada konfigurasi terkuat.

> **Proposal adalah rencana, bukan ramalan.**

## Paper konferensi vs tesis final

Hasil ini sengaja dipisahkan.

- **Paper konferensi ICDSG 2025:** Lagrange–Chebyshev + **CNN–LSTM**, dengan akurasi **0,9691** dan macro F1 **0,9315**.
- **Tesis final S2:** perbandingan 15 skenario yang lebih luas; model terbaik **CNN–BiLSTM**, macro F1 **0,9580**.

## Luaran riset

- [Paper konferensi ICDSG 2025](/publication/2025-11-26-ecg-lc-cnn-lstm)
- Tesis magister selesai **30 Jan 2026**
- Pengembangan jurnal pasca-S2: **masih dikerjakan**

Untuk linimasa metodologis yang lebih luas dan pertanyaan riset berikutnya, gunakan **Riset** pada navigasi utama.
