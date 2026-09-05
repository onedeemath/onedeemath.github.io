---
layout: archive
title: Teaching Experience & Learning Resources
permalink: /teaching/
author_profile: true
lang: en
translation_url: /id/teaching/
---
<p class="odm-kicker">Good formulas are useful. Good questions are often more useful.</p>

<p class="odm-lead">My teaching-related experience has grown mainly through supporting roles: teaching assistant, practicum assistant, and tutor. This section records that experience without presenting me as a course lecturer or course owner.</p>

## Current scope

At this stage, I treat teaching as an area of **experience, learning support, and resource development**. My public record here focuses on roles I have actually held, the courses I have supported, and materials that can help learners revisit mathematical and computational ideas.

The most useful pattern I learned from assistantship is simple:

> **Help should build ownership, not replace it.**

For mathematics and computing, I often think in a connected sequence:

**Understand → Structure → Compute → Interpret → Build**

The goal is not to force every topic into code, but to use computation when it helps make a mathematical idea easier to test, visualize, or reuse.

## Experience in brief

- **Teaching Assistant — Calculus**, Telkom University, 2023–2025
- **Teaching Assistant — Advanced Calculus**, Telkom University, 2023–2025
<!-- - Additional experience as a **practicum assistant and tutor**; more detailed public entries can be added after content and fact verification. -->

<!-- For a role-focused summary, see **[Teaching Experience](/teaching/experience/)**. -->

## Explore teaching

{% include odm-section-nav.html key="teaching_en" %}

## Courses I supported
{: #courses }

{% include base_path %}
{% assign en_courses = site.teaching | where: "lang", "en" | sort: "order" %}
{% for post in en_courses %}
  {% include archive-single.html %}
{% endfor %}

## Possible next steps

In the future, this experience may grow into independent learning support such as **one-to-one tutoring, small-group sessions, or short learning programs that connect mathematics and code**. That direction is still exploratory and is not currently presented as an active enrollment or commercial service.

<!-- See **[Future Learning Support](/teaching/future-learning-support/)** for the working idea. -->

<a class="odm-whisper-link" href="/personal/" title="Wanna know me more?" aria-label="Wanna know me more?">·</a>
