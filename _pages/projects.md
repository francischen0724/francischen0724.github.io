---
layout: page
title: projects
permalink: /projects/
description: full-stack AI platforms, agentic systems, data-centric learning, and multimodal AI.
nav: true
nav_order: 3
---

I build AI platforms and study how intelligent systems should allocate training data, labels, computation, and expensive evaluations. These projects connect method design with reproducible experiments and systems engineering.

<div class="projects-index">

<section class="projects-index-section" aria-labelledby="industry">
  <h2 id="industry">Industry</h2>
  <div class="project-grid">
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">Software Engineer �� May 2026�CPresent</span>
      </div>
      <h3><a href="{{ '/projects/eguoo-wellness/' | relative_url }}">American Best Life Inc.</a></h3>
      <p class="project-card-tag">End-to-end development of an AI wellness platform, evaluated through a participant A/B test and pilot agent recommendations.</p>
      <p class="project-card-metric"><strong>43% �� 78%</strong> completion rate in a 1,000-participant A/B test</p>
      <p class="project-card-links">
        <a href="{{ '/projects/eguoo-wellness/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="americanBestLife" class="resource-link" %}
      </p>
    </article>
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">AI Engineer Intern �� May�CSeptember 2025</span>
      </div>
      <h3><a href="{{ '/projects/2-cube-speech-ai/' | relative_url }}">Speech AI &amp; Data Pipelines �� 2 Cube Global</a></h3>
      <p class="project-card-tag">Curating domain speech data and evaluating adaptation versus zero-shot synthesis for multilingual supply-chain applications.</p>
      <p class="project-card-metric"><strong>45K</strong> aligned utterances from 80+ hours of speech, with 16% misaligned samples filtered</p>
      <p class="project-card-links">
        <a href="{{ '/projects/2-cube-speech-ai/' | relative_url }}">Details</a>
      </p>
    </article>
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">Research Engineer Intern �� May�CSeptember 2024</span>
      </div>
      <h3><a href="{{ '/projects/xiaomi-storage/' | relative_url }}">Distributed Storage Systems �� Xiaomi</a></h3>
      <p class="project-card-tag">Integrating erasure-coded storage, validating correctness and recovery, and tracing performance from coding libraries to file I/O.</p>
      <p class="project-card-metric"><strong>+81.5%</strong> encoding throughput across a 60-node Linux environment</p>
      <p class="project-card-links">
        <a href="{{ '/projects/xiaomi-storage/' | relative_url }}">Details</a>
      </p>
    </article>
  </div>
</section>

<section class="projects-index-section" aria-labelledby="research">
  <h2 id="research">Research</h2>
  <div class="project-grid">
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge">WACV 2027</span>
      <span class="card-badge card-badge-muted">Research lead �� co-first author</span>
      </div>
      <h3><a href="{{ '/projects/radonc-gym/' | relative_url }}">RadOncGym</a></h3>
      <p class="project-card-tag">Studying how agents allocate expensive evaluations under a fixed computation budget.</p>
      <p class="project-card-metric"><strong>81%</strong> fewer full evaluations while retaining 95% of objective gains</p>
      <p class="project-card-links">
        <a href="{{ '/projects/radonc-gym/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="chen2026radoncgym" class="resource-link" %}
      </p>
    </article>
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge">WACV 2027</span>
      <span class="card-badge card-badge-muted">Co-first author</span>
      </div>
      <h3><a href="{{ '/projects/tavo/' | relative_url }}">TAVO</a></h3>
      <p class="project-card-tag">Learning which training examples are useful for a target domain under a fixed data budget.</p>
      <p class="project-card-metric"><strong>+1.9 / +2.2</strong> Dice points over fixed-selector / domain-adaptation baselines at a 12% source-data budget</p>
      <p class="project-card-links">
        <a href="{{ '/projects/tavo/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="chen2026tavo" class="resource-link" %}
      </p>
    </article>
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">Under review �� CVPR 2027</span>
      <span class="card-badge card-badge-muted">First author</span>
      </div>
      <h3><a href="{{ '/projects/tac/' | relative_url }}">TAC</a></h3>
      <p class="project-card-tag">Target-Anchored Coverage for cross-center medical image segmentation.</p>
      <p class="project-card-metric"><strong>+1.5 / +4.1</strong> Dice points over the strongest baseline / full-source training at a 12% source-data budget</p>
      <p class="project-card-links">
        <a href="{{ '/projects/tac/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="chen2026tac" class="resource-link" %}
      </p>
    </article>
  </div>
</section>

<section class="projects-index-section" aria-labelledby="team-projects">
  <h2 id="team-projects">Team projects</h2>
  <div class="project-grid">
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">Team project</span>
      </div>
      <h3><a href="{{ '/projects/vlm-distillation/' | relative_url }}">VLM Distillation</a></h3>
      <p class="project-card-tag">Transferring structured visual reasoning from an 11B teacher to a 2B student.</p>
      <p class="project-card-metric"><strong>+7.34 pts</strong> ScienceQA accuracy over the base student (46.20% �� 53.54%)</p>
      <p class="project-card-links">
        <a href="{{ '/projects/vlm-distillation/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="svrd" class="resource-link" %}
      </p>
    </article>
    <article class="project-card">
      <div class="card-badges">
      <span class="card-badge card-badge-muted">Co-leader �� January�CMay 2025</span>
      </div>
      <h3><a href="{{ '/projects/zero-waste-fashion/' | relative_url }}">ZeroWasteFashionAI</a></h3>
      <p class="project-card-tag">A sketch-to-garment prototype combining computer vision, multimodal understanding, and pattern-layout optimization.</p>
      <p class="project-card-metric"><strong>29.97%</strong> lower net fabric consumption in a 10-piece prototype example</p>
      <p class="project-card-links">
        <a href="{{ '/projects/zero-waste-fashion/' | relative_url }}">Details</a>
        {% include resource_links.liquid key="fashion-production-midterm" class="resource-link" %}
      </p>
    </article>
  </div>
</section>

</div>

<p class="projects-index-note">For experience details, see <a href="{{ '/experience/' | relative_url }}">Experience</a> and my <a href="{{ '/cv/' | relative_url }}">CV</a>. For manuscript titles and status, see <a href="{{ '/publications/' | relative_url }}">Publications</a>.</p>
