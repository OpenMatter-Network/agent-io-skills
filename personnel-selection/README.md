# Personnel Selection skills

Modular guidance for validating and using personnel selection procedures, derived from the
**Society for Industrial and Organizational Psychology (SIOP) / APA *Principles for the Validation
and Use of Personnel Selection Procedures*, 5th edition (2018)** — the official SIOP statement and
APA policy, written to be consistent with the *Standards for Educational and Psychological Testing*
(AERA, APA, NCME, 2014).

> The *Principles* are **guidance, not a mandate**. They are aspirational, not exhaustive, and do
> not interpret statute, regulation, or case law (e.g., Title VII, the *Uniform Guidelines on
> Employee Selection Procedures*, the ADA). Sound practice requires professional judgment about
> which principles apply in a given situation. These skills inherit that caveat.

## The core idea: validity is unitary

Validity is **the degree to which evidence and theory support the interpretations of test scores
for proposed uses** — it is a property of *inferences*, not of a test itself. The *Standards*
describe five sources of validity evidence; the *Principles* emphasize the first three for
employment use:

1. Relationships with other variables (test–criterion) → **criterion-related-validation**
2. Test content → **content-based-validation**
3. Internal structure → **internal-structure-validation**
4. Response processes (situational in employment)
5. Consequences of testing (relevant only via measurement properties)

No single source is "the" validity; each is evidence that may be more or less relevant to a given
inference. Most efforts combine sources.

## Skills in this collection

### Plan & scope
- **[validation-planning](skills/validation-planning/)** — Define the organization's needs, objectives,
  and constraints; specify proposed uses; weigh existing evidence; pick a validation strategy.
- **[work-analysis](skills/work-analysis/)** — Analyze the work to define worker requirements
  (KSAOs/competencies) and inform criteria. Upstream of nearly everything else.

### Gather validity evidence
- **[criterion-related-validation](skills/criterion-related-validation/)** — Predictive/concurrent
  designs, criterion development, predictor choice, data analysis, statistical corrections.
- **[content-based-validation](skills/content-based-validation/)** — Link selection-procedure content to
  the work domain via SME judgment.
- **[internal-structure-validation](skills/internal-structure-validation/)** — Dimensionality and
  internal-structure evidence supporting score interpretation.
- **[generalizing-validity-evidence](skills/generalizing-validity-evidence/)** — Use evidence from
  elsewhere: transportability, synthetic/job-component validity, meta-analytic validity
  generalization.

### Evaluate & decide
- **[fairness-and-bias-analysis](skills/fairness-and-bias-analysis/)** — Fairness meanings, predictive
  bias (differential prediction), measurement bias / DIF, item sensitivity review.
- **[selection-decisions-and-scoring](skills/selection-decisions-and-scoring/)** — Combine procedures
  (compensatory vs. multiple hurdle), cutoff scores, banding, rank order, norms, expectancy, utility.

### Document & operate
- **[technical-validation-report](skills/technical-validation-report/)** — Write the technical report so a
  competent professional could evaluate and replicate the effort.
- **[administration-documentation](skills/administration-documentation/)** — Administration manuals,
  security, scoring/interpretation, candidate feedback, reassessment.
- **[candidate-accommodations](skills/candidate-accommodations/)** — Assess candidates with disabilities
  (accommodation vs. modification) and address linguistic/cultural background.

## Typical sequence

```
validation-planning
        │
   work-analysis ───────────────┐
        │                        │ (defines worker requirements AND criteria)
        ▼                        ▼
 choose evidence source:  criterion-related / content-based / internal-structure
        │                        │
        │                 generalizing-validity-evidence (instead of or alongside local study)
        ▼                        │
 fairness-and-bias-analysis ◄────┘
        ▼
 selection-decisions-and-scoring
        ▼
 technical-validation-report ──► administration-documentation
        ▼
 candidate-accommodations (applies throughout)
```

The order is a logical default, not a rule; real efforts iterate, and a procedure may be
implemented while validation is still under way. Professional judgment governs sequencing.

## Related collection

When the selection procedure is an **AI / machine-learning model** (algorithmic video interviews,
resume screeners, game-based assessments), pair these skills with
[`../ai-personnel-assessment/`](../ai-personnel-assessment/), which adds guidance specific to
auditing AI assessments for validity, utility, and bias. It builds directly on the validity,
criterion, range-restriction, and predictive-bias concepts defined here.

## Source

`../sources/principles-5th-ed-2018.pdf` — *Principles for the Validation and Use of Personnel
Selection Procedures*, 5th ed. (SIOP, 2018). Section page references in each skill point to this PDF.
