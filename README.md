# Personal Profile Card & Project Showcase

A lightweight, single-file responsive profile card with light/dark theme switching and an accessible modal project showcase—built with semantic HTML, modern CSS, and vanilla JavaScript with zero external dependencies.

---

## Highlights

- **Theme Switching:** Respects `prefers-color-scheme`, persists selection in `localStorage`, and animates theme transitions via the View Transitions API (`document.startViewTransition`) with `prefers-reduced-motion` support.
- **Accessible Project Modal:** Uses the native `<dialog>` element with focus trapping, keyboard scroll handling, backdrop click detection, and expandable `<details>` technical summaries.
- **Featured Showcase:** Highlights **FlowState**, **StitchHub ERP**, and **Vishwa Invoice Studio** alongside skills and location details.

---

## Usage

Open `index.html` directly in any modern browser or serve the directory with any static file server:

```bash
npx serve .
```
