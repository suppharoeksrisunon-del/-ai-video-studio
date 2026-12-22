# NOMSOD AI HI-LO Analyzer

Mobile-first static web prototype for reading visible dice faces from screenshots, reviewing/correcting the three values, and recording observed outcomes.

## Deploy to Cloudflare Pages
- Framework preset: None
- Build command: leave empty
- Build output directory: /
- Connect this repository and deploy.

## Features
- Screen-share capture where browser support exists.
- Image upload fallback (recommended on Android).
- Experimental bright-dot component detector; always verify and correct values manually.
- Three-dice sum, high/low/triple classification.
- Local history (localStorage) and CSV export.

## Limitations
- Does not see through an opaque cup or predict random outcomes.
- Screenshot sharing is not supported by every mobile browser.
- The basic computer-vision detector is a prototype and can misread UI elements, reflections, or dice rendered in unusual styles.
- Data is stored only in the current browser/device; no account sync or cloud database is configured.
