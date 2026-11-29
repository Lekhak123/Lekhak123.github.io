---
layout: single
permalink: /
author_profile: true
---

I am a senior at The University of Texas at Arlington, where I am pursuing a Bachelor of Science in Computer Science (expected May 2027). I am applying to PhD programs for Fall 2027.

I do research in the Arlington Computational Linguistics Lab with Dr. Kenny Q. Zhu. My work is on animal vocal communication: I build large animal-sound datasets from web video and train machine learning models that find structure in animal sounds. I also work on self-supervised audio representations and on universal sound separation.

I also work as the senior student web developer for the CSE department.

Please feel free to browse through my publications and news updates to get a better understanding of my work.

## News

{% for post in site.posts limit:5 %}
  {% include archive-single.html %}
{% endfor %}