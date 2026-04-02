---
name: website-audit
description: Audit a website for broken links, missing assets, accessibility issues, and HTML validity. Use when checking website quality.
---

# Website Quality Audit

## 1. Structure & HTML

- Validate HTML structure (proper nesting, closed tags)
- Check all pages have `<title>`, `<meta description>`, and `<meta viewport>`
- Verify favicon exists and loads
- Check `<html lang="">` attribute is set
- Ensure semantic HTML elements are used (header, nav, main, footer, section)

## 2. Links & Assets

- Find and report all broken internal links (404s)
- Check external links are valid
- Verify all images have `alt` attributes
- Check all CSS and JS files load correctly
- Verify fonts load (no FOUT/FOIT issues)

## 3. Accessibility (a11y)

- Sufficient color contrast ratios (4.5:1 minimum)
- All interactive elements are keyboard-accessible
- Form inputs have associated labels
- Skip navigation link exists
- ARIA attributes are used correctly

## 4. Mobile & Responsive

- Viewport meta tag is set correctly
- Content doesn't overflow on mobile widths (320px-768px)
- Touch targets are at least 44x44px
- No horizontal scrolling on mobile
- Images are responsive (srcset or max-width: 100%)

## 5. Performance Quick Check

- Images are optimized (WebP where possible, compressed)
- CSS/JS is minified for production
- No render-blocking resources in `<head>` without async/defer
- Lazy loading on below-fold images

## Output

Provide a scorecard: Pass / Needs Work / Fail for each category with specific issues and fixes.
