# ml-3d instructions

> **Moved.** The published pages now live in the learning portal (https://ylnhari.github.io/learn/, repository `ylnhari/learn`): `learn/3d/`. The HTML pages here are redirects only; do not add or edit content in this repository.

**Agent work split:** Antigravity first, then Codex; spend Claude tokens only when all of those are out. When Antigravity runs out of quota on one Google account, Claude switches Antigravity to the next subscribed account itself and carries on without waiting: sign Antigravity out, start its Google sign-in, complete it in the browser profile already signed in to that account, approve, and continue the work. Move to Codex only after every subscribed Antigravity account is out. Antigravity and Codex build; Claude orchestrates and reviews. Any Claude session starts on Sonnet and moves to Opus only when the task needs it.

- GitHub Pages serves `main` from the root (`.nojekyll`). Each piece is one self-contained `<folder>/index.html`; `index.html` at the root is the home page and lists every piece as a card.
- Pages use three.js 0.187.0 from jsDelivr through an import map; nothing else is loaded from outside except Google Fonts.
- Use 3D only where the third dimension carries meaning. Visuals first, text minimal: only what the viewer needs. No file names, change notes or "why this was built" text on pages. Spell out abbreviations. Every animation has a speed control.
- When a piece is added or renamed, add or update its card on the home page and its line in `README.md` in the same change.
- Design system matches ML Scratchpad (Bricolage Grotesque, IBM Plex Sans, JetBrains Mono, same colour variables, light and dark).
