---
layout: portfolio
title: Zihan Liu · Data Science Portfolio
description: A data science portfolio featuring an analysis of road surface, population density, and collision severity.
---

<header class="intro">
  <p class="eyebrow">Data Science Portfolio</p>
  <h1>Zihan Liu</h1>
  <p class="intro-text">I use Python to explore public datasets and explain what the results mean through charts and reproducible analysis.</p>
  <h2 class="skills-heading">Technical skills</h2>
  <ul class="skills" role="list">
    <li>Python</li>
    <li>pandas &amp; NumPy</li>
    <li>Matplotlib</li>
    <li>Logistic regression</li>
    <li>Git &amp; GitHub</li>
  </ul>
</header>

<article class="project" aria-labelledby="project-title">
  <p class="project-meta">Completed project</p>
  <h2 id="project-title">Road surface and collision severity</h2>
  <p class="question">Among police-reported injury collisions in Great Britain from 2021 to 2025, how did the share involving death or serious injury differ between dry and wet roads? Did the difference vary by population density in England and Wales?</p>

  <figure>
    <a class="figure-link" href="{{ '/assets/collisions-by-density.png' | relative_url }}" aria-label="Open the full-size collision severity chart">
      <img src="{{ '/assets/collisions-by-density.png' | relative_url }}" width="2077" height="1111" alt="Unadjusted severe-collision shares on dry and wet roads across four density groups. The wet-road share is lower in the least dense group and higher in the third group.">
    </a>
    <figcaption>England and Wales, 2021–2025. Each point shows the percentage of reported collisions in which someone was killed or seriously injured (KSI). The four groups contain equal numbers of areas, from the least densely populated (Q1) to the most densely populated (Q4). The bars show 95% confidence intervals.</figcaption>
  </figure>

  <div class="findings">
    <section aria-labelledby="finding-title">
      <h3 id="finding-title">Main finding</h3>
      <p>On wet or damp roads, the severe-collision share was <strong>1.47 percentage points lower</strong> in the least densely populated group and <strong>1.84 points higher</strong> in the third group, compared with dry roads.</p>
    </section>
    <section aria-labelledby="limitation-title">
      <h3 id="limitation-title">Limitation</h3>
      <p>The data cover injury collisions reported to the police. Without knowing how far people drove on dry and wet roads, we cannot estimate the chance of a collision per mile driven.</p>
    </section>
  </div>

  <a class="repo-link" href="https://github.com/LIUZIHAN66/data-science-project">View the project on GitHub</a>
</article>
