---
layout: page
title: RadOncGym
description: Studying how agents allocate expensive evaluations under a fixed computation budget.
img:
importance: 1
category: research
toc:
  sidebar: left
---

<ul class="project-badges" aria-label="Project status">
  <li>WACV 2027</li>
  <li>Research lead �� co-first author</li>
  <li>Agentic AI</li>
</ul>

RadOncGym tests when an LLM agent can rely on fast feedback and when it should request a full radiotherapy planning solve.

<div class="portfolio-actions">
  {% include resource_links.liquid key="chen2026radoncgym" class="portfolio-action" primary_pdf=true %}
</div>

## Key results

<div class="project-metrics">
  <div class="project-metric">
    <p class="project-metric-label">Full evaluations</p>
    <p class="project-metric-value">81% fewer</p>
    <p class="project-metric-delta">under matched compute budgets</p>
  </div>
  <div class="project-metric">
    <p class="project-metric-label">Objective gains</p>
    <p class="project-metric-value">95%</p>
    <p class="project-metric-delta">retained</p>
  </div>
  <div class="project-metric">
    <p class="project-metric-label">Evaluation scale</p>
    <p class="project-metric-value">600</p>
    <p class="project-metric-delta">patient-prediction contexts</p>
  </div>
</div>

Benchmarked **three frontier LLMs and one locally deployed open-source LLM** against optimization baselines across **600 contexts**, reducing full evaluations by **81%** while retaining **95% of objective gains** under matched compute budgets.

**Role:** Research lead and co-first author, Lab for ML, Health and Biomedicine, USC.<br>
**Status:** Accepted to **WACV 2027**.<br>
**Authors:** Tong Miao<sup>\*</sup>, Shupeng Cheng<sup>\*</sup>, Xiwen Chen<sup>\*</sup>, and [Ruishan Liu](https://viterbi-web.usc.edu/~ruishanl/). \* Equal contribution.

## The problem

An AI-predicted radiation dose is an intermediate representation: a planning optimizer must turn it into a physically constrained plan while balancing target coverage and organ-at-risk sparing. The weights assigned to these objectives affect the resulting plan, and evaluating each new set of weights requires an expensive optimization run.

RadOncGym makes this trade-off explicit. An agent searches for better objective weights while deciding which candidates justify a full planning solve.

## How it works

Built on OpenKBP-Opt and a Gurobi planning backend, the Gymnasium-based environment exposes **12 continuous objective weights**, covering target volumes, organs at risk, ring falloff, and posterior-neck sparing.

1. The agent receives a structured summary of patient anatomy, the predicted dose, previous feedback, and its remaining budget.
2. It proposes new weights and decides whether to request a full solve or stop.
3. A frozen surrogate ensemble rapidly estimates mean clinical-criterion violation and uncertainty. A full solve additionally returns exact violations, plan-specific dose-volume histogram (DVH) statistics, and a DVH plot.
4. The environment selects the best successfully solved candidate for final evaluation. Expert-reference information and benchmark DVH/dose scores are used only after plan selection.

The evaluation framework compares **nine memory-role configurations**: three memory mechanisms crossed with direct-planner, evaluator-planner, and candidate-critic structures. Standardized interfaces, experiment orchestration, and trajectory logs support comparisons with numerical optimization methods.

## Evaluation details {#evaluation-and-results}

The evaluation compares **three frontier LLMs and one locally deployed open-source LLM** against optimization baselines across **600 contexts**. Standardized interfaces, automated experiment orchestration, trajectory logging, and end-to-end evaluation support the comparison.

| Measure          | Result       |
| ---------------- | ------------ |
| Full evaluations | 81% fewer    |
| Objective gains  | 95% retained |
| Evaluation scale | 600 contexts |

These results use matched compute budgets. See the [paper](https://arxiv.org/abs/2611.33821) for the experimental protocol and additional analyses.

## My contribution

I led the environment and evaluation framework: modular action/state interfaces, budget-aware experiment orchestration, multi-fidelity feedback, reproducible trajectory logging, and end-to-end model evaluation. I also implemented and compared memory and role configurations to examine where agent decisions succeed or fail.

**Stack**

<ul class="project-stack" aria-label="Stack">
  <li>Python</li>
  <li>Gymnasium</li>
  <li>Gurobi</li>
  <li>scikit-learn</li>
  <li>LLM agents</li>
  <li>Surrogate modeling</li>
  <li>Reproducible evaluation pipelines</li>
</ul>

[All projects]({{ '/projects/' | relative_url }})
