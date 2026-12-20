<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Project

Read `README.md` first. Two Next.js apps share this repo, its `node_modules` and one MongoDB database:

- **Site** (root, `src/`): the public website, deployed on AWS Amplify. Reads games from MongoDB; writes only visitors' accounts, sessions and crew reviews (`users`, `sessions`, `reviews`, `reviewStats`). `npm run dev` → port 4888.
- **Maker** (`maker/`): a local-only editor that writes games to MongoDB. `npm run maker` → port 4889. It has no auth and must never be deployed, built by `npm run build` or imported from `src/`.

### Rules

- `src/` must not import from `maker/`. The maker imports from `src/` through `@/*` (mapped to `../src/*` in `maker/tsconfig.json`), so changes to shared code (`src/content/games.ts`, `src/components/game-report.tsx`, the dictionaries, `src/lib/mongodb.ts`, `src/app/fonts.ts`) affect both apps. Check the maker when you change them.
- `src/content/games.ts` is the schema. When you add a game field, update `GameFields` and `normalizeGame`, the projections in `src/lib/games.ts` (fields are listed explicitly), and the maker's `Draft`, `emptyDraft`, `toDraft`, `toFields` in `maker/lib/draft.ts` plus its form.
- Fields that only apply to ended runs (`scores`, `average`, `finishedOn`, `pros`, `cons`, `gacha`) are hidden by `normalizeGame` for other statuses. Do not rely on them being null in the database.
- Platforms and genres are stored as numeric ids. Never renumber the existing ones in `PLATFORMS` / `GENRES`. Add new ids at the end. A new genre also needs its two axis criteria in `protocol.genreAxes` in both dictionaries.
- Content texts are `Translated` (`{ key, value }[]`) and are read with `pickTranslation()`. UI strings go in `src/i18n/dictionaries/{en,it}.json`, which must have the same keys (`en.json` defines the type).
- Code under `src/lib/` is `server-only`. Client components receive data and strings as props.
- The `data` collection (telemetry and home KPIs) is precomputed by the maker after every save (`computeData` in `maker/lib/data.ts`). Do not add per-request aggregations over `games` on the site. When you change `Data` or how a figure is defined, update `computeData` too.
- Image hosts are listed in both `next.config.ts` and `maker/next.config.ts`. Keep the two lists in sync.
- After changing dependencies, make sure `npm ci` still works with the npm version Amplify uses. See "Deployment" in the README.
- Crew reviews are written by visitors. Their text is cleaned by `sanitizeReviewText()` on the server and rendered with `BoldText links={false}` as React text: never render it with `dangerouslySetInnerHTML`. Every server action re-checks the session (`getViewer()`).
- Run `npm run lint` and `npx tsc --noEmit` (root) plus `npx tsc --noEmit -p maker` before you finish.

## Keep the two claude.ai artifacts in sync

This repository has two companion artifacts on claude.ai. They mirror the site's code, so they must never drift from it. Every change in this repository that affects what they show must also be made in them, in the same task, without waiting to be asked:

| Artifact | Slug | What it mirrors |
| --- | --- | --- |
| **peppobot - system design** (Design System) | `32784d95-a1d1-4a32-a50b-b8c139f65cc1` | Tokens (`src/app/globals.css`, `src/app/fonts.ts`, the colours in `STATUS_COLORS`, `TIERS` and `GACHA_STYLES`), the `hex` and cut-corner shapes, the site's components in `src/components` (guides and previews, styled by `project/components/bundle.css`), the logos and icons in `public/`, the brand guide (voice, colour, type, shape, layout, motion, accessibility) |
| **peppobot - website** (Design canvas) | `ad16bc33-cc73-4bb2-853d-29ce4867826c` | Page **Site**: the site's pages as designs (`project/Main.dc.html` home desktop, `project/Home-mobile.dc.html` home mobile, `Library`, `Report` (Arknights: Endfield), `Telemetry`, `Protocol`). Page **Social**: the channel graphics (`project/Social-*.dc.html`: Twitch banner, offline screen and 5 panels, YouTube banner and watermark, avatar), at their export sizes. Plus its own copy of the tokens (`project/ds/peppobot/tokens.json`) |

What triggers an update:

- A colour, font, type size, spacing, shape (clip-path), breakpoint or animation value is added, changed or removed: update the design system's `tokens.json`, `tokens.css`, `components/bundle.css` and any guide that names it, then copy the new `tokens.json` into the website's `project/ds/peppobot/tokens.json` and update every screen that uses the value.
- A component in `src/components` is added, removed or changes look or behaviour: update its guide and preview in the design system, and the screens in the website that show it.
- UI copy changes (`src/i18n/dictionaries/en.json`; the screens are in English): update the text in the website screens, and quoted examples in the design system's brand guide.
- The brand changes (a colour, the fonts, the logo, the tagline or the ticker slogans): also update the Social graphics, keeping each at its export size. They use their own copy of the logo (white on transparent, not `public/peppobot.png`): replace it only when the logo itself changes.
- A page section, layout or asset (`public/peppobot.png`, `public/og.png`, `public/icons/*`) changes: update both where it appears. A new or changed image is a new upload in each artifact (`upload_asset`), not a file path.

What does not trigger one:

- Game data (titles, scores, hours, reports, KPIs) changed in the maker. The screens hold a snapshot of the data from 2026-12-20; refresh it only when asked.
- The maker (`maker/`), server code with identical output (`src/lib`, actions, API routes), tests, refactors and tooling.

How:

- Read each artifact's current files first (`list_files`, `read_file`): the user also edits them on the page. Change only what the code change touches, and keep their edits.
- In the design system, write `project/design-system.json` last, with `lastChange` describing the change.
- Before changing the website canvas, read its type's instructions (`SKILL.md` in that artifact) and follow them: one artboard per send, `project/canvas.json` only when the layout changes.
- Name both artifacts and what changed in them in your reply. If one could not be updated, say so plainly.
