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
{% if site.data.research_interests and site.data.research_interests.size > 0 %}
Research Interests
======
{{ site.data.research_interests | join: ", " }}
{% endif %}

Publications
======
{% assign equal_pubs = site.publications | where_exp: "p", "p.equal_contribution" %}
{% assign alpha_pubs = site.publications | where: "alphabetical", true %}
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% if equal_pubs.size > 0 or alpha_pubs.size > 0 %}
<p style="font-size: 0.75em; border-top: 1px solid #ddd; padding-top: 0.4em; margin-top: 0.5em;">{% if equal_pubs.size > 0 %}<sup>*</sup> Equal contribution.{% endif %}{% if equal_pubs.size > 0 and alpha_pubs.size > 0 %} &nbsp; {% endif %}{% if alpha_pubs.size > 0 %}(+) Authors listed alphabetically.{% endif %}</p>
{% endif %}

{% if site.data.submissions and site.data.submissions.size > 0 %}
Work in Progress
======
  <ul>{% for paper in site.data.submissions %}
    <div class="list__item"><article class="archive__item"><li>
      <h3 class="archive__item-title">{% if paper.link %}<a href="{{ paper.link }}">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}</h3>
      <p class="archive__item-excerpt">{% include cv-authors.html entry=paper %}. <em>{{ paper.status | default: "Under review" }}</em>.</p>
    </li></article></div>
  {% endfor %}</ul>
{% endif %}

{% if site.grants and site.grants.size > 0 %}
Grants
======
  <ul>{% for g in site.grants reversed %}
    <div class="list__item"><article class="archive__item"><li>
      <h3 class="archive__item-title">{{ g.funder }}{% if g.status %} [Status: {{ g.status }}]{% endif %}</h3>
      <p class="archive__item-excerpt"><em>{{ g.title }}</em>. {{ g.total }}{% if g.bu_share %} ({{ g.bu_share }}){% endif %}, {{ g.when }}.</p>
    </li></article></div>
  {% endfor %}</ul>
{% assign shared_grants = site.grants | where_exp: "g", "g.bu_share" %}
{% if shared_grants.size > 0 %}<p style="font-size: 0.75em;">For collaborative grants, the total award is listed first, with the Boston University portion in parentheses.</p>{% endif %}
{% endif %}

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
{% if site.data.software and site.data.software.size > 0 %}
Open Source Software
======
{% for sw in site.data.software %}* [{{ sw.name }}]({{ sw.url }})
{% endfor %}
{% endif %}
Industry experience
======
{% for job in site.data.experience %}* {{ job.when }}: {{ job.role }} at {{ job.organization }}
  * {{ job.description }}
{% endfor %}