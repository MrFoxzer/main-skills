---
name: new-website
description: Scaffold a new static website project with standard structure, SEO, and Netlify deployment. Use when creating a new website from scratch.
---

# New Website Scaffold

## Setup Steps

1. **Create project directory** in the main workspace folder
2. **Create standard file structure**:

```
project-name/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── images/
│   └── (logos, hero images)
├── pages/
│   └── (additional HTML pages)
├── _redirects          (Netlify redirects)
├── robots.txt
├── sitemap.xml
└── netlify.toml        (if needed)
```

3. **HTML boilerplate** must include:
   - Responsive viewport meta tag
   - SEO meta tags (title, description, og tags)
   - Favicon link
   - Semantic HTML structure (header, nav, main, footer)
   - Mobile-responsive CSS
   - Smooth scroll behavior

4. **Standard features**:
   - Mobile hamburger menu
   - Scroll-to-top button
   - Contact form with Netlify Forms or external handler
   - Google Fonts loaded via `<link>`
   - Social media links in footer

5. **Create GitHub repo**: `gh repo create MrFoxzer/[project-name] --private --source=.`
6. **Deploy to Netlify**: `netlify init` and `netlify deploy --prod`

## Design Defaults

- Dark theme unless specified otherwise
- Clean, modern aesthetic
- Gradient accents
- Smooth animations and transitions
- Professional typography

## Gotchas

- Always add `.gitignore` before first commit
- Set up custom domain DNS after initial deploy
- Add `_redirects` file with `/* /index.html 200` for SPA routing if needed
