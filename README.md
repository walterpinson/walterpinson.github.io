# walterpinson.com — Static Site

A reimagined personal site for Walter Pinson. Static HTML/CSS, zero build step,
ready for direct GitHub Pages deployment.

## Stack

- Vanilla HTML5, CSS3, a few lines of JS for the mobile nav.
- Fonts loaded from Google Fonts (Fraunces, Inter, JetBrains Mono).
- No frameworks, no bundler, no Node dependency.
- Single-color theming via CSS custom properties — change one variable to retheme.

## Local preview

Just open `index.html` in a browser, or run any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

This site is intended to replace the existing content of
`walterpinson/walterpinson.github.io`. Two viable approaches:

### Option A — Clean replacement (recommended)

The cleanest path. Old Hexo post folders stay where they are so existing
permalinks (`/Bail-Ins-are-a-Thing/`, `/Movie-Review-Deep-Web/`, etc.) keep
working — the new site just doesn't link all of them prominently.

1. Clone the existing repo locally.
2. Replace these files at the root of the repo:
   - `index.html` (overwrite the old Hexo-generated one)
   - Add `404.html`
   - Replace `about/index.html`
   - Replace `cv/index.html`
   - Replace `css/` folder (or rename old to `css-legacy/`)
   - Replace `js/` folder (same approach)
   - Add `writing/` folder
   - Add `images/walter.jpg` (your portrait)
3. The existing `CNAME` should already contain `walterpinson.com`. If not, ours does.
4. Commit and push to `master` (the existing default).
5. Visit `https://walterpinson.com` — GitHub Pages serves it within ~1 minute.

### Option B — Fresh repo

If you'd rather start fully clean, create a new branch (`v2`) with these files,
test on a `*.github.io` subdomain, then promote to `master` when ready.

## File map

```
/
├── index.html              # Home — hero, featured article, tracks, selected writing
├── 404.html                # Custom not-found page
├── CNAME                   # Custom domain config
├── about/index.html        # About / bio
├── writing/index.html      # Writing index (current series + curated archive)
├── cv/index.html           # Full curriculum vitae
├── css/style.css           # Single stylesheet — design system + all components
├── js/site.js              # Mobile nav toggle
└── images/                 # Drop walter.jpg here for hero portrait
```

## Remaining items

The only remaining placeholder in the codebase:

1. **Favicon** — A `favicon.ico` reference exists in every page. The repo
   already has one from the old site that will work fine; if you want a fresh
   one, replace `favicon.ico` at the root.

### Already done

- ✅ Hero portrait — `images/walter.jpg` (green-screen removed, composited
  onto a site-matched dark background with subtle accent glow).
- ✅ Microsoft role — "Principal SWE Manager · Microsoft Cloud + AI" wired
  into hero, About, and CV pages.
- ✅ Gherkin article — Medium URL wired into homepage hero CTA, homepage
  featured card, and writing index featured card.
- ✅ Email — `walter@walterpinson.com` wired into footer of every page and
  About page contact line.

## Adding new articles to the Intent-Engineering series

In `writing/index.html`, find the section labeled
`<!-- ============ Featured series ============ -->`. Below the
existing flagship article, add additional cards using the existing `.card`
pattern. Or, when you have 3+ articles, replicate the `.featured` block for
each major piece.

## Customizing the accent color

Open `css/style.css`, find `--accent: #c2410c;` near the top. Change to your
preferred hex. Companion variables `--accent-hover`, `--accent-soft`, and
`--accent-glow` should be tuned together if you want a major shift.

Current palette:
- `--accent: #c2410c` — base burnt orange
- `--accent-hover: #ea580c` — slightly brighter for interactive states
- Both selected to hold up against `#0e0e10` near-black background.
