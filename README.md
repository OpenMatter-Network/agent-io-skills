# io-skills

A library of modular, practitioner-oriented **skills for Industrial-Organizational (I-O) psychologists**. Each skill is a focused, self-contained unit of professional guidance grounded in authoritative professional standards, written so that an I-O psychologist (or an AI assistant supporting one) can pick up a single task in the employment-testing lifecycle without wading through a monolithic manual.

## Domains

| Domain | Status | Source standard |
|--------|--------|-----------------|
| [Personnel Selection](skills/personnel-selection/) | ✅ Available | SIOP/APA *Principles for the Validation and Use of Personnel Selection Procedures* (5th ed., 2018) |
| [AI Personnel Assessment](skills/ai-personnel-assessment/) | ✅ Available | Landers & Behrend (2023), *Auditing the AI Auditors* (American Psychologist) — extends Personnel Selection |
| [AI Selection — Legal & Ethical Concerns](skills/ai-selection-legal-ethical/) | ✅ Available | Tippins, Oswald & McPhail (2021), *Scientific, Legal, and Ethical Concerns About AI-Based Personnel Selection Tools* (Personnel Assessment and Decisions) |
| Training & Development | ⬜ Planned | — |
| Performance Management | ⬜ Planned | — |
| Job/Work Analysis (standalone) | ⬜ Planned | — |

## How the skills are organized

```
skills/
  <domain>/
    README.md          ← index + recommended sequence for the domain
    <skill-name>/
      SKILL.md         ← one focused task; YAML frontmatter + guidance
sources/               ← the source standards the skills are derived from
```

Each `SKILL.md` carries YAML frontmatter (`name`, `description`) compatible with the
[Claude Code Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) format, so the
collection can be dropped into a `.claude/skills/` directory, packaged as a plugin, or read
directly by a human.

## Design principles

- **Granular, not monolithic.** One skill = one decision or deliverable an I-O psychologist
  actually owns (e.g., "design a criterion-related study," "write the technical report"). Skills
  cross-reference each other rather than repeating content.
- **Grounded.** Guidance traces to the cited professional standard. The *Principles* are
  aspirational guidance, not law; every skill flags where local statute, regulation, case law,
  and professional judgment must take over.
- **Actionable.** Each skill leads with *when to use it*, then walks the process, surfaces the
  common pitfalls, and ends with a checklist.

## Disclaimer

These skills summarize and operationalize professional guidance for educational and practice-support
purposes. They are **not** legal advice and **not** a substitute for the source documents,
graduate training in validation, or licensed professional judgment. Always consult the primary
standard ([`sources/`](sources/)) and qualified counsel for high-stakes decisions.
