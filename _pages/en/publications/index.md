---
layout: archive
title: Publications
permalink: /publications/
author_profile: true
lang: en
translation_url: /id/publications/
---

<p class="odm-kicker">
From student research to collaborative scholarly work
</p>

<p class="odm-lead">
My public scholarly record spans computer vision, machine learning, mathematical modeling,
biomedical signals, and collaborative applied data-science research.
Publication entries are maintained as structured Jekyll collection items so that each paper
can remain connected to its related projects, research themes, and broader research journey.
</p>

Degree completion and publication completion do not always happen on the same clock.
Some work begins before graduation and appears afterward; other work continues through
revision, indexing, or publication after the degree itself has already been completed.
This page includes work that has reached a public bibliographic form.

{% if site.author.googlescholar %}
<div class="wordwrap">
  For citation metrics and the latest indexing status,
  see <a href="{{ site.author.googlescholar }}">Google Scholar</a>.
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