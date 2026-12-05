---
layout: portfolio
title: Zihan Liu · Data Science Portfolio
description: A data science portfolio featuring road collision analysis, house-price regression, and automobile sales visualization.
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
    <li>scikit-learn</li>
    <li>Plotly &amp; Dash</li>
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

<article class="project" id="house-prices" aria-labelledby="house-prices-title">
  <p class="project-meta">Completed project · CISC7204 Assignment 1</p>
  <h2 id="house-prices-title">Predicting house sale prices in King County</h2>
  <p class="question">For King County home sales from May 2014 to May 2015, how did sale prices vary with living area? Did additional home features and quadratic terms improve predictions on held-out sales?</p>

  <figure>
    <a class="figure-link" href="{{ '/assets/house-price-model-comparison.png' | relative_url }}" aria-label="Open the full-size house-price model comparison chart">
      <img src="{{ '/assets/house-price-model-comparison.png' | relative_url }}" width="1445" height="629" alt="Test R squared scores of 0.491 for the living-area-only model, 0.648 for linear ridge, and 0.712 for quadratic ridge.">
    </a>
    <figcaption>The three models were compared on the same 3,242 sales reserved for testing. Higher R² means the model explains more of the variation in those sale prices.</figcaption>
  </figure>

  <div class="findings">
    <section aria-labelledby="house-prices-finding">
      <h3 id="house-prices-finding">Main finding</h3>
      <p>Median prices rose from <strong>$285,000</strong> for homes under 1,000 square feet to <strong>$860,000</strong> for homes of 3,000 square feet or more. Adding quadratic terms to ridge regression raised test R² from <strong>0.648 to 0.712</strong> and reduced the average absolute price error from <strong>$135,857 to $118,490</strong> on the test set.</p>
    </section>
    <section aria-labelledby="house-prices-limitation">
      <h3 id="house-prices-limitation">Limitation</h3>
      <p>The test sales came from the same county and period as the training sales. Later sales or other counties would need their own evaluation.</p>
    </section>
  </div>

  <a class="repo-link" href="https://github.com/LIUZIHAN66/data-science-project-assignment1">View the house-price project on GitHub</a>
</article>

<article class="project" id="automobile-sales" aria-labelledby="automobile-sales-title">
  <p class="project-meta">Completed project · CISC7204 Assignment 2</p>
  <h2 id="automobile-sales-title">Automobile sales during recessions</h2>
  <p class="question">How did average automobile sales differ between recession and non-recession observations from 1980 to 2023, and which vehicle types showed the largest gaps?</p>

  <figure>
    <a class="figure-link" href="{{ '/assets/automobile-sales-by-vehicle-type.png' | relative_url }}" aria-label="Open the full-size automobile sales comparison chart">
      <img src="{{ '/assets/automobile-sales-by-vehicle-type.png' | relative_url }}" width="1445" height="663" alt="Recession sales averages were lower for all five vehicle types. Sports cars showed the largest decline at 76.3%, and superminis the smallest at 46.2%.">
    </a>
    <figcaption>Each bar compares sales for one vehicle type. It shows how much lower the recession average was than the non-recession average for that type.</figcaption>
  </figure>

  <div class="findings">
    <section aria-labelledby="automobile-sales-finding">
      <h3 id="automobile-sales-finding">Main finding</h3>
      <p>Across all vehicle types, sales averaged <strong>1,382 vehicles per observation</strong> in recession records and <strong>3,680</strong> in non-recession records. The recession average was <strong>62.5% lower</strong>. Among individual vehicle types, the gap was largest for <strong>sports cars (76.3%)</strong> and smallest for <strong>superminis (46.2%)</strong>.</p>
    </section>
    <section aria-labelledby="automobile-sales-limitation">
      <h3 id="automobile-sales-limitation">Limitation</h3>
      <p>The results describe an IBM Skills Network course dataset and its assigned recession labels. Estimating changes in the wider market would require independent sales data.</p>
    </section>
  </div>

  <a class="repo-link" href="https://github.com/LIUZIHAN66/data-science-project-assignment2">View the automobile sales project on GitHub</a>
</article>
