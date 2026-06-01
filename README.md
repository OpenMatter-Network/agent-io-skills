# io-skills

A library of modular, practitioner-oriented **skills for Industrial-Organizational (I-O) psychologists**. Each skill is a focused, self-contained unit of professional guidance grounded in authoritative professional standards, written so that an I-O psychologist (or an AI assistant supporting one) can pick up a single task in the employment-testing lifecycle without wading through a monolithic manual.

## Domains

| Domain | Status | Source standard |
|--------|--------|-----------------|
| [Personnel Selection](personnel-selection/) | ✅ Available | SIOP/APA *Principles for the Validation and Use of Personnel Selection Procedures* (5th ed., 2018) |
| [AI Personnel Assessment](ai-personnel-assessment/) | ✅ Available | Landers & Behrend (2023), *Auditing the AI Auditors* (American Psychologist) — extends Personnel Selection |
| [AI Selection — Legal & Ethical Concerns](ai-selection-legal-ethical/) | ✅ Available | Tippins, Oswald & McPhail (2021), *Scientific, Legal, and Ethical Concerns About AI-Based Personnel Selection Tools* (Personnel Assessment and Decisions) |
| Training & Development | ⬜ Planned | — |
| Performance Management | ⬜ Planned | — |
| Job/Work Analysis (standalone) | ⬜ Planned | — |

## How the skills are organized

This repo is a **Claude Code plugin marketplace**. Each domain is a self-contained, independently
installable **plugin**; its skills live one level under that plugin's `skills/` directory (the layout
Claude Code discovers).

```
<repo root>/
├── .claude-plugin/
│   └── marketplace.json          ← lists the domain plugins below
├── <domain>/                     ← one installable plugin per domain
│   ├── .claude-plugin/
│   │   └── plugin.json           ← plugin manifest
│   ├── README.md                 ← domain index + recommended sequence
│   └── skills/
│       └── <skill-name>/
│           └── SKILL.md          ← one focused task; YAML frontmatter + guidance
└── sources/                      ← the source standards the skills are derived from
```

Each `SKILL.md` carries YAML frontmatter (`name`, `description`) in the
[Claude Code Agent Skills](https://code.claude.com/docs/en/skills) format. Skill names are globally
unique, so cross-references between skills use the bare skill name (skills are invoked by name once
installed).

## Installation

These skills use the [agentskills.io](https://agentskills.io) `SKILL.md` format, so they load in any
compatible runtime. Every skill is **knowledge-only** (`permissions: []`) — it adds domain guidance
and requests no system access. `sources/` and the README files are documentation, not skills.

### Claude Code (plugin marketplace)

Add this marketplace, then install whichever domains you want:

```
/plugin marketplace add OpenMatter-Network/agent-io-skills
/plugin install personnel-selection@io-skills
/plugin install ai-personnel-assessment@io-skills
/plugin install ai-selection-legal-ethical@io-skills
```

`/plugin marketplace update io-skills` pulls future changes. (Non-interactive CLI:
`claude plugin marketplace add OpenMatter-Network/agent-io-skills` and
`claude plugin install <name>@io-skills`.) Skills are discovered automatically and invoked by name or
on demand.

### OpenClaw

OpenClaw reads the same `SKILL.md` format and discovers a skill wherever a `SKILL.md` appears under a
configured root (nested/grouped layouts are supported), so no conversion is needed.

First configure your model provider and API key (one-time; the wizard writes
`~/.openclaw/openclaw.json`):

```
openclaw onboard --install-daemon
```

Then install the skills with one of:

```
# A) Straight from GitHub — --global installs to ~/.openclaw/skills (visible to all agents)
openclaw skills install git:OpenMatter-Network/agent-io-skills@main --global

# B) From a local checkout
git clone https://github.com/OpenMatter-Network/agent-io-skills
openclaw skills install ./agent-io-skills --as io-skills
```

Or load the whole set at once by pointing a skills root at a clone — add to `~/.openclaw/openclaw.json`:

```json5
{ skills: { load: { extraDirs: ["~/path/to/agent-io-skills"] } } }
```

Scope which agents may use the skills with an allowlist in `openclaw.json`
(`agents.list[].skills: ["criterion-related-validation", ...]`; a non-empty list is the final set,
and does not merge with defaults). Note: OpenClaw prefers one-line `description`s under ~160
characters for slash-command discovery — these skills carry longer, trigger-rich descriptions that
load and work fine but show more text in the menu.

### Other agentskills.io runtimes

Because each skill carries the full agentskills.io frontmatter (`name`, `description`, `version`,
`author`, `license`, `category`, `tags`, `permissions`) and a per-skill `README.md`, the skills also
work with other compatible agents such as **ZeroClaw**, whose installs are registry-based
(`zeroclaw skills audit <name>` then `zeroclaw skills install <name>`) — publish to the ZeroClaw
Skills Hub or sideload into its local `skills/` directory.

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
