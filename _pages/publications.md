---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

\* indicates equal contribution.

## Preprints

{% assign preprints = site.publications | where: "publication_type", "preprint" | sort: "cv_order" %}
{% for post in preprints %}
  {% include archive-single.html %}
{% endfor %}

## Conference Papers

{% assign conferences = site.publications | where: "publication_type", "conference" | sort: "cv_order" %}
{% for post in conferences %}
  {% include archive-single.html %}
{% endfor %}

## Workshop Papers

{% assign workshops = site.publications | where: "publication_type", "workshop" | sort: "cv_order" %}
{% for post in workshops %}
  {% include archive-single.html %}
{% endfor %}
