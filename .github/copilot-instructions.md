# Copilot / AI agent instructions — pet-grooming

Purpose: fast, actionable guidance so an AI coding agent can be productive editing and extending this repository.

-- **Project type:** Single-page static website (plain HTML + CSS). No build tool, package.json, or automated tests found. See [pet-grooming.html](../pet-grooming.html) for the canonical source.

- **Big picture:** The repository is a standalone front-end page that serves marketing and booking information. Design and layout are implemented in a single file using CSS custom properties (`:root`) and grouped component classes (`.hero`, `.service-grid`, `.service-card`, `.care-layout`). Edit that file directly for content, layout, and style changes.

- **Key files to inspect:**
  - Site source: [pet-grooming.html](../pet-grooming.html)

- **CSS / layout conventions:**
  - Theme tokens live in `:root` CSS variables near the top of the file — change colors and shadows there to update the site-wide palette.
  - Component blocks are implemented with semantic class names: `.hero`, `.hero-inner`, `.service-grid`, `.service-card`, `.care-layout`, `.steps`. Use these selectors to scope style changes.
  - Utility-like button styles use `.button` and `.button.secondary` for primary/secondary actions.

- **Assets & third-party integrations:**
  - Google Fonts are loaded via `fonts.googleapis.com` (Noto Sans SC). Avoid inlining a second font; prefer changing the existing import.
  - Icons: `lucide` is loaded from `https://unpkg.com/lucide@latest`.
  - Images are referenced via CDN URLs (e.g., the hero background). For image updates, replace the URL in the `.hero` background declaration or in `<img>` tags.

- **Local development / preview:**
  - No build step — open `pet-grooming.html` in a browser or run a simple static server, e.g. `python -m http.server` in the repo root to test relative asset paths.

- **Editing examples:**
  - Change hero image: update the `background` property on `.hero` in [pet-grooming.html](../pet-grooming.html).
  - Add a service card: copy an existing `.service-card` block and update heading/description and any inline price elements.
  - Update color tokens: edit the `:root` block to alter `--teal`, `--coral`, etc., to affect component themes.

- **Accessibility & i18n notes:**
  - The document language is Chinese (`<html lang="zh-CN">`). Keep or update the `lang` attribute when changing content language.
  - Use alt attributes for images; replace decorative images with empty `alt=""` if applicable.

- **Patterns to preserve:**
  - Visual structure is driven by grid-based classes (e.g., `.service-grid`, `.care-layout`) — prefer adding classes following the same pattern rather than adding inline styles.
  - Minimal JS: the page currently relies on no custom scripts. If adding JS, keep it isolated and avoid introducing a build system unless requested.

- **What I looked for but didn't find:**
  - No CI, test frameworks, or contributor docs. No existing `.github/copilot-instructions.md` or AGENT/AGENTS files were found to merge.

- **When to ask the human:**
  - If you want a multi-page structure, a build pipeline, or package management added.
  - Any content translations or CMS integration plans.

If this matches your intent I can refine sections (e.g., add exact selectors with line links, or include a small PR template). What would you like changed or expanded?
