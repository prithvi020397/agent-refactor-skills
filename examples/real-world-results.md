# Real-world results (example)

This file is a **template + one worked example** showing the KPIs you can
expect from the `html-monolith-refactor` skill. Copy the tables, fill in your
own numbers after a refactor, and open a PR to add your example.

The point is not vanity metrics — it is to prove the skill's guardrails held
(no regressions, no silent breakage) and to capture *when* the rules had to
bend.

---

## Example: pawscode "The Loop" frontend (Flask/Jinja, vanilla JS)

Single-file `templates/index.html` (inline CSS + 3742-line inline JS) split
into ordered static assets. Backend (`app.py`) untouched.

### Size / structure KPIs
| Metric | Before | After | Δ |
|---|---|---|---|
| `templates/index.html` lines | 5335 | 426 | −4909 (−92%) |
| Inline `<style>` block | 1173 lines | 0 (→ `app.css` 1172) | extracted |
| Inline `<script>` body | 3742 lines | 0 (→ 12 modules) | externalized |
| Frontend files | 1 monolith | 15 (1 html + 1 css + 12 js + checklist) | modular |
| Cache-busting tags | none (atomic HTML) | 13 `?v=` tags | deploy-safe |

### Complexity / maintainability KPIs
| Metric | Before | After |
|---|---|---|
| Largest single file | 5335 lines | 120-module.js = 895 lines |
| Magic globals | ~28 scattered `let`s | 1 `App.state` object |
| Raw `fetch()` call sites | 51 | 0 (all via `api()` wrapper) |
| Network calls with logging | 0 | 51 (auto-logged via `api()`) |
| Debug log points | 0 | 6 module entry points (+ api() covers all fetches) |

### Quality / safety KPIs
| Metric | Value |
|---|---|
| Lossless split (concat == original) | 100% verified |
| Modules passing `node --check` | 12/12 (100%) |
| Backend tests passing (untouched) | 43/43 (100%) |
| Runtime exec errors in harness | 0 |
| New console errors introduced | 0 |
| IDs/classes renamed | 0 (DOM contract frozen) |
| Jinja leaked to `/static` | 0 (2 bridged via `window.APP_BOOT`) |
| Commits for refactor | 6 (Step 0 → Step 5, one per step) |
| Skill guardrails held | 6/6 (2 documented deviations) |
| **Behavior change** | **0** |

### Skill guardrails — did they hold?
| Rule | Result |
|---|---|
| Classic scripts only (no `type=module`) | ✅ Used `defer` classic scripts; inline handlers kept working |
| DOM contract frozen | ✅ Markup changed only by removed `<style>`/`<script>` + added `<link>`/`<script src>` |
| Jinja safety (grep before extract) | ✅ Found 2 Jinja in `<script>`, bridged via `APP_BOOT`, 0 leaked |
| Cache busting `?v=` | ✅ Added to every asset |
| Verbatim split first, runnable each step | ✅ Lossless, verified each step |
| Deploy runnable after every step | ✅ Smoke-tested locally each step |

### Deviations (when the rules bent — the useful part)
1. **Step 2 → single bundle first, then split in Step 3.** The skill lists
   numbered files as Step 2 output; a single deferred bundle was produced
   first (lowest-risk verbatim split), then split in Step 3. *This is now an
   explicitly allowed form — see SKILL.md Step 2.*
2. **Generic-ordered module names, not semantic.** The skill assumes
   "logical modules," but the source was feature-tangled (canvas/recording/
   grading/scenario interleaved). A true semantic split would need risky
   cross-file moves, so a lossless ordered slice was used with generic names
   (`00-config.js`, `20-module.js` … `120-module.js`). *Now prescribed for
   tangled code — see SKILL.md Step 3.*

### Takeaway
The skill prevented the three real disasters it exists for: the ES-module
trap (silent dead `onclick`), Jinja-in-static (silent `undefined` at runtime),
and stale-cache breakage on deploy. The two deviations were judgment calls
where the skill's wording was slightly too rigid for tangled real-world code
— both are now documented as allowed paths.
