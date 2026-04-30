# UniStore Responsive Design Specification

## 🎯 Responsive Architecture

This document details the responsive design system, breakpoints, and grid layouts for all device types.

---

## 📏 Breakpoints & Device Coverage

| Label | Width | Device Type | Use Case |
|-------|-------|-------------|----------|
| Mobile | < 640px | Phone (iPhone SE to 12) | Touch-first, single column |
| Tablet | 640px - 1023px | iPad, medium tablets | 2-column layouts |
| Desktop | 1024px - 1279px | Laptops, desktop monitors | 3-4 column layouts |
| Wide | 1280px+ | Large monitors, ultrawide | Maximum width container |

---

## 📱 Mobile-First Approach

All base styles target mobile (< 640px), then enhanced with media queries:

```css
/* Mobile base (always active) */
.grid-auto {
  grid-template-columns: 1fr;
  gap: var(--spacing-md);
}

/* Tablet+: 2 columns */
@media (min-width: 640px) {
  .grid-auto {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop+: 3-4 columns */
@media (min-width: 1024px) {
  .grid-auto {
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  }
}
```

---

## 🎨 Layout Patterns

### 1. Container System

```html
<!-- Full width on mobile, constrained on desktop -->
<div class="container">
  <h1>Content</h1>
</div>

<!-- Responsive padding -->
<!-- Mobile: 1rem (16px) -->
<!-- Desktop: 1.5rem (24px) -->
```

**Container max-widths:**
- `.container.sm`: 640px
- `.container.md`: 768px
- `.container.lg`: 1024px
- `.container.xl`: 1280px
- `.container.2xl`: 1400px

### 2. Grid Layouts

#### Auto-responsive Grid (Recommended)
```html
<div class="grid grid-auto">
  <div class="card">Item 1</div>
  <div class="card">Item 2</div>
  <div class="card">Item 3</div>
</div>
```

**Responsive behavior:**
```
Mobile (< 640px):   1 column
Tablet (640-1023px): 2 columns  
Desktop (1024px+):   3+ columns (auto-fit)
```

#### Fixed Grid Layouts
```html
<!-- 2-column: Mobile=1, Tablet+=2 -->
<div class="grid grid-2">
  <item>1</item>
  <item>2</item>
</div>

<!-- 3-column: Mobile=1, Tablet=2, Desktop=3 -->
<div class="grid grid-3">
  <item>1</item>
  <item>2</item>
  <item>3</item>
</div>

<!-- 4-column: Mobile=1, Tablet=2, Desktop=4 -->
<div class="grid grid-4">
  <item>1</item>
  <item>2</item>
  <item>3</item>
  <item>4</item>
</div>
```

### 3. Flexbox Layouts

```html
<!-- Horizontal flex (mobile: stacks) -->
<div class="flex flex-gap-md">
  <aside>Sidebar</aside>
  <main>Content</main>
</div>

<!-- Vertical flex -->
<div class="flex flex-col flex-gap-lg">
  <header>Header</header>
  <content>Content</content>
  <footer>Footer</footer>
</div>

<!-- Space between (perfect for header) -->
<div class="flex-between">
  <logo>Logo</logo>
  <nav>Nav</nav>
</div>
```

---

## 📋 Page Layout Examples

### Homepage Layout

```
Mobile (< 640px):
┌─────────────────┐
│    HEADER       │
├─────────────────┤
│     HERO        │
├─────────────────┤
│  SEARCH (full)  │
├─────────────────┤
│   PRODUCTS      │
│   (1 column)    │
└─────────────────┘

Tablet (640-1023px):
┌───────────────────────────┐
│        HEADER             │
├─────────┬─────────────────┤
│SIDEBAR  │   HERO          │
│CATEGORIES
│         │   SEARCH        │
├─────────┤                 │
│         │   PRODUCTS      │
│         │   (2 columns)   │
│         │                 │
└─────────┴─────────────────┘

Desktop (1024px+):
┌─────────────────────────────────────┐
│           HEADER                    │
├──────────────┬─────────────────────┤
│  SIDEBAR     │       HERO          │
│              │       SEARCH        │
│ CATEGORIES   │   PRODUCTS (3-4)    │
│              │                     │
│              │                     │
└──────────────┴─────────────────────┘
```

### Product Grid Responsive Behavior

```css
/* Grid for product listings */
.product-grid {
  display: grid;
  gap: var(--spacing-lg);
}

/* Mobile: 1 column */
@media (max-width: 639px) {
  .product-grid {
    grid-template-columns: 1fr;
  }
}

/* Tablet: 2 columns */
@media (min-width: 640px) and (max-width: 1023px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-md);
  }
}

/* Desktop: 3-4 columns */
@media (min-width: 1024px) {
  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  }
}

/* Large desktop: Wider cards */
@media (min-width: 1280px) {
  .product-grid {
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  }
}
```

---

## 📐 Responsive Component Sizing

### Typography

```
Mobile:
h1: 1.5rem (24px)
h2: 1.25rem (20px)
h3: 1.125rem (18px)
body: 1rem (16px)

Desktop:
h1: 2.25rem (36px)
h2: 1.875rem (30px)
h3: 1.25rem (20px)
body: 1rem (16px)
```

### Spacing

```
Mobile:   16px (var(--spacing-md))
Tablet:   20px (var(--spacing-lg))
Desktop:  24px (var(--spacing-lg))
```

### Button Padding

```
Mobile:  12px 20px (small)
Desktop: 14px 28px (normal)
```

### Card Width

```
Mobile:  100% - 16px padding
Tablet:  (50% width) - gap
Desktop: (33% width) - gap
```

---

## 🔄 Common Responsive Patterns

### Navigation

**Mobile:**
```html
<nav class="hide-mobile">Desktop nav (hidden)</nav>
<button class="hide-desktop" id="menuBtn">☰ Menu</button>
<nav id="mobileMenu" class="hide-desktop">Mobile nav</nav>
```

**Desktop:**
```html
<nav>Horizontal nav bar (visible)</nav>
```

### Sidebar + Content

**Mobile:**
```html
<div class="flex flex-col">
  <sidebar class="mb-lg">Sidebar first</sidebar>
  <main>Content</main>
</div>
```

**Desktop:**
```html
<div class="flex flex-gap-2xl">
  <sidebar style="flex: 0 0 280px">Fixed width</sidebar>
  <main style="flex: 1">Flexible content</main>
</div>
```

### Hero Section

```html
<section class="hero">
  <div class="container flex flex-col flex-gap-lg">
    <!-- Mobile: single column, stacked -->
    <!-- Desktop: 2-column grid -->
    <div class="hero-text">
      <h1>Title</h1>
      <p>Description</p>
    </div>
    <div class="hero-image">
      <img src="image.jpg">
    </div>
  </div>
</section>

<style>
  @media (min-width: 1024px) {
    .hero {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 2rem;
    }
  }
</style>
```

### Filterable Grid

```html
<!-- Filters always visible on desktop, collapsible on mobile -->
<div class="page-wrapper">
  <aside class="filters hide-tablet">
    <h3>Filters</h3>
    <!-- Filters -->
  </aside>
  
  <main>
    <div class="product-grid">
      <!-- Products -->
    </div>
  </main>
</div>

<style>
  .page-wrapper {
    display: flex;
    gap: var(--spacing-lg);
  }
  
  @media (max-width: 1023px) {
    .page-wrapper {
      flex-direction: column;
    }
    
    .filters {
      order: 2; /* Move below products */
    }
  }
</style>
```

---

## 🎮 Interactive Elements

### Touch Targets (Mobile)

Minimum touch target size: **44x44px** or **10x10mm**

```html
<!-- Good: 44x44 minimum -->
<button class="btn btn-primary" style="min-height: 44px; min-width: 44px;">
  <i class="fa fa-cart"></i> Add
</button>

<!-- Good: padding creates size -->
<button class="btn btn-primary" style="padding: 12px 20px;">
  Click me
</button>

<!-- Bad: Too small -->
<button style="padding: 4px 8px;">Tiny</button>
```

### Spacing Between Touch Targets

```css
/* Minimum 8px gutter between touch targets */
.button-group {
  display: flex;
  gap: var(--spacing-md); /* 16px minimum */
}
```

### Mobile Gestures

```html
<!-- Swipe-friendly product carousel -->
<div class="carousel" style="touch-action: pan-y pinch-zoom;">
  <div class="carousel-items" style="overflow-x: auto;">
    <item>1</item>
    <item>2</item>
    <item>3</item>
  </div>
</div>
```

---

## 🔍 Testing Checklist

### Mobile (iPhone 12, SE)
- [ ] All text readable (16px+ base)
- [ ] Buttons 44x44px or larger
- [ ] Single column layout
- [ ] Hamburger menu shows
- [ ] Images scale properly
- [ ] No horizontal scroll
- [ ] Spacing adequate

### Tablet (iPad)
- [ ] 2-column grid displays
- [ ] Sidebar visible or accessible
- [ ] Keyboard input works
- [ ] Images optimized
- [ ] Flexbox wraps correctly

### Desktop (1920x1080)
- [ ] All 3-4 column layouts display
- [ ] Sidebar sticky/fixed works
- [ ] Hover states visible
- [ ] No layout shift on scroll
- [ ] Images sharp on 2x displays

### Responsive Testing Tools

```bash
# Chrome DevTools
1. Open DevTools (F12)
2. Toggle Device Toolbar (Ctrl+Shift+M)
3. Test various device presets

# Manual Testing
Firefox: Responsive Design Mode (Ctrl+Shift+M)
Safari: Develop > Enter Responsive Design Mode
```

---

## 🚀 Performance Considerations

### Mobile Optimization

```css
/* Reduce animations on mobile */
@media (max-width: 640px) {
  * {
    animation-duration: 0.15s !important;
    transition-duration: 0.15s !important;
  }
}

/* Reduce shadow complexity */
.card {
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

@media (min-width: 1024px) {
  .card {
    box-shadow: var(--shadow-lg);
  }
}
```

### Image Optimization

```html
<!-- Responsive images -->
<picture>
  <source media="(min-width: 1024px)" srcset="desktop.jpg">
  <source media="(min-width: 640px)" srcset="tablet.jpg">
  <img src="mobile.jpg" alt="Responsive image">
</picture>

<!-- Or use srcset -->
<img 
  src="image-small.jpg"
  srcset="
    image-small.jpg 640w,
    image-medium.jpg 1024w,
    image-large.jpg 1280w"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  alt="Responsive">
```

---

## 📊 Implementation Status

✅ **Completed:**
- Mobile-first CSS architecture
- Responsive breakpoints defined
- Grid system implemented
- Flexbox utilities created
- Touch-friendly sizing
- Accessibility compliance

🔄 **In Progress:**
- Integration with existing pages
- Testing on real devices

📋 **Future Enhancements:**
- CSS Grid advanced layouts
- Container queries for sub-components
- Dark mode support
- Print stylesheet

---

## 📞 Quick Reference

```html
<!-- Mobile-first grid (auto-responsive) -->
<div class="grid grid-auto"></div>

<!-- Flex row with gaps -->
<div class="flex flex-gap-md"></div>

<!-- Flex column stack -->
<div class="flex flex-col flex-gap-lg"></div>

<!-- Full-width container with padding -->
<div class="container"></div>

<!-- Hide on mobile -->
<nav class="hide-mobile"></nav>

<!-- Hide on desktop -->
<button class="hide-desktop"></button>

<!-- Responsive text -->
<h1 style="font-size: clamp(1.5rem, 5vw, 2.25rem);">
  Responsive heading
</h1>
```

---

**Last Updated:** March 2026  
**Version:** 1.0  
**Compatibility:** All modern browsers with CSS3 support
