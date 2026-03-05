---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
title: Home
---

<section class="intro">
  <h2>Featured Sections</h2>
  <p>
    This portfolio highlights semester-wise coursework, personal projects, and blog posts.
    Use the sections below to explore classes or read reflections.
  </p>
  <div class="card-grid">
    <a class="info-card" href="{{ '/course-projects/' | relative_url }}">
      <h3>Course Projects</h3>
      <p>Browse courses by semester and add project links for each class.</p>
    </a>
    <a class="info-card" href="{{ '/blog/' | relative_url }}">
      <h3>Blog</h3>
      <p>Read notes, experiments, and lessons learned while building projects.</p>
    </a>
    <a class="info-card" href="{{ '/about/' | relative_url }}">
      <h3>About Me</h3>
      <p>Share your background, interests, and current focus areas.</p>
    </a>
  </div>
</section>
