# Components reference

Everything you need to map **demos**, **Sass partials**, and **JavaScript** in this repository.

**Prerequisites:** [README.md](../README.md) (how to build and open the hub). **Workflow:** [docs/README.md](./README.md) (checklist for new patterns).

---

## How patterns are built here

| Layer | Where it lives |
|--------|----------------|
| Demo page | `src/htmls/*.html` |
| Styles | `src/assets/scss/components/_*.scss`, listed in `_components.scss` |
| Behavior | `src/assets/js/*.js`, imported from `main.js` |

There is **one shared bundle** for all demos: every page loads the same `main.min.js`, which includes every script imported in `main.js`. Initialization should only run when the right DOM nodes exist.

---

## Component demos (hub order)

These match the cards in [index.html](../index.html), listed alphabetically. **Purpose** is a short description of what the demo illustrates.

| # | Name | Demo file | Purpose | Primary SCSS partial | Primary JS |
|---|------|-----------|---------|------------------------|------------|
| 1 | Accordion | [accordion.html](../src/htmls/accordion.html), [accordion-v2.html](../src/htmls/accordion-v2.html), [accordions-v3.html](../src/htmls/accordions-v3.html), [accordions-v4.html](../src/htmls/accordions-v4.html) | FAQ expand/collapse (v1 Bootstrap; v2 nested; v3 FAQ group shell; v4 team/media panels). Docs: [accordions/](./accordions/README.md) | `accordions` | Bootstrap (v1/v2); `internal-accordion.js` (v3 / v4) |
| 2 | Calendar | [calendar.html](../src/htmls/calendar.html) | Calendar UI | `calendar` | `calendar.js` |
| 3 | Card Expansion | [cards-v4.html](../src/htmls/cards-v4.html) | Expandable cards with a details panel | `card-expansion` | `card-expansion.js` |
| 4 | Card with Icon | [cards-v3.html](../src/htmls/cards-v3.html) | Icon-led cards | `card-with-icon` | `card-with-icon.js` |
| 5 | Cards | [cards-v1.html](../src/htmls/cards-v1.html), [cards-v2.html](../src/htmls/cards-v2.html) | Card layouts and variants | `cards` | — (globals only) |
| 6 | Carousel | [carousel-v1.html](../src/htmls/carousel-v1.html), [carousel-v2.html](../src/htmls/carousel-v2.html), [carousel-v3.html](../src/htmls/carousel-v3.html), [carousel-v4.html](../src/htmls/carousel-v4.html) | Swiper cards (v1–v2); hero + thumbnail gallery (v3, ARRC port); NCM spotlight (v4, Slick). Docs: [carousels/](./carousels/README.md) | `carousels` | `swiper-init.js` (v1–v2); `internal-carousel.js` (v3); `carousel.js` (`initNcmSlider`, v4) |
| 7 | Exemplifi Header | [header-v3.html](../src/htmls/header-v3.html) | Branded Exemplifi header | `exemplifi-header` | `exemplifi-header.js` |
| 8 | Footer | [footer.html](../src/htmls/footer.html) | Footer pattern | `footer` | `footer.js` |
| 9 | Footer V2 | [footer-v2.html](../src/htmls/footer-v2.html) | Alternate footer layout | `footer` | `footer.js` |
| 10 | Form | [form-v1.html](../src/htmls/form-v1.html), [form-v2.html](../src/htmls/form-v2.html) | Form layout and controls | `forms` | `form.js` |
| 11 | Header | [header.html](../src/htmls/header.html) | Site header / navigation | `header` | `header.js` |
| 12 | Hero | [hero-v1.html](../src/htmls/hero-v1.html) | Full-width hero with video/headline/CTA | `heros` | `hero.js` |
| 13 | Icon & Text | [icon-and-text-v1.html](../src/htmls/icon-and-text-v1.html) | Icon with supporting text | `icon-and-text` | `icon-with-text.js` |
| 14 | Image & Text | [image-text-v1.html](../src/htmls/image-text-v1.html) | Image beside or with text | `image-and-text` | — |
| 15 | PG Carousel | [carousel-v2.html](../src/htmls/carousel-v2.html) | Project-style carousel | `pg-carousel` | `pg-carousel.js` (`initPgCarousel` in `main.js`) |
| 16 | Stacked Cards | [banner-v1.html](../src/htmls/banner-v1.html) | Sticky stacked service cards (VVTA Specialized Services) | `stacked-cards` | `stacked-cards.js` |
| 17 | Stats | [stats-v1.html](../src/htmls/stats-v1.html) | Stat blocks and figures | `stats` | — |
| 18 | Table | [table.html](../src/htmls/table.html) | Data / content tables | `tables` | — |
| 19 | Tabs | [tabs-v1.html](../src/htmls/tabs-v1.html), [tabs-v2.html](../src/htmls/tabs-v2.html) | v1 pill bar + panels; v2 chevron route tabs + sample content (ARRC explore-by-route, no nested pills). Docs: [tabs/](./tabs/README.md) | `tabs` | `internal-tabs.js` |
| 20 | Timeline V1 | [timeline-v1.html](../src/htmls/timeline-v1.html) | Scroll-driven historical timeline | `timeline-v1` | `timeline-v1.js` |
| 21 | Timeline V2 | [timeline-v2.html](../src/htmls/timeline-v2.html) | Four-step reimbursement timeline (VVTA Figma 4803:7223) | `timeline-v2` | `timeline-v2.js` |

---

## SCSS partials included in the global stylesheet

Declared in [\_components.scss](../src/assets/scss/components/_components.scss) (order preserved). Some have no dedicated demo file but still style shared UI.

| Partial (`@import` name) | File | Typical use |
|--------------------------|------|-------------|
| `index` | `_index.scss` | Shared bits (e.g. skip-link) |
| `accordions` | `_accordions.scss` | Accordion demo |
| `buttons` | `_buttons.scss` | Buttons across demos |
| `card-with-icon` | `_card-with-icon.scss` | Card with icon demo |
| `cards` | `_cards.scss` | Cards demo |
| `carousels` | `_carousels.scss` | Carousel demo |
| `pg-carousel` | `_pg-carousel.scss` | PG carousel demo |
| `footer` | `_footer.scss` | Footer demos |
| `forms` | `_forms.scss` | Form demo |
| `header` | `_header.scss` | Header demo |
| `calendar` | `_calendar.scss` | Calendar demo |
| `heros` | `_heros.scss` | Hero demo |
| `icon-and-text` | `_icon-and-text.scss` | Icon & text demo |
| `image-and-text` | `_image-and-text.scss` | Image & text demo |
| `stats` | `_stats.scss` | Stats demo |
| `tables` | `_tables.scss` | Table demo |
| `tabs` | `_tabs.scss` | Tabs v1 pill bar + panels |
| `text-only` | `_text-only.scss` | Text-only patterns |
| `typography` | `_typography.scss` | Typography defaults |
| `exemplifi-header` | `_exemplifi-header.scss` | Exemplifi header demo |
| `timeline-v1` | `_timeline-v1.scss` | Timeline V1 demo |
| `timeline-v2` | `_timeline-v2.scss` | Timeline V2 demo |
| `stacked-cards` | `_stacked-cards.scss` | Stacked Cards demo |

Global variables and Bootstrap wiring also come from `styles.scss` and related `utils/` and `base/` files.

---

## JavaScript modules in the bundle

Imported from [main.js](../src/assets/js/main.js) in this order (after libraries and CSS):

| Module | Role |
|--------|------|
| `form.js` | Form demo behavior |
| `hero.js` | Hero demo behavior |
| `script.js` | Shared: Slick carousels (`.slick-carousel-v*`), Bootstrap carousel hooks |
| `card-with-icon.js` | Card-with-icon demo |
| `icon-with-text.js` | Icon-and-text demo (**filename** `icon-with-text` vs **demo** `icon-and-text`) |
| `header.js` | Header demo |
| `footer.js` | Footer demos |
| `exemplifi-header.js` | Exemplifi header |
| `calendar.js` | Calendar |
| `swiper-init.js` | Swiper instances for carousel v1 / v2 markup |
| `internal-carousel.js` | Carousel v3 hero + thumbnail gallery |
| `internal-tabs.js` | Tabs v1 pill bar; Tabs v2 chevron route tabs (`initInternalRouteTabs`) |
| `pg-carousel.js` | PG carousel (`initPgCarousel` called from `main.js` on `$(function(){...})`) |
| `carousel.js` | NCM spotlight slider (`initNcmSlider` called from `main.js` on `$(function(){...})`) |
| `timeline-v1.js` | Timeline V1 scroll spy and progress |
| `timeline-v2.js` | Timeline V2 step autoplay and chevron |
| `stacked-cards.js` | Stacked Cards sticky stack and chevron |
| `internal-accordion.js` | Accordions v3 / v4 id-free collapse (`data-internal-accordion`) |

Libraries loaded before these: **jQuery**, **slick-carousel**, **Bootstrap**, **bs5-lightbox**, **Lucide**, **AOS** (+ AOS CSS).

---

## Bootstrap first

Markup uses Bootstrap 5.3 classes wherever Bootstrap has an exact equivalent: grid, `card`, forms, flex, spacing, position, text and border utilities. Component partials hold only what Bootstrap can't express, such as brand colours, type sizes, fixed dimensions, states and animation.

When you add or change a component:

- Reach for a Bootstrap class before writing Sass. Write Sass when the value isn't on Bootstrap's scale.
- Utilities are `!important`, so don't use one for a property that a `:hover`, `.is-active` or similar rule changes, or that a script sets inline.
- Responsive utilities follow Bootstrap's default breakpoints (576, 768, 992, 1200, 1400).
- Rich text from a CMS (`.content-wrapper`, `.card-expansion__info` and similar) is styled by its parent, so editors don't need classes.
- Don't hook component Sass onto utility classes such as `.bg-white`. Add a named class instead.
- The settings in `utils/_vars-bootstrap.scss` are **not** passed to Bootstrap, which runs on its defaults. Wiring them in would change `gap-3`, `rounded-3`, the breakpoints and every other utility across all demos.

Each file in `src/htmls/` starts with a comment block listing its styles, script, docs and how to copy it.

---

## Naming conventions

| Artifact | Convention |
|----------|------------|
| Demo HTML | `kebab-case.html` under `src/htmls/` |
| SCSS | `_name.scss` in `components/`; import as `"name"` in `_components.scss` |
| JS | Prefer `kebab-case.js`; keep `icon-with-text.js` in sync with `main.js` imports |

---

## Assets

- Images and media: commonly `src/assets/images/` (paths from `src/htmls/` look like `../assets/images/...`).  
- **Lucide:** icons initialized globally in `main.js`.  
- **public/:** favicons, manifest, shared static files for Vite.

---

## Accessibility

Treat each demo like production: semantic HTML, labels, keyboard use, visible focus, sensible headings. Follow [`.cursor/rules/accessibilitystandards.mdc`](../.cursor/rules/accessibilitystandards.mdc).

---

## NCM spotlight slider (carousel v4)

**Demo:** [carousel-v4.html](../src/htmls/carousel-v4.html) (variant 4) · **SCSS:** `carousels` · **JS:** `carousel.js` → `initNcmSlider($)` in `main.js`

Slick card slider with glass “Featured” pill, Lucide prev/next, and live region. Copy the `<section class="carousel carousel--v4 ncm-slider-section">` block from the demo.

| Hook / class | Role |
|--------------|------|
| `.js-ncm-slider` | Slick init target; each `.slider-card` child = one slide |
| `.slider-btn-wrapper` | Nav buttons mount here |
| `[data-ncm-slider-live]` | Screen reader slide announcements |
| `.glass-btn` | Frosted pill on optional featured label |
| `.body-sm` | Card subtitle text |

**Slides shown:** `1.12` mobile · `2.12` ≥768px · `3.12` ≥992px. Edit `responsive` in `carousel.js` to tune. Rebuild after SCSS/JS changes (`npm run build:all`).

---

## Related

| File | Purpose |
|------|---------|
| [README.md](../README.md) | Repo overview and commands |
| [docs/README.md](./README.md) | Handbook and change checklist |
| [accordions/](./accordions/README.md) | Accordion v3 / v4 developer + UI guides |
| [carousels/](./carousels/README.md) | Carousel variants; v3 hero + thumbs guide |
| [tabs/](./tabs/README.md) | Tabs variants; v1 pill bar + panels guide |
| [CHANGELOG.md](../CHANGELOG.md) | Log changes under `[Unreleased]` when you touch patterns |
