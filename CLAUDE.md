# Five Crowns Scoreboard — project conventions

Read this before making changes. Two people (Josh and a friend) collaborate on this repo from separate Claude installs; these conventions keep our changes consistent.

## What this is

A scorekeeping app for the card game Five Crowns. 11 rounds, hand size grows 3→13, wilds rotate 3→K, lowest total wins. Used live at the table, mostly on phones.

## Architecture — intentionally boring

- **Single file.** All HTML, CSS, and JS live in `index.html`. Do not split into separate files, add a build step, a framework, or npm dependencies unless both collaborators have agreed first.
- Vanilla JS in one IIFE. State lives in module-level variables and persists to localStorage under the key `fiveCrownsScoreboard.v1`. If you change the persisted shape, keep `load()` tolerant of the old shape or bump the key.
- Only external dependency: Google Fonts (Fraunces, Inter, Space Mono). Keep it that way.

## Design identity — do not drift

- Palette: felt greens (`--felt-deep/felt/felt-light`), gold accents (`--gold`, `--gold-bright`), cream text (`--cream`, `--cream-dim`), ruby for danger, mint for zero-out. Use the existing CSS variables; don't introduce new hues casually.
- Type: Fraunces for display/headings, Inter for UI text, Space Mono for numbers/scores.
- Motion: ease-out only (`--ease`), no bounce. Every animation must respect `prefers-reduced-motion`. FLIP-animate list reorders rather than teleporting.
- Follow the existing z-index scale variables; never hardcode 999.
- Contrast: body text ≥ 4.5:1 against its background. `--cream-dim` is the floor for dim text on felt.

## UX rules already in place — preserve them

- Score entry chains: submitting a new score auto-opens the next unscored player, then auto-advances the round with a toast. Editing an existing score never chains.
- Card-tap entry and typed quick entry are mutually exclusive; last input used wins and clears the other.
- Destructive actions are two-tap ("sure?") — no browser `confirm()` dialogs.
- Dealer rotates each round from `dealerStart`; tapping the dealer name cycles it. Rotation carries across games.

## Verifying changes

No test framework. Smoke-test with jsdom before pushing UI/logic changes: load `index.html`, add players, score a round (both entry modes), simulate a reload, and check for page errors. Keep changes working with a hard refresh (no service worker yet).

## Git workflow

- Pull before starting a session; push when you stop.
- Small, described commits. One feature or fix per commit.
- For bigger features, use a branch and a PR so the other person sees it before it lands.
- Never force-push `main`.
