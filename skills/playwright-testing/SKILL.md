---
name: playwright-testing
description: Browser automation and testing with Playwright. Use for web scraping, E2E testing, screenshot capture, and automated browser workflows.
---

# Playwright Browser Automation & Testing

## Setup
```bash
npm install playwright @playwright/test
npx playwright install chromium
```

## Common Use Cases

### Web Scraping
```typescript
import { chromium } from 'playwright';

const browser = await chromium.launch({ headless: true });
const page = await browser.newPage();
await page.goto('https://example.com');

// Wait for content to load
await page.waitForSelector('.target-element');

// Extract data
const data = await page.$$eval('.item', items =>
  items.map(item => ({
    title: item.querySelector('h3')?.textContent,
    link: item.querySelector('a')?.getAttribute('href'),
  }))
);

await browser.close();
```

### E2E Testing
```typescript
import { test, expect } from '@playwright/test';

test('user can log in', async ({ page }) => {
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/dashboard');
});
```

### Screenshot Capture
```typescript
await page.screenshot({ path: 'screenshot.png', fullPage: true });
// Element screenshot
const element = await page.$('.hero-section');
await element?.screenshot({ path: 'hero.png' });
```

### Form Automation
```typescript
await page.fill('input[name="name"]', 'Jacob Fischer');
await page.selectOption('select#state', 'MN');
await page.check('input[type="checkbox"]');
await page.click('button[type="submit"]');
```

### Network Interception
```typescript
await page.route('**/api/**', route => {
  console.log(route.request().url());
  route.continue();
});
```

## Best Practices
- Always use `headless: true` for automation
- Add proper waits (`waitForSelector`, `waitForNavigation`)
- Set reasonable timeouts (30s default)
- Use `page.evaluate()` for complex DOM operations
- Handle popups: `page.on('dialog', dialog => dialog.dismiss())`
- Respect robots.txt and rate limits when scraping
- Use stealth mode for sites with bot detection: `playwright-extra` + `puppeteer-extra-plugin-stealth`

## MCP Integration
When Playwright MCP is available, use it for:
- Automated testing of deployed sites
- Visual regression testing with screenshots
- Performance auditing
- Accessibility testing
- Cross-browser compatibility checks
