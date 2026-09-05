---
layout: archive
title: Publikasi
permalink: /id/publications/
author_profile: true
lang: id
translation_url: /publications/
---

<p class="odm-kicker">
Dari riset mahasiswa menuju karya ilmiah kolaboratif
</p>

<p class="odm-lead">
Rekam jejak ilmiah publik saya mencakup computer vision, machine learning, pemodelan matematis,
sinyal biomedis, serta riset sains data terapan yang dilakukan secara kolaboratif.
Setiap entri publikasi dikelola sebagai koleksi Jekyll terstruktur agar tetap terhubung
dengan proyek terkait, tema riset, dan perjalanan riset yang lebih luas.
</p>

<p>
Penyelesaian studi dan penyelesaian publikasi tidak selalu berjalan pada waktu yang sama.
Sebagian riset dimulai sebelum kelulusan dan baru terbit setelahnya; sebagian lainnya
masih melalui revisi, proses indeksasi, atau publikasi setelah jenjang studi telah selesai.
Halaman ini hanya memuat karya yang telah mencapai bentuk bibliografis publik.
</p>

{% if site.author.googlescholar %}
<div class="wordwrap">
  Untuk metrik sitasi dan status indeksasi terbaru,
  lihat <a href="{{ site.author.googlescholar }}">Google Scholar</a>.
</div>
{% endif %}

{% include base_path %}

{% if site.publication_category %}

{% for category in site.publication_category %}

{% assign category_key = category[0] %}
{% assign title_key = "title_" | append: page.lang %}

{% assign matching_publications = site.publications
  | where: "lang", page.lang
  | where: "category", category_key
  | reverse %}

{% if matching_publications.size > 0 %}

## {{ category[1][title_key] }}

{% for post in matching_publications %}
{% include archive-single.html %}
{% endfor %}

{% endif %}

{% endfor %}

{% else %}

{% assign matching_publications = site.publications
  | where: "lang", page.lang
  | reverse %}

{% for post in matching_publications %}
{% include archive-single.html %}
{% endfor %}

{% endif %}