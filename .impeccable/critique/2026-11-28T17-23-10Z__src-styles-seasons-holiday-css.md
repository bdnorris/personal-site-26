---
target: the new holiday color scheme
total_score: 22
max_score: 28
na_heuristics: 7,9,10
p0_count: 0
p1_count: 2
target_identity: "file:/Users/briannorris/Documents/Repos/personal-site-26/src/styles/seasons/holiday.css"
target_fingerprint: "sha256:bb307145432d2724f4f1b4fbf85f0144fa1d07c41bf167f63b17d7a0a0185552"
target_path: /Users/briannorris/Documents/Repos/personal-site-26/src/styles/seasons/holiday.css
timestamp: 2026-11-28T17-23-10Z
slug: src-styles-seasons-holiday-css
closed: true
---
Method: dual-agent (A: design review · B: detector + browser)

## Design Health Score
| # | Heuristic | Score | Key Issue |
|---|---|---|---|
| 1 | Visibility of System Status | 3 | Star fills and label inks when on; fine |
| 2 | Match System / Real World | 3 | "Holiday" label on a Christmas-only palette |
| 3 | User Control and Freedom | 4 | One click, persists, off by default |
| 4 | Consistency and Standards | 2 | Crimson light vs pink dark; warm primary breaks the rare-accent rule |
| 5 | Error Prevention | 4 | Only live season honored; all pairs AA |
| 6 | Recognition Rather Than Recall | 3 | Star legible at 12px |
| 7 | Flexibility and Efficiency | n/a | One-click cosmetic on a portfolio |
| 8 | Aesthetic and Minimalist Design | 3 | Restrained, but palette is thin red+green |
| 9 | Error Recovery | n/a | No error states |
| 10 | Help and Documentation | n/a | Visitor surface |
| **Total** | | **22/28** | **Good (79%)** |

## Design Specificity
Partly authored. Snow paper + luminosity grain is site-specific; red+green is stock Christmas. Detector: CLI clean (0), overlay flags cream-palette on light paper (style flag) and pre-existing oversized-h1. Contrast sweep: zero real failures.

## Priority Issues
1. [P1] Gold never renders: band commented out in about.astro, so the season is two colors. Fix: give gold a rare visible job or drop it from the story.
2. [P1] Light Holiday ≈ Autumn: cranberry #ae1f37 vs maple #a3361a is 1.02:1, 22° hue apart, same role structure (warm primary, green secondary). Fix: let evergreen lead (--acc pine), cranberry rare as --acc2.
3. [P2] Dark berry #f26d7f reads bubblegum (L69 S84). Fix: #ea5a6e (5.31 paper, 4.71 card, 5.31 under button text).
4. [P2] "Holiday" label on Christmas iconography. Fix: own "Christmas" or reframe as "Winter".
5. [P3] Red focus ring/selection read as error; DESIGN.md says "blue-leaning pine" but #2a7350 is hue 151.

## Persona Red Flags
- Sam: red/green accents at 1.2:1 luminance merge for red-green CVD; red focus ring reads as error. No blocker.
- Casey: pink filled button is loudest object at 390px in dark. No layout issues.
- Hiring lead: tone risk only; Autumn-then-near-identical-Holiday weakens the authored-seasons story.

## Questions
- Why does every season promote warm to primary when the base system keeps it rare?
- What would a typesetter's holiday look like: gilt on ink band, two-color letterpress?
- Should seasons be weather (Winter) rather than holidays?
