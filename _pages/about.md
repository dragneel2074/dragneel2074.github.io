---
permalink: /
layout: portfolio-page
title: "Prasant Bagale — AI/ML Engineer"
excerpt: "Nepali speech and language models, mobile LLMs, and practical AI applications by Prasant Bagale."
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<section class="portfolio-hero" aria-labelledby="intro-title">
  <div>
    <h1 id="intro-title">Prasant Bagale</h1>
    <p class="hero-description">AI/ML engineer in Kathmandu, Nepal.<br>I work on Nepali speech and language models, mobile LLMs, and retrieval.</p>
    <div class="portfolio-actions"><a href="https://github.com/dragneel2074">GitHub</a><a href="https://huggingface.co/Dragneel">Hugging Face</a><a href="mailto:prasantbagale78@gmail.com">Email</a></div>
  </div>
  <figure class="portfolio-portrait"><img src="{{ '/images/prasant.jpeg' | relative_url }}" alt="Prasant Bagale" width="140" height="140"></figure>
</section>
<section aria-labelledby="selected-work">
  <div class="portfolio-section-heading"><h2 id="selected-work">Selected work</h2><a href="{{ '/portfolio/' | relative_url }}">All projects</a></div>
  <div class="work-grid">{% for project in site.data.projects %}{% if project.featured %}{% include project-card.html project=project %}{% endif %}{% endfor %}</div>
</section>
<p class="portfolio-more">Interested in Nepali language technology or collaborating on an AI project? <a href="mailto:prasantbagale78@gmail.com">Get in touch.</a></p>
