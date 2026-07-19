# agent-refactor-skills

Community-maintained [Agent Skills](https://opencode.ai/docs/skills/) for
safe, behavior-preserving refactoring. Works with **OpenCode**, **Claude
Code**, and any agent that reads the `skills/*/SKILL.md` convention.

## Skills

| Skill | What it does |
|-------|--------------|
| [`html-monolith-refactor`](skills/html-monolith-refactor/SKILL.md) | Splits a single-file HTML frontend (inline CSS/JS, Flask/Jinja-served, no bundler) into ordered static assets without changing behavior. Encodes a step-by-step migration that keeps the app deployable after every commit. |
| [`flask-monolith-refactor`](skills/flask-monolith-refactor/SKILL.md) | Restructures a single-file Flask backend (giant `app.py`, no blueprints) into `core/` + `services/` + `routes/` with observability first, characterization tests before every move, and zero behavior change. Backend companion to `html-monolith-refactor`. |

## Install

### OpenCode (project-local)

```bash
mkdir -p .opencode/skills
cp -r path/to/agent-refactor-skills/skills/html-monolith-refactor .opencode/skills/
```

Or clone straight in:

```bash
git clone --depth 1 https://github.com/prithvi020397/agent-refactor-skills /tmp/ars \
  && mkdir -p .opencode/skills \
  && cp -r /tmp/ars/skills/* .opencode/skills/
```

### OpenCode (global, all projects)

```bash
cp -r skills/html-monolith-refactor ~/.config/opencode/skills/
```

### Claude Code

```bash
cp -r skills/html-monolith-refactor ~/.claude/skills/     # global
# or .claude/skills/ inside a repo for project-local
```

## Usage

Once installed, just ask your agent naturally:

> "Refactor index.html — pull the CSS and JS out into separate files."

The skill triggers automatically and forces the agent to follow the safe
migration order (baseline → CSS → verbatim JS split → reorganize → fetch
wrapper → state centralization), flag risks up front, and verify after every
step using the bundled [CHECKLIST.md](skills/html-monolith-refactor/CHECKLIST.md).

## Why this exists

Agents asked to "clean up this 5000-line HTML file" tend to rewrite
everything at once, switch scripts to ES modules (silently breaking every
inline `onclick`), move Jinja-templated code into `/static` (silently served
un-rendered), and skip cache busting (breaking returning users on deploy).
This skill encodes the guardrails that prevent all of that.

## Real-world results

See [examples/html-monolith-refactor.md](examples/html-monolith-refactor.md)
for a worked example with before/after KPIs (size, complexity, quality/safety)
and the deviations encountered. One file per skill — copy the template to
document your own refactor.

## Contributing

New skills and improvements welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
