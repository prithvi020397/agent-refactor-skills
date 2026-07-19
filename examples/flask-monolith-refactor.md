# Real-world results (example)

This file is a **template + one worked example** showing the KPIs you can
expect from the `flask-monolith-refactor` skill. Copy the tables, fill in your
own numbers after a refactor, and open a PR to add your example.

The point is not vanity metrics — it is to prove the skill's guardrails held
(no regressions, no silent breakage) and to capture *when* the rules had to
bend.

---

## Example: pawscode "The Loop" backend (single-file Flask, 5719 lines)

One giant `app.py` (71 `@app.route` fns, module-level dict "DB", LLM/parsing/
auth helpers) restructured into `core/` + `services/` + `routes/` blueprints.
Frontend untouched.

### Size / structure KPIs
| Metric | Before | After | Δ |
|---|---|---|---|
| `app.py` lines | 5719 | 1278 (thin entrypoint) | −4441 (−78%) |
| Python files | 1 monolith | 15 (1 entrypoint + 3 core + 5 services + 6 routes + 2 `__init__`) | modular |
| `@app.route` fns in app.py | 71 | 0 (→ blueprints) | extracted |
| Pure helpers in `core/` | 0 | 3 files (constants, questions, concepts) | new |
| Side-effectful helpers in `services/` | 0 | 5 files (llm, extraction, execution, grading, persistence) | new |
| `url_map` rules | 72 | 72 (identical paths + methods) | unchanged |

### Complexity / maintainability KPIs
| Metric | Before | After |
|---|---|---|
| Largest single file | 5719 lines | `routes/practice.py` = 1303 lines |
| Routes sharing one module | 71 (all in app.py) | grouped by domain (pages/auth/documents/analytics/practice/interview) |
| Circular-import risk | n/a (one file) | broken via lazy `from app import …` inside functions |
| Characterization tests pinning fragile fixes | 0 | 19 (Phase 2) |
| Total tests passing | 43 | 63 (100%) |

### Quality / safety KPIs
| Metric | Value |
|---|---|
| `url_map` identical before/after | ✅ 72 rules, 0 path/method changes |
| Response shapes unchanged (curl diff) | ✅ byte-identical on `/api/questions`,`/api/start`,`/api/streak` |
| Tests green after every phase | ✅ 63/63 each phase |
| Fragile fixes preserved | ✅ all 4 (see below) |
| Live smoke test (LEGACY_MODE) | ✅ `/api/questions`,`/api/start`,`/api/streak` → 200 |
| `import app` boots clean | ✅ |
| Commits for refactor | 6 (Phase 0 → Phase 5, one per phase) |
| Skill guardrails held | 6/6 (1 documented gotcha) |
| **Behavior change** | **0** |

### Fragile fixes preserved (the regression traps)
| Fix | Why fragile | Preserved? |
|---|---|---|
| `topic_for()` schema-agnostic | handles classic `prompt` AND v2 `persona`/`triggers`/`rubric` (no `prompt`); breaking it broke `/api/start` | ✅ verbatim |
| `run_judge` `max_tokens=4096` + `_repair_truncated_json()` | depth-aware brace rebalance for truncated judge JSON; broke scoring before | ✅ verbatim |
| gunicorn `workers 1` | module-level state not concurrency-safe; raising workers = data races | ✅ documented, not changed |
| duplicate `/api/transcribe` removed | Flask kept the last-registered (Whisper) handler → returned `text`, needed `OPENAI_API_KEY` (unset in cloud) → transcription broken in prod | ✅ Phase 1 killed the dup |

### Skill guardrails — did they hold?
| Rule | Result |
|---|---|
| Read whole file first | ✅ mapped 71 routes + 4 fragile fixes before moving anything |
| Observability before restructuring | ✅ Phase 0 added RotatingFileHandler + `log.exception` in 18 except blocks |
| One phase = one commit = green tests | ✅ 6 commits, 63 green each |
| Characterize before you move | ✅ Phase 2 pinned schema/banding/repair edges |
| Moves are verbatim | ✅ zero logic edits in move commits |

### Gotcha (the useful part)
1. **Lazy namespace injection form.** When a route fn moves to `routes/X.py`
   it loses `app`'s module-level symbols. A static `from app import NAME,…`
   list **fails** on names that are only *re-exported* into `app.py`
   (e.g. `from core.constants import *`) → `ImportError`. And
   `from app import *` is **illegal inside a function** (SyntaxError). The
   working form is:

   ```python
   def some_route():
       import app as _app  # lazy: whole app namespace at request time
       globals().update({k: v for k, v in vars(_app).items() if not k.startswith("__")})
       # original body unchanged
   ```

   Module-level `import app` would circular-import (app imports the blueprint
   at its end), so the import must be request-time. *Now prescribed in SKILL.md
   Phase 5.* Also: capture the `@app.route(...)` decorator lines when
   extracting a route fn — starting at `def` orphans the decorator in `app.py`
   (SyntaxError) and silently drops the route from the blueprint.

### Takeaway
The skill prevented the two real disasters it exists for: invisible failures
(swallowed exceptions made prod debugging impossible — fixed in Phase 0) and
silent fragile-fix drop (verbatim moves + Phase 2 pins). Phase 1 surfaced a
live production bug (transcription broken by a duplicate route) that the
duplicate-route check exists precisely to catch. The one gotcha — lazy import
form — is now a documented, prescribed pattern.
