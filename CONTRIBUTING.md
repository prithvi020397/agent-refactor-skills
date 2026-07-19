# Contributing

Thanks for helping! Two ways to contribute:

## 1. Improve an existing skill

Open a PR against the skill's `SKILL.md`. Good improvements include:

- A failure mode you hit in the wild that the skill didn't prevent
- Tighter trigger wording in the frontmatter `description`
- Support for another stack (Django templates, PHP, Rails ERB...) —
  prefer extending the existing skill over forking a near-duplicate

Please include in the PR description: the agent you used (OpenCode, Claude
Code, etc.), what went wrong (or could have), and how the change prevents it.

## 2. Add a new skill

```
skills/<your-skill-name>/
├── SKILL.md        # required
└── *.md            # optional supporting files (checklists, references)
```

### SKILL.md requirements

- YAML frontmatter with `name` (kebab-case, matches folder) and
  `description` (2–3 sentences, written as WHEN-to-trigger guidance —
  this is what the agent's router reads, so make triggers explicit).
- Imperative voice. No fluff. Target under ~200 lines; put long reference
  material in supporting files the agent can read on demand.
- Safety rails first: what the agent must NEVER do, before what it should do.
- If the skill performs multi-step changes, define an ordered migration
  where the project is fully working after every step, and a verification
  procedure per step.

### Scope of this repo

Refactoring and code-restructuring skills that are:

- **Behavior-preserving** — the app works identically after every step
- **Toolchain-light** — no assumption of bundlers/frameworks unless the
  skill is explicitly about them
- **Agent-agnostic** — plain SKILL.md, no vendor-specific extensions

### Testing your skill

Before submitting, run it against a real repo with at least one agent and
note the results in your PR. Bonus points for a minimal reproducible
example repo linked in the PR.

## Code of conduct

Be kind, assume good faith, review generously.
