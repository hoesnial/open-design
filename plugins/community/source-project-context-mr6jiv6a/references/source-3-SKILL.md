---
name: minishop-design-skill
description: Mobile-first e-commerce PWA design system for MiniShop (emerald brand, Geist type, 8pt grid) — produces responsive customer + admin HTML prototypes with complete shopping flows.
user-invocable: true
---

# MiniShop Design Skill

> **Skill id:** `user:web-prototype-design-system`
> **Category:** `e-commerce`
> **Source project:** Web Prototype (id: `d7aced44-d9e1-4c7c-a82a-9b149ff770dc`)

## What is inside

A complete, reusable design system extracted from a production-quality MiniShop e-commerce PWA prototype. Includes:

- **12 screens** (9 customer-facing: homepage, catalog, product detail, cart, checkout, order success, bookmarks, signin, signup; 3 admin: dashboard, products, orders)
- **Full CSS component library** with 18+ components (buttons, cards, badges, navbar, sidebar, footer, tables, modals, product cards, pagination, search, toast, chips, steps, forms)
- **Design token system** (CSS custom properties for colors, type, spacing, radii, shadows, motion)
- **Shared JS module** (`MiniShop`) with cart CRUD, bookmark CRUD, toast notifications, sidebar toggle, search state
- **Locale:** Indonesian Rupiah (IDR), bilingual English/Indonesian

## Source context

| Context | Evidence |
|---|---|
| Original project | Web Prototype (id: `d7aced44-d9e1-4c7c-a82a-9b149ff770dc`) |
| Active design system | `shadcn` (with MiniShop custom theme layer) |
| Reconstructed tokens | `css/tokens.css` — all custom properties |
| Component source | `css/components.css` — shared library |
| JS behavior | `js/app.js` — MiniShop module |
| Sketch references | 7 PNG drawings, 1 screenshot, 1 PDF spec |
| Provenance | `context/provenance.md` |

## When to use

- Building an e-commerce web prototype (clothing/electronics/general marketplace)
- Creating an admin dashboard with product/order CRUD
- Designing a mobile-first shopping experience with Indonesian Rupiah localization
- Prototyping auth flows (sign in / sign up with split-layout branded forms)

## When NOT to use

- For non-e-commerce projects (SaaS dashboards, media, social, etc.)
- For static marketing sites without shopping flows
- When the brand needs an entirely different color system (not emerald-green based)

## How to use

1. Include `css/tokens.css`, `css/components.css`, and `js/app.js` in your HTML
2. Initialize the MiniShop module: `const shop = new MiniShop();` (auto-runs cart/bookmark hydration)
3. Use semantic CSS classes (`.btn-primary`, `.product-card`, `.badge`, `.navbar`) throughout your markup
4. Override tokens by redeclaring `var(--accent)`, `var(--font-*)`, etc. in your project's `:root`
5. Preview all components at `preview/components.html` and `preview/components-buttons.html`
6. Review screen implementations at `preview/` hub or `ui_kits/app/index.html`

## Design system highlights

| Token | Default | Source evidence |
|---|---|---|
| `--accent` | `#059669` (emerald) | All pages: primary buttons, links, badges |
| `--font-display` | Geist / system-ui | `font-family` on all headings and CTAs |
| `--space-4` | 16px | Preferred grid gap, navbar/body padding |
| `--radius-md` | 8px | Card corners, input borders, button radius |
| `--container-max` | 1280px | Max width of content wrappers |
| `--nav-height` | 60px | `.navbar` + `.hp-nav` height |

### Color rules
- Emerald `#059669` = primary CTAs, links, active states
- Red `#dc2626` = bookmarks/delete/discount only (never primary branding)
- Gold `#f59e0b` = star ratings only

### Layout rules
- 8px grid: `--space-1` (4px) through `--space-8` (48px)
- Mobile <640px, Tablet 640-1023px, Desktop ≥1024px
- Sidebar 260px, visible on desktop, overlay on mobile
- Product images capped at 480×480px on product detail

### Known anti-patterns (avoid)
1. Footer CSS must be shared via `components.css` — never duplicated inline
2. `--space-10` is undefined — max token is `--space-8: 48px`
3. Sticky bars need `env(safe-area-inset-bottom)` for notched devices
4. Sidebar visible on desktop by default — not hidden on load
5. Product detail images must be capped to prevent unbounded flex squares

## Deliverables

| Surface | What gets built |
|---|---|
| Homepage | Hero carousel, category row, product carousels, promo banner, footer |
| Catalog | Filter sidebar, search, sort, paginated product grid |
| Product Detail | Image gallery, specs table, qty selector, sticky mobile CTA bar |
| Cart | Item list with qty controls, order summary, checkout button |
| Checkout | Step indicator, shipping form, validation, order summary sidebar |
| Order Success | Confirmation card, shipping info, order details |
| Bookmarks | Grid of saved items, toggle from cards |
| Auth | Split-layout signin/signup with branded illustration panel |
| Admin Dashboard | Stat cards, recent orders table, low-stock products |
| Admin Products | Table with search/filter, create/edit/delete modals |
| Admin Orders | Table with status filter, order detail modal |

## Checklist

### P0 — must pass
- [ ] All CSS uses theme tokens (`var(--*)`) — no hardcoded colors
- [ ] Cart total visible at all cart-related screens
- [ ] Stock status shown on product cards and detail page
- [ ] Cannot add more items than available stock
- [ ] Bookmarks toggle persists (localStorage)
- [ ] Navbar badges update dynamically
- [ ] Responsive: no horizontal scroll at 360px, 768px, 1024px, 1440px
- [ ] Footer uses shared `components.css` styles — no inline footer copy

### P1 — should pass
- [ ] Auth forms validate required fields before submit
- [ ] Toast notifications for add/remove cart/bookmark operations
- [ ] Product card names clamped to 2 lines
- [ ] Pagination or infinite scroll for large result sets
- [ ] Admin sidebar collapses/expands with localStorage persistence

### P2 — nice to have
- [ ] Hero carousel auto-rotates with swipe support
- [ ] Product detail thumbnails switch main image
- [ ] Checkout step indicator shows progress as completed/active/pending
