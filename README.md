# Website Graphic Design & Structure Audit

A Claude Code / Agent SDK skill that takes **any website URL** and produces **one self-contained HTML reference document** capturing every page template, UI components, design tokens, copy bank, and a step-by-step rebuild checklist — all in a Notion-style accordion navigation.

Works on any vertical: car rental, hotel, SaaS landing, agency, restaurant, e-commerce, marketplace, portfolio — if it has a frontend, this skill audits it.

Built originally to clone `jocar.ge` for [Rich Cars Bangkok](https://rich-cars-bangkok.vercel.app), then reused as a pitch artifact for [Turbo Luxury Car Rental](https://turbolux-demo.vercel.app). Now open-sourced for any developer who needs to reverse-engineer a website's design and structure.

## What you get

For any URL you feed it, the skill produces:

- **`index.html`** — single self-contained HTML file (Tailwind CDN, dark theme, no build) with:
  - Sidebar TOC (sticky, organized by section group)
  - One section per unique page template (homepage, fleet, detail, booking, filters, FAQ, footer, modals, etc.)
  - **Notion-style accordion navigation** — only one section visible at a time, click TOC to switch, `←/→` keyboard nav, prev/next pager auto-injected
  - Full ASCII wireframes, copy bank, design tokens (real hex codes), 30-step rebuild checklist
- **`screenshots/`** — one full-page PNG per template captured via Playwright
- **A console summary** with paths, page count, top UX patterns, design tokens, and gaps flagged

[Live example output →](https://jocar-audit.vercel.app)

## Install

This skill is distributed via the [`skills`](https://www.npmjs.com/package/skills) CLI. Install it into your Claude Code / Copilot CLI / Codex / Cursor / Gemini agents in one command:

```bash
npx skills add https://github.com/nomad-lab-dev/claude-skills-rental-audit --skill website-design-structure-audit --yes --global
```

This installs the skill at `~/.agents/skills/website-design-structure-audit/` (universal — works across Claude Code, Codex, Cursor, Cline, Gemini CLI, OpenCode, Warp, and 30+ other AI agents).

## Use it

After installing, just ask your agent to audit any rental/hotel/marketplace site:

```
audit https://luxuria.com and save it to ~/Desktop/luxuria-audit/
```

The agent will:

1. Read this skill (auto-discovered via the `Skill` tool)
2. WebFetch the homepage to map internal links
3. Use Playwright to visit each unique URL, capture screenshots and rendered HTML
4. Inspect computed CSS for real design tokens
5. Compile everything into the HTML template (sidebar TOC, accordion nav, copy bank, rebuild checklist)
6. Save to `<output>/index.html` + `<output>/screenshots/`
7. Report back with a 400-word summary

## Requirements

The skill assumes the agent has access to:

- **`WebFetch`** (or equivalent) — for sitemap mapping and quick HTML reads
- **`playwright-skill`** OR **`chrome-devtools` MCP** — for rendered DOM + screenshots (most modern sites are SPAs)
- **`Read`/`Write`/`Bash`** — to compile and save the HTML output

If your agent doesn't have Playwright or Chrome DevTools tools, the skill will still produce a doc but the screenshots will be missing.

## What makes a good audit output

The skill enforces these quality bars in the prompt:

- ✅ Capture **every modal/sheet state**, not just routed pages (filter sheets, login modals, contact popups are easy to miss but critical)
- ✅ **Booking widget pixel-perfect** — every field, label, button, dropdown
- ✅ **Real hex codes** from inspected CSS, never invented values
- ✅ **Copy bank** — raw taglines and button labels you can clone
- ✅ **30-step rebuild checklist** so a developer can recreate the site sequentially
- ✅ **Flag what's missing** from the source — that's the opportunity for the new client

## Output structure

```
<output_dir>/
├── index.html             ← single self-contained file, Notion-mode nav
└── screenshots/
    ├── homepage.png
    ├── homepage-hero.png
    ├── vehicle-detail.png
    ├── booking-widget.png
    ├── filter-brands-open.png
    └── ...
```

## Tech under the hood

- **No build step** — Tailwind via CDN, Google Fonts via CDN
- **Vanilla JS accordion** — ~100 lines, no framework, works in any browser
- **Dark theme** with red `#de1f15` accent + gold `#c8a35a` (override per audit if you want)
- **Playfair Display** display serif + **Inter** body + **JetBrains Mono** for ASCII wireframes
- **Sidebar TOC** sticky, 256px wide, sections grouped by Overview / Pages / Appendix
- **Section pager** auto-injected (prev/next at the bottom of every section)
- **URL hash sync** — bookmarkable + shareable section links
- **Keyboard nav** — `←/→` arrows switch between sections

## Why this exists

Cloning a competitor's UX is the fastest way to ship a credible v1 for a new client. This skill turns "look at this site" into a portable HTML doc that captures everything visual, structural, and copy-related — in one file you can email to the client, store in a project, or come back to months later.

The Notion-mode navigation is the killer feature: instead of scrolling through a 1000-line dump, you read **one section at a time**, navigate via the sidebar, and the doc itself becomes a reading experience.

## License

MIT — use it, fork it, customise it for your own audit pipeline.

## Author

Built by [Nicolas Lucchetta](https://nicolas.nomad-lab.io) at [NomadLab](https://nomad-lab.io).
Part of a larger pipeline of [Claude Code skills](https://github.com/nomad-lab-dev) for solo founders building AI SaaS.

If this saves you a week of audit work, consider starring the repo or sending a thank-you on [LinkedIn](https://www.linkedin.com/in/nicolaslucchetta/).
