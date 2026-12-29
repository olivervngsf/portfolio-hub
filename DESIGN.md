# DESIGN.md — Oliver Nguyen portfolio (v2, Dec 28 2026)

The design contract for the new portfolio and anything posted from this hub. Replaces the old `DESIGN_SYSTEM.md` v0.1 (jobsearch repo, `portfolio/Clickthrough prototype scope/`), which was calm editorial with almost no motion.

Status: **color and type picked. Layout and motion still a draft.** Prototype: `prototype/index.html`.

## IDEA
- One line: **I make complicated systems simple.**
- The site *shows* it: things start messy and settle into order (prep tray, panels folding into one flow, a long bar shrinking).
- Motion explains. It never just decorates.

## IDENTITY v2 (picked by Oliver, Dec 28 2026)
Source: No. 141 in *A Dictionary of Color Combinations*, plus white. Boards: [Navy portfolio boards](https://claude.ai/artifact/4HaLqvLgtoP3buJtVvzHqH). All book options: [identity/index.html](identity/index.html).

| Color | Hex | Job | Text on it |
|---|---|---|---|
| Dark Tyrian Blue | `#12354e` | Hero, headlines, reading text on light | White, 12.8 to 1 |
| Orange | `#f37420` | Main button, one highlight per screen, contact band | `#06131d`, 6.6 to 1 (never white) |
| Yellow Green | `#afd472` | Full-width bands, case cards | Navy, 7.6 to 1 |
| White | `#ffffff` | Header, reading space | Navy, 12.8 to 1 |

- **NO SMALL ORANGE TEXT:** orange on navy is 4.5 to 1 and orange on white is 2.9 to 1. Use green on navy, navy on white.
- **TYPE:** Archivo only. Headlines 800 at 122% width, tracking -0.025em. Body 400 to 700 at normal width.
- **TYPE MOTION:** "complicated" opens from 62% to 122% width on load.
- **LOGO:** the character with one big eye, orange on a green base. Full color on white or navy. One color on green or orange, because half of it disappears there. Rules and files: `brand/index.html`.
- **LIVE LOGO:** contact section only. People can pick it up, drop it and push it. It stays inside that section. No costumes.
- **SHAPE:** square corners, flat color, no shadows, no pills.
- **LABELS:** sentence case on the site (Shipped, Validated, In progress).
- **PREP TRAY:** projects sit in labeled pans. They start scattered, settle on load, and drift apart on scroll. They don't follow the cursor, only the logo's eye does.

## MOTION RULES
- **EASE:** `cubic-bezier(.2,.7,.1,1)`, 0.6–1.1s for reveals, 0.2–0.3s for hover.
- **ONLY ANIMATE:** transform and opacity . No layout-shifting animation.
- **MOMENTS (Dec 16, picked from Oliver's 19-effects list):** stacking cards, scroll text reveal, pinning + scrollytelling (RUM story), split-flap (Chrome "hours → 15 min"), horizontal scroll (timeline, desktop), curved wipe (dark → paper), magnetic buttons, text roll on hover, reveal footer. Plus: the prep tray settles and "complicated" opens wide.
- **SKIPPED:** holographic card, liquid metal, CRT, image trail, cover flow, dock magnification (gimmicky or off-theme). Hover image reveal + image sequence wait for real screenshots.
- **REDUCED MOTION:** `prefers-reduced-motion` = everything shows in its final state, no tray motion, no sticky stack.
- **PERFORMANCE:** rAF only, passive scroll listener, no heavy libraries.

## COOKING LAYER (Dec 16, draft)
- Oliver loves cooking + design. Theme: **mise en place**, prep everything, then cook.
- Case studies read as a recipe, mapped to Maggie's shape: CRAVING (stakes) → INGREDIENTS (team, constraints) → THE CALL → PLATING (labeled outcome) → TASTING NOTES (signal + reflection). No step-by-step process.

## CONTENT RULES
- Every outcome labeled: **Shipped / Validated / In progress / Concept**.
- No invented numbers. Use `jobsearch/resume/CAREER_PROFILE.md` resume-safe bullets and each `case-studies/<project>/reference.md`.
- RUM: validated proof of concept, model shipped in APM. Never ~30% / ~15%.
- Data Viz: no "60% faster".
- Lead 0→1 with ChiroTrack; PolishOS lower and honest.
- Name Splunk in the hero. Link the resume.
- Splunk work has no AI framing. AI belongs to the 2024–26 chapter.

## ACCESSIBILITY
- `lang="en"`, 44px tap targets, visible focus ring (orange on navy, dark on orange), labels ≥ 12.5px, body ≥ 16px on mobile.
- Headlines scale with `clamp()` so they never overflow on phones.

## OPEN
- Name Ben / ChiroTrack publicly?
- Chrome Importer: keep "8+ hours" or just "hours"? (CONFLICTS #2). Prototype says "hours".
- Password: which case studies stay locked, if any? Plan: public summaries for all.
