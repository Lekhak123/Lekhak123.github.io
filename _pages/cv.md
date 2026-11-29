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
* **B.S. in Computer Science**, The University of Texas at Arlington, August 2023 - May 2027 (expected)

Research experience
======
* **Undergraduate Researcher**, Arlington Computational Linguistics Lab, The University of Texas at Arlington (Fall 2023 - Present)
    * Advisor: Dr. Kenny Q. Zhu. Research on animal vocal communication, speech and audio representation learning, and sound separation.

Academic service
======
* Reviewer, AAAI Conference on Artificial Intelligence (2027)
* Reviewer, International Conference on Learning Representations (2027)

Work experience
======
* **Senior Student Web Developer**, The University of Texas at Arlington (Nov 2023 - Present)
    * Developed and deployed Flask-based web applications, migrated legacy applications from PHP to Python, and improved search query performance by over 90%.
* **Junior Full Stack Developer**, SilverLine System Integrators Pvt. Ltd. (Dec 2022 - Jun 2023)
    * Spearheaded the development of 5+ full-stack applications using Django and Flask for a fintech startup.
    * Designed and implemented backend systems, including APIs and authentication mechanisms for point-of-sale devices.
    * Built responsive front-end interfaces with ReactJS and Next.JS, and managed SQL databases.

Skills
======
* **Programming:** Python, JavaScript, TypeScript, Java, SQL, PHP, C
* **Frameworks/Tools:** Next.js, React, Flask, Django, Node.js, Express, Jinja, Postman
* **Databases:** MongoDB, SQL, SQLite, Redis
* **Other Skills:** Full Stack Development, Machine Learning, OpenCV, REST, Automation, GraphQL, Git, Nginx, Linux, Agile Development, Data Scraping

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

Teaching
======
<ul>{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>