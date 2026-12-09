# TokenMaker — TODO

Resumed work list from the code review on 2026-11-11. Group 1, group 2, CI, jsPDF vendoring, and the 2026-12-09 import-zoom fix are done. Session autosave is the next queued item.

Last audit: **55 tests passing** (`node --test tests/*.test.js`). Repo: `mgonzalvez/tokenmaker`, branch `main`, deployed to https://tokenmaker.gonzhome.us/ (Pages, GitHub Actions build).

---

## Done

### Group 1 — bugs
- [x] `traceGuideShape` missing `options` parameter (latent `ReferenceError`) — fixed, plus octagon geometry.
- [x] `state.sheet` initial literal was missing `hexLayoutMode` and mis-indented.
- [x] Two conflicting definitions of "straight-cut" → single `layoutApi.resolveHexLayout()` used by `effectiveHexMode()`, `getSheetLayout()`, `refreshSheetControls()`, and the sheet summary copy.
- [x] `getEffectiveGuideStyle()` ignored its `shape` argument.
- [x] Duplicate `renderTokenSvg` calls per design → `renderTokenSvgCached()` + `paintedVectorMarkup()` caches.
- [x] `display: grid !important`, `nextElementSibling` DOM coupling, silent `catch {}` blocks.

### Group 2 — UX / accessibility
- [x] `hex-dashed` is a real, selectable guide style (hexagon sheets only) instead of dead code.
- [x] Preview parity: bleed and dashed cut lines now render in the live preview; drag mapping scales to the actual viewBox.
- [x] "Draft differs from the saved design" indicator (`designSignature()` + `updateDesignSyncNote()`).
- [x] Keyboard controls: arrow keys nudge the icon/value (Shift = 5), arrow keys swap a focused placed token.
- [x] `aria-pressed` on all segmented toggles; `aria-live` moved from the icon grid to the icon count.
- [x] README + AGENTS.md updated (rules 6, 10–13).

### Group 3 — CI and vendor (completed 2026-12)
- [x] CI workflow: `.github/workflows/deploy-pages.yml` (Node 24, release checks, icon-manifest drift guard, Pages Actions deploy), source-integrity test for it, Pages flipped to Actions, domain verified.
- [x] **Vendor jsPDF locally** (2026-12-09): `vendor/jspdf.umd.min.js` is 2.5.1 downloaded verbatim from cdnjs; the SRI hash in the `index.html` comment confirms byte-identical content. CDN `<script>` tag replaced, fallback toast reworded (no longer mentions the internet), source-integrity test asserts the local file exists, is referenced, and that no external `<script src>` tags remain. Verified end-to-end in headless Chrome: PDF export downloads a valid PDF with no network dependency. README updated.

### Bug fix (2026-12-09)
- [x] **Imported artwork rendered zoomed in** (user report @acs_kiroshi): scale/fit tuned for a previous artwork (e.g. a "Fill shape" run at 160%) persisted into the draft, so every subsequent import started zoomed and cropped. `handleArtworkUpload()` now resets `iconScale` to 100 and `iconFit` to `"fit"`, with a toast when a zoom setting is overwritten. Source-integrity regression test added; flow reproduced and verified in headless Chrome.

---

## Group 3 — remaining (recommended order)

### 1. Session autosave / recovery — ~60–90 min
**Why:** a refresh loses the entire project; `beforeunload` (`app.js:2478`) only warns.
- Debounced snapshot of `serializeProject()` to `localStorage` (key e.g. `tokenmaker-session-v1`), ~2 s after the last change.
- Size guard: localStorage is roughly 5 MB; a 10 MB raster upload's data URL will not fit. Skip rasters above a threshold and tell the user to save the JSON.
- Restore on load with a version check, plus a "Restored your last session" toast and a "Start fresh" affordance.
- Tests: round-trip serialization, the size guard, version mismatch handling.
- Project JSON export remains the durable artifact; autosave is only crash recovery.

### 2. Value input validation + honest units — ~20–30 min
**Why:** `index.html:350` is `type="text"` with `inputmode="numeric"` and `maxlength="5"` — anything is accepted. `valueSize` is labelled "px" (`app.js:957`, `app.js:2368`) but is really a 1000-unit viewBox measure.
- Validate/normalize the value (digits, optional sign, cap length), clamp `valueSize` in `valueTextMarkup` (already clamped at render, but the UI should agree).
- Relabel size units, e.g. "size" with the equivalent printed inches shown alongside.

### 3. `confirm()` dialogs → `<dialog>` — ~40–60 min (deferred: polish only)
**Why (weaker than originally listed):** native `confirm()` works, is accessible, and blocks correctly — the only defect is cosmetic inconsistency with the license modal. Reevaluated 2026-12-09: do this only if already touching those code paths.
- One reusable modal component (Escape closes, focus return, aria labelled).
- Wire delete-design and clear-sheet through it.

### 4. Repo weight — **won't do** (reevaluated 2026-12-09)
The two README-only files (`token example.pdf` 1.2 MB, `Hex_grid_token_template_blank.png` 800 KB) are documented in AGENTS.md as intentionally committed reproducibility references. Deleting them does not shrink the 14 MB git history (that needs a rewrite, not worth it), and no user ever sees the repo weight. Closed with no action.

Debug artifacts (`user_request_*/`, `no borders  issue/`, `blank preview when pointy top is selected.png`) stay gitignored in the working directory; no action needed.

---

## Nice-to-have (unscheduled)

- E2E smoke test in CI: actually load the page, upload an image, export a PDF. A working headless-Chrome + CDP harness pattern (Node's built-in WebSocket + `DOM.setFileInputFiles` + `Page.setDownloadBehavior`, zero dependencies) was proven on 2026-12-09 while fixing the import-zoom bug and verifying jsPDF vendoring — reuse it instead of installing Playwright.
- Undo/redo in the designer.
- "Fill shape" applied to all designs in a project at once.
- Octagon-aware guide geometry beyond the dashed outline.
- Per-design bleed/orientation instead of sheet-level.

---

## Reference commands

```bash
cd /Users/gonz/Desktop/websites/TokenMaker
node --check app.js layout-engine.js scripts/build-icon-manifest.mjs
node --test tests/*.test.js
python3 -m http.server 8766   # local serve; opening index.html directly won't load the icon SVGs
```

Registry rule (portfolio-wide): this repo has no npm dependencies; `.npmrc` pins `registry=https://registry.npmjs.org` so a future `npm install` can never write an Apple internal mirror lockfile into CI.
