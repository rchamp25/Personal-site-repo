# Handoff

Agents append to the log. Do not rewrite earlier entries. Keep **Current** accurate at the end of every session. If a log entry conflicts with **Current**, follow **Current**.

## Current

Rewritten 2026-10-01 into sections; the log below is the history behind it.

### State

- **Live:** `https://rosschamplin.com` (Vercel, static). `www` redirects to it. Ross commits and pushes; Vercel deploys `main`.
- **Built (PLAN.md tasks 1–12 and 14 done; 13 deferred by Ross):** Astro 7 static site, TypeScript strict, Tailwind v4 tokens; content collections; Home (identity, Highlights), `/projects` (every project's full breakdown), `/projects/[slug]`, `/experience`, `/contact`; responsive and accessibility passes.
- **Built beyond the plan, at Ross's request:** motion system (page change, Home first-load sequence, scroll reveals, project row hover and press with a travelling accent); title morph between a project row and its page; running index in the desktop margin with progress fills and drawing rules; logo contact links; education fields and a resume button; sharing basics (favicon, meta, canonical, Open Graph image, sitemap, robots); Vercel Web Analytics; graphite dust background.
- **Content:** real: name, role line ("CS Student at Binghamton University"), email, GitHub, LinkedIn, Home photo, education (Binghamton University, Webster Schroeder High School), roles (3), achievements (6), the resume button (technical resume), NailsByGabs, IdleShapes, yumyum.io, and Personal Site projects. Hidden from the site: MixTwin (Ross, 2026-10-03; `hidden: true`). Bio (2026-10-13), personal note (2026-10-17). BingMCP real since 2026-11-16 (hackathon). No placeholder projects remain. Home photo: Ross's studio headshot (2026-10-02).

### In progress

None.

### Next

- Waiting on Ross: a polished, more technical MixTwin before it returns to the site (the file is marked NEEDS REWRITE and `hidden: true`), The Home photo is settled: Ross wants it big and dominant, not pinned while scrolling (2026-10-02). Ross runs `git rm --cached` on the originals (see the 2026-10-02 log). Excluded at Ross's instruction: TOPSoccer (not started), the AP Water Quality project (first on the technical resume), the technical skills list (outdated).
- Project images are optional: IdleShapes, yumyum.io, Personal Site, and BingMCP have no `image` and show no plate (Ross, 2026-12-12). To add one later, put the file in `src/content/images/projects/` and add an `image` block with `kind`, `src`, and `alt`.
- Ross to enable Web Analytics in Vercel if not done; set the `www` redirect to 308.
- PLAN.md task 13 (performance) stays deferred until Ross asks.
- Not chosen in the visual pass (do not build unless asked): notebook grid, display-size type, footer signature, project hover previews, live readouts.

### Gotchas

**Working rules**
- Agents do not commit or push; Ross does. Do not invent facts; placeholders say they are placeholders. Check work in the browser at 390px and 1440px.
- Ross manages Vercel and Cloudflare DNS. Astro `site` is `https://rosschamplin.com`; do not change it.
- Headless Edge with `--window-size` under about 500px crops screenshots; use DevTools device emulation for phone checks. Edge renders the canvas in software, so its frame rates are a worst case.
- Node 22.12+. TypeScript is pinned to `^6` because `astro check` refuses 7. Import Zod from `astro/zod`. The content store is `node_modules/.astro/data-store.json`.

**Shell and layout ([src/layouts/Base.astro](src/layouts/Base.astro))**
- Every page uses `<Base title? label? sections? description?>`. Leaving out `label` drops the left margin column, so the content spans the full width aligned with the header name: Home (which also omits `title`, so its document title is the name), Projects, Experience, and Contact do this. Only project pages pass a `label` and keep the margin with their section index. Pages never import `global.css`.
- `<title>` is "Ross Champlin" on Home and "<title> · Ross Champlin" elsewhere. `description` may use `{name}`; default is "<name>, <role>.".
- From `md` up `<main>` is an 11rem index column plus content. Below `md` the label stacks above the content. Prose goes in `<Measure>` (65ch). `html` has `scrollbar-gutter: stable` and `scroll-padding-top: 5rem`.
- `<body>` has no background: `<html>` paints the ground so the graphite dust canvas (`z-index: -1`) shows through. Do not add a background to `<body>` or to full-width wrappers.
- The header is sticky with an opaque ground background; on phones it hides the name so the four nav links fit on one row. No menu button.
- `<main id="main" tabindex="-1">` with `outline-none` lets the skip link move focus; keep both.

**Tokens and type ([src/styles/global.css](src/styles/global.css))**
- `@theme static`: colors `ground`, `ink`, `muted`, `hairline`, `accent`; fonts `headline`, `body`, `meta`; `max-w-page`, `max-w-measure`; motion `--duration-page` 240ms, `--duration-reveal` 480ms, `--duration-hover` 180ms, `--ease-out-quart`, `--shift-hover` 4px, `--scale-hover` 1.02. Tailwind's default palette and font stacks are cleared.
- Contrast on ground: ink 16.58, muted 8.85, accent 6.34, hairline 1.30 (rules only, never text).
- Fonts are self-hosted in `public/fonts` (from the official GitHub repos; Fontshare does not carry Instrument Serif or Newsreader). Instrument Serif has only weight 400: headings are 400 with `font-synthesis-weight: none`. No italics ship.
- Links: ink with a muted underline that turns ink on hover. Focus: 2px ink outline, never the accent.

**Accent**
- One oxide accent per view at rest: the rule under the page h1 (`aria-hidden`). Exceptions, Ross's choice: on Home and Contact the photo (`Headshot.astro`) also has a 2px oxide border; on Home both stay oxide all the time, including while a project row is hovered (the old `data-page-accent` dimming is removed). A hovered row also draws its own oxide mark. `/projects` has no rule; instead every project name has a permanent 2px oxide underline (`border-b-2` on an inline-block span, not a link). The dust never uses the accent.

**Motion (source: DESIGN.md "Motion")**
- Page change: `<ClientRouter />` in `<head>`; `<html transition:animate>` runs `page-leave`/`page-arrive` on the tokens. Header (`site-header`), footer (`site-footer`), and the dust canvas (`graphite-dust`) are named with `transition:animate="none"` and hold still. `<main>` is deliberately not named. `::view-transition` has the ground background; header group `z-index: 1`, dust group `z-index: -1`.
- Title morph: the row title span (`ProjectRow`, now used only on Home) and an inline-block span in the project h1 share `transition:name="project-<slug>"` with `transition:animate="initial"`. Keep both inline-block; one row per project per page.
- Home first load: `data-intro` plus `--intro-delay` (label 0, name words 80/160, rule 280 with `draw`, role 360, bio 440, note 520, Highlights 600; done by 840ms). Gated by `html:not([data-nav="client"])`; the script sets `data-nav="client"` on the incoming document in `astro:before-swap`.
- Scroll reveal: `data-reveal`. Only elements starting below the fold are hidden (`data-reveal-pending`) and each is revealed once. Nothing hidden under reduced motion.
- Running index: pages pass `sections={[{ id, label }]}`; rendered from `md` up with a `label` and two or more sections (only project pages have one). The script marks the current link `aria-current="location"` (last section past 35% of the viewport, or the last at page bottom). `.index-progress` and `.header-progress` (phones) fill via `scroll()` timelines and are empty at rest; `draw-rule` draws a `border-top` via a `view()` timeline. Firefox lacks scroll-driven animations: no fills, static rules.
- Project rows: the grid is `16rem | 1fr | fit-content(14rem)`, `fit-content(26rem)` from `lg`; the third column was `auto`, which let a long stack take its full one-line width and squeeze the summary to one word per line. `.row-rule` and `.row-accent` spans; hover only on `(hover: hover)`, press via `:active` (a `touchstart` listener enables it on iOS), focus via `:has(a:focus-visible)`. The title moves `--shift-hover` from `md` up only. The title moves on an inner span because a translated link would shrink its stretched `::after`.
- Any future script that touches the DOM must run on `astro:page-load`.
- Tools I've used: Home's `<style>` block holds its hover (`.tools`, `.tool`, `.tool-logo`, `.tool-name`). Lift is `translate` by `--shift-hover` and `scale: calc(1 + 3 * (var(--scale-hover) - 1))` (1.06; 1 under reduced motion, since the global rule sets `--scale-hover` to 1). Spotlight is `.tools:has(.tool:hover) .tool:not(:hover) { opacity: 0.4 }` inside `(hover: hover)`, plus the same with `:active` for touch. Tiles are plain list items (not focusable, not links); the logo has `alt=""` because the name is printed under it.
- Project breakdown: [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro) renders a project's summary, sections, details, links, image, and commentary for both `/projects/[slug]` and `/projects`. On `/projects` it gets `idPrefix="<slug>-"` (unique section ids), `level={3}` (labels are h3 under the h2 name), and `titleId` so each region is labelled "<name> Problem" and so on; without that axe reports `landmark-unique`. Its scoped `.body` styles cover the Markdown body. `wide` (only `/projects`) makes it a two-column grid from `lg` (`65ch` story column, facts column filling the rest, `gap-x-16`); the right column holds the plate and any commentary. On `/projects` the rule between projects is `draw-rule draw-rule-strong border-muted`: `.draw-rule-strong` (global.css) colors the drawn `::before` muted. Do not do this with an inherited custom property; the inner `draw-rule`s would pick it up.
- Headshot: [Headshot.astro](src/components/Headshot.astro) is the framed square photo for Home and Contact (`<Picture>` AVIF/WebP, quality 90, widths up to 1254). `photo.crop` ({left, top, size} in file pixels; now 60, 0, 1120) zooms with `scale: width/size` and `transform-origin: left/(width-size) top/(width-size)` (as percentages), clipped by `overflow-hidden` on the frame; `sizes` lengths are wrapped in `calc(... * zoom)` so the browser still picks enough pixels. The fit check lives in Headshot, not the schema: `image()` metadata is not available when the content schema runs. On Contact from `lg` the photo's `contain: size` plus `height: 100%`, `width: auto`, and `justify-self: start` make it exactly as tall as the text column without setting the row height; dropping any of them makes it size to the column (464px) instead.

**Graphite dust ([src/components/GraphiteDust.astro](src/components/GraphiteDust.astro))**
- One fixed `<canvas>` behind every page, `transition:persist`, so it survives page changes and keeps its state. Specks: muted color only, two brightness levels (0.7 and 0.35 alpha in open areas), drawn at 0.14 and 0.07 behind text using a 16px grid of text boxes (`main` headings, paragraphs, list items, `dt`/`dd`, links, header, footer) rebuilt on scroll, resize, and page load. Worst case text contrast over a speck: muted 6.99:1, ink 13.09:1. axe marks some text "needs review" for contrast because of the canvas; it is not a failure.
- Count scales with viewport area (140 to 480). Device pixel ratio capped at 1.5. The canvas is sized from its own box (the viewport minus the scrollbar gutter, 100lvh tall); height only grows, so a phone's sliding address bar does not reallocate it. A `ResizeObserver` on the canvas (plus `pageshow` and a re-measure in `start()`) keeps the bitmap in step with the box; without it a phone that settles `100lvh` after load showed stretched specks until a scroll fired `resize` (fixed 2026-12-12). A 0×0 box (hidden or prerendered tab) is skipped until it has a size; a height jump over 20% respreads the specks.
- Input: mouse and pen via `pointermove`; touch via passive `touchstart`/`touchmove` (pointer events cancel once a touch scrolls). Push radius 120px desktop, 90px phone, damped with no bounce. Scrolling stirs specks against the scroll direction (capped); the scroll itself is never touched. No cursor change, no trail, no click burst.
- Performance: measured about 60fps with about 0.1–0.2ms of script per frame in software-rendered headless Edge. Pauses when the tab is hidden. Watchdog: after a 30-frame warmup, if the median frame time over 120 frames exceeds 28ms (outside page changes), it clears the canvas, stops, and sets `sessionStorage["graphite-dust-off"] = "1"` so it stays off for the rest of the visit (tested).
- Reduced motion: one still frame, no input response.
- Every page, always: Ross wants the dust, cursor response included, on all pages permanently (2026-10-02). Do not add a per-page opt-out (a `data-cursor-calm` one existed briefly and was removed).

**Content ([src/content/README.md](src/content/README.md), [src/content.config.ts](src/content.config.ts))**
- `placeholder: true` entries may omit facts; real entries must have them or the build fails (projects: `kind`, `role`, `start`, `stack`; roles and achievements: `org`, `start`; education: `degree`, `end`; links: `href`).
- Projects: file name is the slug; the Markdown body is "what was built"; use `##` or deeper in the body (a `#` adds a second h1). Home shows up to four `featured` by `order` (now three: NailsByGabs, BingMCP, IdleShapes; Personal Site is not featured and MixTwin is hidden, both at Ross's request). Orders: NailsByGabs 1, BingMCP 2, IdleShapes 3, yumyum.io 4 (not featured), Personal Site 5, MixTwin 6. Hidden projects (`hidden: true`) are filtered in [src/lib/projects.ts](src/lib/projects.ts) `getProjects()`, which Home, `/projects`, and `[slug].astro` all use; query projects through it, not `getCollection("projects")`, or a hidden project leaks back in.
- Experience: grouped Education, Roles, Achievements, then Resume. Education `title` is the school and `org` the college or place (shown in the meta line before the dates); `degree`, optional `major`, `end` with `expected`, `gpa`, `honors`, `involvement`; no courses. Dates are `"YYYY"` or `"YYYY-MM"`; missing `end` means ongoing ([src/lib/dates.ts](src/lib/dates.ts); `[slug].astro` still has its own copy).
- Resume: once `profile.resume.href` is set, Experience shows a button (its first section, first in the running index) and Contact shows a Resume logo link after LinkedIn (`Icon` "resume", Bootstrap's file-earmark-person); both open it in a new tab. It is not in links.yaml, so the footer stays Email, GitHub, LinkedIn. Adding a Contact row makes the Contact photo taller, since it matches the text block's height.
- Tools: `src/content/tools.yaml` (`name`, `logo`, `order`), logos in `src/content/logos/` through `image()` and `<Image>` (SVG passes through unprocessed). Sources are listed at the top of tools.yaml. Processing done once (2026-10-03, by script, not in the repo): Next.js, Vercel, GitHub (Simple Icons' copy of the official Invertocat, from github.com/logos), Cursor (its kit's light-on-dark cube), and OpenAI Codex use white; Roblox Studio and Claude Code are Simple Icons marks filled with their brand hex; Google Antigravity is its site favicon with the light/dark background circle removed and the viewBox cropped to the mark; Astro is the press kit's light-with-gradient icon. A new logo should be the brand's own SVG, checked on the dark ground before adding.
- Links: logo links (`Icon.astro`, Bootstrap Icons, MIT) on Contact and in the footer; the address is the hover title, never printed. A link is live only with `placeholder: false` and an `href`.
- Project plates: [ProjectFigure.astro](src/components/ProjectFigure.astro). `image.kind` is `screenshot` (`object-cover object-top`) or `logo` (`object-contain` with padding); 16:10 frame, `border-muted`, `bg-ground`. `image.background` (hex, logos only) colors the frame and drops the logo padding, for a logo whose file has a solid background (NailsByGabs: 500×500 PNG, black on opaque white, so it would otherwise show as a white box on the dark frame). Raster files go through `<Picture>` (AVIF/WebP, widths capped at the file's width) with `pictureAttributes` sizing the `<picture>` to the frame (without it the img overflows the frame); an SVG logo goes through `<Image>` as is. Tested 2026-10-02 with a temporary PNG and SVG at 390px and 1440px, then removed. The facts strip (`#<prefix>details`: a flex-wrap `dl` of role, dates, stack plus the links row, between `border-y` hairlines) sits under the summary, outside the grid. In the `wide` grid the plate is column 2 row 1, the story spans rows 1–2 of column 1, and commentary is column 2 row 2; one column reads summary, facts, plate, story, commentary. Project pages' running index lists The problem, What I built, and Commentary (the facts strip is at the top, so it has no index entry). `/projects` articles carry `id={slug}` for the "At a glance" anchors. At a glance rows (`.glance-row`) are whole-row links (stretched `a::after`); `.glance-name` is an inline-block span that redraws the link underline (`text-decoration: inherit`) and carries the oxide `::after` bar (`scale` 0 → 1 from the left over `--duration-page`); hover only inside `(hover: hover)`, press via `:active`, focus via `:has(a:focus-visible)`; styles in the page's `<style>`. The summary is wrapped in its own `max-w-measure` div because 65ch of the larger summary type is wider.
- Project pages: not yet seen in a browser with real links or a commentary. Astro's default Shiki colors would be off-palette if a project adds code blocks.

**Sharing and analytics**
- Head tags come from `Base`: description, canonical (no trailing slash; the host serves both forms), `theme-color`, icons, Open Graph, X card. `public/og.png`, `favicon-32.png`, `favicon.ico`, `apple-touch-icon.png` are generated by `npm run share-images` ([scripts/make-share-images.mjs](scripts/make-share-images.mjs), headless Edge or Chrome, `BROWSER_PATH` overrides); rerun after changing the name, role, or `public/favicon.svg`. Keep `name` and `role` as one-line values in `profile.yaml`.
- `@astrojs/sitemap` writes `sitemap-index.xml` with trailing slashes stripped; `public/robots.txt` points to it.
- `<Analytics />` (`@vercel/analytics/astro`) sits at the end of `<body>`, so each client-side page change counts. It requests `/_vercel/insights/script.js` in production only.

**JavaScript shipped**
- `ClientRouter` bundle (16,357 bytes) plus inline modules: graphite dust (3,590), Vercel Analytics loader (2,817), motion (1,285: intro gate, reveals, running index, iOS touch). All are in use; keep them in the performance pass.

## Log

### 2026-09-30 — Auto

- Recorded the approved plan in the docs below. No site scaffold, no commits of application code.
- [DESIGN.md](DESIGN.md): kept the reference list and aim paragraph; replaced `AGGENTS:` with `AGENTS:` and wrote color, type, layout, motion, anti-patterns, and a first visualization note.
- [PLAN.md](PLAN.md): ordered checklist, tasks 1–14, plus the route list those tasks build.
- [AGENTS.md](AGENTS.md): set the stack to Astro + Tailwind + GitHub Pages; added site map, content you must supply, folder map, and a technical log entry.
- [HANDOFF.md](HANDOFF.md): added this Current block and log.

### 2026-09-30 — Auto

- Recorded Ross’s answers to the five clarifying questions.
- [DESIGN.md](DESIGN.md): switched v1 from paper to a dark lab notebook. Ground `#12110f`, ink `#f4f0e6`, muted `#b7b1a6`, hairline `#2c2924`, oxide `#e07a4a` once per view. No theme toggle.
- [AGENTS.md](AGENTS.md): display name Ross Champlin; public email, GitHub, and LinkedIn; placeholders until content exists; purpose is school work, personal projects, a bio, other achievements, and commentary.
- [PLAN.md](PLAN.md): tasks 2, 5, 8, and 9 and the route list now include the personal note, commentary, and life achievements.
- [HANDOFF.md](HANDOFF.md): updated Current and appended this entry.

### 2026-09-30 — Auto

- Recorded scaffold answers. Domain `rosschamplin.com` (`base` `/`). npm. TypeScript strict. Empty folder skeleton and a placeholder home page for task 1.
- Recommended Tailwind v4 and recorded it: CSS-first `@theme`, no `tailwind.config.js`, which matches task 3’s CSS variables. Ross had asked for a recommendation.
- [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [HANDOFF.md](HANDOFF.md): scaffold constraints added. No application code.

### 2026-09-30 — Auto

- Recorded how Claude should build. Agents work in this local checkout, one PLAN task at a time, and do not commit, push, or open pull requests. Ross commits.
- Deploy target changed from GitHub Pages to Vercel static (`dist`, no SSR adapter). Task 14 prepares the build and README only. Ross connects Vercel.
- `rosschamplin.com` is not owned yet. Ross will register it at Cloudflare and point DNS. Astro `site` must not use that host until he owns it. `base` stays `/`.
- Locked self-hosted fonts in `public/fonts` for task 3.
- [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [HANDOFF.md](HANDOFF.md) updated. No application code. Left uncommitted because Ross commits.

### 2026-09-30 — Auto

- Ross corrected the public URL: deploy is Vercel and the host ends in `.vercel.app`. No custom domain in this build.
- [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [HANDOFF.md](HANDOFF.md): removed the Cloudflare / `rosschamplin.com` deploy step. Astro `site` stays unset until the real `*.vercel.app` hostname exists. Agents still do not create the Vercel project. Left uncommitted because Ross commits.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 1 done. Scaffolded by hand, not with `create-astro`, so there is no template content and no `git init`.
- Files: [package.json](package.json), `package-lock.json`, [astro.config.mjs](astro.config.mjs) (static, `base` `/`, `site` unset, Tailwind Vite plugin), [tsconfig.json](tsconfig.json) (extends `astro/tsconfigs/strict`), [.gitignore](.gitignore), [README.md](README.md), [src/styles/global.css](src/styles/global.css), [src/pages/index.astro](src/pages/index.astro), `.gitkeep` in `src/layouts`, `src/components`, `src/content`.
- Versions: astro 7.3.5, tailwindcss and @tailwindcss/vite 4.3.3, @astrojs/check 0.9.10, typescript 6.0.3 (downgraded from 7.0.2 because `astro check` does not support 7).
- Added `src/styles/` beyond the four folders the task lists. Tailwind v4 needs one stylesheet to import, and AGENTS.md says `@theme` lives in one stylesheet.
- Placeholder page copy says “Placeholder”, shows the display name Ross Champlin, and says the page is a placeholder with no real content yet. No bio, projects, or contact details.
- Verified: `npm run build` writes `dist/index.html`. `npm run dev` serves `/` with status 200. `npm run check` shows 0 errors. Browser check in headless Edge with device emulation: 390×844 has no horizontal overflow (scrollWidth 390) and the text wraps; 1440×900 renders with the prose measure capped.
- No content collections, tokens, fonts, deploy config, or Vercel project. Nothing committed; changes are in the working tree for Ross.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 2 done. Content collections in [src/content.config.ts](src/content.config.ts). I read the task's "`site` config" as this content config (profile, projects, experience, links); there is no separate `site.config` file. Astro `site` is still unset.
- Collections: `profile` and `links` use the `file()` loader on YAML; `projects` and `experience` use `glob()` on Markdown. `experience.kind` covers education, roles, and achievements that are not jobs. Both have optional `commentary`.
- Seed, all placeholders that say so: profile (name Ross Champlin; role, bio, note, and resume label are placeholders; no resume href), links (GitHub `https://github.com/rchamp25` is real; email and LinkedIn are placeholders with no href), three placeholder projects, and one placeholder each for education, role, and achievement. No invented projects, dates, stats, or life story.
- Schema requires facts on real entries (see Gotchas in Current). Tested by adding a temporary non-placeholder project with missing fields: the build failed with the schema message. Removed the test file.
- [src/pages/index.astro](src/pages/index.astro) now reads the name from `profile` instead of hard-coding it. The rendered HTML is unchanged. Checked at 390×844 (no horizontal overflow) and 1440×900.
- Removed `src/content/.gitkeep` since the folder now has files. Added two lines to [README.md](README.md) about `src/content` and `src/content.config.ts`.
- Verified: `npm run check` 0 errors, 0 warnings; `npm run build` succeeds; all ten seed entries load.
- No design changes, tokens, fonts, new pages, or deploy config. Nothing committed.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 3 done. Tokens and `@font-face` rules in [src/styles/global.css](src/styles/global.css). No `tailwind.config.js`.
- Colors: ground `#12110f`, ink `#f4f0e6`, muted `#b7b1a6`, hairline `#2c2924`, accent `#e07a4a`. Contrast on ground: ink 16.58, muted 8.85, accent 6.34, hairline 1.30. Muted passes AA, so it is unchanged. Tailwind's default palette is removed so there is no second accent to reach for.
- Type: `font-headline` (Instrument Serif, then Iowan Old Style, Palatino Linotype, Palatino, serif), `font-body` (Newsreader, then Georgia, Times New Roman, serif), `font-meta` (IBM Plex Mono, then Courier New, Courier, monospace). Body is the default family; mono is the default mono family.
- Fonts: Fontshare's catalog has neither Instrument Serif nor Newsreader, so, as Ross allowed, both came from their official GitHub repos. IBM Plex Mono came from `IBM/plex`. Files in [public/fonts](public/fonts): `instrument-serif-regular.woff2` (static, 27 KB), `newsreader-variable.woff2` (weight and optical size, 215 KB), `ibm-plex-mono-variable.woff2` (weight, 83 KB), plus `OFL-*.txt` for each, since the OFL requires the license to ship with the fonts. All `font-display: swap`. Axis ranges were read from each file's `fvar` table.
- Measures: `max-w-page` 72rem, `max-w-measure` 65ch. Default spacing scale kept. No left-margin index.
- Motion: `--duration-page` 240ms, `--ease-out-quart` `cubic-bezier(0.25, 1, 0.5, 1)` (no overshoot), `--scale-hover` 1.02. Under `prefers-reduced-motion: reduce`, transitions and animations are off (including view-transition pseudo-elements) and `--scale-hover` is 1. I used the scale token instead of a global `transform: none`, which would also disable layout transforms such as a translated skip link. No stagger and no view transitions yet.
- [src/pages/index.astro](src/pages/index.astro): body is ground, ink, and Newsreader; the "Placeholder" label is Plex Mono in muted; the name is Instrument Serif; the text column is `max-w-measure`. Same copy, no new sections.
- Verified: `npm run check` 0 errors; `npm run build` succeeds and copies the fonts to `dist/fonts`. In headless Edge at 390×844 and 1440×900: all three faces report `loaded`, fonts are requested only from `/fonts` on the same origin, no other host is contacted, background is `rgb(18, 17, 15)`, no horizontal overflow at 390px, and `--scale-hover` is 1 under emulated reduced motion.
- `src/content` untouched. Astro `site` unset. Nothing committed.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 4 done. Layout primitives built only from the existing tokens. No new colors, fonts, or accent.
- [src/layouts/Base.astro](src/layouts/Base.astro): the page shell. It owns `<html>`, `<head>`, and the `global.css` import (moved out of the home page). Body is ground, ink, Newsreader, and a full-height column so the footer sits at the bottom. A "Skip to content" link appears on first Tab. `<main id="main">` is `max-w-page` (72rem); from `md` up it is a grid with an 11rem left index column.
- [src/components/SiteHeader.astro](src/components/SiteHeader.astro): sticky, ground background (opaque, no blur), hairline bottom rule, IBM Plex Mono. Name from `profile` on the left (from `sm` up), and nav Home, Projects, Experience, Contact linking to `/`, `/projects`, `/experience`, `/contact`. The header is 41px on phones and 53px on desktop. No hamburger.
- [src/components/SiteFooter.astro](src/components/SiteFooter.astro): hairline top rule, mono, "© year Ross Champlin" in muted, and the non-placeholder links from `src/content/links.yaml` (GitHub only).
- [src/components/SectionLabel.astro](src/components/SectionLabel.astro): the running index label, mono uppercase muted with a hairline rule above. [src/components/Measure.astro](src/components/Measure.astro): `max-w-measure` wrapper for prose.
- [src/styles/global.css](src/styles/global.css) base layer: headlines at weight 400 with `font-synthesis-weight: none`; links in ink with an underline; `aria-current="page"` underline; `:focus-visible` 2px ink ring; `scroll-padding-top`.
- [src/pages/index.astro](src/pages/index.astro): uses `Base` with `label="Home"`. Copy unchanged ("Placeholder", the name, the placeholder sentence).
- Fixed during the browser check: the nav focus ring first wrapped the link's padded box and ran past the header's top and bottom. I moved the padding to the header so the ring fits inside it.
- Verified: `npm run check` 0 errors and 0 warnings; `npm run build` succeeds. In headless Edge at 390×844: header sticky at top 0 after scrolling 1200px (content was lengthened in the browser only), label above the h1 at the same left edge, all four nav labels on one row, no horizontal overflow. At 1440×900: label in the left column (x 176) and h1 in the content column (x 384, aligned with the nav), header sticky, label stays in view while scrolling. Tab 1 focuses the visible skip link and Tab 2 focuses Home, both with a 2px ink outline. h1 computes to weight 400 with synthesis off. Footer link is ink and underlined.
- No new routes, no home bio or project list, no stagger or view transitions. `src/content` untouched. Astro `site` unset. Removed `.gitkeep` from `src/layouts` and `src/components`. Nothing committed.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 5 done. [src/pages/index.astro](src/pages/index.astro) uses `Base` with `label="Home"` and `title` set to the name only ("Ross Champlin"). It does not import `global.css`.
- Reads profile entry `ross` and renders, inside `Measure`: the name as `h1` (font-headline through the base rule, weight 400, `text-5xl` / `sm:text-6xl` / `md:text-7xl`), then the role line, the bio, and the note. The three strings are rendered exactly as written in `profile.yaml`; they are still placeholders.
- Removed the "This is a placeholder page" sentence and the mono "Placeholder" eyebrow above the name, so the page holds only the four requested items plus the rule.
- Accent: one 4rem × 2px oxide rule between the name and the role line, decorative (`aria-hidden`). No other accent on the page.
- Motion: first-paint stagger on the h1 only. Two word spans fade and rise 0.2em using `--duration-page` (240ms) and `--ease-out-quart`, the second word 80ms after the first. No new tokens. Reduced motion is handled by the existing global rule; I added nothing to get around it.
- Verified: `npm run check` 0 errors and 0 warnings; `npm run build` succeeds. In headless Edge at 390×844 and 1440×900: the heading reads "Ross Champlin", weight 400; order is h1, role, bio, note; exactly one element uses the accent color; no horizontal overflow; prose width 358px on the phone and 572px on desktop (65ch). With motion, both words start at opacity 0 and finish at 1 (animations `rise@0ms/240ms`, `rise@80ms/240ms`), and a mid-animation screenshot shows the second word trailing. With reduced motion emulated, there are no running animations and both words are at opacity 1.
- No project list, contact block, or new route. `src/content` untouched. Astro `site` unset. Nothing committed.

### 2026-09-30 — Claude (Opus 5.5)

- PLAN.md task 6 done. Home page now has a "Selected work" section after the identity block, which is unchanged.
- [src/pages/index.astro](src/pages/index.astro): `getCollection("projects")` filtered on `featured`, sorted by `order`, first three. The section has a mono uppercase muted `h2` "Selected work" (`aria-labelledby`), then a `ul` with a hairline top rule. The section is omitted if no project is featured.
- New [src/components/ProjectRow.astro](src/components/ProjectRow.astro): the "index row" primitive from the AGENTS.md folder map. Title (`h3` by default, Instrument Serif `text-2xl`) linking to `/projects/<file name>`, summary, and a mono muted meta line for year and stack only when content has them. Hairline rule under each row. No card, no background, no accent. Built for reuse by `/projects` in task 7.
- Placeholders render as written: titles "Placeholder project 1–3" and their placeholder summaries. No year and no stack, because the entries have no `start` and an empty `stack`. Nothing invented.
- Verified: `npm run check` 0 errors and 0 warnings; `npm run build` succeeds. In headless Edge at 390×844 and 1440×900: exactly one accent-colored element (the rule under the name); three rows in order 1, 2, 3 linking to `/projects/placeholder-project-1` to `-3`; row and list rules are hairline `rgb(44, 41, 36)`; row text is only title and summary; clicking the summary hits the title link; a focused title shows the 2px ink ring; no horizontal overflow; rows stack on the phone and form three columns on desktop. The h1 stagger is unchanged, and there is no new animation.
- Fixed the stale task 4 line in Current that said the accent was unused.
- `src/content` untouched. No new route; `/projects/<slug>` is task 8. Astro `site` unset. Nothing committed.

### 2026-10-01 — Auto

- Ross deployed the site. Live URL: [https://personal-site-pearl-tau-17.vercel.app](https://personal-site-pearl-tau-17.vercel.app/).
- [astro.config.mjs](astro.config.mjs): set `site` to `https://personal-site-pearl-tau-17.vercel.app`.
- [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [HANDOFF.md](HANDOFF.md): recorded that host. Task 14 still includes writing the URL into the README. Left uncommitted because Ross commits. A push is required before this `site` value is on the live deploy.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 7 done. New [src/pages/projects/index.astro](src/pages/projects/index.astro), served at `/projects`.
- Uses `Base` with `title="Projects"` and `label="Projects"`; no `global.css` import in the page. `h1` "Projects" (Instrument Serif, weight 400 through the base rule). Below it, a `ul` with a hairline top rule holding one `ProjectRow` per project with `headingLevel={2}`.
- Loads every entry from `src/content/projects` with `getCollection("projects")` and no `featured` filter; sorted by `order`, then title. All three are placeholders and render as written. No year or stack shows, because none has `start` or a non-empty `stack`.
- No accent on this page. Rows use ink, muted, and hairline only. Titles link to `/projects/<slug>`; those pages are task 8.
- Astro `site` stays `https://personal-site-pearl-tau-17.vercel.app`, as the 2026-10-01 Auto entry set it. Not touched. Home page and `src/content` not touched.
- Fixed one stale line in Current: `CLAUDE.md` is tracked now.
- Verified: `npm run check` 0 errors and 0 warnings; `npm run build` succeeds and writes `/projects/index.html` and `/index.html`. In headless Edge at 390×844 and 1440×900 on `/projects`: title "Projects"; nav marks Projects with `aria-current`; label "Projects" sits above the h1 on the phone and in the left column on desktop (x 176, with the h1 at x 384); headings are h1 "Projects" then three h2 titles; each row's visible text is only title and summary; row and list rules are hairline `rgb(44, 41, 36)`; no accent-colored elements; no horizontal overflow. On `/` at both widths: exactly one accent-colored element, the rule under the name.
- Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 8 done. New [src/pages/projects/[slug].astro](src/pages/projects/[slug].astro): one static page per entry in `src/content/projects` (`/projects/placeholder-project-1` to `-3`), via `getStaticPaths` and `render()`.
- Uses `Base` with `label="Projects"` (nav marks Projects) and `title` set to the project title. No `global.css` import in the page.
- Order on the page: title `h1` (weight 400); a 4rem × 2px oxide rule (`aria-hidden`; the only accent on the page); summary; "Problem"; "What was built" (Markdown body); a role, dates, and stack list only for fields present (a missing `end` reads "ongoing"); repo and demo links only when the URLs exist; image only when present, with its `alt`; "Commentary" last, only when present, set apart by a hairline rule above and styled like the home note (muted, hairline left rule). Prose sits in `Measure`.
- Placeholders render as written. Each page shows the title, summary, problem, body, and commentary placeholders, and no role, dates, stack, links, or image, because none are in content. Nothing invented. No stagger.
- Verified: `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds and writes three project pages plus `/projects` and `/`. In headless Edge, starting on `/projects` and clicking the first row's summary, the browser landed on `/projects/placeholder-project-1`. At 390×844 and 1440×900: nav marks Projects, label "Projects" above the h1 on the phone and in the left column on desktop (x 176 vs h1 x 384), sections in the required order, exactly one accent-colored element (the rule), commentary in muted `rgb(183, 177, 166)`, prose width 358px and 572px, no horizontal overflow.
- Not exercised in a browser: the role, dates, stack, links, and image branches, because no entry has those fields and I left `src/content` unchanged. See Gotchas in Current.
- Home page, projects index, `src/content`, and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 9 done. New [src/pages/experience.astro](src/pages/experience.astro) at `/experience`, new [src/components/ExperienceRow.astro](src/components/ExperienceRow.astro), and new [src/lib/dates.ts](src/lib/dates.ts).
- Page: `Base` with `title="Experience"` and `label="Experience"` (nav marks Experience); no `global.css` import. `h1` "Experience", then one 4rem × 2px oxide rule (`aria-hidden`), the only accent on the page.
- Loads every `src/content/experience` entry, sorts by `order` (then title), and groups by `kind` into Education, Roles, and Achievements, each a section with a mono muted `h2` and a hairline-ruled list. Rows are not cards: title, org and dates only when present, bullets, an optional Markdown body only when non-empty, and commentary last under a "Commentary" label.
- Placeholders render as written. The education entry shows its title and bullet and no commentary (it has none). The role and achievement show title, bullet, and commentary. No org, dates, school name, or Binghamton anywhere.
- Resume: a "Resume" section below the entries shows `profile.resume.label` ("Placeholder: resume PDF not added yet.") as plain text. No link, no PDF path. It becomes a link automatically once `resume.href` is set.
- `src/lib/dates.ts` holds the date formatting; Node test: no start returns nothing, `2025` with no end gives "2025 – ongoing", `2024-09`/`2028-05` gives "Sep 2024 – May 2028", equal start and end give one date, and `2023`/`2024` gives "2023 – 2024". The project page's own copy was left alone, as instructed.
- Fixed two stale lines in Current: project row links no longer 404, and only `/contact` is missing from the nav targets.
- Verified: `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds and writes `/experience/index.html`. In headless Edge at 390×844 and 1440×900: title "Experience"; nav marks Experience; label above the h1 on the phone and in the left column on desktop; headings h1, then h2 Education, Roles, Achievements, Resume with h3 entry titles; row rules hairline `rgb(44, 41, 36)`; resume paragraph has no link; exactly one accent-colored element (the rule); no horizontal overflow.
- `src/content`, project pages, home page, and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 10 done. New [src/pages/contact.astro](src/pages/contact.astro) at `/contact`.
- `Base` with `title="Contact"` and `label="Contact"` (nav marks Contact); no `global.css` import. `h1` "Contact", then one 4rem × 2px oxide rule (`aria-hidden`), the only accent on the page.
- Loads every entry in `src/content/links.yaml` and sorts by `order`. A hairline-ruled `<dl>`, not cards and not a form: Email shows "Placeholder: email address not added yet." as plain text; GitHub shows "rchamp25" linking to `https://github.com/rchamp25`; LinkedIn shows "Placeholder: LinkedIn URL not added yet." as plain text. A link is made only when `placeholder` is false and `href` exists.
- No form, inputs, phone number, `mailto:`, or `tel:`. No invented address or URL.
- Fixed one stale line in Current: all four nav targets exist now.
- Verified: `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds and writes `/contact/index.html`. In headless Edge at 390×844 and 1440×900: title "Contact"; nav marks Contact; label above the h1 on the phone and in the left column on desktop (x 176, h1 at x 384); three rows in order Email, GitHub, LinkedIn with hairline rules; the only link in the list is `rchamp25` → `https://github.com/rchamp25`, ink with underline; 0 form controls; 0 `mailto:`/`tel:` links; exactly one accent-colored element; no horizontal overflow.
- `src/content` and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 11 done: responsive pass in headless Edge with device emulation at 390×844 (mobile) and 1440×900 (desktop) on `/`, `/projects`, `/projects/placeholder-project-1`, `/experience`, and `/contact`.
- Checked on every route at both widths: horizontal overflow (`scrollWidth` against `clientWidth`, plus any element past either edge); vertical scrollbar width; the left edge of header nav, section label, h1, and footer; label above the h1 (phone) or in the left column (desktop); nav labels on one row, all inside the viewport; no `button`, `[aria-haspopup]`, or `details` (no menu toggle); header height; header still at top 0 after scrolling 1500px (height added in the browser only and removed after).
- Baseline before any change: everything passed except the known shift. `/experience` at 1440px is taller than the viewport and gets a 15px scrollbar, which moved the whole centered column 7px left (nav and h1 at x 377, label and footer at 169) compared with the four shorter pages (384 and 176). Phones were unaffected (overlay scrollbars).
- Change: [src/styles/global.css](src/styles/global.css) base layer, `html { scrollbar-gutter: stable; }` with a comment. Nothing else changed.
- After: at 1440px all five routes line up at nav and h1 x 377 and label and footer x 169. At 390px all five routes are unchanged: label above the h1 at x 16, header 41px and sticky (top 0 after scroll), four nav labels on one row inside the viewport, no menu control, no horizontal overflow. At 1440px: label left of the h1 on every route, header 53px and sticky, no horizontal overflow. Screenshots reviewed for `/contact` and `/experience` at 1440px and the project page at 390px.
- Verified: `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds and the built CSS contains `scrollbar-gutter:stable`.
- No redesign, no new sections, `src/content` and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- PLAN.md task 12 done: accessibility pass on `/`, `/projects`, `/projects/placeholder-project-1`, `/experience`, and `/contact` in headless Edge at 1440×900, against the dev server.
- Checked on every route, before and after the fixes:
  - axe-core 4.13 (installed in the session scratch folder, not in the project), tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`, `best-practice`: 0 violations and 0 incomplete, both runs.
  - Landmarks: one `header` (banner), one `nav` labeled "Main", one `main`, one `footer` (contentinfo); `lang="en"`.
  - Headings: exactly one `h1` per page, no skipped levels (Home 1-2-3-3-3, Projects 1-2-2-2, project 1-2-2-2, Experience 1-2-3-2-3-2-3-2, Contact 1).
  - Keyboard: first Tab stop is "Skip to content", visible when focused. Walked every Tab stop: each shows a solid 2px ink `rgb(244, 240, 230)` ring, none uses the accent.
  - Decorative rules: every `border-accent` rule has `aria-hidden="true"` (Projects has none).
  - Text colors in use: only ink and muted. Ink is 16.58:1 and muted 8.85:1 on ground (AA needs 4.5:1). Hairline is used only in borders; no `text-hairline` or `text-accent` anywhere.
  - Reduced motion (emulated): Home has 0 animations 60ms after load, h1 word spans at opacity 1 and transform none; screenshot shows the name fully readable.
- Failures found and fixed:
  - Skip link did not move focus: Enter set `#main` but `document.activeElement` stayed `<body>`. Fix in [src/layouts/Base.astro](src/layouts/Base.astro): `<main id="main" tabindex="-1" class="outline-none …">`. After: Enter focuses `MAIN#main` with no outline, and the next Tab goes to the first link in the content.
  - Document titles were not unique across the site's naming pattern. Fix in `Base`: `title` is optional and the document title is composed from the profile name. Home dropped its `title` prop ([src/pages/index.astro](src/pages/index.astro)). Built titles: "Ross Champlin", "Projects · Ross Champlin", "Placeholder project 1 · Ross Champlin" (and 2 and 3), "Experience · Ross Champlin", "Contact · Ross Champlin".
- Updated stale lines in Current about titles and the `Base` call.
- Verified: `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds.
- No redesign. `src/content` and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- Added the page transition from DESIGN.md ("Astro view transitions under 300ms"). Not a PLAN.md task; nothing in PLAN.md was marked, and task 13 is still next.
- [src/layouts/Base.astro](src/layouts/Base.astro): `import { ClientRouter } from "astro:transitions"` and `<ClientRouter />` in `<head>`, so every page that uses `Base` (all of them) navigates client-side. `<html transition:animate={pageTransition}>`, typed `TransitionDirectionalAnimations`: forwards and backwards both `astroFadeOut` (old) and `astroFadeIn` (new) with `duration: "var(--duration-page)"`, `easing: "var(--ease-out-quart)"`, `fillMode: "both"`. One fade of the whole page. No slide, scale, second stagger, or animation library.
- [src/styles/global.css](src/styles/global.css): `::view-transition-group(*)` gets `animation-duration: var(--duration-page)` and `animation-timing-function: var(--ease-out-quart)`, so the browser's group animation does not run its default 250ms. The existing reduced-motion rule was already in place and still overrides it with `!important`.
- Verified in headless Edge at 390×844 and 1440×900, clicking Home → Projects in the nav and then pressing Back:
  - Motion allowed: both directions are client-side swaps (no full reload). Recorded view-transition animations: `::view-transition-old` `astroFadeOut`, `::view-transition-new` `astroFadeIn`, and the group, each 240ms with computed timing `cubic-bezier(0.25, 1, 0.5, 1)`. Mid-transition screenshots at about 120ms show the old page fading out under the new one. Nav `aria-current` and the document title update.
  - Back to Home: the h1 stagger replays (`rise` 0ms and 80ms, 240ms each), unchanged.
  - Reduced motion emulated: both directions swap with zero view-transition animations and no stagger.
  - Keyboard after a client-side navigation: the first Tab is "Skip to content", and Enter focuses `MAIN#main`.
- `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds. The build adds one script, `ClientRouter` (16,357 bytes), the only JS on the site.
- `src/content`, colors, type, and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- Motion pass at Ross's request, to the level of the fluidity references (Cuberto, Fuselab, Linear, Stripe). Not a PLAN.md task; nothing in PLAN.md was marked, and task 13 is still next. The earlier "one fade only" notes are history; Current and DESIGN.md "Motion" now describe the following.
- Page change. [src/layouts/Base.astro](src/layouts/Base.astro): the whole-page cross-fade is replaced. `<html transition:animate>` now runs `page-leave` and `page-arrive` (in [src/styles/global.css](src/styles/global.css)) on `--duration-page` and `--ease-out-quart`. [SiteHeader](src/components/SiteHeader.astro) and [SiteFooter](src/components/SiteFooter.astro) have `transition:name` plus `transition:animate="none"`, so they hold still. `::view-transition` has the ground background.
- Home first load. [src/pages/index.astro](src/pages/index.astro): `data-intro` with `--intro-delay` on the name words, the oxide rule (`draw`), role, bio, note, and Selected work. `Base` has a new `intro` prop for the section label, and [SectionLabel](src/components/SectionLabel.astro) now passes extra attributes through. Gated to real first loads by `data-nav="client"`, set in `astro:before-swap`. The old `.stagger` style is removed.
- Scroll reveals. A small inline script in `Base` handles `data-reveal` on `astro:page-load`: below-fold elements only, once each, through an IntersectionObserver, nothing under reduced motion. Marked: project rows (Home, `/projects`), the project page's Problem, What was built, details, links, image, and Commentary, Experience section labels, rows ([ExperienceRow](src/components/ExperienceRow.astro)), and Resume, and the Contact list.
- Project rows. [src/components/ProjectRow.astro](src/components/ProjectRow.astro): new `.row-rule` and `.row-accent` spans (the hairline moved off the `li` border onto `.row-rule`), with the title text in an inline-block `.row-title` span. Hover (hover-capable devices), `:active`, and keyboard focus brighten the rule to muted and draw a 4rem oxide mark; from `md` up the title also moves by `--shift-hover` (4px). `global.css` dims `[data-page-accent]` (the Home name rule) to hairline meanwhile.
- New tokens in `@theme`: `--duration-reveal` 480ms, `--duration-hover` 180ms, `--shift-hover` 4px (0 under reduced motion). Colors, type, and layout unchanged; no glass, gradient, neon, cursor, or scroll hijacking.
- [DESIGN.md](DESIGN.md): rewrote "Motion" (including that the accent may travel to the active row) and added a dated note.
- Verified in headless Edge at 390×844 (touch emulation, `hover: none`) and 1440×900 on `/`, `/projects`, `/projects/placeholder-project-1`, `/experience`, `/contact`:
  - No horizontal overflow on any route, including while scrolling and with a row hovered or pressed. Nav on one row. Header sticky (top 0 after scrolling). Label above the h1 on the phone, left column on desktop.
  - Home first load: 8 animations (`rise` at 0, 80, 160, 360, 440, 520, and 600ms, and `draw` at 280ms, each 240ms), the last ending at 840ms. Every `data-intro` element at opacity 1 afterwards. A mid-sequence screenshot shows the label and name in and the rule drawing.
  - Home → Projects by clicking the nav: root `page-leave` and `page-arrive` 240ms with `cubic-bezier(0.25, 1, 0.5, 1)`. During the transition `::view-transition-old(site-header)` is `animation none, opacity 0` and `::view-transition-new(site-header)` is `animation none, opacity 1`, so the header does not fade or move; the footer is the same. The mid-transition screenshot shows the header steady. Projects → Home (client-side): 0 intro animations, `data-nav="client"`.
  - Reveals: `/experience` had 1 below-fold element pending at load on each width, cleared while scrolling, and not re-hidden after scrolling back up (0 pending, 0 transitions running, 0 elements below opacity 1). Other routes have nothing below the fold with placeholder content.
  - Desktop hover on row 2 (`/projects` and `/`): that row's title moves 4px, its rule turns muted `rgb(183, 177, 166)`, and its oxide mark scale is 1; rows 1 and 3 unchanged; on `/` the name rule turns hairline, so exactly one accent element is visible. Mouse away restores everything.
  - Phone press: a real finger `:active` could not be produced in headless Edge (synthesized taps did not reach the row; dispatched `touchstart` does reach the page). With `:active` forced on row 2 through DevTools: rule muted, oxide mark drawn, title not moved (below `md`), Home name rule dims, no overflow; released, it all restores, so no stuck state. Worth one check on a real phone.
  - Reduced motion: 0 intro animations, 0 view-transition animations (header and footer `none`), 0 pending reveals, hover title travel `0px`; everything visible.
- `npm run check` 0 errors, 0 warnings, 0 hints; `npm run build` succeeds. JS: `ClientRouter` bundle (16,357 bytes) plus a 639-byte inline module.
- `src/content` and Astro `site` not touched. Nothing committed.

### 2026-10-01 — Auto

- Ross said the performance pass is not needed right now.
- [PLAN.md](PLAN.md) task 13 is deferred. [HANDOFF.md](HANDOFF.md) next step is nothing queued. [AGENTS.md](AGENTS.md) technical log notes the same. Fonts and the motion scripts stay as they are. Left uncommitted because Ross commits.

### 2026-10-01 — Claude (Opus 5.5)

- Content round 1, from Ross's answers. Checked Ross's edits to `links.yaml` and `profile.yaml`: valid YAML and valid against the schema (check and build passed). Email and LinkedIn were still `placeholder: true` with no `href`, so they rendered as plain text; fixed below.
- Contact links as logos, at Ross's request ("the full URL, covered by a logo"). New [src/components/Icon.astro](src/components/Icon.astro): inline SVG email, GitHub, LinkedIn, and external-link icons from Bootstrap Icons 1.13.1 (MIT), no library or request. [links.yaml](src/content/links.yaml): all three live (`mailto:rosschamplin25@gmail.com`, `https://github.com/rchamp25`, `https://www.linkedin.com/in/ross-champlin/`), each with an `icon`. [contact.astro](src/pages/contact.astro): ruled list of logo plus label links, full address as hover title. [SiteFooter](src/components/SiteFooter.astro): logo-only links with `aria-label`.
- Projects: deleted `placeholder-project-1..3.md` from the working tree; added [mixtwin.md](src/content/projects/mixtwin.md) and [nailsbygabs.md](src/content/projects/nailsbygabs.md) (real titles, `featured: true`, orders 1 and 2, every other field a labeled placeholder, `placeholder: true`). Pages `/projects/mixtwin` and `/projects/nailsbygabs` build.
- Education: [content.config.ts](src/content.config.ts) adds optional `degree`, `major`, `expected`, `gpa`, `honors`, `involvement`; a real education entry needs degree, major, and end. [ExperienceRow](src/components/ExperienceRow.astro) renders them (school as title, "Degree, Major", "Expected <date> · GPA …", labeled Honors and Involvement lists). The education placeholder now shows each field as a placeholder.
- Resume: [experience.astro](src/pages/experience.astro) shows a button that opens `profile.resume.href` in a new tab once set; until then the placeholder label stays text.
- Photo: `public/images/profile/` (with `.gitkeep`) and an optional `profile.photo` field. Not rendered yet.
- New [src/content/README.md](src/content/README.md): how to fill in and add profile, links, projects, and experience entries.
- Verified: temporary test entry (real education with `expected`, GPA) rendered "Expected May 2028 · GPA 3.9 / 4.0"; a real education entry without degree failed the build with the schema message; a temporary resume `href` rendered the new-tab button. All test changes reverted (`profile.yaml` restored byte-identical from a backup, test file deleted). axe-core on `/`, `/projects`, `/projects/mixtwin`, `/experience`, `/contact`: 0 violations. Every Tab stop shows the ink ring (footer and resume transitions limited so the ring color does not animate). 390px and 1440px: no horizontal overflow, nav one row, label placement unchanged. `npm run check` 0/0/0; `npm run build` succeeds.
- Mistake caught and undone: one command ran `git rm --cached` on `placeholder-project-1.md`, staging a deletion. Unstaged immediately with `git restore --staged`; the index has nothing staged.
- Not changed: AGENTS.md "Decisions from Ross" still says email and LinkedIn are missing; left for Ross to update. Nothing committed.
- Follow-up, at Ross's request: updated AGENTS.md "Decisions from Ross" (contact line now lists the email, GitHub, and LinkedIn addresses and the logo-link rule) and "Content you must supply" (contact marked supplied), and added a dated technical log entry. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- Custom domain. Ross bought `rosschamplin.com` (nameservers `journey`/`lakas.ns.cloudflare.com`) and, with step-by-step help, added it in Vercel (main domain `rosschamplin.com`, `www` set to redirect) and in Cloudflare DNS (A `@` → `76.76.21.21`, CNAME `www` → `02a034b774e335d6.vercel-dns-017.com`, both DNS only).
- Verified from here: `rosschamplin.com` A record is `76.76.21.21`; `https://rosschamplin.com` returns 200 from Vercel with a valid certificate and serves the site (title "Ross Champlin"); `http://rosschamplin.com` redirects 308 to HTTPS.
- Open issues at the time of writing: `www.rosschamplin.com` does not resolve (NXDOMAIN on Cloudflare's and Google's resolvers), so the `www` CNAME is not saved in Cloudflare yet. `https://personal-site-pearl-tau-17.vercel.app` now returns Vercel `DEPLOYMENT_NOT_FOUND`; harmless for the custom domain, but that old address no longer works.
- Repo updated to the new domain: [astro.config.mjs](astro.config.mjs) `site: "https://rosschamplin.com"`; [AGENTS.md](AGENTS.md) Stack, Hosting, and Astro `site` decisions plus a log entry; [PLAN.md](PLAN.md) task 14 text; [README.md](README.md) one-line wording; HANDOFF Current. Earlier log entries that name the `vercel.app` host are history.
- `npm run check` and `npm run build` pass. Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- Domain follow-up: `https://rosschamplin.com` serves the site; `http://` redirects 308 to HTTPS. `www.rosschamplin.com` still did not exist on Cloudflare's own nameservers (`journey`/`lakas`), so the `www` CNAME was not yet saved in Cloudflare DNS; told Ross the exact record. The old `*.vercel.app` host returns `DEPLOYMENT_NOT_FOUND`; nothing in config, pages, or Current references it any more (only dated log entries, kept as history).
- Built E, the title morph. [ProjectRow](src/components/ProjectRow.astro) row title and the [project page](src/pages/projects/[slug].astro) h1 span share `transition:name="project-<slug>"`.
- Built G, the scroll-linked margin. [Base.astro](src/layouts/Base.astro): new `sections` prop, a desktop running index ("On this page", numbered, current in ink) with a progress track, and a current-section script. [SiteHeader](src/components/SiteHeader.astro): phone progress rule. [global.css](src/styles/global.css): index styles, `scroll()`/`view()` animations under `@supports`, `fill-down`/`fill-across` keyframes, the `draw-rule` class, a header z-index during transitions, and reduced-motion hiding of the fills. Pages pass their sections and mark list rules `draw-rule`: [Home](src/pages/index.astro), [project page](src/pages/projects/[slug].astro), [Experience](src/pages/experience.astro), [Projects](src/pages/projects/index.astro), and [Contact](src/pages/contact.astro). [Measure](src/components/Measure.astro) passes attributes through.
- [DESIGN.md](DESIGN.md) Motion: added the title morph and running index, and widened the reduced-motion line; dated note added.
- Verified in headless Edge at 390×844 and 1440×900:
  - E: clicking the MixTwin title on `/projects` and on `/` runs `::view-transition-group(project-mixtwin)` (240ms) with old and new cross-fade, and the header group has z-index 1. Back morphs it home. A mid-transition screenshot shows the title settling into the headline.
  - G: on `/experience` the current index item goes 01 Education → 02 Roles → 04 Resume as the page scrolls, and the margin fill scales 0 → 0.33 → 0.66 → 1. On phones the header fill does the same and the index is hidden. The third Experience list rule draws from 0 to full on entering. Short pages (desktop Home, MixTwin) show an empty track.
  - axe: 0 violations on `/`, `/experience`, `/projects/mixtwin`. No horizontal overflow anywhere.
  - Reduced motion: no morph animation, fills hidden, rules fully drawn, current-section highlight still updates.
  - One reduced-motion run on desktop Home showed the click not navigating; 4 reruns all navigated (the previous Back had not settled), so it was a test timing flake.
- `npm run check` 0/0/0; `npm run build` succeeds. JS: `ClientRouter` (16,357 bytes) plus the inline module (1,316 bytes). Nothing committed.

### 2026-10-01 — Claude (Opus 5.5)

- `www.rosschamplin.com`: Ross had the Cloudflare CNAME fields swapped (name and target reversed); fixed by Ross. Afterwards Cloudflare's nameservers, Google (8.8.8.8), and Cloudflare (1.1.1.1) all resolve `www` to Vercel, and Vercel redirects it to `https://rosschamplin.com`. The Binghamton campus resolver (`bingnet2.cc.binghamton.edu`) kept serving a cached "does not exist" for a while; suggested switching the `www` redirect to 308 in Vercel.
- Sharing basics, Ross's pick. New [public/favicon.svg](public/favicon.svg) ("RC", Instrument Serif outlined with opentype.js, ink on ground) and [scripts/make-share-images.mjs](scripts/make-share-images.mjs) (`npm run share-images`), which wrote `public/favicon-32.png`, `public/favicon.ico`, `public/apple-touch-icon.png`, and `public/og.png` (1200×630: mono "rosschamplin.com", name in Instrument Serif, oxide rule, role in Newsreader, hairline frame). New [public/robots.txt](public/robots.txt).
- [Base.astro](src/layouts/Base.astro): `description` prop and head tags (description, canonical, theme-color, icons, sitemap link, Open Graph, X/Twitter card), plus `<Analytics />`. Pages pass descriptions: [Projects](src/pages/projects/index.astro), [project page](src/pages/projects/[slug].astro), [Experience](src/pages/experience.astro), [Contact](src/pages/contact.astro); Home uses the default. [astro.config.mjs](astro.config.mjs): `@astrojs/sitemap` with trailing slashes stripped. New dependencies: `@astrojs/sitemap` 3.7.4, `@vercel/analytics` 2.0.1. [src/content/README.md](src/content/README.md): rerun `npm run share-images` after changing name or role.
- Verified with `astro preview` (production build) in headless Edge: every page has a unique title, description, canonical (`https://rosschamplin.com`, `/projects`, `/projects/mixtwin`, `/experience`, `/contact`), and `og:image` `https://rosschamplin.com/og.png`; no console errors or exceptions; only failed request is the expected local 404 for `/_vercel/insights/script.js` (exists only on Vercel once enabled). `window.va` loaded; a Home → Projects client-side click queued a second page view. Icons, `og.png`, `robots.txt`, `sitemap-index.xml`, and `sitemap-0.xml` all served 200 with correct types. Sitemap lists the six pages without trailing slashes. Rendered images reviewed.
- `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed. Ross still has to enable Web Analytics in Vercel.

### 2026-10-01 — Claude (Opus 5.5)

- Graphite dust background, Ross's choices: graphite dust concept, every page behind content, noticeable, touch and scroll on phones; ink and muted only (no oxide), no cursor trail, no click burst; switch off on frame drops but tuned not to need it.
- New [src/components/GraphiteDust.astro](src/components/GraphiteDust.astro), rendered first in `<body>` by [Base.astro](src/layouts/Base.astro). `<body>` lost `bg-ground` so the canvas (`z-index: -1`) shows through; `<html>` still paints the ground. [global.css](src/styles/global.css): `::view-transition-group(graphite-dust) { z-index: -1 }`. Details are in Current → Gotchas → Graphite dust.
- Fixes during testing: the watchdog's page-change pause first used a class on `<html>`, which Astro's root attribute swap would wipe, so it became a module variable. The canvas was first sized from `innerWidth` (1440) while drawn at 1425 because of the scrollbar gutter, which stretched specks about 1%; it is now sized from its own box. Visibility was raised after the first screenshots (open-area alpha 0.55 → 0.7, dim 0.28 → 0.35, 2px specks 18% → 28%, drift 0.05–0.22 → 0.08–0.3 px per frame).
- Verified in headless Edge at 390×844 (touch emulation, DPR 3) and 1440×900: canvas fixed, `z-index: -1`, bitmap matches its box (585×1266 at DPR cap 1.5; 1425×900). About 60fps; about 0.1–0.2ms of script and about 2ms of total task time per frame (software rendering). Max speck alpha behind the h1 0.14 vs about 0.5–0.7 in open areas. Holding the mouse or a finger on an open spot cleared it (about 20–32 lit pixels to 0) and it refilled within about 4s on the phone. Page change: same canvas element before and after (`transition:persist`), one canvas, `::view-transition-group(graphite-dust)` z-index -1 with no animation during the transition, still animating afterwards. Reduced motion: still frame (0 pixels changing), no pointer response, persists across pages. Watchdog: with about 45ms burned per frame it cleared the canvas, set `sessionStorage["graphite-dust-off"]`, and stayed off on the next page. axe: 0 violations on all five pages; new "needs review" color-contrast items come from the canvas behind text; computed worst case is muted 6.99:1 and ink 13.09:1 over a dim speck. First Tab stop is still the skip link. No horizontal overflow; no exceptions.
- Docs brought up to date, at Ross's request: HANDOFF Current rewritten into State, In progress, Next, and topic Gotchas (the old single-line Current is replaced; this log is unchanged). [AGENTS.md](AGENTS.md): rules for Ross's direct requests, Stack (motion script, dust canvas, integrations), Decisions (look and motion level, dust, photo-only Home visual, analytics, resume button, growing content), site map, content list, folder map, log entry; removed the stale "no custom domain" line. [PLAN.md](PLAN.md): fixed the stale `/content` path, refreshed task 13, marked task 14 done (static `dist`, no adapter, domain live, `site` set, README names the URL), updated routes, added "Beyond the plan" (done and open). [DESIGN.md](DESIGN.md): Direction, accent may travel, dust is muted only, font sources, Home layout, Motion (dust, reduced motion, tools), custom-cursor note, dated note. [README.md](README.md): kept Ross's line, added run commands and where things live. All five docs keep CRLF line endings.
- JS shipped now: `ClientRouter` 16,357 bytes plus inline modules: graphite dust 3,590, analytics loader 2,817, motion 1,285.
- `npm run check` and `npm run build` pass (rerun after the doc edits). Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross added `RossChamplin2026Resume.pdf`, `RossChamplinTechnicalResumeUpdated.pdf`, `BallTuxFull.JPEG`, and `BallTuxFullZoomedOut.JPEG` to `src/content`. His instructions: leave out TOPSoccer (not started), the first project on the technical resume (AP Water Quality Data Processor), and the technical skills (outdated); use the photo that is not zoomed out, cropped so it is not full body, styled after matthewgresock.com.
- Experience ([src/content/experience](src/content/experience)): removed the three placeholders; added `binghamton-university` (B.S. Computer Science, Watson College, expected May 2029, Dean's List, intramural soccer) and `webster-schroeder-high-school` (diploma June 2025, GPA 96.47/100 unweighted, Summa Cum Laude, Regents with Distinction, AP Scholar Award, Link Crew, Wind and Jazz Ensemble); roles `junior-site-assistant` (WonderCare, Nov 2024 to now) and `summer-camp-counselor` (Webster Parks and Recreation, Jun 2023 to Aug 2026); achievements `varsity-athletics`, `lakefront-soccer-club`, `national-honor-society`, `tri-m-music-honor-society`, `best-buddies`, `community-service`. Wording is the resumes', with small edits: "Lead" to "Led" for the camp, captaincies from the general resume merged into the soccer and lacrosse lines, "the" added in two places. No address, phone, or school email anywhere.
- Schema ([src/content.config.ts](src/content.config.ts)): education `major` is optional (a real education entry needs `degree` and `end`); `profile.photo` now uses Astro's `image()` with a path relative to `profile.yaml`. [ExperienceRow](src/components/ExperienceRow.astro) shows `org` for education too.
- MixTwin ([src/content/projects/mixtwin.md](src/content/projects/mixtwin.md)): summary "A DJ set planning assistant.", Full-Stack Developer, Jan–Mar 2026, stack React, Vercel, Spotify API, Web Audio, and a body from the resume bullets. Still `placeholder: true` because its kind and problem are unknown.
- Photo: cropped `BallTuxFull.JPEG` (2268×4032) to a 4:5 head-to-waist frame (x 248, y 300, 1700×2125), resized to 1200×1500, metadata stripped (the original had EXIF), saved as [src/content/images/ross-champlin.jpg](src/content/images/ross-champlin.jpg) (288 KB). Home renders it with `<Picture>` (AVIF and WebP at 480, 720, 960, 1200; served files 20–174 KB), `loading="eager"`, `fetchpriority="high"`. Styling after matthewgresock.com: no frame, `contrast(1.04) brightness(0.9) saturate(0.9)`, mask fades on every edge (stronger left and bottom). Layout: from `lg` a right column (22rem, 26rem from `xl`) beside the text; on phones full width above the name. It joins the first-load sequence at 200ms. Removed the unused `public/images/profile/`.
- Docs: [src/content/README.md](src/content/README.md) (photo and education), [DESIGN.md](DESIGN.md) (Home visual), [AGENTS.md](AGENTS.md) (Home visual, site map, content list, log), [PLAN.md](PLAN.md) (open items), and this file's Current.
- Verified in headless Edge at 390×844 and 1440×900: photo 390×488 edge to edge above the name on the phone, 416×520 beside the text on desktop, AVIF served; Experience shows Education (2), Roles (2), Achievements (6), Resume; MixTwin shows role, dates, and stack; no horizontal overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross's answers: publish the technical resume; MixTwin is a personal project for beginners struggling to build DJ sets, with his plain-language description to be replaced by a technical one later; the photo should be bigger, "more persistent", cut less close above the head, and more vivid; keep the original photos and general resume out of the repo; summer camp stays Jun 2023 – Aug 2026; WonderCare stays ongoing (he works during breaks).
- Resume: moved `src/content/RossChamplinTechnicalResumeUpdated.pdf` to `public/Ross-Champlin-Resume.pdf`; `profile.resume` is `label: Resume (PDF)`, `href: /Ross-Champlin-Resume.pdf`. The Experience button opens it in a new tab (verified: a new page target opens and the tab stays on `/experience`). It shows Ross's phone and school email; that was his choice.
- [.gitignore](.gitignore): `src/content/BallTuxFull.JPEG`, `src/content/BallTuxFullZoomedOut.JPEG`, `src/content/RossChamplin2026Resume.pdf`. They were already committed in `5fb039e` (pushed; the GitHub repo answers 404 to unauthenticated API and raw requests, so it appears private), so the ignore alone does not remove them; Ross is to run `git rm --cached src/content/BallTuxFull.JPEG src/content/BallTuxFullZoomedOut.JPEG src/content/RossChamplin2026Resume.pdf` and commit. They stay in history unless the history is rewritten. Agents did not touch the index.
- MixTwin ([src/content/projects/mixtwin.md](src/content/projects/mixtwin.md)): `kind: personal`, problem "Putting together DJ sets is a struggle for beginners.", summary "A DJ set planning assistant for beginners.", `placeholder: false`; body is Ross's description (spelling fixed: analyzed, determine, beat pattern, structure, certain, environment, windowed, rekordbox) followed by the resume bullets. A `NEEDS REWRITE` comment at the top marks it for his technical version.
- Photo: re-cropped `BallTuxFull.JPEG` at 2:3 (x 248, y 60, 1700×2550; about 16% headroom above the hair, down to just past the hands), 1200×1800, metadata stripped, 350 KB source. Home: from `lg` a 26rem (30rem from `xl`) column at `min(100svh - 10rem, 46rem)` tall, `object-cover object-top`; phones `aspect-[3/4]`, full width. Filter now `contrast(1.06) saturate(1.15)` (was `contrast(1.04) brightness(0.9) saturate(0.9)`, which made it look dull; the crop itself kept the original's color, checked by mean saturation 0.29 in both). Measured: desktop 480×736, phone 390×520.
- Docs: [src/content/README.md](src/content/README.md), [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), and this file's Current.
- `npm run check` 0/0/0; `npm run build` succeeds. No horizontal overflow or exceptions at 390px and 1440px. Nothing committed.
- Follow-up: Ross confirmed "more persistent" meant bigger and more dominant, as built, not pinned while scrolling. No change to the page.

### 2026-10-02 — Claude (Opus 5.5)

- At Ross's request, made the Home photo fades sharper ([src/pages/index.astro](src/pages/index.astro)): phones top 6% to 2% and bottom 30% to 12%; from `lg` left 22% to 8%, right 8% to 3%, top 8% to 2%, bottom 28% to 12%. [DESIGN.md](DESIGN.md) Home line updated. Checked at 390px and 1440px; `npm run check` 0/0/0, `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross removed the Home photo: it looked poorly filtered and he looked pale. Deleted `src/content/images/ross-champlin.jpg` (and the empty folder) and the `photo` entry in [profile.yaml](src/content/profile.yaml), which now carries a "PHOTO TO BE REPLACED" comment with the shape of the new entry. The original `BallTuxFull.JPEG` stays local and ignored.
- [src/pages/index.astro](src/pages/index.astro): the intro grid is always two columns from `lg`. With no photo, a hairline-bordered frame labeled "Placeholder: new photo coming" (mono, muted) takes the photo's place: full photo height on desktop, 16:9 on phones. Adding a `photo` entry renders the photo again with no code change (the `<Picture>` branch, crop pinned to the top, mask fades, and filter are unchanged).
- Docs: [src/content/README.md](src/content/README.md), [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), and this file's Current.
- Verified at 390px and 1440px: placeholder frame 358×201 above the name on the phone, 480×736 beside the text on desktop; no horizontal overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds with no photo assets generated. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross added `src/content/professional-headshot-ross` (a PNG with no extension, 1254×1254, sRGB, no EXIF): a studio headshot on a gray backdrop. Added it to [.gitignore](.gitignore); the site uses a processed copy.
- The hair started at row 49 of 1254, too tight at the top. Extended the backdrop upward by 180px: a straight copy of the top row left vertical streaks and a seam, so the extension is the per-column average of the 40 backdrop rows above the hair, box-blurred sideways (radius 30, three passes), with fine seeded grain, feathered into the original's first 36 rows. Result: [src/content/images/ross-headshot.jpg](src/content/images/ross-headshot.jpg), 1200×1372, 151 KB, no metadata. The processing script was a one-off in the session scratch folder (not in the repo).
- [profile.yaml](src/content/profile.yaml) has the `photo` entry again. [src/pages/index.astro](src/pages/index.astro): no color filter now (the photo is shown as shot); desktop frame `lg:aspect-[4/5]` (480×600 at 1440px) instead of the full-height strip, which would have cut the square headshot's shoulders; phones stay 3:4 (390×520); crisp fades unchanged; the placeholder branch stays for a missing photo.
- Docs: [src/content/README.md](src/content/README.md), [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), and this file's Current.
- Verified at 390px and 1440px: filter `none`, pinned to the top, sizes as above, no horizontal overflow, no exceptions. `npm run check` 0/0/0; `npm run build` succeeds (12 generated image files). Nothing committed.
- Line endings: `core.autocrlf` is true, so git normalizes on commit. Files in the working tree are a mix of CRLF and LF, each file consistent within itself; keep it that way when editing. In this Git Bash, counting carriage returns with grep is unreliable; count with Node (match `\r\n` with a regex) instead.

### 2026-10-02 — Claude (Opus 5.5)

- Ross wants the original headshot used, for full quality. Moved `src/content/professional-headshot-ross` to [src/content/images/ross-headshot.png](src/content/images/ross-headshot.png) unchanged (SHA-1 `1cebebae8d04b4793c9624f8e8a222691263a0a0` before and after; the extension lets Astro read it); deleted the edited `ross-headshot.jpg`; removed the PNG's line from [.gitignore](.gitignore); `profile.photo.src` is `./images/ross-headshot.png`.
- [src/pages/index.astro](src/pages/index.astro): `<Picture>` widths 480, 720, 960, 1254 at `quality={90}`. `sizes` now gives the rendered width, not the column width: the square photo fills a taller frame (4:5 from `lg`, 3:4 below), so it draws 1.25× or 1.33× wider than its column; with the old `sizes` desktop picked the 480w file and upscaled it to 600px. Now desktop at DPR 1 gets 600×600 and the phone 518×518; high-density screens get up to the full 1254px. Generated files: AVIF 37–220 KB, WebP 26–146 KB, PNG fallbacks 114–709 KB for old browsers.
- Trade-off: without the extended backdrop the hair sits about 23px from the top of the desktop frame (the original has 49px of 1254 above the hair). Ross chose the original.
- Docs: [src/content/README.md](src/content/README.md), [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md). Verified at 390px and 1440px: no overflow, no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- At Ross's request the Home photo keeps its square shape: [src/pages/index.astro](src/pages/index.astro) uses `aspect-square` at every width (was `aspect-[3/4]` on phones and `lg:aspect-[4/5]` on desktop, which cropped the square headshot's sides) and drops `object-top`. `sizes` is the plain column width again ("(min-width: 1280px) 30rem, (min-width: 1024px) 26rem, (min-width: 640px) 36rem, 100vw"), since the photo now draws exactly as wide as its column. The whole original shows, including its 49px above the hair.
- Measured: desktop 480×480 (480w source at DPR 1), phone 390×390; no overflow; no exceptions. Docs: [DESIGN.md](DESIGN.md), [src/content/README.md](src/content/README.md), [AGENTS.md](AGENTS.md). `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- At Ross's request: removed the Home photo's edge fade (the page's `<style>` block held only the mask, so it is gone), then, from his follow-up, outlined the photo with a 2px oxide border matching the rule under his name ([src/pages/index.astro](src/pages/index.astro): `border-2 border-accent` and `data-page-accent` on the photo wrapper; the edge-to-edge `-mx-4` on phones was dropped so the border sits inside the page margins).
- This is a second accent on Home, against DESIGN.md's once-per-view rule, chosen by Ross; DESIGN.md now records it as the one exception. Because the frame carries `data-page-accent`, the existing rule in global.css dims it to hairline with the name rule while a project row is hovered: verified (both `rgb(224, 122, 74)` at rest, both `rgb(44, 41, 36)` on hover, back after).
- Measured: desktop image 476×476 inside the 2px border, phone 354×354; no overflow; no exceptions. Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross asked for the oxide around his headshot and under his name to stay on during project hover, and for Home to lose its left-side "tabs" (the HOME label and the 01/02 running index), since the header nav covers navigation.
- [src/layouts/Base.astro](src/layouts/Base.astro): `label` is optional; without it the margin column (label, running index, desktop progress track) is not rendered and `<main>` is not a two-column grid. Removed the `intro` prop (it only staged the label in Home's first load). Other pages are unchanged: verified `/projects` and `/experience` still show their labels, Experience its 4-item index, and their h1 at x 377.
- [src/pages/index.astro](src/pages/index.astro): `<Base>` with no props; removed the `sections` list and both `data-page-accent` attributes; updated comments (first-load sequence: name 80/160ms, photo 200ms, rule 280ms, role, bio, note, Selected work 600ms). [global.css](src/styles/global.css): removed the `[data-page-accent]` dimming rules (no other users). [ProjectRow](src/components/ProjectRow.astro) comment updated.
- Verified in headless Edge: on Home at 1440px the name rule and photo frame are `rgb(224, 122, 74)` at rest, during row hover (the row's oxide mark draws), and after; Home h1 at x 169, matching the header name; no overflow at 390px or 1440px; no exceptions. Docs: [DESIGN.md](DESIGN.md) (accent exception, page shell, project rows), [AGENTS.md](AGENTS.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- At Ross's request, removed the left margin column from [Projects](src/pages/projects/index.astro) and [Contact](src/pages/contact.astro) by no longer passing `label` to `Base`. Verified at 1440px: both h1 at x 169, matching the header name (Experience and MixTwin stay at x 377 with their labels and indexes); the projects list spans 1088px; the contact list keeps its 572px measure; no overflow at 390px or 1440px. Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross's request: add BingMCP (placeholder for now) and this site as projects, both featured, with Home showing four; give NailsByGabs an active link to its live site from the project page title, opening in a new tab (Ross chose: rows still go to the project page; the project page title goes to the live site).
- New [src/content/projects/bingmcp.md](src/content/projects/bingmcp.md) (`placeholder: true`, order 3) and [src/content/projects/personal-site.md](src/content/projects/personal-site.md) (real, order 4): written from the build (Astro 7, strict TypeScript, content collections with schema checks, Tailwind v4 tokens, self-hosted fonts, ClientRouter transitions, title morph, scroll-driven index, graphite dust canvas, accessibility, image pipeline, sitemap, analytics, Vercel with Cloudflare DNS). Role reads "Design direction and development, built with Claude Code"; flagged for Ross to review. No repo link (the repo is private) and no live-site link (visitors are already on it).
- [src/content/projects/nailsbygabs.md](src/content/projects/nailsbygabs.md): `demo: http://nailsbygabs.com`. Checked 2026-10-02: `https://nailsbygabs.com` fails the TLS handshake (curl schannel error 35, Edge `ERR_CONNECTION_CLOSED`); `http://` returns 200 from nginx 1.20.1 at 85.10.206.21 with only a bare "Nails by Gabs" heading. Told Ross.
- [src/pages/projects/[slug].astro](src/pages/projects/[slug].astro): with a `demo`, the h1 is a link to it (new tab, `rel="noopener"`, thin 2px underline inherited by the inline-block title span, ↗ icon, screen-reader "(live site, opens in a new tab)"); the title span keeps its `transition:name`, and the morph from rows still runs (verified from `/projects` and `/`). Links list: "Demo" relabelled "Live site"; Repository and Live site open in a new tab with a ↗ icon and "(opens in a new tab)". [src/pages/index.astro](src/pages/index.astro): `slice(0, 4)`.
- Verified at 390px and 1440px: Home and `/projects` list MixTwin, NailsByGabs, BingMCP, Personal Site linking to their pages; clicking the NailsByGabs title opens one new tab and leaves the page; axe 0 violations on `/`, `/projects/nailsbygabs`, `/projects/personal-site`; no overflow. A first morph check failed only because the new tab left the test page hidden (the browser aborts transitions on hidden documents); rerun without it passed. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross's request: on Projects show each project's full breakdown instead of needing to open it, underline every project name in oxide at all times, and have no cursor-activated components there; on Contact keep the text where it is and add his headshot in equal proportion to the contact text.
- New [src/components/ProjectBreakdown.astro](src/components/ProjectBreakdown.astro), moved out of [src/pages/projects/[slug].astro](src/pages/projects/[slug].astro) (which now uses it; unchanged in output). [src/pages/projects/index.astro](src/pages/projects/index.astro) renders all four projects as articles: h2 name with an oxide underline (not a link), then the breakdown. No `ProjectRow` there, so no hover rows and no title morph from `/projects`; links inside a breakdown (NailsByGabs "Live site") keep the standard link hover underline.
- [src/components/GraphiteDust.astro](src/components/GraphiteDust.astro): `data-cursor-calm` makes the dust ignore the mouse; `/projects` sets it. I read "no cursor activated components" as including the dust; Ross can say if he only meant the rows.
- New [src/components/Headshot.astro](src/components/Headshot.astro), shared by Home and [src/pages/contact.astro](src/pages/contact.astro). On Contact the text column is unchanged (h1 at x 169); from `lg` the photo sits beside it at 351×351, the text block's height; on phones it is full width below the links (358×358).
- Verified in headless Edge at 390px and 1440px: four articles on `/projects`, each name underlined `rgb(224, 122, 74) 2px`, no title links, no duplicate ids; dust under a moving cursor on `/projects` unchanged; all sections reveal on scroll and rules draw; axe 0 violations on `/projects`, `/contact`, `/`, `/projects/nailsbygabs`; no overflow; no exceptions. Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross reversed the Projects dust change: "the dust will persist on all pages forever." Removed `data-cursor-calm` from [src/components/GraphiteDust.astro](src/components/GraphiteDust.astro) and the wrapper from [src/pages/projects/index.astro](src/pages/projects/index.astro) (comment updated). Projects keeps its full breakdowns, oxide-underlined names, and no hover rows.
- Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md) (Decisions: dust on every page, no opt-out), this file's Current.

### 2026-10-02 — Claude (Opus 5.5)

- Ross's requests: remove Claude Code's credit from the Personal Site project; make the rule between projects on `/projects` brighter than the rules inside a project; on desktop center the Projects information and widen it (a shorter page is fine); and ideas for eye-catching logos or graphics on Projects (ideas only, nothing built).
- [src/content/projects/personal-site.md](src/content/projects/personal-site.md): role is now "Design direction and development"; the source comment no longer asks for review.
- [src/pages/projects/index.astro](src/pages/projects/index.astro): project dividers are muted (`rgb(183, 177, 166)`), inner rules stay hairline (`rgb(44, 41, 36)`); new `.draw-rule-strong` in [global.css](src/styles/global.css). [src/components/ProjectBreakdown.astro](src/components/ProjectBreakdown.astro): `wide` prop for the two-column layout; `Measure` replaced by two `max-w-measure` blocks, so project pages look the same.
- Verified in headless Edge: at 1440px each project spans 169–1257px (story 572px, facts 452px), page height 3626 → 3182px; at 390px one column, no overflow; Personal Site shows no "Claude" text; axe 0 violations on `/projects`, `/projects/personal-site`, `/projects/mixtwin`; no exceptions. Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross's requests: framed screenshots on Projects as placeholders until he supplies images, a branding logo instead of a screenshot for NailsByGabs and Personal Site, no big index numbers, and Personal Site's role set to "Full-Stack Developer" like the other projects.
- [src/content.config.ts](src/content.config.ts): projects' `image` is now `{ kind: "screenshot" | "logo" (default screenshot), src?: image(), alt? }`, with `alt` required once `src` is set; the schema became the `({ image }) =>` form. No project had an image before, so nothing migrated.
- New [src/components/ProjectFigure.astro](src/components/ProjectFigure.astro); [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro) shows it after the summary (phones and project pages) or at the top of the right column (`wide`, from `lg`), and no longer renders the old bare `<img>`.
- Entries: [mixtwin.md](src/content/projects/mixtwin.md) and [bingmcp.md](src/content/projects/bingmcp.md) `kind: screenshot`; [nailsbygabs.md](src/content/projects/nailsbygabs.md) and [personal-site.md](src/content/projects/personal-site.md) `kind: logo`; Personal Site role "Full-Stack Developer". NailsByGabs and BingMCP had no role (placeholders); I did not set one (see the next entry). [src/content/README.md](src/content/README.md) explains the field.
- Verified in headless Edge at 390px and 1440px: four plates (desktop 452×283 at x 805, top aligned with Problem; phone 358×224 after the summary), captions and placeholder labels correct; a temporary PNG fills a screenshot frame (cover) and an SVG sits inside a logo frame (contain), both loaded, then removed; summary back at 572px; desktop page 3530px (plates add height for the short placeholder projects); axe 0 violations on `/projects`, `/projects/mixtwin`, `/projects/personal-site`, `/projects/nailsbygabs`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-02 — Claude (Opus 5.5)

- Ross: NailsByGabs's role is Full-Stack Developer; hold off on BingMCP. [src/content/projects/nailsbygabs.md](src/content/projects/nailsbygabs.md) has `role: Full-Stack Developer` (still `placeholder: true`, so it shows a Role row under its logo plate with no dates or stack); its comment now says which fields are real. BingMCP unchanged: do not give it a role until Ross does.
- Verified in headless Edge at 390px and 1440px: NailsByGabs shows Role "Full-Stack Developer" on `/projects` and its own page; axe 0 violations; no overflow. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: Supabase belongs to NailsByGabs and MixTwin. [mixtwin.md](src/content/projects/mixtwin.md) stack is now React, Supabase, Vercel, Spotify API, Web Audio; [nailsbygabs.md](src/content/projects/nailsbygabs.md) has `stack: ["Supabase"]`, marked in its comment as partial, so its Stack row reads only "Supabase" until Ross sends the rest.
- (Built the same day; see the next entry.) Pending at the time: a "What I've worked with" section on Home (full-color logos with names). Agreed list so far, 23 items: Java, Python, TypeScript, SQL, R; React, Next.js, Astro, Tailwind CSS, CSS, Node.js; Git, Visual Studio Code, Vim, IntelliJ IDEA, RStudio, Roblox Studio; Google Antigravity, Cursor, OpenAI Codex, Claude Code; Vercel, Supabase. Cloudflare left off (only registrar and DNS so far). Waiting on Ross's answers: the DESIGN.md exception (logo grid, full color), the SQL logo, white variants for black logos, logo sources, grouping, placement after Selected work, static or linked, and whether to add C, JavaScript, HTML, or GitHub.
- Verified: `npm run check` 0/0/0; `npm run build` succeeds; built `/projects` shows both stacks. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross asked for "What I've worked with" on Home: the official full-color logo of each language, framework, tool, and service he has used, with the name underneath. He gave the list; I corrected names (Next.js, Tailwind CSS, Claude Code, Visual Studio Code, Vim, IntelliJ IDEA, RStudio) and he chose: full color (exception to DESIGN.md), PostgreSQL with the elephant for SQL (Supabase's database), official white versions of black logos, official logos, one block without groups, below Selected work, static with no links, hover ideas 1 + 3 (lift and brighten, dim the rest), add Vercel and Supabase, leave off Cloudflare, C, JavaScript, HTML, and GitHub.
- 23 SVGs in [src/content/logos/](src/content/logos/), [src/content/tools.yaml](src/content/tools.yaml) (sources in its header), `tools` collection in [src/content.config.ts](src/content.config.ts), the section and its hover `<style>` in [src/pages/index.astro](src/pages/index.astro). Official sources where the brand publishes an SVG (12); Devicon (6), Simple Icons (4), and LobeHub Icons (OpenAI Codex; openai.com refused the download) for the rest. Checked all 23 on the ground color in a contact sheet first.
- Verified in headless Edge: 23 logos load, none broken, in Ross's order after Selected work; 3 per row on phones (40px logos), 8 per row at 1440px (48px, 3 rows); hover on a logo: `translate 0 -4px`, `scale 1.06`, name ink, others opacity 0.4, all back after; with reduced motion only the name and the dimming change; axe 0 violations on `/`; no overflow at 390px or 1440px; no exceptions. Docs: [DESIGN.md](DESIGN.md) (palette and logo-wall exceptions, Home layout, motion), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [src/content/README.md](src/content/README.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: add Resume to the Contact page the same way as Email, GitHub, and LinkedIn; move Resume to the top of Experience.
- [src/pages/contact.astro](src/pages/contact.astro): a fourth row after LinkedIn, same markup and style, from `profile.resume` (no second copy of the path), `target="_blank"`, hover title "Resume (PDF)", screen-reader "(PDF, opens in a new tab)". New "resume" icon in [Icon.astro](src/components/Icon.astro). The footer is unchanged (Ross asked only for Contact).
- [src/pages/experience.astro](src/pages/experience.astro): the Resume section moved above Education, and the running index lists it first.
- Verified in headless Edge at 390px and 1440px: Contact rows Email, GitHub, LinkedIn, Resume (PDF returns 200); desktop photo 422×422, equal to the text block (was 351 with three rows); footer still three links; Experience h2 order Resume, Education, Roles, Achievements, index 01 Resume current at load; axe 0 violations on `/contact` and `/experience`; no overflow; no exceptions. Docs: [DESIGN.md](DESIGN.md), [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [src/content/README.md](src/content/README.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross pointed to his NailsByGabs write-up (`C:\Users\rossa\CS_Projects\NailsByGabs\docs\PROJECT_ARCHITECTURE.md`, read in place, not copied). Its live site is `nailsbygabs.org` (HTTPS, 200); the `nailsbygabs.com` link was Ross's typo and pointed at someone else's bare page.
- [src/content/projects/nailsbygabs.md](src/content/projects/nailsbygabs.md) is now a real entry: summary, problem, body (booking with PostgreSQL functions and row level security, owner tools, Google Calendar sync, Resend email and 48-hour reminders via daily cron, analytics with SVG charts, Eastern time fix, tagged portfolio and themes), role Full-Stack Developer, June 2026 to ongoing, stack Next.js, React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Resend, Google Calendar API, Vercel, `demo: https://nailsbygabs.org`. Left out at Ross's request: the no-payments reasoning, the revenue figure, admin setup; I also left out the owner's email setup and the salon's town names. `kind: personal`: built for a local business, not as paid client work; `kind` is not shown anywhere.
- New `repoPending` field ([content.config.ts](src/content.config.ts)); [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro) shows "Repository (coming soon)" in muted type before the links.
- Bug found while checking: on Home the NailsByGabs row's long stack squeezed its summary to one word per line (row 311px tall at 1440px). [ProjectRow.astro](src/components/ProjectRow.astro) caps the stack column with `fit-content`. Rows at 1440px: 71, 83, 71, 95px; no overflow at 390, 768, 1024, or 1440px.
- Verified in headless Edge: NailsByGabs h1 and Live site link to `https://nailsbygabs.org`, Repository shown without a link, details Role, Dates "Jun 2026 – ongoing", Stack; 7 body bullets; all sections reveal; axe 0 violations on `/`, `/projects`, `/projects/nailsbygabs`; no exceptions. Docs: [AGENTS.md](AGENTS.md), [PLAN.md](PLAN.md), [DESIGN.md](DESIGN.md), [src/content/README.md](src/content/README.md), this file's Current. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: the NailsByGabs repo is public (`https://github.com/rchamp25/NailsByGabs`, returns 200) and its plate should show the brand logo (`public/branding/Nails by Gabs.png` in that repo).
- [nailsbygabs.md](src/content/projects/nailsbygabs.md): `repo` set, `repoPending` removed (the field stays available in the schema). Logo copied byte for byte to [src/content/images/projects/nailsbygabs-logo.png](src/content/images/projects/nailsbygabs-logo.png) (500×500 PNG, opaque white background, black mark); `image.background: "#ffffff"` so the plate is white and the file is not edited. New `background` field in [content.config.ts](src/content.config.ts), used by [ProjectFigure.astro](src/components/ProjectFigure.astro).
- Verified in headless Edge at 390px and 1440px: logo loads (desktop 450×281 contained in a white 452×283 plate, phone 356×222), Repository and Live site links open in a new tab, axe 0 violations on `/`, `/projects`, `/projects/nailsbygabs`, `/projects/mixtwin`, `/projects/personal-site`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: change "Repository" to "Repo"; he wants the site to feel less formal, more inviting and lighthearted. [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro) now shows "Repo" and "Repo (coming soon)"; the voice direction is recorded at the top of [DESIGN.md](DESIGN.md). No other copy changed yet; a wider tone pass is offered to Ross, not done.
- Verified: built `/projects/nailsbygabs` and `/projects` show "Repo"; no "Repository" left in `src`. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross's label changes: "Selected work" → "What I've built", "Live site" → "See it live" (sentence case, matching the other link labels), "What I've worked with" → "Tools I've used", "Problem" → "The problem". Files: [index.astro](src/pages/index.astro) (section ids now `what-ive-built` and `tools-used`; comments updated), [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro), [[slug].astro](src/pages/projects/[slug].astro) (running index label), plus the tools.yaml, content.config.ts, and README comments. Docs: current-state text in DESIGN, AGENTS, PLAN, and this file's Current now use the new names; dated log entries keep the old ones.
- The project page's screen-reader text on a linked title still says "(live site, opens in a new tab)"; "What was built" is unchanged (not asked).
- Verified in headless Edge at 390px and 1440px: Home h2s "What I’ve built" and "Tools I’ve used" with working `aria-labelledby`; project labels "The problem", "What was built"; running index "The problem"; links "Repo", "See it live"; axe 0 violations on `/`, `/projects`, `/projects/nailsbygabs`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: "What was built" becomes "What I built" (he typed "What I build"; read as "built", told him). [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro) label and [[slug].astro](src/pages/projects/[slug].astro) running index. Docs that describe the Markdown body as "what was built" (the field, not the label) are unchanged.
- Verified: built pages show "What I built" on `/projects` and `/projects/mixtwin` (label and index); `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: Home's "What I've built" becomes "Highlights" (it should read as a selection, not every project); on Projects the order is NailsByGabs, BingMCP, Personal Site, MixTwin.
- [index.astro](src/pages/index.astro): heading "Highlights", id `highlights`. Project `order` fields: nailsbygabs 1, bingmcp 2, personal-site 3, mixtwin 4. One `order` drives both pages, so Home's Highlights uses the same order (told Ross; a separate Home order would need its own field).
- Verified in headless Edge at 390px and 1440px: Home h2s "Highlights", "Tools I’ve used"; Home rows and `/projects` articles both NailsByGabs, BingMCP, Personal Site, MixTwin; axe 0 violations on `/` and `/projects`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: remove Personal Site from Home's Highlights. [personal-site.md](src/content/projects/personal-site.md) `featured: false`; it is still on `/projects` (third) and has its own page. Highlights now shows NailsByGabs, BingMCP, MixTwin.
- Verified in headless Edge at 390px and 1440px: Home rows NailsByGabs, BingMCP, MixTwin; `/projects` still lists all four; axe 0 violations on `/`; no overflow. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: in the photo on Home and Contact he is not centered; zoom in and crop so his shoulders sit evenly against the frame edges.
- Measured the 1254×1254 file: face centered (head midpoint about x 612–618), but the body is turned, so the shoulders (y 900–950) span about x 9–1140, midpoint 574; the left shoulder runs off the left edge. Hair top at y 39; pocket square starts at y 1125.
- Chose a 1120px square at x 14, y 0: each shoulder meets a frame edge, headroom unchanged, bottom just above the pocket square. Zoom 1254/1120 = 1.12. The face sits about 3.6% right of center as a result.
- [profile.yaml](src/content/profile.yaml) `photo.crop`, schema in [content.config.ts](src/content.config.ts), zoom in [Headshot.astro](src/components/Headshot.astro). The PNG is untouched.
- Verified in headless Edge at 390px and 1440px: on Home and Contact the image box is exactly frame × 1.12 and offset -14/1120 of the frame (phone 396px in a 358px frame, desktop Home 533px in 480, Contact 468px in 422); the browser loads the 480w (phone) and 720w (desktop) files; frame clips the rest; axe 0 violations on `/` and `/contact`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross: after the shoulder-centered crop, his head should be centered instead (move the photo slightly left). Measured the head's horizontal midpoint over rows y 120–600: face about 612, with hair about 623; centered the 1120px square on x 620: `crop.left` 14 → 60 in [profile.yaml](src/content/profile.yaml). The right shoulder now has a little gray beside it and the left shoulder runs off the edge.
- Verified in headless Edge at 390px and 1440px: image offset -60/1120 of the frame on Home and Contact (phone -19px, desktop Home -25px, Contact -22px), head visually centered; no overflow; axe 0 violations on `/` and `/contact`; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Decision (Ross): MixTwin comes off the site for now; it is far from polished. Kept, not deleted: [mixtwin.md](src/content/projects/mixtwin.md) stays with `hidden: true` and a comment, so it can return by flipping that flag once Ross has polished it and supplied the technical rewrite.
- New `hidden` field in [content.config.ts](src/content.config.ts) and [src/lib/projects.ts](src/lib/projects.ts) (`getProjects()`: non-hidden, sorted by order then title). [index.astro](src/pages/index.astro), [projects/index.astro](src/pages/projects/index.astro), and [[slug].astro](src/pages/projects/[slug].astro) use it, so MixTwin has no Home row, no `/projects` entry, and no page (`/projects/mixtwin` is 404, not in the sitemap). [src/content/README.md](src/content/README.md) documents the field.
- Side effects to know: Home's Highlights now shows only NailsByGabs and BingMCP (BingMCP is still a placeholder; Personal Site is unfeatured). The technical resume PDF still lists MixTwin; it is Ross's file and unchanged. Supabase and React stay in "Tools I've used" (NailsByGabs uses both).
- Verified in headless Edge at 390px and 1440px: Home rows NailsByGabs, BingMCP; `/projects` NailsByGabs, BingMCP, Personal Site; no "MixTwin" anywhere in `dist`; axe 0 violations on `/` and `/projects`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-03 — Claude (Opus 5.5)

- Ross added IdleShapes (repo `rchamp25/IdleShapes`, write-up at `C:\Users\rossa\IdleShapes-portfolio-context.md`, read in place) and asked for it in Projects and third in Highlights.
- New [src/content/projects/idleshapes.md](src/content/projects/idleshapes.md): summary, problem, body (endless seeded Voronoi levels, fixed-step physics on its own timer, aura lasers, Star Map, self-updating Electron installer and 12 releases, versioned saves, the v1.2.7 hardening numbers: 10 modules, strict mode, 38 tests, CI, npm audit 32 → 0), role "Solo Developer" (the write-up's wording; Ross's other projects say Full-Stack Developer), Feb 2026 to ongoing (the write-up says released and maintained), stack of 9, repo and `download` (latest release, checked: 200, v1.2.7). Stayed inside section 11's guardrails; the starter template and AI assistance are not mentioned, matching Ross's choice on Personal Site (the write-up only forbids claiming the opposite).
- `order`: IdleShapes 3, Personal Site 3 → 4, MixTwin 4 → 5. New `download` field ([content.config.ts](src/content.config.ts), [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro): "Download for Windows" between Repo and See it live). Plate is a screenshot placeholder (no screenshots exist yet).
- Not added to "Tools I've used" (Ross's list): Matter.js, Electron, Vite, Vitest, GitHub Actions. Asked Ross.
- Verified in headless Edge at 390px and 1440px: Home Highlights NailsByGabs, BingMCP, IdleShapes; `/projects` NailsByGabs, BingMCP, IdleShapes, Personal Site; IdleShapes page details, 7 bullets, Repo and Download for Windows open in new tabs, all sections reveal; axe 0 violations on `/`, `/projects`, `/projects/idleshapes`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross: build the yumyum.io section of the Projects page from `C:\Users\rossa\CS_Projects\yumyum.io\WRITEUP.md` (read in place); repo `rchamp25/yumyum.io`; no image yet.
- New [src/content/projects/yumyum-io.md](src/content/projects/yumyum-io.md) (page `/projects/yumyum-io`): summary, problem, intro, and 8 bullets (React plus canvas engine in refs, fixed-timestep loop fixing 2.4× speed on 144 Hz, six features lost in the single-player pivot restored and about 25 bugs fixed, save fixes, Supabase sign-in with row-level security or guest play, performance with 1,750 enemies, no paid server, 75 Playwright checks and PGlite trigger tests). Repo (200) and live site `https://yumyum-io.vercel.app` (200; the title links to it, plus See it live). Dates Nov 2025 to ongoing. Stack: TypeScript, React, Canvas 2D, Vite, Tailwind CSS, Supabase, PostgreSQL, Vercel, Playwright. Screenshot placeholder.
- Choices to confirm with Ross: role "Full-Stack Developer" (the write-up names none; it matches his other projects); not featured on Home (he asked for the Projects page only); order 4, ahead of Personal Site (5; MixTwin 6, still hidden). Left out: the AI Studio start (as on Personal Site and IdleShapes, with no "from scratch" claim), the old dev password, the known-limitations list.
- Verified in headless Edge at 390px and 1440px: `/projects` NailsByGabs, BingMCP, IdleShapes, yumyum.io, Personal Site; Home Highlights unchanged; yumyum.io page details, 8 bullets, links open in new tabs, all sections reveal; axe 0 violations on `/`, `/projects`, `/projects/yumyum-io`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross: yumyum.io stays off Highlights and keeps order 4; role stays Full-Stack Developer. Its problem is now his own wording, lightly edited: a prototype based on one of his favorite games, a multiplayer server tried and dropped because of the cost, and now playable from a link with no account, no paid server, and the same speed at any refresh rate (his "syncs across different refresh rates", phrased to match the fixed-timestep fix). [yumyum-io.md](src/content/projects/yumyum-io.md).
- Verified: built `/projects` and `/projects/yumyum-io` show the new text; `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross: in Tools I've used, change Git to GitHub. [tools.yaml](src/content/tools.yaml) entry `github` (name GitHub, order 12, where Git was); new [src/content/logos/github.svg](src/content/logos/github.svg), the official Invertocat mark in white (GitHub's own color is #181717, which would vanish on the ground); `git.svg` deleted. Source comment in tools.yaml updated.
- Verified in headless Edge at 390px and 1440px: 23 logos, none broken, GitHub 12th; hover still lifts and dims; axe 0 violations on `/`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross: remove the navigation on Experience so it matches the other pages. [experience.astro](src/pages/experience.astro) no longer passes `label` or `sections` to `Base` (the `sections` list is gone), so there is no margin label, running index, or progress track; the section ids stay. Project pages are now the only pages with a margin column.
- Ross also asked how to make `/projects` feel less like a wall of text; ideas given, nothing built yet.
- Verified in headless Edge at 390px and 1440px: Experience h1 at x 169 (desktop) and 16 (phone) like the other pages, no index links, rows 1088px wide on desktop, all sections reveal; axe 0 violations; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross wanted `/projects` to feel less like a block of text. From the ideas offered he chose: an overview at the top, facts first, and at most five bullets per project.
- [projects/index.astro](src/pages/projects/index.astro): "At a glance", a `nav` with a ruled list (name as a link to `#slug`, summary, start year), styled like Home's rows but with plain links (no hover rows on this page). Each `article` has `id={slug}`; the existing `scroll-padding-top` lands it under the sticky header (verified: 80px from the top).
- [ProjectBreakdown.astro](src/components/ProjectBreakdown.astro): role, dates, and stack moved from the bottom of the right column into a facts strip under the summary, with the links (Repo, Download for Windows, See it live, or "Repo (coming soon)") under them. The old details block is gone; commentary stays in the right column. [[slug].astro](src/pages/projects/[slug].astro): running index drops "Details".
- Bullets: NailsByGabs 7 → 5 (time-zone fix folded into Booking, Calendar sync into Owner tools), IdleShapes 7 → 5 (Auras with Star Map, auto-update with saves), yumyum.io 8 → 5 (React/canvas split into the performance bullet, the 75 Playwright checks into the restored-features bullet); Personal Site already had 5. No new claims. [src/content/README.md](src/content/README.md) now says at most five.
- Verified in headless Edge at 390px and 1440px: glance list of 5 with working anchors; facts strip directly under each summary (BingMCP, a placeholder, has none); 5 bullets each; no duplicate ids; all sections reveal; desktop page 6,515px; axe 0 violations on `/projects`, `/projects/nailsbygabs`, `/projects/yumyum-io`, `/projects/bingmcp`; no overflow; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-04 — Claude (Opus 5.5)

- Ross: on /projects, hovering a project in At a glance should bring up the orange accent under its name. [projects/index.astro](src/pages/projects/index.astro): each row is now a whole-row link (like Home's Highlights) and a 2px oxide line draws in under the name on hover, press, or keyboard focus, replacing the thin muted underline while it shows (same look as the permanent underline on each project name below). Recorded in DESIGN.md as the one hover on /projects.
- Verified in headless Edge at 1440px: at rest all bars `scale 0 1`; hovering row 2's summary text: its bar `scale 1`, underline transparent, other rows unchanged; back after leaving; keyboard focus on row 3 shows its bar; clicking row 4's summary jumps to `#yumyum-io` (80px from the top); reduced motion: bar shows at once (transition 0s). At 390px rows unchanged in layout, no overflow. axe 0 violations; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-13 — Claude (Opus 5.5)

- Session check (Ross asked how the site looks): `npm run check` 0/0/0, build makes 9 pages; sweep of all pages at 390px and 1440px found no overflow, broken images, stuck reveals, or exceptions, axe 0 violations; rosschamplin.com serves every page and matches commit `adeafb0`. Uncommitted then: the At a glance hover. No custom 404 page exists (`/projects/mixtwin` shows the default); suggested to Ross, not built.
- Ross supplied his bio. Grammar fixed ("interested", "cybersecurity", "who" pointing at the university, double space) and, at his choice, the repeats of the heading and role line trimmed while keeping cybersecurity: "Hey! I'm a sophomore studying computer science, with an interest in cybersecurity. I enjoy building solutions to everyday problems in ways that make sense for the people who use them. Outside of class, you can find me playing soccer, lifting, adventuring with friends, DJing, or gaming." In [profile.yaml](src/content/profile.yaml) with a source comment.
- Verified in headless Edge at 390px and 1440px: bio renders under the role line; desktop text column 480px tall beside the 480px photo; no overflow; axe 0 violations; no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.
- Scratchpad note: the session scratchpad was reset, so axe-core was reinstalled there (`scratchpad/axe`).

### 2026-10-13 — Claude (Opus 5.5)

- Ross: he is learning the basics of red teaming; add a "right now" line about maintaining NailsByGabs and learning red teaming. Added to the bio in [profile.yaml](src/content/profile.yaml), right after the cybersecurity sentence: "Right now I'm maintaining NailsByGabs and learning the basics of red teaming." (four sentences now). A `sed -i` briefly turned profile.yaml's CRLF into LF; restored to CRLF.
- Ross asked what to put in the personal note, feeling the bio already covers a lot; options given, nothing written yet.
- Verified in headless Edge at 390px and 1440px: bio renders, desktop text column fits beside the 480px photo, no overflow, axe 0 violations, no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-10-17 — Claude (Opus 5.5)

- Ross: the personal note is "Go Bills!". Set in [profile.yaml](src/content/profile.yaml) with a source comment (CRLF kept). It shows in the existing note style under the bio (muted, left hairline). Home's only remaining placeholder is the BingMCP row in Highlights.
- Verified in headless Edge at 390px and 1440px: note renders under the bio, desktop text column fits beside the 480px photo, no overflow, axe 0 violations, no exceptions. `npm run check` 0/0/0; `npm run build` succeeds. Nothing committed.

### 2026-11-16 — Claude (Opus 5.5)

- Ross: bring NailsByGabs up to date; it has changed since the 2026-10-03 write-up. Sources: its `docs/PROJECT_ARCHITECTURE.md` (reviewed 2026-10-27) and the repo's commits through 2026-11-03 (overhaul, new logo, loyalty, cuticle oil, Turnstile, visitor analytics, Thanksgiving theme).
- [nailsbygabs.md](src/content/projects/nailsbygabs.md): intro mentions the loyalty program, owner tools, and seasonal themes; the five bullets are now Booking (time zone, race-safe PostgreSQL functions, three-booking cap, members-only times), Owner tools (slots, loyalty, in-place editing of services, cuticle oil, and gallery, analytics, Google Calendar), Email (all Resend notices in theme colors, daily cron reminders), Security (row-level security, Turnstile, local attack script, GitHub Actions CI), Portfolio and themes (WebP pipeline 238 MB to 9.4 MB, metadata stripped, three color themes plus scheduled Halloween and Thanksgiving). Stack adds Cloudflare Turnstile and GitHub Actions. The 2026-10-03 exclusions still hold (no-payments reasoning, revenue figure, admin and email setup, town names). The time zone bug anecdote and chart details were dropped to keep five bullets.
- Plate: [nailsbygabs-logo.png](src/content/images/projects/nailsbygabs-logo.png) replaced, unedited, with the current logo (`public/branding/NailsByGabsLogo.png` in its repo, 1513×1001, opaque white ground; the frame stays `#ffffff`); alt text updated.
- Verified: `npm run check` 0/0/0; `npm run build` succeeds. Headless Edge at 1440px and in a 390px iframe (headless windows cannot go below about 500px, so a plain 390 window screenshot looks clipped): plate, stack, and bullets render, no overflow. Nothing committed.
- Flagged to Ross: `src/content/RossChamplin2026Resume.pdf` (general resume, home address) is still tracked, and the GitHub repo is now public. Waiting on his call. Next: Ross is refactoring the technical resume; he wants the site and resume kept in step (generated-from-content approach recommended, not chosen yet).

### 2026-11-16 — Claude (Opus 5.5), BingMCP

- Ross: BingMCP lives in HackBU-2026 (`github.com/mitoiscool/HackBU-2026`, public, a teammate's account; team commits luljaj 31, mitoiscool 9, Ross 1). His part: found and reverse-engineered every campus API with Chrome DevTools, helped scaffold the backend architecture, made the Baxter mascot images (with ChatGPT; the page says "created", no AI mention). Hackathon projects are a separate kind. Link the repo; no image.
- [content.config.ts](src/content.config.ts): `kind` adds `hackathon`; new optional `event` (where it was built), shown first in the facts strip as "Event" ([ProjectBreakdown.astro](src/components/ProjectBreakdown.astro)). `kind` itself is still not shown anywhere. `/projects` meta description now "School, personal, and hackathon projects". [src/content/README.md](src/content/README.md) documents both.
- [bingmcp.md](src/content/projects/bingmcp.md): real (`placeholder: false`), `kind: hackathon`, `event: HackBU 2026`, role "Campus API Research and Backend", Mar 2026, stack, repo, no `image` (no plate renders), still featured order 2. Body credits the team for the build and names Ross's part. Facts from the repo's READMEs and code (7 tools, 6 sources, 31 laundry rooms, cache TTLs, 15-minute events poller). No placement known.
- Verified: `npm run check` 0/0/0; build succeeds; `/projects/bingmcp` at 1440px and in a 390px iframe: Event, Role, Dates, Stack, Repo render, no plate, no overflow. Nothing committed.

### 2026-11-16 — Claude (Opus 5.5), technical resume

- Ross: replace the technical resume with the new PDF in Downloads. Copied `Ross-Champlin-Resume-Technical.pdf` (1 page, Word export, saved 10:54; its `.docx` sits beside it) over [public/Ross-Champlin-Resume.pdf](public/Ross-Champlin-Resume.pdf), same name, so the Experience button and Contact link are unchanged. Read in full first: town only (Webster, NY), phone, personal email, site, GitHub, LinkedIn; no street address. Lists NailsByGabs and BingMCP; MixTwin and the AP Water Quality project are gone.
- New on the resume, not yet on the site: Binghamton GPA (3.91 cumulative, 4.0 major), Intramural Sports Official at Binghamton Recreation (Sep 2026 to now), a merged NHS and Tri-M line, Best Buddies folded into Community Service, and a skills list. Coursework is on the resume; the site does not show courses (Decisions). Offered to Ross; not changed yet.

### 2026-11-16 — Claude (Opus 5.5), Experience from the new resume

- Ross: add the Binghamton GPA and the officiating job from the new technical resume to Experience; skip courses.
- [binghamton-university.md](src/content/experience/binghamton-university.md): `gpa: "3.91 cumulative, 4.0 major"` (shows "GPA 3.91 cumulative, 4.0 major" in the meta line).
- New role [intramural-sports-official.md](src/content/experience/intramural-sports-official.md): Intramural Sports Official, Binghamton Recreation, Sep 2026 to now, two bullets from the resume wording. Role orders: officiating 1, Junior Site Assistant 2, Summer Camp Counselor 3 (newest first).
- Not changed: the resume's merged NHS and Tri-M line and Best Buddies under Community Service (the site keeps them separate), and coursework (not shown, per Decisions).
- Verified: `npm run check` 0/0/0; build succeeds; `/experience` at 1440px and in a 390px iframe: GPA and the new role render, no overflow; `/Ross-Champlin-Resume.pdf` returns 200 at 169,730 bytes (the new file). Nothing committed.
- Ross confirmed Summer Camp Counselor ends Aug 2026 (the site is right). At his request the resume .docx in Downloads was edited ("June 2023 - Present" to "June 2023 - August 2026", the only change) and re-exported to PDF through Word; the new PDF replaced both the Downloads copy and [public/Ross-Champlin-Resume.pdf](public/Ross-Champlin-Resume.pdf). Still one page.
- Same way, at Ross's request: the camp bullet's "Lead engaging activities" became "Led" (past job). Re-exported through Word (one page) and copied to Downloads and `public/`.

### 2026-12-12 — Claude (Opus 5.5), orchestrator: tools and plates

- Fresh clone on a new device: `npm ci`, `npm run check` 0/0/0, build OK. The "gitignored" originals (`src/content/RossChamplin2026Resume.pdf`, two `BallTux*.JPEG`) are present because they are still tracked; flagged to Ross again (repo is public; resume has his home address).
- Ross: add Ollama, Cline, LM Studio Bionic, T3 Code, Docker to Home's "Tools I've used". Delegated to Codex. [tools.yaml](src/content/tools.yaml) is now 28 entries, renumbered: Docker after GitHub (13); Cline, T3 Code, Ollama, LM Studio Bionic after Claude Code (23–26). New SVGs in `src/content/logos/`: ollama (official repo `docs/ollama-logo.svg`, black recolored white), cline (cline.bot brand kit `BOT_DARK.svg`, white, unchanged), lm-studio-bionic (LM Studio's color icon SVG from lmstudio.ai brand assets; Bionic's own icon is only published as PNG), t3-code (pingdotgg/t3code `assets/prod/logo.svg`, unchanged, black tile with white T3), docker (docker.com brand `docker-mark-ether.svg`, the post-2026-rebrand mark, recolored to brand blue, see below). Sources added to the tools.yaml header.
- Ross: remove the screenshot/logo placeholder plates from IdleShapes, yumyum.io, and Personal Site. Delegated to Antigravity: the `image` blocks are deleted (CRLF kept), so no plate renders, like BingMCP. Only NailsByGabs has a plate; MixTwin (hidden) keeps its `image`.
- Verified by Claude: `npm run check` 0/0/0; build OK; no "placeholder" text in built Home or project pages; `/projects` and `/projects/idleshapes` at 1440px, tools block at 1440px and 390px: all 28 logos load and read on the dark ground, no overflow. Nothing committed.
- Ross chose: Docker in blue (the official new mark filled `#475BFF`, docker.com's `--color-primary`; Docker publishes the new mark only in black), and keep the LM Studio icon for LM Studio Bionic.

### 2026-12-12 — Claude (Opus 5.5), orchestrator: shorter project copy

- Ross: shorten and humanize the project descriptions; they can stay technical, a little less is fine. Delegated to Cursor (Claude Opus 5.5). NailsByGabs, BingMCP, IdleShapes, yumyum.io, Personal Site: `problem` cut to 1–2 conversational sentences; body is a 2–3 sentence first-person intro plus 4 bullets (was 5). Body words: NailsByGabs 296→193, BingMCP 321→202, IdleShapes 266→182, yumyum.io 272→186, Personal Site 203→152. Summaries and all other fields unchanged; MixTwin untouched.
- Cut or merged: NailsByGabs email bullet folded into Owner tools; BingMCP plug-in tools bullet; IdleShapes auras and Star Map bullet; yumyum.io 1,750-enemies performance bullet (the count stays in the intro); Personal Site Delivery bullet. yumyum.io's `problem` (Ross's own words) was shortened, not reworded in meaning.
- Reviewed by Claude: every claim traced to the previous text (no new facts); per-file guardrails held (BingMCP credits the team, IdleShapes/NailsByGabs exclusions, no AI credit). `npm run check` 0/0/0; build OK; Home at 1440px (reduced motion forced, since headless screenshots freeze the intro animation mid-way) and `/projects` in a 390px iframe: renders, no overflow. Nothing committed.
- Gotcha: headless Edge screenshots of Home taken without `--force-prefers-reduced-motion` show only the name and photo (the intro sequence has not run); that is not a bug.

### 2026-12-12 — Claude (Opus 5.5), orchestrator: resume and photos

- Ross approved the shorter project copy as is.
- Ross: fine with the general resume (`src/content/RossChamplin2026Resume.pdf`) staying tracked in the public repo, after being reminded it has his home address. Not linked from the site. Stop flagging it.
- Ross: does not want the BallTux photos in the repo. `git rm --cached src/content/BallTuxFull.JPEG src/content/BallTuxFullZoomedOut.JPEG` stages their removal (local files kept; `.gitignore` already lists them); Ross commits. They remain in git history unless it is rewritten.

### 2026-12-12 — Claude (Opus 5.5), dust stretched on mobile first load

- Ross: on phones the dust sometimes loads stretched and looks odd until touched or scrolled. Cause: [GraphiteDust.astro](src/components/GraphiteDust.astro) sized its bitmap once from the canvas box and re-measured only on window `resize`; a phone that settles the viewport after load leaves the bitmap shorter than the `100lvh` box, so CSS stretched each speck vertically until a scroll (address bar) fired `resize`.
- Fix: `ResizeObserver` on the canvas, `pageshow`, and `resize()` in `start()`; skip a 0×0 box; respread specks when the height jumps over 20%.
- Verified over the DevTools protocol in headless Edge at 390×844 (DPR 3, mobile): growing the canvas box to 1400px with no window resize left the old code's bitmap at 1266px (specks 1.66× tall) and the fixed code's at 2100px (1:1). Screenshots at 390 and 1440 look normal. `npm run check` 0/0/0; build OK. Not tested on a real phone. Nothing committed.
