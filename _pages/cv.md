---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
{% for item in site.data.education %}* {{ item.degree }}, {{ item.institution }}, {{ item.year }}
{% endfor %}
Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

Teaching and Mentoring
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-teaching-cv.html %}
  {% endfor %}</ul>

Industry experience
======
{% for job in site.data.experience %}* {{ job.when }}: {{ job.role }} at {{ job.organization }}
  * {{ job.description }}
{% endfor %}