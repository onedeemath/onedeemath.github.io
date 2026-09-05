---
title: Arrhythmia Classification using Interpolated ECG
collection: portfolio
permalink: /projects/ecg-arrhythmia/
excerpt: S2 thesis research integrating numerical interpolation, class balancing, ECG morphology, deep learning, statistical validation, and a funded research context.
date: 2026-01-30
lang: en
translation_url: /id/projects/ecg-arrhythmia/
project_stage: S2 Informatics
project_type: Thesis Research
status: Thesis Completed / Journal Extension Ongoing
---
<p class="odm-kicker">S2 · Numerical Methods × Signal Processing × Deep Learning × Research</p>

### Numerical Methods Approach for Electrocardiogram Waveform Interpolation and Arrhythmia Classification

This project is the flagship S2 research line. It asks whether mathematically grounded interpolation can refine synthetic ECG beats generated for class balancing and improve downstream arrhythmia classification.

<div class="odm-supervisor-note">
<strong>Research supervisor.</strong> <strong>Assoc. Prof. Dr. Putu Harry Gunawan, S.Si., M.Si., M.Sc. [PHN]</strong> supervised the S2 thesis research.
</div>

## Funded research context

The S2 research line was connected to a **2025 National Research Grant (DRTPM)** under the postgraduate/master's-thesis research scheme (**PPS–PTM**):

- **Project:** *Development of a Numerical Model for Approximating Arrhythmic ECG Waveforms*
- **Principal investigator:** **Assoc. Prof. Dr. Putu Harry Gunawan, S.Si., M.Si., M.Sc. [PHN]**.
- **My role:** **Student Research Member**, contributing to numerical modeling and ECG signal analysis.

## Research framework

**MIT-BIH Arrhythmia Database → preprocessing → stratified split → SMOTE on training data only → physiological P/QRS/T segmentation → adaptive interpolation → deep-learning classification → statistical validation**

### Interpolation methods

- Bernstein
- Bézier–Bernstein
- Lagrange–Chebyshev

### Classifiers

- CNN
- CNN–LSTM
- CNN–BiLSTM

Five training-data variants were evaluated across three classifiers: **15 experimental scenarios**.

## Selected final thesis result

- Best scenario: **SMOTE + Lagrange–Chebyshev + CNN–BiLSTM**.
- Macro F1-score: **0.9580**.
- Macro specificity: **0.9928**.
- Balanced accuracy: **0.9563**.
- MCC / Cohen's kappa: **0.9614**.
- Statistical validation: **McNemar's test + 5,000 paired bootstrap resamples**.

A useful research outcome was that the proposal originally expected Bernstein-family interpolation to outperform Lagrange–Chebyshev, while the final evidence favored Lagrange–Chebyshev in the strongest configuration.

> **The proposal was a plan, not a prophecy.**

## Conference paper vs final thesis

These results are intentionally kept separate.

- **ICDSG 2025 conference paper:** Lagrange–Chebyshev + **CNN–LSTM**, with reported accuracy **0.9691** and macro F1 **0.9315**.
- **Final master's thesis:** broader 15-scenario comparison; best model **CNN–BiLSTM**, macro F1 **0.9580**.

## Research outputs

- [ICDSG 2025 conference paper](/publication/2025-11-26-ecg-lc-cnn-lstm)
- Master's thesis completed **30 Jan 2026**
- Post-S2 journal extension: **work in progress**

For the broader methodological timeline and future questions, use **Research** in the main navigation.
