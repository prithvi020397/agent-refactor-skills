# Backend Refactor Verification Log

Copy this file into the target repo (e.g. `refactor/BACKEND-CHECKLIST.md`)
and fill it in as you go. One row per phase. Do not start phase N+1 until
phase N is ✅.

## Baseline (capture BEFORE Phase 0)

- [ ] `app.url_map` dumped to `refactor/routes-baseline.txt`
- [ ] JSON responses of 2–3 representative endpoints captured via curl
- [ ] Full test suite green (count: ____)
- [ ] Pre-existing errors/warnings listed below

```
(paste pre-existing errors here — anything listed is NOT a regression)
```

## Fragile-fix inventory (from reading the whole file)

| Function / constant | Why it's fragile | Preserved? |
|---------------------|------------------|------------|
| | | ☐ |

## Phase log

| Phase | Commit hash | Tests green | url_map unchanged | curl diff clean | Notes |
|-------|-------------|-------------|-------------------|-----------------|-------|
| 0 logging | | ☐ | ☐ | ☐ | rotation verified: ☐ |
| 1 duplicate routes | | ☐ | ☐ | ☐ | dupes found: |
| 2 characterization tests | | ☐ | ☐ | ☐ | new tests: |
| 3 core/ extracted | | ☐ | ☐ | ☐ | |
| 4 services/ extracted | | ☐ | ☐ | ☐ | |
| 5 blueprints | | ☐ | ☐ | ☐ | |
| 6 (optional) persistence | | ☐ | ☐ | ☐ | user opted in? ☐ |

## Push gate

- [ ] User explicitly approved push
- [ ] All phases above ✅ at time of push
