---
name: frontend-design
description: Premium 2026 front-end design system. Use when building or redesigning websites, apps, landing pages, or any UI work.
---

# Premium Frontend Design System (2026)

## Design Philosophy
Build every interface to look like a premium SaaS product. Dark-first, futuristic, immersive.

## Core Design Tokens

### Color Palette
- Background: #050510 to #0a0a1a (near-black with blue undertone)
- Surface: rgba(255, 255, 255, 0.03) to rgba(255, 255, 255, 0.08)
- Primary accent: #a29bfe (soft purple)
- Secondary accent: #00f0ff (cyan)
- Tertiary: #f093fb (pink)
- Text primary: #ffffff
- Text secondary: rgba(255, 255, 255, 0.6)
- Success: #00d4aa, Error: #ff4757, Warning: #ffa502

### Aurora Background Effect
Animated gradient blobs that pulse and shift colors behind content:
```css
.aurora-blob {
  position: fixed;
  border-radius: 50%;
  filter: blur(120px);
  opacity: 0.15;
  animation: aurora-drift 8s ease-in-out infinite alternate;
}
```
Use 3 blobs: purple (top-left), cyan (bottom-right), pink (center) with different animation timings.

### Glassmorphism Cards
```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
}
```

### Bento Grid Layout
Use CSS Grid with varying span sizes for visual hierarchy:
- Hero cards: span 2 columns
- Standard cards: span 1 column
- Featured: span full width
- Gap: 20-24px

### Typography
- Headings: Inter or system-ui, weight 700-800
- Body: Inter or system-ui, weight 400
- Mono: JetBrains Mono for code/stats
- Gradient text: `background: linear-gradient(135deg, #a29bfe, #00f0ff); -webkit-background-clip: text;`

### Animations
- Entrance: fade-in + slide-up (0.6s ease-out, staggered 0.1s per element)
- Hover: translateY(-4px) + enhanced glow shadow
- Buttons: gradient background with glow shadow on hover
- Counters: animated number counting on scroll
- Word rotator: cycling through key phrases

### Buttons
```css
.btn-primary {
  background: linear-gradient(135deg, #a29bfe, #6c5ce7);
  border: none;
  border-radius: 12px;
  padding: 14px 32px;
  font-weight: 600;
  box-shadow: 0 4px 20px rgba(162, 155, 254, 0.3);
  transition: all 0.3s ease;
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(162, 155, 254, 0.5);
}
```

### Noise Texture Overlay
Add subtle noise for depth:
```css
.noise-overlay {
  position: fixed;
  inset: 0;
  background: url("data:image/svg+xml,...") repeat;
  opacity: 0.03;
  pointer-events: none;
  z-index: 9999;
}
```

## Component Patterns

### Navigation
- Sticky top bar with glass background
- Logo left, nav links center, CTA right
- Mobile: hamburger with slide-out panel

### Hero Section
- Large bold heading with gradient text
- Subtitle in muted text
- Word rotator for dynamic keywords
- Two CTAs: primary gradient + secondary outline
- Trust badges below (company logos, stats)

### Pricing Cards
- 3-tier layout (Starter, Pro, Enterprise)
- Featured card with glow border and "Most Popular" badge
- Glass card backgrounds
- Check marks for features, X for missing

### Dashboard Layout
- Left sidebar: glass background, nav icons + labels, user avatar at bottom
- Top bar: search, notifications, profile
- Main content: bento grid with stat cards, charts, activity feeds
- All cards use glassmorphism

## React Native (Mobile)
- Use expo-linear-gradient for gradient backgrounds
- Animated API for entrance animations and pulsing effects
- Use AuroraBackground component wrapping all screens
- GlassCard component for all card surfaces
- SecureStore for sensitive data

## Responsive Breakpoints
- Mobile: < 768px (single column, hamburger nav)
- Tablet: 768-1024px (2 columns)
- Desktop: > 1024px (full layout, 3-4 columns)

## Accessibility
- Maintain contrast ratios despite dark theme
- Focus states with visible outlines
- Reduced motion media query support
- Semantic HTML elements
