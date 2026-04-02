---
name: performance-check
description: Check website or app performance including load times, bundle size, and Core Web Vitals. Use when optimizing speed or diagnosing slow pages.
---

# Performance Check

## 1. Page Load Analysis

- Measure total page weight (HTML + CSS + JS + images + fonts)
- Count total HTTP requests
- Identify largest assets
- Check for render-blocking resources
- Verify gzip/brotli compression is enabled

## 2. Image Optimization

- Check image formats (prefer WebP/AVIF over PNG/JPEG)
- Verify images are appropriately sized (not 4000px wide for a 400px display)
- Check lazy loading on below-fold images (`loading="lazy"`)
- Look for missing width/height attributes (causes CLS)

## 3. JavaScript

- Check bundle size (flag anything over 200KB gzipped)
- Look for unused JS (dead code)
- Verify async/defer on non-critical scripts
- Check for expensive DOM operations in loops

## 4. CSS

- Check for unused CSS rules
- Verify critical CSS is inlined or loaded first
- Look for expensive selectors (deep nesting, universal selectors)
- Check for layout thrashing patterns

## 5. Caching

- Verify cache headers on static assets
- Check service worker configuration (if PWA)
- Verify CDN is being used for static assets

## Core Web Vitals Targets

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP | < 2.5s | 2.5s - 4.0s | > 4.0s |
| CLS | < 0.1 | 0.1 - 0.25 | > 0.25 |
| INP | < 200ms | 200ms - 500ms | > 500ms |

## Output

List findings by impact (high/medium/low) with specific fix recommendations and estimated improvement.
