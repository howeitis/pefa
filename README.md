# PEFA™

**The corporate website of a football league that should not exist.**

PEFA™ (Private Equity Football Accelerate™) is the fictional owner of the Superior League, and the
villain of [Superior League 2036](https://superior-league-2036.vercel.app/), a free, satirical
football manager game. This repo is PEFA's website, written entirely in character: investor
relations, a decree register, redacted committee minutes, a newsroom, and a lottery that sells
places in the league.

**[pefa-alpha.vercel.app](https://pefa-alpha.vercel.app)** · Play the game:
[browser](https://superior-league-2036.vercel.app/) ·
[Android](https://play.google.com/store/apps/details?id=com.howeitis.superiorleague) ·
[iOS](https://apps.apple.com/us/app/superior-league-2036/id6827202859)

[![The PEFA home page: "Football did not die. It was algorithmically optimized."](docs/home.webp)](https://pefa-alpha.vercel.app)

> This is satire. PEFA™, the Superior League, its clubs, people, partners and products are all
> invented. The only real thing on the site is the game.

## What's on the site

| Page                                                             | What it is                                                                                    |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [Superior League](https://pefa-alpha.vercel.app/superior-league) | Fifteen permanent founders, five guest berths, no relegation, and the Global Series play-off  |
| [Synergy Draft™](https://pefa-alpha.vercel.app/synergy-draft)    | How the five berths are sold, with an eligibility calculator that always recommends upgrading |
| [Superior Venue™](https://pefa-alpha.vercel.app/superior-venue)  | The stadium, replaced: 19°C, dynamically priced, a venue render for every club                |
| [Technology](https://pefa-alpha.vercel.app/technology)           | Microsack, Clawed AI, ChatGDP and GloobAl. The match is supervised                            |
| [Investors](https://pefa-alpha.vercel.app/investors)             | A share board for all 30 clubs, the prospectus and the Annual Report                          |
| [Governance](https://pefa-alpha.vercel.app/governance)           | All 37 league decrees, and minutes that get more redacted each time you ask                   |
| [Newsroom](https://pefa-alpha.vercel.app/newsroom)               | Press releases from incorporation to the present                                              |
| [Play](https://pefa-alpha.vercel.app/play)                       | Out of character: what the game is, screenshots, trailers and a plain FAQ                     |

Plus a page for every club, leadership, careers, partners, support and legal.

## Stack

React 19 and [React Router 8](https://reactrouter.com/) in framework mode, with every route
prerendered to static HTML. Tailwind CSS 4, MDX for press releases, Vite 8, Vitest and Playwright.
Hosted on Vercel. No cookies, no third-party requests, self-hosted fonts.

## Getting started

Requires Node 22.18 or later.

```bash
git clone https://github.com/howeitis/pefa.git && cd pefa
npm install
npm run dev        # http://localhost:5173
```

The game's lore is committed in `src/canon/game/`, so the site builds on its own. The game's source
repo is private; `npm run canon:import` only works with it checked out next to this one.

## Commands

| Command                | What it does                                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `npm run dev`          | Dev server on :5173                                                                                                  |
| `npm run build`        | Generates OG cards, prerenders every route to `build/client`, then writes `404.html`, `sitemap.xml` and `robots.txt` |
| `npm run preview`      | Serves the build on :4173, the way a static host would                                                               |
| `npm run typecheck`    | Route typegen + `tsc`                                                                                                |
| `npm run lint`         | ESLint, zero warnings allowed                                                                                        |
| `npm run format`       | Prettier (`format:check` to verify without writing)                                                                  |
| `npm test`             | Vitest: the canon lint and build checks (see [Canon](#canon))                                                        |
| `npm run test:e2e`     | Playwright against the build: every route at desktop and 375px, axe, no off-site requests                            |
| `npm run canon:import` | Re-imports locked canon from `../superior-league-2036` (read-only)                                                   |
| `npm run brand`        | Regenerates the PEFA™ mark, favicon, app icons, manifest and default OG image                                        |
| `npm run og`           | Regenerates the per-page OG cards in `public/og/` (gitignored; runs before every build)                              |
| `npm run land`         | Regenerates `src/data/land-dots.json`, the land mask for the home-page globe (committed; rarely needed)              |
| `npm run thumbs`       | Regenerates the crest thumbnails and ledger minis from `public/club-crests/`                                         |

## Canon

The site may **expand** the game's world but never **contradict** it. [`CANON.md`](CANON.md) is
the rulebook.

- **Locked canon** (clubs, lore, decrees, the league's structure) is imported from the game into
  `src/canon/game/`. Don't edit it by hand: the canon test checks it against its checksums.
- **Site canon** (anything new the site says) lives in `src/canon/site/` and needs a row in
  `CANON.md`, or the test fails.
- The canon test also fails if site copy restates a locked figure wrongly, such as the number of
  founders or the incorporation date, or links to a club the game doesn't have.
- `src/canon/site/clubOverrides.ts` replaces real company names in the game's club lore. The
  overrides are applied at build time (`vite.canon-overrides.ts`), so the originals never ship, and
  the test scans the build output to prove it.

## Layout

- `src/site-map.ts` is the single source for routes: path, title, **material** and nav placement.
  The root layout sets `data-material` on `<body>` from it, and the prerender list comes from it.
- `src/styles/tokens.css` defines the three materials: `floodlight` (dark brand pages), `filing`
  (paper documents) and `ooc` (out of character, `/play` only). Utilities such as
  `bg-ground text-ink` resolve per material.
- `src/content/newsroom/*.mdx` are press releases, with frontmatter.
- `src/play-links.ts` holds the real, out-of-character links to the game. `/play`, the site-wide
  launch strip, the structured data and `llms.txt` all read them.
- `src/site.json` is the only place the site's origin is set.
- Search: a page's `seoTitle` in `src/site-map.ts` overrides its `<title>` for search results
  without changing its in-world title. `/play` carries VideoGame and FAQPage structured data, and
  the build writes `llms.txt` from `src/content/llms.md`.

## Motion

The site is built to move, without ever hiding content from someone who can't run it.

- `src/lib/boot.ts` is inlined into `<head>`. It marks `<html data-js>` before first paint and
  reveals `[data-reveal]`, `.reveal`, `.split` and `.redacted` elements as they scroll in. Content
  is only hidden under `[data-js]` with motion allowed, so the prerendered HTML and every
  reduced-motion visitor get the plain page.
- `src/styles/motion.css` holds the reveal vocabulary (`up`, `clip`, `line`, `line-y`, `scale`,
  `draw`, `stamp`, `row`, `fade`). Text moves or unmasks; only decorative pieces fade, because a
  half-faded word fails contrast.
- `src/components/motion/` has the React pieces: `SplitText` (headings rise word by word;
  `*asterisks*` set gold italic), `CountUp`, `Marquee`, `TickerTape`, `FieldCanvas` (the hero's
  data pitch) and `Globe`. Canvases pause off screen and stand still under reduced motion.
- Internal links pass `viewTransition`, so client navigations wipe between pages.

## House rules

- **Anything addressed to the real visitor wears the `.ooc` style.** The fiction notice is in every
  page's footer, in its exact wording.
- **Nothing leaves the site** except cookieless page views to Vercel Web Analytics, served from the
  site's own `/_vercel/insights` path. The e2e suite fails if a page makes an off-site request or
  sets a cookie.
- **No real marks.** Real federation crests and art showing real brands are kept out of the repo.
  The satire is aimed at the breakaway, not at the clubs that stayed behind.

## License

[MIT](LICENSE) © 2026 Owen Howe
