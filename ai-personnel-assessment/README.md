# AI Personnel Assessment skills

Modular guidance for **using, evaluating, and auditing AI / machine-learning predictive models in
personnel selection** — e.g., algorithmically scored video interviews, resume screeners, game-based
assessments, and other "high-stakes AI predictive models" that make or inform employment decisions.

Primary source: **Landers, R. N., & Behrend, T. S. (2023). Auditing the AI Auditors: A Framework for
Evaluating Fairness and Bias in High-Stakes AI Predictive Models. *American Psychologist, 78*(1),
36–49.** (`../sources/2022-30899-001.pdf`)

Related: [`ai-selection-legal-ethical`](../ai-selection-legal-ethical/) frames the *scientific, legal,
and ethical concerns* (Tippins, Oswald & McPhail, 2021) an AI selection tool raises — a complementary
"what to worry about and what to ask" lens to this collection's component-by-component audit method.

This collection **extends** [`personnel-selection`](../personnel-selection/). Landers & Behrend
explicitly treat the SIOP/APA *Principles* (5th ed., 2018) as "the most current and authoritative set
of professional standards for psychological measurement in organizational contexts" and the starting
point for auditing in that context. So validity, criterion development, range restriction, and
predictive-bias concepts come from the personnel-selection skills; these skills add what is **specific
to AI/ML** models and to **auditing** them.

> Source note: the bundled PDF contains the article's conceptual framework and the complete
> 12-component audit table (Table 1). Guidance traces to that material; treat it as a faithful
> operationalization of the framework, not a substitute for the full paper, the *Principles*, the
> *Standards*, or qualified legal counsel (e.g., Title VII, the ADA, NYC Local Law 144, the EU AI Act).

## The central idea: the psychological audit

A **psychological audit** is *an impartially conducted conceptual and empirical evaluation of claims
about psychological characteristics (traits, attitudes, emotions, behaviors, and other quantities not
directly observable) as measured or predicted by algorithms.* Audits are most valuable for claims of:
- **Validity** — is measurement/prediction of the targeted characteristic done consistently and
  accurately?
- **Utility** — does the algorithm provide value from its implementation?
- **Lack of bias** — the hardest, because "bias" and "fairness" mean different things to different
  audiences.

Because *fairness* and *bias* have no single cross-disciplinary meaning, **an audit must first define
and defend its standard of fairness** — otherwise its results are uninterpretable across disciplines.
That is why [`ai-fairness-lenses`](skills/ai-fairness-lenses/) comes first.

## Skills in this collection

### Foundations
- **[ai-fairness-lenses](skills/ai-fairness-lenses/)** — Define what "fair"/"unbiased" means before
  auditing, through three lenses: individual attitudes (justice theory), legality/ethicality/morality,
  and technical domain-embedded meanings (statistics vs. ML vs. psychometrics).
- **[ai-audit-planning](skills/ai-audit-planning/)** — Scope an audit: the claim(s) to evaluate, auditor
  stance & credibility (internal / external / independent), formative vs. summative, audience, and
  data/documentation access.

### Auditing the model (Category 1: components 1–6)
- **[ai-input-data-and-design-audit](skills/ai-input-data-and-design-audit/)** — Components 1–2: input data
  (population, sampling, range restriction) and model design (criterion/"ground truth" definition,
  predictor set, algorithm choice).
- **[ai-model-development-audit](skills/ai-model-development-audit/)** — Components 3–5: development
  (cross-validation strategy, documentation), features (engineering, NLP tokens vs. topics,
  speech-to-text), and processes (estimation, stress tests).
- **[ai-model-outputs-audit](skills/ai-model-outputs-audit/)** — Component 6: output quality — reliability,
  validity evidence, cross-validation/generalizability, and subgroup differences across protected
  classes.

### Auditing information, perceptions, and integrity (Categories 2–3: components 7–12)
- **[ai-claims-and-stakeholder-audit](skills/ai-claims-and-stakeholder-audit/)** — Components 7–9:
  first-party developer claims (transparency/honesty), second-party effects on those assessed
  (reactions, justice, false positives vs. false negatives), third-party understanding (regulators,
  public).
- **[ai-audit-meta-components](skills/ai-audit-meta-components/)** — Components 10–12: cultural context and
  power differentials, respect / conformance to ethical standards (*Standards*, SIOP *Principles*,
  OECD, UGAI), and the integrity of the research designs behind every claim.

### Communicating
- **[ai-audit-reporting](skills/ai-audit-reporting/)** — Produce dual-audience reports (a precise technical
  report **and** a layperson-friendly summary), and decide on releasing results.

## The 12 components at a glance (Landers & Behrend, 2023, Table 1)

| # | Component | Category |
|---|-----------|----------|
| 1 | Input data | Models |
| 2 | Model design | Models |
| 3 | Model development | Models |
| 4 | Model features | Models |
| 5 | Model processes | Models |
| 6 | Model outputs | Models |
| 7 | First-party interpretation (developer claims) | Information & perceptions |
| 8 | Second-party effects (those affected) | Information & perceptions |
| 9 | Third-party understanding (outside observers) | Information & perceptions |
| 10 | Cultural context | Meta |
| 11 | Respect (ethical-standards conformance) | Meta |
| 12 | Research designs | Meta |

Table 1 is "not exhaustive" — it is a framework for the most important issues. If a developer makes a
claim the framework can't fully evaluate, ask additional questions relevant to professional standards.

## Typical sequence

```
ai-fairness-lenses ──► ai-audit-planning
                            │
            ┌───────────────┼────────────────────────┐
            ▼               ▼                          ▼
 ai-input-data-and-   ai-model-development-     ai-model-outputs-
   design-audit            audit                     audit            (Category 1)
            └───────────────┴────────────────────────┘
                            │
       ai-claims-and-stakeholder-audit  +  ai-audit-meta-components   (Categories 2–3)
                            │
                   ai-audit-reporting
```

Order is "likely but not necessarily chronological" — audits iterate, and the most valuable audits
are **formative** (running alongside development), which can diminish or even preclude the need for
later post-hoc auditing.
