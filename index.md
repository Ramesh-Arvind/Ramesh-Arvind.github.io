---
layout: default
title: Home
---
<section class="hero">
  <div class="hero-text">
    <h1>Ramesh Arvind Naagarajan</h1>
    <p class="lede">
      PhD researcher at the Chair of Automatic Control and System Dynamics,
      TU Chemnitz. I study how people can understand and oversee machines
      that make their own decisions. This includes planning controllers in
      greenhouses and buildings, AI agents that use tools, and teams of
      agents. My tools are causal reasoning, monitoring, and looking inside
      language models.
    </p>
    <p class="muted">
      I am part of the <a href="https://www.tu-chemnitz.de/etit/control/">Automatic Control and System Dynamics</a>
      group at TU Chemnitz, led by Prof. Dr.-Ing. Stefan Streif.
    </p>
  </div>
  <div class="hero-photo">
    <img src="{{ '/assets/img/headshot.jpg' | relative_url }}" alt="Portrait of Ramesh Arvind Naagarajan">
  </div>
</section>

<section class="cards">
  <a class="card" href="/research/">
    <h3>Research</h3>
    <p class="muted">AI agents and agent teams, monitoring, what-if questions, and controllers that explain themselves.</p>
  </a>
  <a class="card" href="/publications/">
    <h3>Publications</h3>
    <p class="muted">Papers at ICML 2026 and in a NeurIPS 2026 competition, two journal papers, and a new preprint on AI agents.</p>
  </a>
  <a class="card" href="/blog/">
    <h3>Writing</h3>
    <p class="muted">Plain-language notes on AI agents, control, and explanations.</p>
  </a>
  <a class="card" href="/cv/">
    <h3>CV</h3>
    <p class="muted">Background, current projects and competitions. PDF and web versions.</p>
  </a>
</section>

<hr>

<section class="recent">
  <h2>Recent</h2>
  <ul class="post-list">
    {% for post in site.posts limit:5 %}
      <li>
        <p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</p>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </li>
    {% endfor %}
  </ul>
</section>
