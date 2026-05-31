# AI Selection — Scientific, Legal & Ethical Concerns

Modular guidance for **evaluating AI-based / technologically enhanced personnel selection tools
against scientific, legal, and ethical standards** — the concerns an I-O psychologist must raise
before an organization adopts (or a vendor markets) algorithmic hiring tools such as online games,
video interviews, social-media scraping, and big-data resume screeners.

Primary source: **Tippins, N. T., Oswald, F. L., & McPhail, S. M. (2021). Scientific, Legal, and
Ethical Concerns About AI-Based Personnel Selection Tools: A Call to Action. *Personnel Assessment
and Decisions, 7*(2), Article 1.** (`../sources/Scientific Legal and Ethical Concerns.pdf`;
DOI 10.25035/pad.2021.02.001)

This collection **complements** the other two:
- [`personnel-selection`](../personnel-selection/) — the underlying psychometric standards (the SIOP
  *Principles*) these concerns are measured against.
- [`ai-personnel-assessment`](../ai-personnel-assessment/) — the Landers & Behrend *audit* framework
  (how to evaluate an AI model component-by-component).

Where those tell you *how to validate* and *how to audit*, this collection enumerates **what to be
concerned about** when the selection tool is AI/ML, and **what questions to ask** — framed against
the law and professional ethics.

> The paper deliberately **raises questions rather than answering them.** These skills preserve that
> stance: each surfaces the concern, the relevant standard/law, and the open questions to put to a
> vendor or design team — not pat answers. The authors note the discussion is "decidedly U.S.-centric
> because of the legal requirements; however, many of the concerns apply globally." Nothing here is
> legal advice; consult qualified counsel.

## The framing: technologies × data × algorithms

Evaluate any "technologically enhanced" tool by separating three independent things (Tippins et al.,
2021; the "modular approach," Lievens & Sackett, 2017):
- **Technologies** (games, video interviews, social media) — *independent of the constructs measured*;
  a technology is **never "universally valid."**
- **Data** — on a continuum from **intentional** (a test answer) to **incidental** (facial movements,
  voice, social-media posts collected with little applicant control).
- **Algorithms** (AI ⊃ ML ⊃ deep learning; supervised vs. unsupervised).

See [`ai-selection-tech-data-algorithms`](skills/ai-selection-tech-data-algorithms/) first.

## Skills (mapped to the article)

### Framing
- **[ai-selection-tech-data-algorithms](skills/ai-selection-tech-data-algorithms/)** — the 3-part framework.
- **[ai-selection-legal-landscape](skills/ai-selection-legal-landscape/)** — *Uniform Guidelines*, Title VII
  disparate impact + job-relatedness/business-necessity, OFCCP (2019), the *Guardians* case, the
  Illinois AI Video Interview Act, state legislation, and why "no adverse impact" ≠ "valid."

### The 11 concerns
1. **[ai-predictor-theoretical-basis](skills/ai-predictor-theoretical-basis/)** — atheoretical/scraped
   predictors and proxy variables. *(Concern 1)*
2–3. **[ai-job-analysis-and-relevancy](skills/ai-job-analysis-and-relevancy/)** — job analysis and job
   relatedness. *(Concerns 2–3)*
4. **[ai-ml-methodology-evaluation](skills/ai-ml-methodology-evaluation/)** — ML interpretability, metrics,
   the black box, and the I-O education gap. *(Concern 4)*
5. **[ai-validity-evidence](skills/ai-validity-evidence/)** — validity as legal/business *sine qua non* for
   AI tools. *(Concern 5)*
6. **[ai-reliability](skills/ai-reliability/)** — score stability for AI/ML measures. *(Concern 6)*
7. **[ai-dynamic-models-and-revalidation](skills/ai-dynamic-models-and-revalidation/)** — "dynamic"
   models/norms, score adjustments, and revalidation cadence. *(Concern 7)*
8. **[ai-candidate-data-control](skills/ai-candidate-data-control/)** — data outside the applicant's control;
   scraped data; consent. *(Concern 8)*
9–10. **[ai-applicant-reactions-and-communications](skills/ai-applicant-reactions-and-communications/)** —
   applicant reactions and what is communicated to candidates/stakeholders. *(Concerns 9–10)*
11. **[ai-selection-ethics](skills/ai-selection-ethics/)** — the APA Ethics Code (§9) applied. *(Concern 11)*

### The thesis
- **[ai-extending-professional-standards](skills/ai-extending-professional-standards/)** — the Call to
  Action: I-O psychologists and SIOP should develop **interpretive guidance applying the *Principles*
  to technologically enhanced assessments** (not rewrite them), in collaboration with data science,
  statistics, and the legal community.

## How to use

For a quick vendor evaluation, run the framing skills (`tech-data-algorithms`, `legal-landscape`),
then walk the 11 concerns as a question bank. The scientific concerns (1–7) lean on
`personnel-selection`; the ethical concerns (8–11) lean on `ai-personnel-assessment` and the APA
Ethics Code. `ai-extending-professional-standards` ties it together.

*The paper notes most AI selection tools are currently "deficient in terms of transparency and
documentation" — so expect many of these questions to surface gaps, not answers. That is the point.*
