---
layout: page
title: Course Projects
subtitle: Semester-wise course pages to document assignments, labs, and final projects.
permalink: /course-projects/
---

{% for semester in site.data.courses.semesters %}
<section class="semester">
  <h2>{{ semester.name }}</h2>
  <div class="course-grid">
    {% for course in semester.courses %}
      <a class="course-card" href="{{ '/courses/' | append: course.slug | append: '/' | relative_url }}">
        <h3>{{ course.title }}</h3>
        <p class="course-code">{{ course.code }}</p>
        <p>{{ course.description }}</p>
        <span class="course-link">View course →</span>
      </a>
    {% endfor %}
  </div>
</section>
{% endfor %}
