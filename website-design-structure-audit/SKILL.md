---
name: website-design-structure-audit
description: Use when the user asks to audit, snapshot, document, or reverse-engineer the graphic design, UX structure, or visual identity of ANY website — car rental, hotel, marketplace, SaaS, agency, restaurant, e-commerce, portfolio, etc. Crawls every unique page template via Playwright, captures screenshots, and compiles a single self-contained HTML reference document with sidebar TOC, Notion-style accordion navigation, design tokens, UX patterns, copy bank, and a rebuild checklist. Output is a portable .html file that can be sent to clients as a pitch artifact or stored as a reference template for replication.
---

# Audit any website's graphic design & structure into a single HTML reference doc

You are auditing a third-party website to produce **one self-contained HTML document** that captures the full UX, structure, and design tokens — so the experience can be cloned page-for-page on a new client site later.

## Inputs

- **`<TARGET_URL>`** (required) — the homepage URL of the site to audit. Examples: `https://jocar.ge`, `https://turboluxurycarrental.com`, `https://richcarsthailand.com`, `https://luxuria.com`
- **`<OUTPUT_DIR>`** (optional) — where to save the doc. Defaults to `~/Desktop/site-audits/<domain>/`
- **`<CLIENT_NAME>`** (optional) — for branding the doc header (e.g., "Rich Cars Bangkok · Reference library")

## What to produce

1. **One HTML file** at `<OUTPUT_DIR>/index.html`, fully self-contained:
   - Tailwind via CDN (no build)
   - Google Fonts (Inter + Playfair Display + JetBrains Mono)
   - Dark theme by default (`#0b0d10` bg, accent `#de1f15` red, gold `#c8a35a`)
   - Left **sidebar TOC** (sticky, 256px wide, organized by section group)
   - Main content area (max-width 1024px) with one `<section>` per page template
   - Notion-style accordion JS at the bottom: ONE section visible at a time, prev/next pager auto-injected, keyboard `←/→` nav, URL hash sync
2. **A `screenshots/` subfolder** alongside the HTML, with one PNG per page captured via Playwright (full-page where possible)
3. **A console summary** under 400 words: paths, page count, screenshot count, top UX patterns, design tokens, gaps flagged

## How to crawl

1. **Start with `WebFetch <TARGET_URL>/`** to map internal links from the homepage HTML or `/sitemap.xml` if present.
2. **Most modern sites are SPAs** (React/Vue/Next) — `WebFetch` may only return schema markup. **Use the playwright-skill or chrome-devtools MCP** to load each page in a real browser, take a full-page screenshot, and capture the rendered HTML for analysis.
3. **Save screenshots** to `<OUTPUT_DIR>/screenshots/<page-slug>.png` (use a kebab-case slug from the URL path).
4. **Find and document EVERY unique template, including modal/sheet states**:
   - Homepage / landing
   - Fleet or product listing page
   - Individual product detail page (the booking flow)
   - About / story
   - Contact
   - Pricing / packages (if separate)
   - FAQ
   - Auth (login, signup, account) — if present
   - Search / filter results
   - Filter sheets / modals (if filters open in an overlay)
   - Booking widget on product pages — every field, label, button
   - Footer

## What to capture per template

For each template, document:

1. **URL + page title**
2. **Hero section** — image, headline, CTA, layout
3. **Layout structure** — labeled wireframe in ASCII art or HTML divs showing the regions
4. **Sections in order** — content type (e.g., "fleet grid 4 cols", "testimonials carousel 3 visible")
5. **The booking widget** (if applicable) — every field, dropdown, button, label
6. **Color tokens / fonts** — hex codes from inspecting the rendered CSS
7. **Copy bank** — exact taglines, button labels, microcopy
8. **Distinct UX patterns** worth replicating

## HTML doc structure (template)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>[domain] — UX & Structure Audit ([client name])</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
  <script>
    tailwind.config = { theme: { extend: {
      colors: { bg:'#0b0d10', bg2:'#12151a', panel:'#171a20', line:'#23262d',
                ink:'#f1f2f4', dim:'#8f96a3', red:'#b0140c', red2:'#de1f15', gold:'#c8a35a' },
      fontFamily: { serif:['"Playfair Display"','Georgia','serif'],
                    sans:['Inter','system-ui','sans-serif'],
                    mono:['"JetBrains Mono"','monospace'] }
    }}}
  </script>
  <style>
    /* Base styles, .wire, .chip, .card, .toc, etc. — see reference doc */
  </style>
</head>
<body class="min-h-screen">
<div class="flex">
  <!-- Sidebar TOC (sticky 256px) -->
  <aside class="hidden lg:block w-64 shrink-0 sticky top-0 h-screen overflow-y-auto border-r border-line bg-bg2/50 backdrop-blur">
    <div class="p-5 border-b border-line">
      <p class="text-[10px] font-semibold tracking-[.18em] uppercase text-gold mb-1">Reference Doc</p>
      <p class="serif text-xl text-ink leading-tight">[domain]<br/><span class="text-dim text-base">UX audit</span></p>
    </div>
    <nav class="toc py-2">
      <h4>Overview</h4>
      <a href="#summary">Executive summary</a>
      <a href="#inventory">Page inventory</a>
      <a href="#tokens">Design tokens</a>
      <a href="#patterns">UX patterns to replicate</a>

      <h4>Pages</h4>
      <a href="#homepage">1. Homepage</a>
      <!-- ...one entry per template... -->

      <h4>Appendix</h4>
      <a href="#copy">Raw copy bank</a>
      <a href="#rebuild">Rebuild checklist</a>
    </nav>
  </aside>

  <!-- Main content -->
  <main class="flex-1 max-w-5xl mx-auto px-6 md:px-12 py-12 space-y-20">
    <header class="border-b border-line pb-10"> [doc header] </header>
    <section id="summary" class="sec"> [executive summary] </section>
    <section id="inventory" class="sec"> [page inventory] </section>
    <section id="tokens" class="sec"> [design tokens with .swatch divs] </section>
    <section id="patterns" class="sec"> [top UX patterns] </section>
    <section id="homepage" class="sec space-y-6">
      <h4 class="lbl">01 · Page</h4>
      <h2 class="hdr">Homepage</h2>
      <img src="screenshots/homepage.png" class="shot" />
      <div> [layout wireframe in <pre class="wire">] </div>
      <div> [section breakdown] </div>
      <div> [copy bank] </div>
    </section>
    <!-- ...one section per template... -->
    <section id="copy" class="sec"> [raw copy appendix] </section>
    <section id="rebuild" class="sec"> [step-by-step rebuild checklist] </section>
  </main>
</div>

<!-- ════════════════════════════════════════════════════════════════
     NOTION-MODE: only one section visible at a time, TOC drives nav
     ════════════════════════════════════════════════════════════════ -->
<style>
  body.notion-mode main > section.sec { display: none; }
  body.notion-mode main > section.sec.is-active { display: block;
    animation: fadeSlide 320ms cubic-bezier(0.22, 1, 0.36, 1); }
  body.notion-mode main > header,
  body.notion-mode main > footer { display: block; }
  @keyframes fadeSlide { from { opacity:0; transform:translateY(8px); }
                          to { opacity:1; transform:translateY(0); } }
  .toc a.is-active { color:#f1f2f4; border-color:#de1f15;
    background:rgba(222,31,21,0.08); font-weight:500; }
  .section-pager { margin-top:4rem; padding-top:2rem; border-top:1px solid #23262d;
    display:flex; justify-content:space-between; gap:1rem; }
  .section-pager a, .section-pager span.spacer { flex:1; max-width:50%; }
  .section-pager a { display:block; padding:1rem 1.25rem; border:1px solid #23262d;
    border-radius:10px; color:#cfd3db; text-decoration:none; background:#12151a;
    transition:all 200ms cubic-bezier(0.22, 1, 0.36, 1); }
  .section-pager a:hover { border-color:#de1f15; color:#f1f2f4; transform:translateY(-1px); }
  .section-pager .pager-label { display:block; font-size:10px; text-transform:uppercase;
    letter-spacing:.18em; color:#8f96a3; margin-bottom:.35rem; }
  .section-pager .pager-title { font-family:'Playfair Display',Georgia,serif; font-size:1.05rem; }
  .section-pager .next { text-align:right; }
</style>
<script>
  (function(){
    const body = document.body;
    body.classList.add('notion-mode');
    const sections = Array.from(document.querySelectorAll('main > section.sec'));
    const tocLinks = Array.from(document.querySelectorAll('.toc a[href^="#"]'));
    const sectionMeta = sections.map((sec, i) => {
      const tocLink = tocLinks.find(a => a.getAttribute('href') === '#' + sec.id);
      return { id: sec.id, title: tocLink ? tocLink.textContent.trim() : sec.id, index: i, el: sec };
    });
    sectionMeta.forEach((meta, i) => {
      const prev = sectionMeta[i - 1], next = sectionMeta[i + 1];
      const pager = document.createElement('div');
      pager.className = 'section-pager';
      pager.innerHTML =
        (prev ? `<a href="#${prev.id}" data-pager><span class="pager-label">← Previous</span><span class="pager-title">${prev.title}</span></a>` : `<span class="spacer"></span>`) +
        (next ? `<a href="#${next.id}" class="next" data-pager><span class="pager-label">Next →</span><span class="pager-title">${next.title}</span></a>` : `<span class="spacer"></span>`);
      meta.el.appendChild(pager);
    });
    function showSection(id) {
      let target = sections.find(s => s.id === id) || sections[0];
      sections.forEach(s => s.classList.toggle('is-active', s === target));
      tocLinks.forEach(a => a.classList.toggle('is-active', a.getAttribute('href') === '#' + target.id));
      window.scrollTo({ top: 0, behavior: 'instant' });
    }
    const initialId = location.hash.replace('#', '') || sections[0]?.id;
    if (initialId) showSection(initialId);
    tocLinks.forEach(a => a.addEventListener('click', e => {
      e.preventDefault();
      const id = a.getAttribute('href').slice(1);
      history.pushState(null, '', '#' + id);
      showSection(id);
    }));
    document.addEventListener('click', e => {
      const link = e.target.closest('[data-pager]');
      if (!link) return;
      e.preventDefault();
      const id = link.getAttribute('href').slice(1);
      history.pushState(null, '', '#' + id);
      showSection(id);
    });
    window.addEventListener('hashchange', () => {
      const id = location.hash.replace('#', '') || sections[0]?.id;
      if (id) showSection(id);
    });
    document.addEventListener('keydown', e => {
      if (e.target.matches('input, textarea, [contenteditable]')) return;
      const currentId = sections.find(s => s.classList.contains('is-active'))?.id;
      const idx = sectionMeta.findIndex(m => m.id === currentId);
      if (e.key === 'ArrowRight' && idx < sectionMeta.length - 1) {
        const next = sectionMeta[idx + 1];
        history.pushState(null, '', '#' + next.id);
        showSection(next.id);
      } else if (e.key === 'ArrowLeft' && idx > 0) {
        const prev = sectionMeta[idx - 1];
        history.pushState(null, '', '#' + prev.id);
        showSection(prev.id);
      }
    });
  })();
</script>
</body>
</html>
```

## Required CSS classes (use as-is from the template above)

- `.wire` — JetBrains Mono code block for ASCII wireframes (`<pre class="wire">`)
- `.chip` / `.chip.red` / `.chip.gold` — pill badges for tags
- `.card` — bordered panel
- `.shot` — bordered screenshot wrapper
- `.toc a` — sidebar nav links with active state
- `.kv` — key-value definition list grid
- `.swatch` — color token chip with `.box` square
- `.quote` — pull-quote with red left border
- `h4.lbl` — uppercase tracked label (gold)
- `h2.hdr` — Playfair Display section heading
- `code.inline` — inline code badge

## Workflow steps

1. **Receive `<TARGET_URL>`** from the user.
2. **WebFetch the homepage** to get internal links (look for `<a href>` and `/sitemap.xml`).
3. **Use playwright-skill or chrome-devtools** to visit each unique URL, take a full-page screenshot, capture rendered HTML.
4. **Inspect computed CSS** for design tokens (background, primary, font-family, radius, max-width).
5. **Compile** all findings into the HTML template structure above. Save to `<OUTPUT_DIR>/index.html`.
6. **Save screenshots** to `<OUTPUT_DIR>/screenshots/`.
7. **Verify** the HTML opens and the Notion-mode JS works (use `open <output>` or `curl` to spot-check).
8. **Report** to the user under 400 words: paths, page count, screenshot count, top patterns, design tokens, gaps.

## Quality bar

- **Be exhaustive on the booking widget** if the site has one. That's the most valuable section to capture pixel-perfect.
- **Always document modal/sheet states** that aren't real routes (filter sheets, login modals, contact popups). These are easy to miss but critical.
- **Always include a copy bank section** at the end with raw taglines, button labels, FAQ questions — these are the highest-leverage content to clone.
- **Always include a 30-step rebuild checklist** so a developer can follow it sequentially to recreate the site in a new project.
- **Flag what's MISSING** from the source site too — that's the opportunity for the new client (e.g., "no contact form, no newsletter, no legal pages").
- **Use real hex codes** from inspected CSS, not invented values.

## Anti-patterns

- ❌ Do NOT skip pages because they look similar — modal states count as templates
- ❌ Do NOT invent design tokens — inspect the actual rendered CSS
- ❌ Do NOT use Markdown for the output — it must be a self-contained HTML file with the Notion-mode JS embedded
- ❌ Do NOT skip the screenshot step — visual reference is what makes the doc useful
- ❌ Do NOT leak French/template default copy ("Exclusif", "Lorem ipsum") if you spot it on the source — flag it explicitly so the new client doesn't inherit the bug

## Example invocation

> User: "audit https://luxuria.com and put it in ~/Desktop/luxuria-audit/"
>
> You: read this skill, then:
> 1. WebFetch the homepage
> 2. Use playwright to visit each unique route and capture screenshots
> 3. Inspect tokens
> 4. Compile the HTML using the template structure above
> 5. Save to `~/Desktop/luxuria-audit/index.html` + `~/Desktop/luxuria-audit/screenshots/`
> 6. Report back with paths and a 400-word summary

## Why this skill exists

Cloning a competitor's UX is the fastest way to ship a credible v1 for a new client. This skill turns "look at this site" into "here's a portable HTML doc with every section, every label, every screenshot, in one file you can email to the client and reference forever." The Notion-mode navigation makes the doc itself a reading experience — one section at a time, sidebar TOC, prev/next pager, keyboard arrows.

Built originally for jocar.ge → richcarsthailand.com → turboluxurycarrental.com pipeline. Now reusable for any rental, hotel, marketplace, or e-commerce audit.
