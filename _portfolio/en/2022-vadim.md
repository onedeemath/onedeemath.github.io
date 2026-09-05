---
title: Vadim — Valvular Diseases Monitoring System
collection: portfolio
permalink: /projects/vadim/
excerpt: Digital-stethoscope competition prototype combining mobile and web software with AI-based valvular heart-sound classification; MERIT Award at APICTA 2022.
date: 2022-12-11
lang: en
translation_url: /id/projects/vadim/
project_stage: S1 (originated Semester 2; APICTA development later in 2022)
project_type: Healthcare Technology Competition Prototype
status: Archived Prototype
---
<p class="odm-kicker">S1 · Software × AI × Healthcare · APICTA 2022</p>

**Vadim (Valvular Diseases Monitoring) System** was a digital-stethoscope prototype presented in the **Student Tertiary** category at **APICTA 2022** in Islamabad, Pakistan. The project originated during my S1 project period and was developed into the APICTA competition submission later in 2022.

## Team

- **Wandi Yusuf Kurniawan**
- Muhammad Rafli Ramadhan
- Nariswari Yoga Nandita
- Nur Afina Rahmani — **APICTA presentation speaker**

<div class="odm-supervisor-note">
<strong>Competition supervisor.</strong> <strong>Assoc. Prof. Satria Mandala, S.T., M.Sc., Ph.D. [SMD]</strong> supervised both Telkom University teams represented on this page: <strong>Vadim</strong> and the separate companion team <strong>AMons</strong>.
</div>

## System concept

The APICTA submission described a system that combined a **digital stethoscope, mobile and web interaction, WAV heart-sound data, and artificial-intelligence classification**. User accounts could submit heart-sound data, while doctor-facing workflows could review scan history.

Five classification statuses were used in the submission:

- Normal (N)
- Aortic Stenosis (AS)
- Mitral Regurgitation (MR)
- Mitral Stenosis (MS)
- Mitral Valve Prolapse (MVP)

## Technical evidence from the codebase

<div class="odm-chip-row"><span class="odm-chip">Android / Kotlin</span><span class="odm-chip">Bluetooth</span><span class="odm-chip">WAV processing</span><span class="odm-chip">TensorFlow Lite</span><span class="odm-chip">MQTT</span><span class="odm-chip">Laravel</span><span class="odm-chip">PHP</span></div>

The Android code includes Bluetooth/audio handling and TensorFlow Lite-related dependencies; the accompanying web application is Laravel-based and includes MQTT-related components. The surviving README also documents rewriting transmitted audio into a clean WAV structure before prediction.

## Outcome

**MERIT Award — APICTA 2022, Tertiary Student category.**

<div class="odm-language-note"><strong>Scope note.</strong> Vadim was a student competition prototype. This page does not present it as a clinically validated medical device or diagnostic system.</div>

## Companion Telkom University team: AMons

Vadim was one of **two Telkom University student projects** at APICTA 2022. The companion team developed **AMons (Arrhythmia Monitoring System)**:

- Adelio Ferhan Soebroto — **APICTA presentation speaker**
- I Putu Bagus Erix Wijaya
- Mar'i Fauzan Rambe
- Michael Fernandito Sanfia

AMons combined a portable ECG device, Bluetooth-connected mobile software, a server/web monitoring layer, and AI-based classification. Project material described five heartbeat categories: Normal, Left Bundle Branch Block beat, Right Bundle Branch Block beat, Atrial Premature beat, and Premature Ventricular Contraction.

**Both Telkom University teams received MERIT recognition and shared the same competition supervisor, Assoc. Prof. Satria Mandala, S.T., M.Sc., Ph.D. [SMD].** At APICTA, **Nur Afina Rahmani** presented Vadim and **Adelio Ferhan Soebroto** presented AMons. These are presentation-speaker roles, not team-leadership designations. AMons is credited here as a separate companion team, not as part of Vadim.
