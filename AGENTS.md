# Ganz Schön Clever — Digital Score Sheet

## Project Overview

Digital score sheet / tracker for the "Ganz schön clever" dice game. Contains two separate apps in a single repo — no build step, no framework, no external dependencies.

## Apps

### `generator.html` (primary — "Clever Sheets")
Procedural sheet generator that creates randomized game sheets from a seed. PWA-capable (manifest.json + sw.js). This is the main/active app.

### `index.html` (legacy)
Static, faithful score sheet for the original board game with hardcoded layout (Yellow, Blue, Green, Orange, Purple).

## File Structure

```
generator.html    # Main app — all game logic, UI, scoring, recipes, bonuses, persistence (~1570 lines)
index.html        # Original static score sheet (~1760 lines)
manifest.json     # PWA manifest (start_url: generator.html)
sw.js             # Service worker (stale-while-revalidate caching)
```

Both HTML files are fully self-contained: inline CSS + JS, zero dependencies.

## Tech Stack

- Vanilla HTML/CSS/JS, zero deps
- CSS custom properties, mobile-first responsive
- State: plain JS object, JSON serialization
- Persistence: `localStorage` (keys: `clever-gen`, `clever-seed-history`)
- PWA: manifest.json + sw.js
- RNG: `mulberry32` seeded PRNG
- Sharing: URL hash seeds (`#<base36>`), `navigator.share()`, clipboard API

## Build / Test

No build step. Open HTML files directly in browser or serve with any HTTP server.
No automated tests. Manual testing only.
Update the `CACHE` version string in `sw.js` when deploying changes.

## generator.html — Architecture

### Key Code Sections

| Section | Lines (approx) |
|---------|---------------|
| CSS styles | 11–510 |
| Constants (colors, enums) | 516–562 |
| Scoring generators (budget system) | 564–606 |
| Recipe definitions | 612–731 |
| Scoring generation (genScoring) | 736–788 |
| Bonus generation (genBonuses) | 793–872 |
| Sheet generator (generateSheet) | 877–951 |
| Play state + validation | 956–1021 |
| Score calculation (areaScore) | 1026–1059 |
| Bonus triggers | 1064–1082 |
| Input dialog (showDlg) | 1087–1103 |
| Cell click handling | 1108–1165 |
| Rendering (render, rAreas, rLinear, rGrid, rCell) | 1170–1330 |
| Scoring footer | 1332–1347 |
| Balance analysis (debug) | 1370–1407 |
| Persistence (localStorage) | 1410–1456 |
| URL seed sharing | 1458–1506 |
| Main actions (doGenerate, applySeed, resetPlay) | 1510–1538 |
| Init | 1550–1567 |

### Colors (8 available, 5 randomly chosen per sheet)

Each color has a fixed recipe association (same color = same rules every game):

| Color | Recipe |
|-------|--------|
| Yellow | threshold |
| Blue | odd_even |
| Green | column_grid |
| Orange | weighted |
| Purple | ascending |
| Red | target_grid |
| Teal | simple_sum |
| Pink | descending |

### Recipe Types

| Recipe | Input | Layout | Constraints | Scoring |
|--------|-------|--------|-------------|---------|
| threshold | Check | Linear | Sequential + Min threshold | Lookup |
| ascending | Write | Linear | Sequential + Ascending | Lookup |
| descending | Write | Linear | Sequential + Descending | Lookup |
| weighted | Write | Linear | Sequential | Weighted sum |
| simple_sum | Write | Linear | Sequential | Plain sum |
| odd_even | Write | Linear | Sequential + Odd/Even | Lookup |
| target_grid | Check | Grid | Free + Exact target sum | Lookup |
| column_grid | Write | Grid | Sequential per row | Column completion |

### Scoring Types

- `ST.LOOKUP` — Count filled cells → index into generated lookup table (power curve, shape 1.4–2.6)
- `ST.SUM` — Simple sum of entered values
- `ST.WSUM` — Weighted sum: Σ(value × multiplier × sign)
- `ST.COLCOMP` — Column completion: fully completed columns earn their colScore

### Budget System (Balance)

- Target expected score per area: `55 + rng()*20` (55–74) × `0.85 + rng()*0.30` variance
- `maxBudget = targetExpected / (acceptance × fillFactor)`
- `fillFactor` ≈ 0.55–0.65
- Acceptance rate factors: ASC/DESC halves it, thresholds reduce proportionally, ODDEVEN halves it
- Clamped to 30–150

### Persistence

- `localStorage` key `'clever-gen'` stores `{ config: cfg, state }` (full sheet config + play state)
- `localStorage` key `'clever-seed-history'` stores last 5 seeds
- Saved on every action via `persist()` called from `snap()`
- Loaded on page init: URL hash seed takes priority, then localStorage, then auto-generate
- Undo history (`hist` array, max 50) is NOT persisted across reloads

### Bonus Types

- `BT.REROLL` — Recovers a used reroll
- `BT.PLUS1` — Recovers a used +1
- `BT.FOX` — Increments fox counter (foxScore = foxes × min area score)
- `BT.FREE` — Free entry in a target area (skip constraints)
- `BT.EXTRA` — Extra turn

### Rule Hints (shown in area header)

| Recipe | Hint |
|--------|------|
| threshold | "Check left-to-right. Die ≥ threshold." |
| ascending | "Each value must be > previous. 6 resets." |
| descending | "Each value must be < previous. 1 resets." |
| weighted | "Write values left-to-right. Score = Σ(value × multiplier)." |
| simple_sum | "Write die values left-to-right. Score = sum." |
| odd_even | "Alternate odd/even." or "Alternate even/odd." |
| target_grid | "Check any cell. Two dice must sum to target." |
| column_grid | "Fill rows left-to-right. Complete columns for points." |

## Common Pitfalls

- Both HTML files are single-file apps (~1500+ lines each). Changes must be inline.
- The generator assigns random colors AND random recipes — "Red" and "Green" don't have fixed rules; rules depend on which recipe was randomly assigned.
- sw.js caches aggressively — bump CACHE version string after changes.
- URL hash seed takes priority over localStorage on load; sharing a link always generates a fresh sheet.
