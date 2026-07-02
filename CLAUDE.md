# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repo currently tracks a single artifact at the root: `coaching-landing-updated.zip`. There is no
extracted source tree, no `package.json`, no build config, and no test suite committed to git — the
zip *is* the codebase. Before making any changes, unzip it and work with the extracted files, then
re-zip (or replace the archive) when done, unless the task explicitly calls for extracting the site
into tracked source files instead.

```bash
# Inspect / extract
unzip -l coaching-landing-updated.zip        # list contents
unzip coaching-landing-updated.zip -d site   # extract to a working dir

# Preview locally (no build step — plain static files)
cd site && python3 -m http.server 8000       # then open http://localhost:8000

# Re-package after edits (from inside the extracted dir)
cd site && zip -r ../coaching-landing-updated.zip index.html style.css app.js
```

There is no linter, formatter, package manager, or test runner configured anywhere in this project —
don't invent `npm run` / `pytest` style commands; they don't exist here.

## What the site is

A single-page marketing/landing site for **Claire Beck Coaching**, a brain-based leadership coaching
practice (Zürich, Switzerland). It's a plain HTML/CSS/vanilla-JS site with no framework and no backend:

- `index.html` — the entire page, built from anchor-linked `<section>`s: `#hero`, `#pillars`
  (Emerging / Evolving / Elevating / Connecting — the site's core "four pillars" branding, referenced
  repeatedly in copy and in `app.js`), `#about`, `#services`, `#testimonials`, `#contact`, plus a footer.
- `style.css` — a design-token system (CSS custom properties in `:root`) layered as: primitive color/
  spacing/typography tokens → semantic tokens (`--color-primary`, `--color-surface`, etc.) → component
  styles. A `@media (prefers-color-scheme: dark)` block remaps the semantic tokens for dark mode — when
  changing colors, edit the token, not individual component rules, and update both the light (`:root`)
  and dark-mode override if the token exists in both. Component classes follow a BEM-style modifier
  convention, e.g. `btn btn--primary btn--lg`, `service-card featured`.
- `app.js` — one `DOMContentLoaded` handler wiring up all page behavior: mobile nav toggle, smooth-scroll
  for `#anchor` links, scroll-triggered reveal animations via `IntersectionObserver`, active-nav-link
  highlighting on scroll, a hero title typewriter effect, parallax on the hero, staggered entrance
  animations for card grids, and calendar time-slot selection.

## Key conventions / gotchas

- **The contact form has no backend.** Submission is entirely client-side simulated: `app.js` validates
  name/email, shows a success toast via `showNotification()`, resets the form, and only
  `console.log`s the payload. Don't assume email delivery happens — if wiring up real submission is
  requested, that logic needs to be added (e.g. a form endpoint or mailto/service integration).
- Toast notifications (`showNotification(message, type)`, types: `success` | `error` | `info`) are the
  established pattern for user feedback in this codebase — reuse it rather than adding `alert()` or a
  new notification component.
- Service names in the "Services" section (`#services`) are matched by substring in `app.js`
  (`serviceName.includes('Brain-Based')`, etc.) to pre-select the matching `<option>` in the contact
  form's dropdown when a service's "Get Started" button is clicked. If you rename a service card's
  `<h3>`, update the corresponding match string in `app.js` and the `<option value>`/text in the
  `#service` `<select>` in `index.html` together.
- Pricing, credentials, and testimonials are hardcoded directly in `index.html` — there's no data file
  or templating layer.
