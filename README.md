# CURA — AI Readiness Webinar

An interactive 14-slide webinar presentation built as a single-page HTML application, deployed via GitHub Pages.

**Live site:** https://cura-co.github.io/cura-ai-webinar/

---

## What this is

A fully self-contained webinar deck covering AI readiness for SMEs. Built with the CURA design system — dark-mode first, animated Three.js background, no build step required.

**Slides:**
1. Opening / hook
2. The AI gap (73% explore, 12% deploy)
3. Agenda
4. Three types of AI that matter for business
5. How LLMs work (animated layer visualisation)
6. The 5 pillars of AI readiness
7. Live self-assessment with radar chart
8. CURA positioning
9. Four-phase CURA process
10. Client case study
11. Interactive ROI estimator
12. Live audience poll
13. 30/90/180-day roadmap
14. Call to action / free audit offer

**Interactive features:**
- Animated particle network (Three.js)
- Radar chart self-assessment with live sliders
- ROI calculator with industry/team size inputs
- Audience poll with vote simulation
- Presenter mode bar with live timer
- Keyboard navigation (← → Space) and touch swipe support

---

## Running locally

No build step. Just open `index.html` in a browser:

```bash
open index.html
# or
python3 -m http.server 8080
```

---

## GitHub Pages setup

1. Push this repo to `github.com/Cura-Co/cura-ai-webinar`
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → `main` → `/ (root)`**
4. Site will be live at `https://cura-co.github.io/cura-ai-webinar/`

---

## Tech stack

- Vanilla HTML/CSS/JS — zero dependencies except Two external CDNs:
  - [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) — particle background
  - [Google Fonts](https://fonts.google.com) — Inter + JetBrains Mono
- CURA design system tokens (dark mode default, light mode variables defined)
- Canvas API — radar chart rendered natively

---

## Design system

| Token | Value |
|---|---|
| Background | `#080C14` |
| Surface | `#0D1320` |
| Primary blue | `#3B82F6` |
| Teal | `#14B8A6` |
| Text primary | `#F1F5F9` |
| Text muted | `#64748B` |
| Border | `#1E293B` |
| Success | `#22C55E` |
| CTA gradient | `linear-gradient(135deg, #3B82F6, #2563EB)` |

Typography: **Inter** (UI) · **JetBrains Mono** (code/data)

---

## Files

```
index.html                    # The webinar (single file, fully self-contained)
files/
  CURA_Webinar_Overview.docx  # Presenter notes / overview document
  CURA_Webinar_Slideshow.pptx # Source PowerPoint (design reference)
  cura-logo-dark-Bjrh0FR_.webp
```

---

## License

© 2026 CURA. All rights reserved. See [LICENSE](LICENSE).
