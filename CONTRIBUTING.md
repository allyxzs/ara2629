# Contributing to ARA 2629 — Landscape Guide · Rain

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that sharpen how the Landscape Guide reads rainy landscapes — waterfalls, misty forests, viewpoints, wet trails — are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` in a browser. No account, no required server, no build step, no tracking. Outing notes stay on the device unless the user shares them.
- **i18n parity:** every user-facing string exists in English, Português, and Español. A new key in one language means new keys in all three, including landscape and trail terms.
- **Safety honesty:** never encourage flooded crossings, thunder exposure, or ignoring trail closures for a view; always offer a wet-weather alternative.
- **Small, specific changes:** one concern per commit or pull request, naming the landscape feature affected.

## Before you commit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks page structure, trilingual strings, and required files (READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, workflows). CI runs the same command on push and pull request.
2. Open `index.html` and switch through EN/PT/ES, confirming nothing is blank or untranslated.
3. Keep numbers (mm, temperatures, timings) consistent across guide and scenarios in all languages.

## What to contribute
- Rainy-landscape case studies: waterfall timing, cloud-sea viewpoints, forest drizzle walks.
- Trail, terrain, and settlement terminology in PT/ES.
- Accessibility improvements that keep the page dependency-free.
- Tests for new strings or files in `tests/run.mjs`.

## What not to add
Remote APIs, analytics, or accounts; single-language features; wording that presents the guide as a substitute for local warnings or closures.

## Reporting problems
Describe place, terrain, rain inputs, group, language selected, and the itinerary versus what conditions justified.
