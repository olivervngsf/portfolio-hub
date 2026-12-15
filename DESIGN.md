# DESIGN.md — Oliver Nguyen portfolio (v1, Dec 15 2026)

The design contract for the new portfolio and anything posted from this hub. Replaces the old `DESIGN_SYSTEM.md` v0.1 (jobsearch repo, `portfolio/Clickthrough prototype scope/`), which was calm editorial with almost no motion.

Status: **direction draft, waiting on Oliver's OK.** Prototype: `prototype/index.html`.

## IDEA
- One line: **I make complicated systems simple.**
- The site *shows* it: things start messy and settle into order (hero dots, panels folding into one flow, a long bar shrinking).
- Motion explains. It never just decorates.

## LOOK
- **GROUND:** near-black `#0c0c0b`, warm paper `#f3efe7` for reading sections.
- **ACCENT:** orange `#ff5b22`, matches the logo. One accent only.
- **CASE CARDS:** each project gets its own flat color field (ChiroTrack orange, RUM navy, Chrome sand, Data Viz sage, PolishOS plum).
- **TYPE:** Manrope 800 for headlines (tight tracking), Manrope 400–600 for body, Instrument Serif italic for one accent word max.
- **LOGO:** `oliver-logo.svg` unchanged, 28–32px in the header.
- **SHAPE:** big rounded cards (28px), pill buttons, thin rules.

## MOTION RULES
- **EASE:** `cubic-bezier(.2,.7,.1,1)`, 0.6–1.1s for reveals, 0.2–0.3s for hover.
- **ONLY ANIMATE:** transform and opacity (plus canvas). No layout-shifting animation.
- **MOMENTS:** hero settle (load + cursor), headline line-reveal, sticky stacked cards, one small diagram per case, timeline progress line, words lighting up on scroll.
- **REDUCED MOTION:** `prefers-reduced-motion` = everything shows in its final state, no canvas loop, no marquee, no sticky stack.
- **PERFORMANCE:** one canvas, rAF only, passive scroll listener, no heavy libraries.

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
