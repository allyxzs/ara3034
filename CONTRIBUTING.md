# Contributing to ARA 3034 · Fantasy Guide

Thank you for helping this guide lead travellers well. ARA 3034 is part of the **Tales** family: a local-first, trilingual (EN/PT/ES) dreams & fantasy agent that explores invented worlds, journeys, characters, creatures, magic and quests.

## Principles

- **Local-first.** The agent runs entirely in the browser. Never add network calls, trackers, analytics or remote fonts. Journeys stay in local storage.
- **i18n parity.** Every user-facing string exists in English, Português (pt-BR) and Español. If you add or change a string in one language, update all three READMEs and the guide in the same pull request.
- **Choice and consent.** The guide offers routes and costs; it never forces a path. Roleplay scenes must be pausable, skippable and adaptable to the chosen audience (child, teen, adult).
- **Magic has a price.** New magic rules must state their cost, limits and who may learn them.
- **No build step.** Plain HTML, CSS and JavaScript in `index.html`; it must work opened directly from disk.

## Development

1. Fork and clone the repository.
2. Open `index.html` in a browser to try your change.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check that the page declares all three languages, keeps the Fantasy Guide identity, and contains no external network references.
4. Update `CHANGELOG.md` under an "Unreleased" heading.

## Pull requests

- Keep each pull request focused: one guide mode, one language fix, or one document at a time.
- Use a clear title, for example `Add Creature safe-approach notes` or `Fix es Quest labels`.
- Describe how you tested: the `node tests/run.mjs` output and the browser you opened.
- Screenshots are welcome for visual changes, in each affected language.

## Content contributions

New scenarios belong in `examples/scenarios.md`: a prompt, the mode, what the guide returns, and a follow-up, with Portuguese and Spanish summaries. Guide changes go in `docs/guide.md`, keeping the EN/PT/ES sections parallel and the safety/consent notes intact.

## Code of conduct

Be kind and precise. Every traveller chooses their own road; every contributor deserves the same respect.
