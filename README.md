# 🌿 Tuinslangen Design System

**A comprehensive design system for a Belgian garden hose e-commerce webshop.**

Version: `1.0.0` · Market: Belgium (NL/FR) · Product: Tuinslangen & Accessories

---

## Quick Start

```html
<!-- 1. Add Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- 2. Include the design system -->
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
```

Open `preview.html` in a browser to see the complete living style guide.

---

## File Structure

```
tuinslangen-design-system/
├── tokens.css       # Design tokens (CSS custom properties)
├── components.css   # Component styles
├── preview.html     # Living style guide & demo
└── README.md        # This documentation
```

---

## Design Tokens (`tokens.css`)

All design decisions are stored as CSS custom properties on `:root`.

### Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary-500` | `#43a047` | Main brand green |
| `--color-primary-600` | `#388e3c` | Buttons, links, interactive |
| `--color-primary-700` | `#2e7d32` | Hover states |
| `--color-secondary-500` | `#00897b` | Water/teal accent |
| `--color-accent-500` | `#ffb300` | CTA highlights, sale |
| `--color-neutral-900` | `#212121` | Body text |
| `--color-neutral-600` | `#757575` | Muted text |

**Semantic colors:** `--color-success`, `--color-warning`, `--color-error`, `--color-info` (each with `-light` and `-dark` variants).

Full 10-step palette (50–900) for primary, secondary, accent, and neutrals.

### Typography

```css
--font-sans:    'Inter', system-ui, sans-serif;      /* Body */
--font-heading: 'DM Sans', system-ui, sans-serif;    /* Headings */
--font-mono:    'JetBrains Mono', monospace;          /* Code */
```

**Scale (major third 1.25):**

| Token | Size | Use |
|-------|------|-----|
| `--text-xs` | 12px | Hints, labels |
| `--text-sm` | 14px | Secondary text |
| `--text-base` | 16px | Body text |
| `--text-md` | 18px | Lead text |
| `--text-lg` | 20px | H5 |
| `--text-xl` | 24px | H4 |
| `--text-2xl` | 30px | H3 |
| `--text-3xl` | 36px | H2 |
| `--text-4xl` | 48px | H1 |
| `--text-5xl` | 60px | Display |

### Spacing (4px base)

| Token | Value |
|-------|-------|
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-6` | 24px |
| `--space-8` | 32px |
| `--space-12` | 48px |
| `--space-16` | 64px |
| `--space-20` | 80px |
| `--space-24` | 96px |

### Shadows

```css
--shadow-sm    /* Subtle lift */
--shadow-md    /* Cards at rest */
--shadow-lg    /* Cards on hover */
--shadow-xl    /* Modals, dropdowns */
--shadow-primary  /* Green-tinted glow for primary buttons */
--shadow-accent   /* Amber glow for CTAs */
```

### Motion

| Token | Duration | Use |
|-------|----------|-----|
| `--duration-instant` | 50ms | Toggles |
| `--duration-fast` | 150ms | Buttons, hover |
| `--duration-normal` | 250ms | Cards, menus |
| `--duration-slow` | 400ms | Page transitions |

**Easing:** `--ease-default`, `--ease-in`, `--ease-out`, `--ease-bounce`, `--ease-spring`

**Keyframes:** `fadeIn`, `fadeInUp`, `fadeInDown`, `scaleIn`, `slideInRight`, `pulse`, `spin`, `shimmer`

### Breakpoints

| Name | Value | Use |
|------|-------|-----|
| sm | 640px | Mobile landscape |
| md | 768px | Tablet |
| lg | 1024px | Desktop |
| xl | 1280px | Wide desktop |
| 2xl | 1440px | Max container |

---

## Components (`components.css`)

### Buttons

```html
<!-- Primary -->
<button class="btn btn-primary">In winkelwagen</button>

<!-- Secondary -->
<button class="btn btn-secondary">Meer info</button>

<!-- Accent (CTA) -->
<button class="btn btn-accent">Shop nu</button>

<!-- Ghost -->
<button class="btn btn-ghost">Annuleren</button>

<!-- Sizes -->
<button class="btn btn-primary btn-sm">Klein</button>
<button class="btn btn-primary btn-lg">Groot</button>

<!-- With icon -->
<button class="btn btn-primary">🛒 Toevoegen</button>

<!-- Icon only -->
<button class="btn btn-ghost btn-icon" aria-label="Zoeken">🔍</button>
```

### Product Card

The most important component. Designed for garden hoses with specs, pricing, badges, and quick-add.

```html
<div class="product-card">
  <div class="product-card__image">
    <img src="hose.jpg" alt="Premium Tuinslang 25m" loading="lazy">
    <div class="product-card__badges">
      <span class="badge badge-sale">-20%</span>
    </div>
    <button class="product-card__wishlist" aria-label="Verlanglijst">🤍</button>
  </div>

  <div class="product-card__body">
    <span class="product-card__category">Tuinslangen</span>
    <h3 class="product-card__title">
      <a href="/product/premium-tuinslang">Premium Flexibele Tuinslang 25m — ½″</a>
    </h3>
    <div class="product-card__specs">
      <span class="product-card__spec">📏 25 meter</span>
      <span class="product-card__spec">💧 ½ inch</span>
      <span class="product-card__spec">🔵 30 bar</span>
    </div>
    <div class="product-card__rating">
      <span class="product-card__stars">★★★★★</span>
      <span class="product-card__rating-count">(47)</span>
    </div>
  </div>

  <div class="product-card__footer">
    <div class="product-card__price">
      <span class="product-card__price-current">€39,95</span>
      <span class="product-card__price-original">€49,95</span>
      <span class="product-card__price-vat">incl. BTW</span>
    </div>
    <button class="product-card__add-btn">🛒 Toevoegen</button>
  </div>
</div>
```

### Badges

```html
<span class="badge badge-primary">Tuinslang</span>
<span class="badge badge-sale">-25%</span>
<span class="badge badge-new">NIEUW</span>
<span class="badge badge-stock">Op voorraad</span>
<span class="badge badge-stock badge-stock--low">Nog 3 stuks</span>
<span class="badge badge-stock badge-stock--out">Niet op voorraad</span>
```

### Forms

```html
<div class="form-group">
  <label class="form-label">E-mailadres</label>
  <input type="email" class="form-input" placeholder="jan@voorbeeld.be">
  <span class="form-hint">We delen uw e-mail nooit.</span>
</div>

<!-- Search -->
<input type="text" class="form-input search-input" placeholder="Zoek tuinslangen...">

<!-- Error state -->
<input type="text" class="form-input form-input--error" value="123">
<span class="form-error">Ongeldige postcode.</span>

<!-- Checkbox -->
<label class="form-check">
  <input type="checkbox"> Gratis verzending
</label>
```

### Navigation

```html
<div class="usp-bar">
  <span class="usp-bar__item">🚚 Gratis verzending vanaf €50</span>
  <span class="usp-bar__item">↩️ 30 dagen retour</span>
  <span class="usp-bar__item">🇧🇪 Belgisch bedrijf</span>
</div>

<nav class="navbar">
  <div class="container">
    <div class="navbar__main">
      <a href="/" class="navbar__logo">🌿 Tuinslangen.be</a>
      <div class="navbar__search">
        <input class="form-input search-input" placeholder="Zoek...">
      </div>
      <div class="navbar__actions">
        <a href="/cart" class="navbar__action">
          <span class="navbar__action-icon">🛒<span class="navbar__cart-count">3</span></span>
        </a>
      </div>
    </div>
    <div class="navbar__categories">
      <a href="#" class="navbar__cat-link navbar__cat-link--active">Tuinslangen</a>
      <a href="#" class="navbar__cat-link">Koppelingen</a>
    </div>
  </div>
</nav>
```

### Hero Section

```html
<section class="hero">
  <div class="container">
    <div class="hero__content">
      <h1 class="hero__title">Kwaliteitstuinslangen voor elke tuin</h1>
      <p class="hero__subtitle">Snel geleverd in heel België.</p>
      <div class="hero__actions">
        <button class="btn btn-accent btn-lg">Shop nu</button>
      </div>
    </div>
  </div>
</section>
```

### Filters / Facets

```html
<div class="active-filters">
  <span class="filter-chip">½ inch <button class="filter-chip__remove">×</button></span>
</div>

<div class="filters">
  <div class="filter-group">
    <div class="filter-group__title">Categorie ▾</div>
    <div class="filter-group__options">
      <div class="filter-option">
        <label class="form-check"><input type="checkbox"> Tuinslangen</label>
        <span class="filter-option__count">42</span>
      </div>
    </div>
  </div>
</div>
```

### Alerts

```html
<div class="alert alert-success">✅ Product toegevoegd!</div>
<div class="alert alert-warning">⚠️ Nog maar 3 op voorraad!</div>
<div class="alert alert-error">❌ Betaling mislukt.</div>
<div class="alert alert-info">ℹ️ Gratis verzending vanaf €50.</div>
```

### Layout Grid

```html
<div class="container">
  <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4">
    <!-- Product cards -->
  </div>
</div>
```

### Loading Skeleton

```html
<div class="skeleton skeleton--image"></div>
<div class="skeleton skeleton--title"></div>
<div class="skeleton skeleton--text"></div>
```

---

## Responsive Grid

| Breakpoint | Columns | Container Max |
|------------|---------|---------------|
| < 640px | 1 | 100% |
| 640px+ | 2 | 640px |
| 768px+ | 2–3 | 768px |
| 1024px+ | 3–4 | 1024px |
| 1280px+ | 4–5 | 1280px |
| 1440px+ | — | 1440px |

Grid gap: `--grid-gap` (24px default). Use `.grid` + responsive column classes.

---

## Iconography

**Recommended:** [Lucide Icons](https://lucide.dev/) (MIT licensed, 1500+ icons)

- Default size: 24×24px (20px compact, 16px inline)
- Stroke: 1.5px
- Color: `currentColor`
- Always pair with text labels or `aria-label`
- Consistent with the clean, modern aesthetic

---

## Accessibility

- All interactive elements have `:focus-visible` styles
- Color contrast meets WCAG AA (4.5:1 for text)
- `prefers-reduced-motion` support disables animations
- Semantic HTML throughout
- Form inputs have associated labels
- Icon-only buttons require `aria-label`
- `.sr-only` utility for screen-reader-only text

---

## Belgian Market Notes

- **Language:** Default Dutch (NL-BE), with FR support via `lang` attribute
- **Currency:** EUR with Belgian formatting (€39,95 — comma as decimal)
- **VAT:** Always show "incl. BTW" / "TVA incluse"
- **Payment methods:** Bancontact (primary), Visa, Mastercard, iDEAL, PayPal, KBC
- **Trust signals:** Belgian company badge, fast delivery, 30-day returns
- **Legal:** BTW/TVA number in footer, comply with Belgian e-commerce regulations

---

## License

MIT — Built for Tuinslangen.be
