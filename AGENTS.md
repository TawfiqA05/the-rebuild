# AGENTS.md

The Rebuild is a local-first habit tracker PWA that enforces one discipline system: never miss twice, 2-minute minimum reps, and five phases opened in order. It runs in the browser with no account and no backend.

## Stack

- Vite 6, React 18, Tailwind v4 (`@tailwindcss/vite`)
- One state object in `localStorage`, managed by `src/store.jsx` and loaded through `src/lib/migrate.js` and `src/lib/repair.js`
- Service worker and manifest in `public/` for the PWA
- Vitest with jsdom for unit tests, Playwright (Chromium) for the headless e2e
- Node 20 (`.nvmrc`). CI uses Node 20 too.
- Hosted on Cloudflare Pages

## Run it

```bash
npm install
npm run dev       # local dev server
npm test          # Vitest unit suite
npm run build     # production build to dist/
npm run preview   # serve the production build
npm run e2e       # build, then the headless 390px e2e (scripts/e2e/viewport.mjs)
npm run deploy    # manual deploy: tests, build, wrangler upload (needs wrangler login)
```

Other scripts:

- `node scripts/upgrade-check.mjs --old <old dist folder> --new dist` checks that saved data survives an update and a revert. Run `npm run build` first.
- `node scripts/readme-shots.mjs` retakes the README screenshots from made-up data.
- `node scripts/gen-icons.mjs` turns the icon SVGs into PNG sizes.

Deploys: a push to `main` runs `.github/workflows/deploy.yml` (tests, build, e2e, then Cloudflare Pages). Pull requests run `.github/workflows/ci.yml` with the same checks and no deploy. Every merge to `main` is a release, so `npm test` and `npm run e2e` must pass before you push.

## Project rules

Product:

- Data stays in `localStorage`. No accounts, no backend, no analytics or telemetry, no cloud sync.
- No shame mechanics. A miss resets only the consecutive-day count; lifetime totals only go up. No red guilt states.
- No gamification: no confetti, badges, XP, levels, leaderboards or streak competition.
- Tasks and the food log never touch the daily score, streaks or never-miss-twice. A finished task counts one vote and nothing else. The food log stays awareness-only: no calories, macros, goals or streaks.
- The Daily anchor is one line per day, chosen by date. No feed, no refresh button, no external links.
- Scripture (Qur'an, hadith) appears only with its exact wording plus a citation. Never paraphrase it.
- Islamic content is optional. Every Islamic habit, prompt and quote must be registered in `src/lib/faith.js`. The e2e opens every main screen with Islamic practices set to No and fails if any Islamic term shows.
- There are no reminders or notifications today. Don't add any without the owner's go-ahead.

Language and RTL:

- English and Arabic are both first-class. Every new English string in `src/lib/i18n/en.js` needs an Arabic entry in `src/lib/i18n/ar.js` with the same placeholders. The parity test fails otherwise.
- Built-in habit names are i18n keys. Habits the user types stay exactly as written.
- Check new UI at 390px in both English and Arabic (RTL) before calling it done.
- Mark Arabic phrasing you are unsure of with a `// REVIEW:` comment so a native speaker can check it.

Privacy and outbound requests:

- The only outbound requests are Google Fonts, AlAdhan prayer times (only with Islamic practices on and a location set) and the Google Calendar link (only on tap). Don't add another without listing it in the README's "What leaves your device" section.
- Round coordinates to two decimals before any request that carries location. Keep the exact value on the device only.
- The share card reads habits only. Never let food entries or other logs reach it.
- Read the privacy rules in the brain repo's projects/the-rebuild/STATUS.md before writing README text, screenshots, commit messages or share cards.
- Screenshots and sample data use made-up content. Use `scripts/readme-shots.mjs`, never a real device's data.

Code:

- Fixed overlays (sheets, dialogs, spotlights) must render through `createPortal(..., document.body)`. Screen containers keep a `transform` from `.animate-rise`, which breaks `position: fixed` for anything inside them.
- Rules live as pure functions in `src/lib/logic.js`. Day math goes through `dayKeyFor()` in `src/lib/time.js` (the day rolls over at 3am by default).
- New seed habits go in `src/lib/seed.js`; `migrate()` merges them into old saves. Any change to the saved shape needs a migration and a test.
- Never drop or overwrite saved data the app can't read. Follow the repair and rescue-copy path in `src/lib/repair.js` and `src/lib/rescue.js`.
- Text wraps, it never truncates with an ellipsis.
- No em dashes in UI copy or the README. Keep copy plain and calm.
- Don't do major dependency upgrades (React 19, Vite 8 and so on) without the owner's go-ahead.

## Git rules

- Never force-push. Never rewrite pushed history.
- No AI co-author trailers and no "Generated with" lines in commits, PRs or the README.
- Commits are authored as "Tawfiq Abulail". Write messages in plain first person, one change per commit.
- Keep `.env` files, data exports and backups out of commits. Check `git status` before you stage, and stage files by name instead of `git add .`.
- Don't delete branches or files unless the owner asks in that session.

Status and decisions are in the private brain repo under projects/the-rebuild/.
