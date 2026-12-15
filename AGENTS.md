# ml-3d instructions

**Agent work split:** Antigravity first, then Codex; spend Claude tokens only when both are exhausted. When Antigravity runs out on one subscribed Google account, switch Antigravity to the next subscribed account before moving to Codex. Antigravity and Codex build; Claude orchestrates and reviews. Any Claude session starts on Sonnet and moves to Opus only when the task needs it.

- GitHub Pages serves `main` from the root (`.nojekyll`). Each piece is one self-contained `<folder>/index.html`; `index.html` at the root is the home page and lists every piece as a card.
- Pages use three.js 0.187.0 from jsDelivr through an import map; nothing else is loaded from outside except Google Fonts.
- Use 3D only where the third dimension carries meaning. Visuals first, text minimal: only what the viewer needs. No file names, change notes or "why this was built" text on pages. Spell out abbreviations. Every animation has a speed control.
- When a piece is added or renamed, add or update its card on the home page and its line in `README.md` in the same change.
- Design system matches ML Scratchpad (Bricolage Grotesque, IBM Plex Sans, JetBrains Mono, same colour variables, light and dark).
