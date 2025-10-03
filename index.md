---
title: Lauren Coghlan
layout: left-profile
date: 2024-12-02
---


# Lauren Coghlan

I am a medieval history MA candidate at the University of New Mexico. Originally from Brookhaven, Mississippi, I received my history BA from the University of Southern Mississippi. This site is built using GitHub Pages, a free platform for web hosting that gives me full control over my content, files, and style.

{% assign essays = site.pages | where: "homepage", true %}
{% include card-list.html cards = essays %}
