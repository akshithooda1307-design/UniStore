# UniStore Responsive CSS Theme Guide

## 📋 Overview

The new responsive CSS theme (`/css/theme.css`) provides a complete design system with:
- **Design Tokens** — CSS variables for colors, typography, spacing, shadows, and transitions
- **Responsive Utilities** — Mobile-first responsive classes and grid systems
- **Reusable Components** — Buttons, cards, badges, modals, inputs
- **Animations** — Smooth transitions and micro-interactions
- **Accessibility** — WCAG 2.1 compliance with focus-visible, reduced-motion, color contrast

---

## 🎨 Design Tokens

### Colors

All colors are defined as CSS variables and can be overridden in `:root`:

```css
/* Primary palette */
--color-primary: #667eea;
--color-primary-dark: #3b5fcb;
--color-primary-light: #8fa5f5;
--color-secondary: #764ba2;
--color-accent: #f093fb;

/* Semantic colors */
--color-success: #27ae60;
--color-error: #e74c3c;
--color-warning: #f39c12;
--color-info: #3498db;

/* Neutral scale (0-7) */
--color-neutral-white: #ffffff;
--color-neutral-1: #f7f9fc;
--color-neutral-2: #ecf0f1;
--color-neutral-7: #2c3e50;
```

**Usage:**
```html
<div style="color: var(--color-primary);">Primary text</div>
<button style="background: var(--color-primary);">Primary button</button>
```

Or use utility classes:
```html
<p class="text-primary">Primary text</p>
<p class="text-success">Success message</p>
<div class="bg-primary-light">Light primary background</div>
```

### Typography

```css
--font-family-base: 'Inter', 'Segoe UI', ...;
--font-size-sm: 0.875rem;    /* 14px */
--font-size-base: 1rem;      /* 16px */
--font-size-lg: 1.125rem;    /* 18px */
--font-size-xl: 1.25rem;     /* 20px */
--font-size-2xl: 1.5rem;     /* 24px */
--font-size-3xl: 1.875rem;   /* 30px */
--font-size-4xl: 2.25rem;    /* 36px */

--font-weight-normal: 400;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-extrabold: 800;

--line-height-tight: 1.2;
--line-height-normal: 1.5;
--line-height-relaxed: 1.75;
```

### Spacing Scale

```css
--spacing-xs: 0.5rem;    /* 8px */
--spacing-sm: 0.75rem;   /* 12px */
--spacing-md: 1rem;      /* 16px */
--spacing-lg: 1.5rem;    /* 24px */
--spacing-xl: 2rem;      /* 32px */
--spacing-2xl: 3rem;     /* 48px */
--spacing-3xl: 4rem;     /* 64px */
```

### Border Radius

```css
--radius-sm: 0.375rem;   /* 6px */
--radius-md: 0.5rem;     /* 8px */
--radius-lg: 1rem;       /* 16px */
--radius-xl: 1.5rem;     /* 24px */
--radius-2xl: 2rem;      /* 32px */
--radius-full: 9999px;   /* pill-shaped */
```

### Shadows

```css
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
--shadow-2xl: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
```

Usage:
```html
<div style="box-shadow: var(--shadow-lg);">Card with large shadow</div>
```

---

## 📱 Responsive Utilities

### Breakpoints

- **Mobile:** < 640px
- **Tablet:** 640px - 1023px
- **Desktop:** 1024px+
- **Large:** 1280px+

### Responsive Display

```html
<!-- Hide on mobile -->
<nav class="hide-mobile">Desktop nav</nav>

<!-- Hide on tablet -->
<aside class="hide-tablet">Desktop sidebar</aside>

<!-- Hide on desktop -->
<button class="hide-desktop">Mobile menu</button>
```

### Flexbox Utilities

```html
<!-- Flex row with center alignment -->
<div class="flex-center">Centered content</div>

<!-- Flex space between -->
<div class="flex-between">
  <span>Left</span>
  <span>Right</span>
</div>

<!-- Column layout -->
<div class="flex flex-col flex-gap-md">
  <item>1</item>
  <item>2</item>
</div>
```

### Grid Utilities

```html
<!-- Auto-responsive grid -->
<div class="grid grid-auto">
  <card>1</card>
  <card>2</card>
  <card>3</card>
</div>

<!-- 2-column grid (mobile: 1 column) -->
<div class="grid grid-2">
  <item>1</item>
  <item>2</item>
</div>

<!-- 3-column grid (mobile: 1, tablet: 2) -->
<div class="grid grid-3">
  <item>1</item>
  <item>2</item>
  <item>3</item>
</div>
```

### Spacing Utilities

```html
<!-- Padding -->
<div class="p-md">Padding medium</div>
<div class="p-lg">Padding large</div>

<!-- Margin -->
<div class="m-md mb-lg">Margin & margin-bottom</div>
<div class="mt-lg">Margin top large</div>

<!-- Common pattern -->
<div class="mt-md mb-lg">Content with spacing</div>
```

### Text Utilities

```html
<p class="text-center">Centered text</p>
<p class="text-primary">Primary color</p>
<p class="text-bold">Bold text</p>
<p class="text-uppercase">UPPERCASE TEXT</p>
<p class="text-truncate">Long text that...</p>
```

---

## 🧩 Component System

### Button

**Basic buttons:**
```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-danger">Delete</button>
<button class="btn btn-success">Save</button>
```

**Button sizes:**
```html
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Default</button>
<button class="btn btn-primary btn-lg">Large</button>
```

**Button states:**
```html
<button class="btn btn-primary">Normal</button>
<button class="btn btn-primary" disabled>Disabled</button>
<button class="btn btn-primary btn-block">Full width</button>
```

### Card

**Basic card:**
```html
<div class="card">
  <div class="card-header">
    <h2 class="card-title">Card Title</h2>
  </div>
  <div class="card-body">
    Content here
  </div>
</div>
```

**Card with hover effect:**
```html
<div class="card hoverable">
  <h3 class="card-title">Hover me</h3>
  <p>Content</p>
</div>
```

**Elevated card:**
```html
<div class="card elevated">Premium card</div>
```

### Badge

```html
<span class="badge badge-primary">New</span>
<span class="badge badge-success">Approved</span>
<span class="badge badge-error">Error</span>
<span class="badge badge-warning">Warning</span>
```

### Input

**Basic input:**
```html
<input class="input" type="text" placeholder="Enter text">
<input class="input input-lg" type="text" placeholder="Large input">

<!-- With error state -->
<input class="input error" type="text" placeholder="Error">

<!-- With success state -->
<input class="input success" type="text" placeholder="Success">
```

### Modal

```html
<div class="modal-overlay" id="myModal">
  <div class="modal-dialog">
    <div class="modal-header">
      <h2 class="modal-title">Modal Title</h2>
      <button class="modal-close">&times;</button>
    </div>
    <div class="modal-body">
      Modal content here
    </div>
    <div class="modal-footer">
      <button class="btn btn-secondary">Cancel</button>
      <button class="btn btn-primary">Confirm</button>
    </div>
  </div>
</div>
```

---

## ⚡ Animations

Pre-built animation classes:

```html
<!-- Fade in -->
<div class="animate-fadeIn">Content</div>

<!-- Slide up -->
<div class="animate-slideUp">Content</div>

<!-- Slide down -->
<div class="animate-slideDown">Content</div>

<!-- Scale in -->
<div class="animate-scaleIn">Content</div>
```

Custom animations available:
- `fadeIn`, `fadeOut`
- `slideUp`, `slideDown`, `slideLeft`, `slideRight`
- `scaleIn`, `pulse`, `bounce`, `spin`

Use in CSS:
```css
.my-element {
  animation: slideUp var(--transition-base) ease;
}
```

---

## ♿ Accessibility Features

### Focus Visible

All interactive elements have visible focus rings:
```html
<button>Click me (press Tab)</button>
```

### Reduced Motion

Respects user's motion preferences:
```css
@media (prefers-reduced-motion: reduce) {
  /* Animations are disabled */
}
```

### Color Contrast

All text meets WCAG AA color contrast ratios.

### Screen Reader Only

Hide visual elements from sighted users but keep visible to readers:
```html
<span class="sr-only">For screen readers only</span>
```

---

## 📝 Usage Examples

### Product Card

```html
<div class="card hoverable">
  <img src="product.jpg" alt="Product">
  <div class="card-body">
    <h3>Product Name</h3>
    <p class="text-muted">₹399</p>
    <button class="btn btn-primary btn-block">Add to Cart</button>
  </div>
</div>
```

### Filter Section

```html
<div class="flex flex-wrap gap-md mb-lg">
  <button class="btn btn-primary btn-sm">All</button>
  <button class="btn btn-secondary btn-sm">Category 1</button>
  <button class="btn btn-secondary btn-sm">Category 2</button>
</div>
```

### Responsive Grid

```html
<div class="grid grid-auto">
  <article class="card">Content 1</article>
  <article class="card">Content 2</article>
  <article class="card">Content 3</article>
  <article class="card">Content 4</article>
</div>
```

### Header with Spacing

```html
<header class="p-lg mb-2xl">
  <div class="container flex-between">
    <h1>Logo</h1>
    <nav class="hide-mobile">Navigation</nav>
  </div>
</header>
```

### Form Layout

```html
<form class="flex flex-col flex-gap-md">
  <div>
    <label>Email</label>
    <input class="input" type="email" required>
  </div>
  <div>
    <label>Password</label>
    <input class="input" type="password" required>
  </div>
  <button class="btn btn-primary btn-block">Login</button>
</form>
```

---

## 🎯 Migration Checklist

✅ **Done:**
- Theme CSS created and linked to all pages
- Design tokens defined
- Responsive utilities built
- Component classes created
- Accessibility standards met

📋 **Next Steps:**
- Replace inline styles with utility classes
- Use design tokens for consistent theming
- Add more component variants as needed
- Create theme customization guide for admins

---

## 🔧 Customization

To customize the theme:

1. **Override in `:root`:**
   ```css
   :root {
     --color-primary: #your-color;
     --spacing-md: 1.2rem;
   }
   ```

2. **Create color variants:**
   ```css
   :root.dark-theme {
     --color-neutral-white: #1a1a1a;
     --color-neutral-7: #e0e0e0;
   }
   ```

3. **Add custom components:**
   ```css
   .card-alt {
     @extends .card;
     border: 2px solid var(--color-primary);
   }
   ```

---

## 📚 File Structure

```
/css/
  ├── theme.css       ← Design tokens, utilities, components
  ├── style.css       ← Project-specific styles (existing)
  ├── login.css       ← Login page styles
  └── mockup.css      ← Optional mockup styles
```

---

## 💡 Best Practices

1. **Use variables, not hardcoded colors**
   ```css
   /* ❌ Bad */
   color: #667eea;
   
   /* ✅ Good */
   color: var(--color-primary);
   ```

2. **Leverage spacing scale**
   ```css
   /* ❌ Bad */
   margin: 17px;
   
   /* ✅ Good */
   margin: var(--spacing-lg);
   ```

3. **Use semantic class names**
   ```html
   <!-- ❌ Bad -->
   <div class="red-box">Error</div>
   
   <!-- ✅ Good -->
   <div class="badge badge-error">Error</div>
   ```

4. **Mobile-first approach**
   ```css
   /* Base: mobile */
   .grid-auto {
     grid-template-columns: 1fr;
   }
   
   /* Tablet+ */
   @media (min-width: 640px) {
     .grid-auto {
       grid-template-columns: repeat(2, 1fr);
     }
   }
   ```

---

## 📞 Support

For issues or questions:
1. Check existing component examples
2. Review CSS variables in `:root`
3. Verify responsive breakpoint rules
4. Test with accessibility tools

---

**Last Updated:** March 2026  
**Version:** 1.0  
**Compatibility:** All modern browsers (Chrome, Firefox, Safari, Edge)
