# MAISON — Ecommerce Landing Page

A single-file, production-quality ecommerce homepage built with pure **HTML** and **CSS** (plus a tiny vanilla JS snippet). No frameworks, no build tools — just open `index.html` in a browser.

---

## File Structure

```
index.html   ← Everything lives here (styles, markup, script)
README.md    ← This file
```

---

## Architecture Overview

The page is divided into **10 distinct sections**, each wrapped in a semantic HTML element. All styling lives in a single `<style>` block inside `<head>`, organised with comment banners so you can jump to any section quickly.

```
ANNOUNCEMENT BAR  →  full-width promo strip
NAVBAR            →  sticky top navigation
HERO              →  split-screen headline + image
TRUST STRIP       →  4 delivery/warranty signals
CATEGORIES        →  asymmetric photo grid
PRODUCTS GRID     →  4-up product cards with hover actions
FEATURE BANNER    →  dark editorial brand section
TESTIMONIALS      →  3-column customer quotes
NEWSLETTER        →  email capture bar
FOOTER            →  4-column links + legal
```

---

## Section-by-Section Breakdown

### 1. CSS Custom Properties (Design Tokens)
**Location:** top of `<style>`, inside `:root {}`

All colours, fonts, transitions and shadows are stored as CSS variables. Change a value here and it updates everywhere on the page.

| Variable | Purpose |
|---|---|
| `--cream`, `--warm-white` | Page backgrounds |
| `--charcoal` | Primary text and dark surfaces |
| `--accent`, `--accent-dark` | Brand amber / call-to-action colour |
| `--mid-grey`, `--light-grey` | Secondary text and borders |
| `--soft-green` | "New" badge background |
| `--font-display` | Cormorant Garamond — headlines |
| `--font-body` | DM Sans — body copy and labels |
| `--transition` | Shared cubic-bezier easing |

---

### 2. Reset & Base Styles
**Selectors:** `*, body, img, a, ul`

- Universal `box-sizing: border-box` prevents layout surprises.
- `overflow-x: hidden` on `body` stops horizontal scrollbars from animations.
- `img { display: block; width: 100%; object-fit: cover }` makes all images fill their containers without distortion.

---

### 3. Utility Classes

| Class | What it does |
|---|---|
| `.container` | Centers content, max-width 1280px, horizontal padding |
| `.tag` | Small-caps label (10px, wide letter-spacing) |
| `.btn` | Base button — flex, uppercase, letter-spaced |
| `.btn-dark` | Dark fill → amber on hover |
| `.btn-outline` | Transparent + border → fills dark on hover |
| `.btn-accent` | Amber fill → darker amber on hover |

---

### 4. Announcement Bar
**Element:** `<div class="announcement">`

A full-width charcoal strip above the navbar with a promotional message. Styled with uppercase tracking for an editorial feel.

---

### 5. Navbar
**Element:** `<nav class="navbar">`

- `position: sticky; top: 0; z-index: 100` — stays visible while scrolling.
- Three zones: **logo** (left) · **nav links** (centre) · **action icons** (right).
- Nav links have an underline reveal effect using a `::after` pseudo-element that expands `width` from 0 to 100% on hover.
- The cart icon has a `.cart-badge` — an absolutely-positioned amber circle showing item count.

---

### 6. Hero Section
**Element:** `<section class="hero">`

Split into two columns via CSS Grid (`grid-template-columns: 1fr 1fr`):

**Left — `.hero-content`** (cream background)
- Staggered entrance animations using `@keyframes fadeUp` with increasing `animation-delay` on each child (eyebrow → title → description → CTA → stats).
- A subtle radial gradient blob via `::before` adds soft depth.

**Right — `.hero-image`**
- The photo slowly zooms on hover (`transform: scale(1.04)` over 8s) for a living editorial feel.
- `.hero-badge` is a circular absolutely-positioned element showing the current sale offer.

---

### 7. Trust Strip
**Element:** `<div class="trust-strip">`

Four equally-spaced trust signals in a 4-column grid, separated by `border-right` dividers. Sits between the hero and categories as a visual reassurance layer.

---

### 8. Categories Section
**Element:** `<section class="categories">`

An asymmetric 3-column grid (`2fr 1fr 1fr`) showing room categories. Each `.category-card` has:
- An image that scales on hover.
- A `.category-overlay` using `linear-gradient` from transparent to dark — so the label is always readable regardless of image colour.

---

### 9. Products Grid
**Element:** `<section class="products" id="products">`

**Filter tabs** (`.filter-tabs`) — clicking applies `.active` via JavaScript (visual only; no filtering logic).

**Product cards** (`.product-card`) use a `3/4 aspect-ratio` image container. On hover:
- The card lifts with `translateY(-4px)` and a deeper drop shadow.
- The image scales gently.
- `.product-actions` slides up from `translateY(16px)` and fades in from `opacity: 0`.

**Badge variants:**

| Class | Colour | Meaning |
|---|---|---|
| `.badge-new` | Green | New arrival |
| `.badge-sale` | Amber | Discounted |
| `.badge-limited` | Charcoal | Low stock |

---

### 10. Feature Banner
**Element:** `<section class="feature-banner">`

Dark charcoal background. A giant watermark word ("MAISON") is rendered via `::before` in near-transparent white — adds depth without visual noise. Two columns: photo (left) + editorial copy (right). The decorative corner accent on the image is a `position: absolute` empty `<div>` with only a CSS border.

---

### 11. Testimonials
**Element:** `<section class="testimonials">`

Three cards in a 3-column grid. Each card uses `::before` to render a large decorative opening quotation mark in amber. Avatar images load from pravatar.cc (free placeholder service).

---

### 12. Newsletter
**Element:** `<section class="newsletter">`

Full-width amber section. The email input and submit button sit flush together (no gap, no border-radius) for a clean look. Stacks vertically on mobile.

---

### 13. Footer
**Element:** `<footer>`

A 4-column grid: brand column (`2fr`) + three link columns. Social icons are emoji characters styled as square bordered buttons. The bottom bar has copyright (left) and legal links (right) separated by a faint horizontal rule.

---

## JavaScript (inline `<script>` at end of body)

Three small behaviours — no libraries required:

```js
// 1. Filter tab switching
// Removes .active from all tabs, applies it to the clicked tab.

// 2. Smooth scroll
// Intercepts the "Shop the Collection" hero link and
// scrolls smoothly to #products.

// 3. Cart counter
// Each "Add to Cart" button increments a counter,
// updates the navbar badge, shows "Added ✓" for 1.5s,
// then resets the button text.
```

---

## Responsive Behaviour

| Breakpoint | Changes |
|---|---|
| `≤ 1024px` | Products → 2 columns; categories → 2 columns; footer → 2 columns |
| `≤ 768px` | Nav links hidden; hero stacks; testimonials → 1 column; feature banner → 1 column; newsletter stacks; trust strip → 2 columns; footer → 1 column |

---

## External Resources Used

| Resource | Source | Purpose |
|---|---|---|
| Cormorant Garamond | Google Fonts | Display / headline typeface |
| DM Sans | Google Fonts | Body / UI typeface |
| Unsplash images | `images.unsplash.com` | Section and product photos |
| Pravatar | `i.pravatar.cc` | Placeholder avatars for testimonials |

> **To use offline:** download fonts locally and replace the `<link>` tag. Replace Unsplash URLs with your own hosted images.

---

## How to Customise

**Change brand colour** — update `--accent` and `--accent-dark` in `:root`.

**Add a product card** — copy any `.product-card` block inside `.product-grid` and update the image src, name, category, price and badge class.

**Add a nav link** — add `<li><a href="#">Label</a></li>` inside `<ul class="nav-links">`.

**Change the hero image** — replace the `src` on the `<img>` inside `.hero-image`.

**Change fonts** — update the Google Fonts `<link>` href and the `--font-display` / `--font-body` variables.
"# chumma1" 
"# chumma1" 
