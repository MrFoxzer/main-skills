---
name: seo-check
description: Audit a website for SEO best practices including meta tags, structured data, and crawlability. Use when optimizing search rankings.
---

# SEO Audit

## 1. Meta Tags & Head

- Every page has a unique `<title>` (50-60 chars)
- Every page has a unique `<meta name="description">` (150-160 chars)
- Open Graph tags present: `og:title`, `og:description`, `og:image`, `og:url`
- Twitter Card tags present: `twitter:card`, `twitter:title`, `twitter:description`
- Canonical URL is set: `<link rel="canonical">`
- No duplicate title or description tags

## 2. Content & Structure

- One `<h1>` per page containing primary keyword
- Heading hierarchy is logical (h1 > h2 > h3, no skipping)
- Images have descriptive `alt` text with keywords where natural
- Internal linking between related pages
- Content is substantial (not thin pages)

## 3. Technical SEO

- `robots.txt` exists and is properly configured
- `sitemap.xml` exists and lists all important pages
- Site loads over HTTPS
- No broken links (internal or external)
- Clean URL structure (no query params for main pages)
- 301 redirects in place for any moved pages

## 4. Local SEO (for service businesses)

- NAP (Name, Address, Phone) is consistent across all pages
- Schema.org LocalBusiness structured data is present
- Google Business Profile link or embed
- Service area pages if targeting multiple locations
- Reviews/testimonials section

## 5. Performance (SEO Impact)

- Page load time under 3 seconds
- Core Web Vitals: LCP < 2.5s, CLS < 0.1, INP < 200ms
- Mobile-friendly (Google Mobile-First Indexing)

## Output

Provide a checklist with status (done/missing/needs fix) for each item, plus priority recommendations.
