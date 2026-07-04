# MiniShop Design System

> **Tagline:** "Let's Shop Beyond Boundaries"
> **Type:** Mobile-first e-commerce PWA (customer-facing + admin panel)
> **Design system id:** `user:web-prototype-design-system`

## Product Overview

MiniShop is a full-featured e-commerce web prototype that supports two surfaces:

- **Customer shopping experience** — 9 screens covering the complete customer journey: browsing a product catalog, viewing product details, managing a cart, checking out, viewing order confirmation, saving bookmarks (wishlist), and authenticating (signin/signup). Built with a mobile-first responsive layout supporting breakpoints at <640px (mobile), 640-1023px (tablet), and ≥1024px (desktop).
- **Admin management panel** — 3 screens for business operations: a dashboard with stat cards and recent orders, product CRUD with modals, and order management with status filtering.

All screens share a single CSS component library (`css/components.css`), a token system (`css/tokens.css`), and a shared JavaScript module (`js/app.js`).

## Package Contents

| Path | Description |
|---|---|
| `css/tokens.css` | Design tokens (colors, typography, spacing, radii, shadows, motion, layout) |
| `css/colors_and_type.css` | Portable color & typography token file (root-level export) |
| `css/components.css` | Component library (buttons, cards, navbar, sidebar, footer, tables, modals, etc.) |
| `js/app.js` | MiniShop JS module (cart, bookmarks, sidebar, toast, search, utilities) |
| `context/provenance.md` | Source project artifact taxonomy & design decisions |
| `context/source-context.md` | Source generation contract & case study brief |
| `DESIGN.md` | Full design system specification |
| `SKILL.md` | Reusable ODC skill definition with YAML frontmatter |

## Preview manifest

The following `preview/*.html` cards are generated for visual inspection:

| Card | File(s) | Content |
|---|---|---|
| Colors | `preview/colors.html`, `preview/colors-primary.html` | Brand palette, semantic, text, border tokens |
| Typography | `preview/typography.html`, `preview/typography-specimens.html` | Type scale, families, usage specimens |
| Spacing | `preview/spacing-tokens.html` | 8px grid tokens with visual bars |
| Components | `preview/components.html` | All components rendered in isolation |
| Buttons | `preview/components-buttons.html` | All button variants, sizes, states |
| Brand Assets | `preview/brand-assets.html` | Logo, wordmark, color guidelines |
| Hub | `preview/index.html` | Central navigation to all preview cards + source screens |

Open `preview/index.html` to browse them all.

### Preserved source files

| Surface | Files | Count |
|---|---|---|
| Customer screens | `index.html`, `customer/{catalog,product-detail,cart,checkout,order-success,bookmark,signin,signup}.html` | 9 |
| Admin screens | `admin/{dashboard,products,orders}.html` | 3 |
| Source artifacts | `drawing-*.png` (7), `image-*.png` (2), PDF spec | 10 |

All captured PNG sketches and the Roketin case study PDF are preserved as source-backed design evidence in the project root. The assets/fonts resources (for brand imagery and font files) are available when deploying.

### Applied UI Kit (`ui_kits/app/`)

| File | Description |
|---|---|
| `index.html` | Interface index — cards linking to all 12 source screens |
| `components.html` | Component showcase with live rendering and code snippets |
| `README.md` | Kit usage documentation |

## Quick start

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="css/components.css">
<script src="js/app.js"></script>
<script>
  const shop = new MiniShop();
</script>
```

Override any token by redeclaring it in your project's `:root`.

## Visual identity

- **Brand accent:** Emerald green (`#059669`) — primary CTAs, links, active states
- **Danger:** Red (`#dc2626`) — only for bookmark/delete icons and discount badges
- **Type family:** Geist (display + body), Fira Code (mono)
- **Spacing:** 8px grid (`--space-1` 4px through `--space-8` 48px)
- **Locale:** Indonesian Rupiah (IDR) pricing, bilingual English/Indonesian

## Component inventory

- Buttons (`.btn` — primary, secondary, ghost, danger; sizes sm/lg)
- Cards (`.card`, `.card-hover`, `.card-lg`)
- Badges (`.badge` — neutral, success, warning, danger, info, sale)
- Tables (`.table-wrap` — responsive, hover rows)
- Modals (`.modal-overlay + .modal` — open/close with transitions)
- Navbar (`.navbar` — sticky, responsive, badge support)
- Sidebar (`.sidebar` — fixed, collapsible, mobile overlay)
- Product Card (`.product-card` — image, name, price, wishlist, stars)
- Search Bar (`.search-bar` — input + icon + optional button)
- Toast (`.toast-container + .toast` — success/error/info)
- Pagination (`.pagination` — numbered buttons)
- Form groups (`.form-group`, `.form-row`)
- Steps indicator (`.steps` — checkout flow)
- Summary rows (`.summary-row` — cart/checkout totals)
- Footer (`.hp-footer` — gradient dark, multi-column grid)
- Auth form fields (`.field-input-wrap` — icon + input + toggle password)
- Category chips (`.chip` — pill filters)
- Empty states (`.empty-*` — centered icon + heading + CTA)

## How to use

1. **Explore:** Open `preview/index.html` in a browser to browse all design surfaces
2. **Inspect tokens:** Review `css/tokens.css` (or `colors_and_type.css` for portable export)
3. **Browse components:** Open `preview/components.html` or `preview/components-buttons.html` for live rendering
4. **View screens:** Use `ui_kits/app/index.html` to navigate source screen implementations
5. **Customize:** Override `var(--accent)`, `var(--font-body)`, etc. in your own CSS layer
6. **Audit:** Run `od tools connectors design-system-package-audit --path . --fail-on-warnings` to validate

## Design rules

1. **Footer CSS must live in `components.css` only** — never duplicate footer styles inline per page.
2. **`--space-10` is undefined** — the largest token is `--space-8: 48px`. Using `--space-10` produces `padding: 0`.
3. **Product detail main image capped at 480×480px** — prevents unbounded squares on flex layouts.
4. **Sticky bar safe-area support** — both `.pd-sticky-bar` and `.pd-wrap` use `env(safe-area-inset-bottom)`.
5. **Sidebar visible by default** on desktop — toggle adds `.hidden`, not removed on load.
