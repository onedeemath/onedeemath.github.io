---
layout: archive
permalink: /id/news/
title: Kabar & Aktivitas
author_profile: true
lang: id
translation_url: /year-archive/
---
<p class="odm-lead">Catatan singkat, pembaruan, ungkapan terima kasih, kegiatan, dan hal-hal yang layak disimpan meskipun tidak masuk ke CV formal.</p>

<div class="odm-language-note">Sebagian tulisan lama masih dipertahankan dalam bahasa aslinya. Tulisan baru dapat memiliki pasangan bahasa Inggris/Indonesia secara bertahap.</div>

{% include base_path %}
{% capture written_year %}'None'{% endcapture %}
{% for post in site.posts %}
  {% capture year %}{{ post.date | date: '%Y' }}{% endcapture %}
  {% if year != written_year %}<h2 id="{{ year | slugify }}" class="archive__subtitle">{{ year }}</h2>{% capture written_year %}{{ year }}{% endcapture %}{% endif %}
  {% include archive-single.html %}
{% endfor %}
