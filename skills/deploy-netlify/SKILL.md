---
name: deploy-netlify
description: Deploy a website to Netlify via CLI. Use when deploying sites, pushing to production, or publishing website changes.
---

# Netlify Deployment

## Pre-Deploy Checks

1. Verify the site builds without errors locally
2. Check that all links, images, and assets resolve correctly
3. Confirm no hardcoded localhost URLs remain
4. Verify forms have `netlify` attribute if using Netlify Forms
5. Check `_redirects` or `netlify.toml` for proper routing

## Deploy Steps

1. Ensure `netlify-cli` is installed: `npm install -g netlify-cli` or `brew install netlify-cli`
2. Check auth status: `netlify status`
3. If not linked, link the site: `netlify link`
4. For preview deploy: `netlify deploy`
5. For production deploy: `netlify deploy --prod`

## Post-Deploy

1. Verify the live URL loads correctly
2. Test all forms submit properly
3. Check mobile responsiveness
4. Verify SSL certificate is active
5. Test any Netlify Functions or serverless endpoints

## Common Projects & Sites

Reference the project memory files to find the correct Netlify site name for each project. Always confirm which site before deploying.

## Gotchas

- Always deploy from the correct publish directory (usually `./` for static HTML sites)
- Netlify Functions must be in a `netlify/functions/` directory
- Environment variables set in Netlify UI are NOT available at build time for static sites
- Large media files (>100MB) should use Netlify Large Media or external CDN
