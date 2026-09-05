---
layout: archive
title: Sitemap
permalink: /sitemap/
author_profile: true
lang: en
translation_url: /id/sitemap/
---
<p class="odm-lead">Looking for something specific? This is the plain directory of public pages, posts, and collections.</p>

{% include base_path %}

## Pages
{% for post in site.pages %}
  {% assign plang = post.lang | default: "en" %}
  {% if plang == "en" and post.hidden != true %}{% include archive-single.html %}{% endif %}
{% endfor %}

## Posts
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}

{% capture written_label %}'None'{% endcapture %}
{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" %}
  {% capture label %}{{ collection.label }}{% endcapture %}
  {% if label != written_label %}
  <h2>{{ label | replace: '_', ' ' | capitalize }}</h2>
  {% capture written_label %}{{ label }}{% endcapture %}
  {% endif %}
{% endunless %}
{% for post in collection.docs %}
  {% assign plang = post.lang | default: "en" %}
  {% unless collection.output == false or collection.label == "posts" or post.hidden or plang != "en" %}
  {% include archive-single.html %}
  {% endunless %}
{% endfor %}
{% endfor %}
