# AGENTS.md: srdphub.com

Instructions for coding agents working on this repository. `README.md` gives the
overview for people. This file has the rules. If the two disagree, this file is
correct; fix the README.

## What this is

The public website of SRDP Hub, the cooperative behind SRDP, at https://srdphub.com.

- **Plain static HTML, CSS and JavaScript.** There is no framework, no build step,
  no package manager and no generator. Do not add one: no npm, Tailwind, Jekyll
  config, bundler or CDN libraries.
- **Hosting:** GitHub Pages serves `main` from the repository root. **A push to
  `main` is live within about a minute.** The domains are in `CNAME`
  (`srdphub.com`, `www.srdphub.com`).
- **Shared repository:** it belongs to the `srdp-hub` organisation, not to a
  single partner.

## Files

| Path | Purpose |
|---|---|
| `index.html` | Home: hero, problem, what SRDP is, three steps, switchability, cases, partner band, CTA |
| `cases.html` | Client cases (SEIN `#sein`, Intrakoop `#intrakoop`) |
| `partners.html` | Cooperative model, partner profiles, "Same direction" (Rijks ICT Gilde, Mozilla) |
| `contact.html` | For organisations: the main CTA target ("Praat met een partner") |
| `join.html` | For professionals (`#consultant`) and MSPs (`#msp`) |
| `404.html` | Not-found page. Uses root-absolute paths (`/assets/...`) because it is served from any URL; keep it that way |
| `assets/tokens.css` | Design tokens: the single source of truth for colours, fonts, radii, shadows |
| `assets/site.css` | Shared styles. Page-specific styles live in a `<style>` block in that page's `<head>` |
| `assets/site.js` | Language toggle, mobile menu, form fallback. No dependencies |
| `assets/partners/` | Partner logos (SVG preferred, PNG accepted) |
| `assets/logo/`, `assets/mozilla/` | SRDP Hub logos and Mozilla brand motifs |
| `sitemap.xml`, `robots.txt`, `llms.txt` | Crawler and AI-engine files |
| `_archive/` | Unpublished pages (see below) |

## Preview and checks

Serve the repository root with any static server, for example:

```bash
python3 -m http.server 8766 --bind 127.0.0.1   # then open http://localhost:8766
```

From the SRDP workspace (`srdp-werkplek`), `./srdp website` does the same, and
`./srdp website check` checks every external link.

There are no tests. Before you finish:

- Check that the HTML is well formed (every tag closed) and that each
  `application/ld+json` block parses as JSON.
- Look at the page in **both languages** and at a **mobile width** (the main
  breakpoint is `max-width: 920px`).

## Two languages on every page

Dutch is the default and English sits behind the NL/EN toggle. Both languages are
in the HTML, and CSS hides the inactive one
(`html[data-lang="nl"] [lang="en"] { display: none }`).

- Every visible text exists twice: inline as
  `<span lang="nl">…</span><span lang="en">…</span>`, or as two sibling block
  elements (`<h2 lang="nl">` followed by `<h2 lang="en">`). NL comes first.
- **When you change one language, change the other.** Leave text without `lang`
  only if it is identical in both languages (for example a product name or "Training").
- The small inline script at the top of each `<head>` sets the language before
  first paint. Keep it as the first `<script>`.

## Per page

- Each page has its own `<title>`, meta description, canonical URL, Open Graph
  tags and JSON-LD. Update them when the content they describe changes.
- The navigation exists twice on every page: `.nav-links` (desktop) and
  `.nav-menu` (mobile). The footer is copied into every page as well. A change to
  the nav or footer must be made on **all** pages, including `404.html` where it
  has one.
- New or renamed page: add it to `sitemap.xml` and `llms.txt`, to both navs and to
  the footer where appropriate.
- `site.css` is loaded as `assets/site.css?v=3`. After a change to `site.css`,
  raise the number on every page so visitors don't get a cached stylesheet.

## Brand (identity v1.0)

- **Fonts:** Mozilla Headline (headings), Mozilla Text (body), JetBrains Mono
  (labels). Loaded from Google Fonts.
- **Colours:** ink `#161616` on paper `#FBFAF6`. Cyan `#7DEDF6` is the only
  accent and is used for surfaces only. For coloured text use deep blue `#006BD4`.
  Use one accent at a time.
- **Style:** 2px ink borders, tight radii, hard offset shadows (`8px 8px 0` cyan),
  marker highlight `.mark`, Mozilla motifs as CSS masks. No gradients, no glows.
- Use the variables from `tokens.css`. Don't hard-code new colours or sizes.
- **Logo:** branching-nodes icon with a Mozilla Headline wordmark. On cyan
  backgrounds use the all-ink icon. Never set extra text against the lockup.
- **Every footer credits the Mozilla Foundation.** Don't remove it.

## Content rules

- **Partners:**
  - The founding partners are always listed alphabetically: Factful, @kapitan,
    KundoLabs, Timformatie.
  - Partners who joined later get their own block below them on
    `partners.html`, also alphabetical: Datap, datavloot.
  - The order on the home page's partner band is: founding partners, Yannick
    Vinkesteijn, then the later partners.
- **Rijks ICT Gilde** is a kindred mission ("Same direction"). Never call it a
  partner or a partnership.
- **GitHub links** point to the organisation https://github.com/srdp-hub or to one
  of its public repositories (such as https://github.com/srdp-hub/srdp). Never link
  to Timformatie repositories: they are private, so visitors get a 404.
- **Facts about a partner or client** (profiles, cases, logos, quotes) need that
  partner's or client's sign-off. Write a draft and ask; don't invent claims,
  client names or figures.
- The general contact address is `hello@srdphub.com`.

## Adding or changing a partner

A partner appears in four places. Keep them consistent:

1. `partners.html`: a `.partner-row` in the right block (logo or `.wordmark`, one
   NL and one EN paragraph, two or three `.tag`s, the link to their website).
   Also update the names in the meta description and in `og:description`.
2. `index.html`: a `.partner-tile` in the partner band, and an entry in the
   JSON-LD `member` list.
3. `llms.txt`: the partner list in "Key facts".
4. `assets/partners/`: the logo file, if there is one. Without a logo, use
   `<span class="wordmark">Name</span>`, written the way the partner writes its
   own name.

The profile text follows the existing pattern: a noun phrase about the expertise,
then a sentence starting with a verb ("Bouwt…", "Helpt…") about what the partner
brings to the cooperative.

## Forms

`contact.html` and `join.html` post to Formspree (form ID `xpqeozlb`). Each form
has a hidden `audience` field (`client`, `consultant`, `msp`) that is used to filter
submissions. Don't change the ID or the `audience` values without agreement.

## `_archive/` and Jekyll

GitHub Pages runs Jekyll over the repository. Jekyll skips folders whose names
start with `_`, so `_archive/` (for example the DHD PLUGIN case) is **not
published**. **Never add a `.nojekyll` file**: that would put `_archive/` online.

## Working in git

- **Partners, cases or positioning:** anything that affects the partners goes
  through a branch and a pull request, so the other partners can review it.
- **Small fixes:** a typo fix may go straight to `main`.
- **Commit messages:** in English, short and in the imperative ("Add Datap and
  datavloot as partners").
- **Never commit:** `.DS_Store` files (they are in `.gitignore`), secrets, or local
  tooling.
- The repository `srdp-hub/srdphub.com` is archived. Don't work there.
