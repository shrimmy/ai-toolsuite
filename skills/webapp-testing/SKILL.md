---
name: webapp-testing
description: >
  Toolkit for testing local web applications using Playwright.
  Supports screenshot capture, DOM inspection, browser log analysis, and headless CI execution.
activation: When the user needs to test or debug a web application in the browser.
use_when:
  - Testing frontend functionality
  - Debugging UI behavior
  - Capturing browser screenshots
  - Viewing browser console logs
  - Verifying responsive layouts
  - Running end-to-end browser tests
---

# Web App Testing Skill

## Summary

Provides browser automation for testing local web applications using Playwright. Covers navigating pages, interacting with elements, capturing screenshots, reading console logs, and asserting page state.

## Prerequisites

- Node.js 18+ installed
- Playwright available (`npx playwright install` to download browsers)

## Procedure

### 1. Set Up Playwright

```bash
# Install Playwright and browser binaries
npm init -y
npm install -D @playwright/test
npx playwright install
```

### 2. Navigate to the Target URL

```javascript
const { chromium } = require('playwright');

const browser = await chromium.launch({ headless: true });
const page = await browser.newPage();
await page.goto('http://localhost:3000');
```

### 3. Interact with the Page

```javascript
// Click a button
await page.click('button#submit');

// Fill a form field
await page.fill('input[name="email"]', 'test@example.com');

// Select from a dropdown
await page.selectOption('select#role', 'admin');

// Wait for navigation or network idle
await page.waitForLoadState('networkidle');
```

### 4. Capture Screenshots

```javascript
// Full page screenshot
await page.screenshot({ path: 'full-page.png', fullPage: true });

// Element screenshot
await page.locator('.dashboard').screenshot({ path: 'dashboard.png' });
```

### 5. Inspect the DOM

```javascript
// Get text content
const heading = await page.textContent('h1');

// Check visibility
const isVisible = await page.isVisible('.error-message');

// Get attribute value
const href = await page.getAttribute('a.nav-link', 'href');

// Evaluate in browser context
const count = await page.evaluate(() => document.querySelectorAll('.item').length);
```

### 6. Capture Browser Console Logs

```javascript
// Listen for console messages
page.on('console', msg => {
  console.log(`[${msg.type()}] ${msg.text()}`);
});

// Listen for uncaught exceptions
page.on('pageerror', error => {
  console.error('Uncaught exception:', error.message);
});
```

### 7. Assert Page State

```javascript
const { expect } = require('@playwright/test');

// Assert text content
await expect(page.locator('h1')).toHaveText('Dashboard');

// Assert element count
await expect(page.locator('.list-item')).toHaveCount(5);

// Assert URL
await expect(page).toHaveURL(/.*\/dashboard/);

// Assert element is visible
await expect(page.locator('.success-banner')).toBeVisible();
```

### 8. Clean Up

```javascript
await browser.close();
```

## Tips

- **Use headless mode for CI** — Set `headless: true` (the default) for automated pipelines. Use `headless: false` for local debugging to watch the browser.
- **Screenshot before and after** — Capture screenshots before and after interactions for visual diffing.
- **Set viewport for consistency** — Use `page.setViewportSize({ width: 1280, height: 720 })` to ensure consistent rendering across environments.
- **Use locators over selectors** — Prefer `page.locator()` over `page.$()` for auto-waiting and better assertions.
- **Network interception** — Use `page.route()` to mock API responses for isolated frontend testing.
- **Trace recording** — Enable `browser.newContext({ recordVideo: { dir: 'videos/' } })` to record test sessions for debugging failures.
- **Parallel execution** — Playwright Test runner supports `--workers=4` for parallel test execution.

## Common Issues

| Problem | Solution |
|---------|----------|
| Browser not found | Run `npx playwright install` to download browser binaries |
| Timeout waiting for selector | Increase timeout: `page.click('button', { timeout: 10000 })` |
| Element not interactable | Wait for element: `await page.waitForSelector('button', { state: 'visible' })` |
| Tests flaky in CI | Use `waitForLoadState('networkidle')` and avoid hard-coded waits |
| Screenshots differ across OS | Set explicit viewport size and use `--update-snapshots` for baseline updates |
