---
title: Vadim — Valvular Diseases Monitoring System
collection: portfolio
permalink: /id/projects/vadim/
excerpt: Prototipe stetoskop digital yang menggabungkan perangkat lunak mobile/web dan klasifikasi AI untuk bunyi katup jantung; MERIT Award APICTA 2022.
date: 2022-12-11
lang: id
translation_url: /projects/vadim/
project_stage: S1 (bermula Semester 2; dikembangkan untuk APICTA kemudian pada 2022)
project_type: Prototipe Kompetisi Teknologi Kesehatan
status: Prototipe Diarsipkan
---
<p class="odm-kicker">S1 · Perangkat Lunak × AI × Kesehatan · APICTA 2022</p>

**Vadim (Valvular Diseases Monitoring) System** adalah prototipe stetoskop digital yang dipresentasikan pada kategori **Student Tertiary** di **APICTA 2022**, Islamabad, Pakistan. Proyek bermula pada periode proyek S1 saya dan kemudian dikembangkan menjadi submission APICTA pada paruh akhir 2022.

## Tim

- **Wandi Yusuf Kurniawan**
- Muhammad Rafli Ramadhan
- Nariswari Yoga Nandita
- Nur Afina Rahmani — **pembicara presentasi APICTA**

<div class="odm-supervisor-note">
<strong>Pembimbing kompetisi.</strong> <strong>Assoc. Prof. Satria Mandala, S.T., M.Sc., Ph.D. [SMD]</strong> membimbing kedua tim Universitas Telkom yang ditampilkan pada halaman ini: <strong>Vadim</strong> dan tim pendamping yang terpisah, <strong>AMons</strong>.
</div>

## Konsep sistem

Dokumen pengajuan APICTA menjelaskan sistem yang menggabungkan **stetoskop digital, interaksi aplikasi mobile dan web, data bunyi jantung WAV, serta klasifikasi kecerdasan buatan**. Akun pengguna dapat mengirim data bunyi jantung, sedangkan alur untuk dokter dapat memeriksa riwayat hasil pemindaian.

Lima status klasifikasi yang digunakan:

- Normal (N)
- Aortic Stenosis (AS)
- Mitral Regurgitation (MR)
- Mitral Stenosis (MS)
- Mitral Valve Prolapse (MVP)

## Bukti teknis dari basis kode

<div class="odm-chip-row"><span class="odm-chip">Android / Kotlin</span><span class="odm-chip">Bluetooth</span><span class="odm-chip">WAV processing</span><span class="odm-chip">TensorFlow Lite</span><span class="odm-chip">MQTT</span><span class="odm-chip">Laravel</span><span class="odm-chip">PHP</span></div>

Kode Android mencakup penanganan Bluetooth/audio dan dependensi TensorFlow Lite; aplikasi web pendamping berbasis Laravel dan memiliki komponen MQTT. README yang tersisa juga mendokumentasikan penulisan ulang audio hasil transmisi ke struktur WAV yang bersih sebelum prediksi.

## Hasil

**MERIT Award — APICTA 2022, kategori Tertiary Student.**

<div class="odm-language-note"><strong>Catatan ruang lingkup.</strong> Vadim adalah prototipe kompetisi mahasiswa. Halaman ini tidak menampilkannya sebagai perangkat medis atau sistem diagnosis yang sudah tervalidasi klinis.</div>

## Tim pendamping Universitas Telkom: AMons

Vadim adalah salah satu dari **dua proyek mahasiswa Universitas Telkom** di APICTA 2022. Tim pendamping mengembangkan **AMons (Arrhythmia Monitoring System)**:

- Adelio Ferhan Soebroto — **pembicara presentasi APICTA**
- I Putu Bagus Erix Wijaya
- Mar'i Fauzan Rambe
- Michael Fernandito Sanfia

AMons menggabungkan perangkat ECG portabel, perangkat lunak mobile terhubung Bluetooth, lapisan server/web untuk pemantauan, dan klasifikasi AI. Materi proyek menyebut lima kategori detak: Normal, Left Bundle Branch Block beat, Right Bundle Branch Block beat, Atrial Premature beat, dan Premature Ventricular Contraction.

**Kedua tim Universitas Telkom memperoleh pengakuan MERIT dan memiliki pembimbing kompetisi yang sama, Assoc. Prof. Satria Mandala, S.T., M.Sc., Ph.D. [SMD].** Pada APICTA, **Nur Afina Rahmani** menjadi pembicara untuk Vadim dan **Adelio Ferhan Soebroto** menjadi pembicara untuk AMons. Peran ini adalah peran pembicara presentasi, bukan penetapan ketua tim. AMons diberi atribusi sebagai tim pendamping yang terpisah, bukan bagian dari Vadim.
