---
name: publish-news
description: Publish or refresh any news page on the project-openan.github.io website in the unified "paper & ink" news style — hero with tilted cover collage and star seal, white section cards, optional closing ink band — plus the synced news.html list card, local preview and DCO sign-off commit. Use when the user asks to publish a news item, announcement, release note, event recap or keynote, or to restyle an existing news page to the current template. For "organization joins OpenAN" announcements use member-join/publish-news instead.
---

# OpenAN News Pages

Publish a news item for the project-openan.github.io site using the unified
news style. The base file is `news/template.html`; the look comes from
`news/styles.css` (structure) plus `news/theme-paper.css` (paper & ink theme).

## Inputs to collect first

- Headline, date (used in the filename `news/YYYY-MM-DD-<slug>.html` and the subtitle) and author (default "by OpenAN").
- The source text (press release, docx, mail). **Never rewrite supplied copy** unless the user asks; structure it into sections, keep wording, numbers and punctuation.
- Category: `release` / `announcement` / `event` / `community` (plain "News" if none apply), and 2–3 tags.
- Cover photo: check `src/images/news/covers/` first. If the user supplies a document, extract its image (docx → `word/media/imageN.jpeg`) and copy it to `src/images/news/covers/<slug>.jpg`. Extra in-article photos go to `src/images/news/contents/` (parallel to covers/, see ADR-016).

## Page structure

Base the file on `news/template.html` and fill the five `TODO(n/5)` markers.

1. `<head>` — title `News — <headline> | OpenAN`, one-sentence meta description, Google Fonts link (Bricolage Grotesque + Geist + Geist Mono + Instrument Sans), then `../components/navbar.css`, `styles.css`, `theme-paper.css` in that order.
2. Navbar placeholder `<div id="navbar" data-active="news">` plus the inline `<svg>` star sprite — copy both verbatim, never hand-write navigation.
3. Breadcrumb — `Home / News / <headline>`, plain text matching the `h1`.
4. Hero `<header class="hero">`:
   - `.hero-copy`: optional `.tag` eyebrow (event name, release, org), `h1` with the key phrase wrapped in `<mark>`, optional `.lede`, `.subtitle` (`News · <Month DD, YYYY> · by OpenAN`), `.news-pills`.
   - `.collage`: `.print--a` (main cover), optional `.print--b` (square detail), optional rotating `.seal` — edit the `<textPath>` text only.
   - Modifiers: `hero--text` (no cover photo, drop `.collage`), `hero--long` (headline longer than ~8 words).
5. Body — one `.section` card per idea: optional `h2` (star marker), paragraphs, lists, `.prints`, `.metric-grid`, `.highlight`. Use `.track` / `.track-head` when the page has two or more groups of sections.
6. Optional closing `.band` (wave + ink block) for an "About …" / "What this means" wrap-up, then `.footer-note`.

## Template flexibility

`news/template.html` is a starting point, not a form to fill in. Every news item may adapt the layout and the styling a little to fit its own content: add, remove or reorder sections, pick another hero variant (`hero--text`, `hero--long`), drop the collage, the second print or the seal, and add a small page-scoped `<style>` block for one-off needs. What stays fixed is the site theme (navy canvas, Geist type, blue/white palette tokens from `news/theme-site.css`), the breadcrumb / `<title>` / meta description conventions, and the `news.html` card sync.

## Style rules

- Use the theme's building blocks only; never hard-code colours — the palette tokens (`--paper`, `--ink`, `--sun`, `--aqua`) live in `news/theme-paper.css`. Page-specific CSS goes in a `<style>` block in `<head>`.
- **Keep every image level.** The hero collage may overlap a small print on the main cover; content images (`.prints`, `.arch-image`, `.band-body .print`) are plain frames.
- Portrait photos (speaker at a podium, trophy) get `print--portrait` so they keep a 3:4 frame instead of being cropped to 3:2.
- Every `<img>` needs `width`/`height` attributes and a descriptive `alt`.
- Target ~150–300 words of body copy for announcements; longer for keynotes or release notes. Marketing-flavored but factual: never fabricate quotes, numbers, or "first/largest" claims.
- SEO: breadcrumb text must match the `h1`; meta description is one sentence.

## news.html sync

Insert the card at the top of the list in `news.html` (newest first), copying an existing `<a class="news-card">`: cover image, date block (`<strong>DD</strong>Mon YYYY`), `category-pill`, author "by OpenAN", `h3` headline, and tags matching the detail page pills. For photo covers add `class="cover-fill"` to the `<img>` (required for portrait photos, otherwise they are letterboxed or cropped in the 16:10 frame).

## Verify, then commit

- Serve the site locally (`python -m http.server 8080` from the repo root), open the page, check the console for errors and confirm the hero, cards and images render; stop the server afterwards.
- Commit with DCO sign-off: `git commit -s`, message style `feat(news): ...` — mention only what this change contains.
- Ask the user whether to commit on a feature branch or directly on `main` before pushing.
