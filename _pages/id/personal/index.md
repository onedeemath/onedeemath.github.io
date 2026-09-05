---
permalink: /id/personal/
title: Mau Kenal Saya Lebih Jauh?
author_profile: true
lang: id
translation_url: /personal/
hidden: true
sitemap: false
search: false
robots: noindex, nofollow, noarchive
---
<p class="odm-kicker">Bagian yang tidak muat di CV</p>

<p class="odm-lead">Situs formal menceritakan apa yang saya pelajari dan apa yang saya hasilkan. Sudut tersembunyi ini berisi versi yang lebih berantakan: rencana yang gagal, jalur pendidikan yang sempat saya tolak secara emosional, orang-orang yang menaikkan standar saya, kebiasaan personal yang harus saya hadapi, dan kesadaran perlahan bahwa matematika, sains data, dan rekayasa perangkat lunak sebenarnya saling membutuhkan.</p>

Bagian ini sengaja **tidak masuk navigasi utama**. Kalau Anda menemukannya, kemungkinan salah satu petunjuk kecil yang disembunyikan di situs berhasil menjalankan tugasnya. Selamat datang di ruang yang lebih personal di dalam OneDeeMath.

<div class="odm-language-note">
<strong>Bahasa:</strong> gunakan tombol bahasa pada navigasi atas
untuk berpindah antara Bahasa Indonesia dan English.
Halaman pengantar dan seluruh sebelas bab memoar mengikuti mekanisme bilingual yang sama.
</div>

## Kisah Kehidupan Kuliah

Bab-bab ini mengikuti tiga alur yang saling bertumpuk:

- **Intelektual:** Matematika → Rekayasa Perangkat Lunak dengan sedikit matematika → Sains Data dengan jauh lebih banyak matematika sambil mencoba mengisolasi Rekayasa Perangkat Lunak → Matematika × Sains Data × Rekayasa Perangkat Lunak.
- **Identitas akademik:** ingin jalur akademik S1 langsung → masuk D3 → transfer ke S1 → bertahan untuk S2 → memilih lingkungan yang lebih luas sebagai preferensi tahap berikutnya.
- **Personal:** ego dan kemarahan → membantu tanpa batas yang cukup → keakraban, ketergantungan, dan penilaian yang menjadi kabur di dalam hubungan bimbingan yang berhasil → kepemilikan yang lebih kuat tanpa harus mengisolasi diri.

Pendidikan berjalan paralel sebagai keyakinan lama tentang belajar dan kemungkinan masa depan, bukan perubahan arah yang muncul terlambat. Kesehatan menjadi domain riset penting dan lensa interdisipliner pendukung; pendidikan menjadi arah manusia/aplikasi utama dalam jangka panjang.

<div class="odm-language-note"><strong>Catatan editorial:</strong> pengaruh positif dapat disebut dengan nama depan. Konflik sensitif sengaja dianonimkan dan ditulis dari sisi apa yang saya pelajari, bukan sebagai penghakiman publik terhadap orang lain.</div>

## Bab

{% assign current_lang = page.lang | default: site.default_lang | default: "en" %}
{% assign chapters = site.pages | where: "lang", current_lang | where: "personal_series", "college-life" | sort: "chapter" %}

<div class="odm-story-list">
{% for item in chapters %}
  <a class="odm-story-card" href="{{ item.url | relative_url }}">
    <span class="odm-story-number">{{ item.chapter }}</span>
    <span class="odm-story-content">
      <strong>{{ item.short_title }}</strong>
      <small>{{ item.subtitle }}</small>
      <em>{{ item.period }}</em>
    </span>
  </a>
{% endfor %}
</div>
