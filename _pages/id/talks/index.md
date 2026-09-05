---
layout: archive
permalink: /id/talks/
title: Presentasi & Konferensi
author_profile: true
lang: id
translation_url: /talks/
---
<p class="odm-lead">Arsip untuk presentasi undangan, seminar, lokakarya, dan presentasi konferensi. Rekam kegiatan akan ditampilkan ketika data aktual tersedia; contoh bawaan templat tidak digunakan.</p>

{% include base_path %}
{% for post in site.talks reversed %}{% include archive-single.html %}{% endfor %}
