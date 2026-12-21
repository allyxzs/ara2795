# Contributing to ARA 2795 — Tracker · Frogs & Toads

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no account, no tracking and no network calls for core features. User data stays on the device unless the user exports it.
- **i18n parity:** every user-facing string and document section exists in English, Portuguese and Spanish. If you change one language, change all three in the same pull request (README.md, README.pt-BR.md, README.es.md, and the guide in `docs/guide.md`).
- **Wildlife ethics:** tracking features must encourage non-invasive observation — no handling, no moving animals, boot disinfection between wetlands, dim brief light.
- **Small, focused commits:** one logical change per commit, with a clear message.

## Development
1. Clone the repository and open `index.html` in a browser — there is no build step.
2. Make your change, keeping EN/PT/ES text in parity.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request, using Node 20.
4. If you add a feature, add or extend a check in `tests/run.mjs` and a short note in `CHANGELOG.md`.

## Documentation
- Usage details belong in `docs/guide.md` (trilingual).
- Worked examples belong in `examples/scenarios.md` (English, with PT/ES summaries).
- Keep the banner in `docs/banner.svg` in sync with the agent name and theme.

## Pull requests
Describe what changed, why, and how you tested it (`node tests/run.mjs` output). Screenshots help for UI changes. By contributing you agree your work is licensed under the repository LICENSE.
