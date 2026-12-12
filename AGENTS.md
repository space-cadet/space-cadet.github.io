# AGENTS.md — Deepak Vaid's Portfolio (`space-cadet.github.io`)

Verify publication links, affiliations and dates against supplied records before updating the portfolio.

## Project Overview

Professional static portfolio website for Deepak Vaid (theoretical physicist in quantum gravity, quantum information, and many-body physics), with main portfolio (`index.html`) and dedicated projects page (`projects/index.html`).

## Commands

```bash
pnpm test    # Run project tests
```

## Code Structure & Conventions

- **HTML**: Semantic elements (`<section>`, `<article>`, `<nav>`), 2-space indentation, logical nesting, `id` for anchors/JS targets, `class` for styling hooks, ARIA attributes for accessibility.
- **CSS**: Section-based organization, BEM-inspired naming (`.block__element--modifier`), CSS variables for theming, mobile-first media queries (breakpoints: base mobile, 768px tablet, 1024px desktop, 1440px large desktop).
- **JavaScript**: Event delegation where appropriate, `const`/`let` (no `var`), `camelCase`, organized by functionality, avoid global variables.
- **File naming**: HTML lowercase hyphenated (`research-detail.html`), CSS lowercase descriptive (`research-section.css`), JS `camelCase` (`particleAnimation.js`), images lowercase with dimension suffix (`profile-photo-800w.jpg`).

## Visual Design & Performance

- **Typography**: Playfair Display (headings, line-height 1.2–1.3), Inter (body, 16px / `1rem` base, line-height 1.5–1.6), relative `rem` units; keep text visible during webfont loading.
- **Colors**: Primary `#2C3E50`, secondary `#3498DB`, light background `#ECF0F1`, dark background `#1A252F`, with quantum-themed accents and accessible contrast.
- **Spacing & animations**: Consistent 8px spacing multiples; keep UI animations subtle (<300ms), transform/opacity-based, and respect `prefers-reduced-motion`.
- **Performance**: Optimize images before adding; minimize DOM manipulations.
- **Writing voice**: Professional, accessible, concise; first-person for personal sections, third-person for publications and formal content.

## Memory Bank & Workflow

- **Recordkeeping**: Follow `memory-bank/integrated-rules-v6.12.md`.
- For ongoing work, consult relevant existing task and session records as needed. Missing optional records do not block work.
- **Git**: Commit or push only when explicitly requested by the user.
