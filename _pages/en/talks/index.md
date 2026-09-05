---
layout: archive
title: Talks & Conference Presentations
permalink: /talks/
author_profile: true
lang: en
translation_url: /id/talks/
---
<p class="odm-lead">A home for actual presentations: invited talks, seminars, workshops, guest lectures, and conference presentations. Conference service roles are kept under Activities instead so the two records do not get mixed.</p>

{% if site.talks.size > 0 %}
  {% for post in site.talks reversed %}
    {% include archive-single-talk.html %}
  {% endfor %}
{% else %}
<p>No public talk records have been added yet.</p>
{% endif %}
