# AGENTS.md: Holden Flett’s personal site

## What this is

A small static personal homepage for **Holden Flett**: a human-readable alternative to LinkedIn, not a second polished resume. Primary audience: people who already know him or find the link (employers included), plus later readers of his writing. LinkedIn stays the formal credential surface; this site should sound like Holden.

## Voice and tone

- Specific, slightly conversational, a little dry. Explain like a person, not a brand.
- Prefer concrete decisions and honest limits over “passionate / driven / results-oriented” filler.
- Don’t invent facts, employers, dates, metrics, or achievements. If unknown, mark `TODO` and ask.
- Never publish private info (home address, phone, passwords, payment details). No trackers.
- **No em dashes (—)** in site copy. Use commas, colons, semicolons, or parentheses instead.
- Say **cycling**, not “riding.”
- Holden is a **fourth-year** undergrad (class of 2027), not third-year.
- Working-style line that’s OK to use: digs into the representation before tuning; won’t oversell a thin result. Do **not** joke about lateness on the site.
- Human bits that matter: endurance sports (run/cycle; Strava currently stale due to injury), coaches running twice a week, board/card games, avid MTG (Limited + EDH), thinks about how the anthropological world works, loves a good Socratic debate, always down for music discourse (AOTY).

## Vibe / design

Gwern-inspired: monochrome, Source Serif 4 + Source Sans 3, justified body on wide screens, drop cap on the lede, quiet nav, paper-like background, sensible `prefers-color-scheme` dark mode. No framework, no build step, no card grids, no purple gradients, no stock “AI portfolio” look. Keep it readable and a bit essay-like.

## File structure

```
index.html          Home
style.css           Shared styles
writing/index.html  Writing index (coming soon for now)
writing/_template.html   Copy this for a new post
images/             Figures (e.g. hearts-nn-pipeline.png)
AGENTS.md           This file
CLAUDE.md           Pointer to this file
RESUME.md           How to add a public resume PDF later
CNAME               Custom domain (added when domain is set)
```

Local-only / do not deploy casually: `HoldenFlettResume.pdf` (remove before or when going public unless Holden asks to publish a resume).

## How pages link

Home → Writing via `writing/`. Writing → Home via `../`. Shared CSS at repo-root `style.css` (from writing pages: `../style.css`).

## Adding a Writing post

1. Copy `writing/_template.html` to `writing/your-slug.html`.
2. Fill title, description, date, and body. Keep the voice rules above.
3. Add a list item on `writing/index.html` linking to `your-slug.html` (replace the “Coming soon” placeholder when the first real post lands).
4. Optionally mention the post on the home Writing section.
5. Confirm with Holden before committing/pushing.

## Deployment

- Host: **GitHub Pages** from the `main` branch, site root (`/`). Repo: `two-twentyseven/two-twentyseven.github.io`.
- A push to `main` updates the live site within a minute or two.
- Free URL: `https://two-twentyseven.github.io/`
- Custom domain: later via Cloudflare Registrar + DNS pointing at GitHub Pages. When known, put the apex domain in `CNAME` and document DNS here.
- `.gitignore` excludes PDFs (resume stays local). `.nojekyll` tells GitHub not to run Jekyll on the static HTML.

## Rules for agents

1. Plain HTML + CSS only unless Holden asks for a framework or build step. Minimal JS only if clearly worth it.
2. Never invent facts about Holden.
3. Never publish private info.
4. Keep the site accessible and mobile-friendly (semantic HTML, alt text, contrast, keyboard focus).
5. **Confirm with Holden before pushing**, creating remotes, or changing GitHub/DNS settings.
6. This is the human site. If a change would make the page read like LinkedIn again (dense achievement bullets, “seeking opportunities” hero, skill tag clouds), don’t.

## Contact (public)

Order on the page (most → least “professional”), each with a why-blurb:

1. Email (`twoorthreewords@gmail.com`): professional contact
2. LinkedIn: polished work history
3. GitHub (`two-twentyseven`): unfiltered project repos
4. Discord (`.hol`): direct chat
5. Strava: running/cycling; note injury / not posting lately
6. Album of the Year (`westsidematcha`): in-progress music log; open to discourse

Collaborative projects (separate section from solo work): Your City in 2080, power outage analysis.

No resume PDF on the site unless Holden asks (see `RESUME.md`).
