---
layout: page
permalink: /research/
title: research
description:
nav: true
nav_order: 1
---

I use adversarial methods to understand how machine learning systems can be
manipulated, and what those vulnerabilities reveal about how models learn. My
work spans three connected areas:

- **Training data privacy and adversarial robustness** — why models expose their
  training data, and how this relates to adversarial robustness.
- **Data attribution, compensation, and AI incentives** — how training-data
  attribution mechanisms can be gamed by strategic model developers.
- **Security and safety of foundation models** — how vulnerabilities in shared
  foundation models transfer to the downstream systems built on them.

## Conference Papers

<div class="publications">

{% bibliography --query @*[category=conference] %}

</div>

**ICLR 2027 — _Adaptive Model Inversion Attacks Generalize a Privacy-Robustness Tradeoff._**
We show that standard model inversion evaluations can substantially
underestimate training-data leakage. Adaptive attacks and alternative
evaluation methods reveal a broader relationship between adversarial robustness
and privacy.

**ICLR 2026 — _Reducing Information Dependency Does Not Cause Training Data Privacy. Adversarially Non-Robust Features Do._**
We show that memorization alone cannot explain exposure to model inversion
attacks, and identify a causal role for adversarially non-robust features in
training-data privacy.

## Workshop Papers

<div class="publications">

{% bibliography --query @*[category=workshop] %}

</div>

**NeurIPS 2026 ATTRIB Workshop — _Attribution-Based Compensation Is Incentive-Incompatible for LLMs._**
We show how model developers can manipulate training-data attribution to reduce
compensation to external contributors while retaining the benefits of their
data.

## Preprints

<div class="publications">

{% bibliography --query @*[category=preprint] %}

</div>

**_Concept-Based Adversarial Audio: Query-Free Attacks via CLAP Dependencies._**
We demonstrate that adversarial audio can transfer across unseen downstream
systems by exploiting their shared dependence on publicly available CLAP
encoders, without querying the target systems.
