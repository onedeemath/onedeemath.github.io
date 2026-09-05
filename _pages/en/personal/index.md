---
permalink: /personal/
title: Wanna Know Me More?
author_profile: true
lang: en
translation_url: /id/personal/
hidden: true
sitemap: false
search: false
robots: noindex, nofollow, noarchive
---
<p class="odm-kicker">The part that does not fit in a CV</p>

<p class="odm-lead">The formal website tells you what I studied and what I produced. This hidden corner is about the less tidy version: plans that failed, a degree path I resisted, people who changed my standards, personal habits I had to confront, and the slow realization that mathematics, data science, and software engineering belong together.</p>

This is intentionally **not in the main navigation**. If you found it, one of the tiny clues hidden around the site probably did its job. Welcome to the more personal room inside OneDeeMath.

<div class="odm-language-note">
<strong>Language:</strong> use the language toggle in the top navigation
to switch between English and Indonesian.
The hub and all eleven memoir chapters follow the same bilingual mechanism.
</div>

## Story of College Life

The chapters follow three overlapping arcs:

- **Intellectual:** Mathematics → Software Engineering using a little mathematics → Data Science using a lot of mathematics while trying to isolate Software Engineering → Mathematics × Data Science × Software Engineering.
- **Academic identity:** wanting a direct S1 academic path → entering D3 → transferring to S1 → staying for S2 → choosing a wider environment as the preferred next step.
- **Personal:** ego and anger → helping without enough boundaries → familiarity, dependence, and blurred judgment inside successful mentorship → more ownership without isolation.

Education runs in parallel as an older belief about learning and future possibilities rather than a late pivot. Healthcare becomes an important research domain and a supporting interdisciplinary lens; education becomes the primary long-term human/application direction.

<div class="odm-language-note"><strong>Editorial note:</strong> positive influences may be mentioned by first name. Sensitive conflicts are intentionally anonymized and written from the perspective of what I learned, not as a public judgment of other people.</div>

## Chapters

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
