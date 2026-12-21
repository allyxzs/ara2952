# Contributing to ARA 2952 — Home Chronicler · Houseplants

Thank you for helping ARA 2952 keep plant stories alive. Local-first, trilingual (EN/PT/ES): one `index.html`, docs in `docs/`, examples in `examples/`, tests in `tests/`.

## Local-first
- No accounts, analytics, trackers, or network calls; works offline from a plain file.
- Chronicle data stays in the browser; no backend or third-party scripts.
- Zero dependencies: vanilla HTML, CSS, JavaScript. Fictional people and plants in examples.

## Tests
Node.js 20+:

```bash
node tests/run.mjs
```

Checks page structure, three READMEs, banner, and i18n parity. Run before committing; keep CI green.

## i18n parity (EN/PT/ES)
Every string in all three languages, equal facts/sections per language, READMEs updated together, `docs/guide.md` mirrored in all sections.

## Chronicler guidelines
Cover arrivals, milestones, blooms, propagation lineage, illness and loss honestly, and seasonal diary patterns. Dates and provenance matter; never invent a plant's history in examples.

## Changes
1. Open or pick an issue. 2. Small focused commits. 3. Run tests and check all languages. 4. Update `CHANGELOG.md`. 5. Pull request explaining changes and testing.

Style: two-space indent, semantic accessible HTML, no inline handlers. MIT License applies.
