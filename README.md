<!-- [MD] # = sabse bada heading: repo ka naam -->
# Playwright Practice

<!-- [MD] ek line: repo kya hai, sach sach -->
My Playwright (JavaScript) learning repository. I practice UI test automation on public demo sites.

## Tech stack
<!-- [MD] - se bullet banta hai -->
- Playwright Test (JavaScript, ES modules)
- Node.js

## Practice sites
- [Sauce Demo](https://www.saucedemo.com) - login, products, cart, checkout
- [The Internet](https://the-internet.herokuapp.com) - alerts, iframes, uploads, drag and drop

## Config highlights
<!-- [MD] jo playwright.config.js me sach me hai wahi likho -->
- `baseURL` set to Sauce Demo
- `testIdAttribute: 'data-test'`
- Runs on Chromium, Firefox and WebKit
- HTML report, trace on first retry

## How to run
<!-- [MD] teen backtick ke beech code dabba -->
```bash
npm ci
npx playwright install
npx playwright test
npx playwright show-report
```

## Status
<!-- [MD] [x] = ho gaya, [ ] = baaki -->
- [x] Project setup and config
- [ ] Tests (adding soon)
- [ ] Page Object Model
- [ ] CI with GitHub Actions