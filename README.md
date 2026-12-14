# srdphub.com

The website of SRDP Hub, the cooperative behind SRDP: https://srdphub.com.

It is plain static HTML, CSS and JavaScript, with no framework and no build step.
GitHub Pages serves `main` from the repository root, so **a push to `main` is live
within about a minute**. `CNAME` points the site at `srdphub.com` and
`www.srdphub.com`, and GitHub renews the HTTPS certificate automatically.

Rules for editing, for people and coding agents alike, are in
[`AGENTS.md`](AGENTS.md).

## Preview

```bash
python3 -m http.server 8766 --bind 127.0.0.1   # open http://localhost:8766
```

## Making changes

- **Partners, cases or positioning:** anything that affects the partners goes
  through a branch and a pull request, so the other partners can review it.
- **Small fixes:** a typo fix may go straight to `main`.
- **Both languages:** every page contains Dutch and English. Change both.

The old repository `srdp-hub/srdphub.com` is archived.

## What's here

| File | Purpose |
|---|---|
| `index.html` | Home: hero, problem, what SRDP is, three steps, switchability, cases, partner band, CTA |
| `cases.html` | SEIN (`#sein`) and Intrakoop (`#intrakoop`). The DHD PLUGIN case is archived in `_archive/dhd-plugin-case.html` |
| `partners.html` | Cooperative model, the founding partners, the partners who joined later, and "Same direction" (Rijks ICT Gilde, Mozilla) |
| `contact.html` | For organisations: the main CTA target ("Praat met een partner"), one form and what happens next |
| `join.html` | For professionals (`#consultant`) and MSPs (`#msp`), two forms |
| `404.html` | Not-found page, which GitHub Pages picks up automatically |
| `assets/` | `tokens.css` (design tokens v1.0), `site.css`, `site.js`, logos, partner logos, Mozilla motifs, favicon, og-image |
| `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt` | Domain and crawler/AI-engine files |
| `_archive/` | Not published: Jekyll skips folders starting with `_`. **Never add `.nojekyll`**, or `_archive/` goes online |

## Forms

The forms post to Formspree (form ID `xpqeozlb`). Each form sends a hidden
`audience` field (`client`, `consultant`, `msp`) so submissions can be filtered.

## SEO and AI engines

- Both languages are in every page's HTML (Dutch by default, English through the
  toggle, which is remembered in `localStorage`), so crawlers and AI engines see both.
- Each page has its own `<title>`, meta description, canonical URL, Open Graph tags
  and `og-image.png`.
- JSON-LD: Organization and WebSite (home), ContactPage, AboutPage, CollectionPage.
- `llms.txt` gives AI engines a summary they can cite. `sitemap.xml` and
  `robots.txt` are for crawlers.
- If real `/en/` routes are ever wanted for SEO, generate them from these pages and
  add `hreflang` links, but keep the toggle.

## Brand (identity v1.0)

- **Fonts:** Mozilla Headline (display), Mozilla Text (body), JetBrains Mono (labels).
- **Colours:** ink `#161616` on paper `#FBFAF6`. Cyan `#7DEDF6` is the accent, used
  on surfaces only. For coloured text use deep blue `#006BD4`. Use one accent at a time.
- **Style:** hard offset shadows (`8px 8px 0` cyan), 2px ink borders, tight radii,
  marker highlights (`.mark`), Mozilla motifs as CSS masks. No gradients or glows.
- **Logo:** branching-nodes icon with a Mozilla Headline wordmark. On cyan
  backgrounds use the all-ink icon. Never set extra text against the lockup.
- **Rijks ICT Gilde** is always a kindred mission, never a partnership.
- **Mozilla Foundation:** keep the credit in the footer of every page.
- **Partner order:**
  - The founding partners are always alphabetical: Factful, @kapitan, KundoLabs,
    Timformatie.
  - The partners who joined later have their own block, also alphabetical:
    Datap, datavloot.

## Open items

- **Partner logos:** @kapitan, Datap and datavloot have no logo yet and are shown as
  wordmarks. Put the files in `assets/partners/` (SVG preferred) and swap them in on
  `partners.html` and `index.html`.
- **Fonts:** they load from the Google Fonts CDN. The brand guideline says to
  self-host them (all OFL): download Mozilla Headline, Mozilla Text and JetBrains
  Mono into `assets/fonts/` and replace the `<link>` tags.
