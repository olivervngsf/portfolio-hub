# DESIGN.md — Oliver Nguyen portfolio (v1, Dec 15 2026)

The design contract for the new portfolio and anything posted from this hub. Replaces the old `DESIGN_SYSTEM.md` v0.1 (jobsearch repo, `portfolio/Clickthrough prototype scope/`), which was calm editorial with almost no motion.

Status: **direction draft, waiting on Oliver's OK.** Prototype: `prototype/index.html`.

## IDEA
- One line: **I make complicated systems simple.**
- The site *shows* it: things start messy and settle into order (hero dots, panels folding into one flow, a long bar shrinking).
- Motion explains. It never just decorates.

## IDENTITY v2 (Dec 28, proposed, waiting on Oliver's pick)
Oliver likes navy, matched with *A Dictionary of Color Combinations*. Compare options in [identity/index.html](identity/index.html). If he says yes, this replaces COLOR and TYPE in LOOK below.
- **RECOMMENDED COLOR, No. 141:** Dark Tyrian Blue `#12354e` (hero, text), Orange `#f37420` (button, one highlight per screen), Yellow Green `#afd472` (full-width bands), white for reading.
- **OTHER COLORS:** No. 179 (`#1c4286` `#dd4027` `#f3a257`), No. 279 (`#12354e` `#bb7125` `#eea78c` `#c2ae93`).
- **RECOMMENDED TYPE:** Archivo. Headlines 800 at 122% width, body 400 to 600 at normal width. "Complicated" opens from narrow to wide on load.
- **OTHER TYPE:** Hepta Slab + Work Sans, Young Serif + Instrument Sans.
- **LOGO:** keep it on white. Its dark reds get lost on navy.
- **TEXT ON ORANGE:** near-black `#06131d`, not white (white is only 2.9 to 1).
- **COOKING LINK:** projects sit in a labeled prep tray.

## LOOK (current prototype)
- **GROUND:** near-black `#0c0c0b`, warm paper `#f3efe7` for reading sections.
- **ACCENT:** orange `#ff5b22`, matches the logo. One accent only.
- **CASE CARDS:** each project gets its own flat color field (ChiroTrack orange, RUM navy, Chrome sand, Data Viz sage, PolishOS plum).
- **TYPE:** Manrope 800 for headlines (tight tracking), Manrope 400–600 for body, Instrument Serif italic for one accent word max.
- **LOGO:** `oliver-logo.svg` unchanged, 28–32px in the header.
- **SHAPE:** big rounded cards (28px), pill buttons, thin rules.

## MOTION RULES
- **EASE:** `cubic-bezier(.2,.7,.1,1)`, 0.6–1.1s for reveals, 0.2–0.3s for hover.
- **ONLY ANIMATE:** transform and opacity (plus canvas). No layout-shifting animation.
- **MOMENTS (Dec 16, picked from Oliver's 19-effects list):** stacking cards, scroll text reveal, pinning + scrollytelling (RUM story), split-flap (Chrome "hours → 15 min"), horizontal scroll (timeline, desktop), curved wipe (dark → paper), magnetic buttons, text roll on hover, reveal footer. Plus: hero dots settle, "complicated" letters scramble then resolve.
- **SKIPPED:** holographic card, liquid metal, CRT, image trail, cover flow, dock magnification (gimmicky or off-theme). Hover image reveal + image sequence wait for real screenshots.
- **REDUCED MOTION:** `prefers-reduced-motion` = everything shows in its final state, no canvas loop, no marquee, no sticky stack.
- **PERFORMANCE:** one canvas, rAF only, passive scroll listener, no heavy libraries.

## COOKING LAYER (Dec 16, draft)
- Oliver loves cooking + design. Theme: **mise en place**, prep everything, then cook.
- Case studies read as a recipe, mapped to Maggie's shape: CRAVING (stakes) → INGREDIENTS (team, constraints) → THE CALL → PLATING (labeled outcome) → TASTING NOTES (signal + reflection). No step-by-step process.

## CONTENT RULES
- Every outcome labeled: **SHIPPED / VALIDATED / IN PROGRESS / CONCEPT**.
- No invented numbers. Use `jobsearch/resume/CAREER_PROFILE.md` resume-safe bullets and each `case-studies/<project>/reference.md`.
- RUM: validated proof of concept, model shipped in APM. Never ~30% / ~15%.
- Data Viz: no "60% faster".
- Lead 0→1 with ChiroTrack; PolishOS lower and honest.
- Name Splunk in the hero. Link the resume.
- Splunk work has no AI framing. AI belongs to the 2024–26 chapter.

## ACCESSIBILITY
- `lang="en"`, 44px tap targets, visible orange focus ring, labels ≥ 12.5px, body ≥ 16px on mobile.
- Headlines scale with `clamp()` so they never overflow on phones.

## OPEN
- Name Ben / ChiroTrack publicly?
- Chrome Importer: keep "8+ hours" or just "hours"? (CONFLICTS #2). Prototype says "hours".
- Password: which case studies stay locked, if any? Plan: public summaries for all.
