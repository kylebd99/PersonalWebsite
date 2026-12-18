---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
follow_button: false
redirect_from:
  - /resume
---

{% include base_path %}

<p><a href="{{ base_path }}/files/cv.pdf" class="btn btn--primary"><i class="fas fa-file-pdf" aria-hidden="true"></i> Download CV (PDF)</a></p>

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

{% if site.data.service and site.data.service.size > 0 %}
Service
======
{% for s in site.data.service %}* {{ s.year }}: {{ s.role }}{% if s.venue %}, {{ s.venue }}{% endif %}
{% endfor %}
{% endif %}
Industry experience
======
{% for job in site.data.experience %}* {{ job.when }}: {{ job.role }} at {{ job.organization }}
  * {{ job.description }}
{% endfor %}