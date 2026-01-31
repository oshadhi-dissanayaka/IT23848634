# ✍️ Singlish to Sinhala Automation Suite

**Framework:** Playwright + TypeScript  
**Purpose:** Validate Singlish → Sinhala translations on [Swift Translator](https://www.swifttranslator.com/)

## Why It's Special
- Human-like typing (`.type()` with 150ms delay) triggers translations correctly  
- Regex wait (`/[\u0D80-\u0DFF]/`) ensures Sinhala text is ready  
- Data-driven (`testData.json`) for easy test case addition  

## Structure
- `tests/singlish_test.spec.ts` – main test  
- `testData.json` – inputs/outputs  
- `playwright.config.ts` – Headed mode, screenshots, tracing  

## Run
```bash
npm install
npx playwright test --project=chromium
npx playwright show-report
