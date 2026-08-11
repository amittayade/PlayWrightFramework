# PlayWrightFramework

PlayWrightFramework for UI and API Automation built with [Playwright](https://playwright.dev/) and TypeScript.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- npm

## Setup

```bash
npm install
npx playwright install
```

## Folder Structure

```
├── src/
│   ├── api/             → API clients
│   ├── config/          → Environment configuration
│   ├── fixtures/        → Custom Playwright fixtures
│   ├── pages/           → Page Object Model
│   ├── testdata/        → Test data
│   ├── tests/           → Test cases
│   └── utils/           → Reusable utilities
│
├── docs/                → Documentation
├── rules/               → Framework conventions/rules
├── .github/             → CI/CD workflows
│
├── .env                 → Environment variables (gitignored)
├── package.json
├── playwright.config.ts
└── tsconfig.json
```

## Configuration

| File                     | Purpose                                  |
| ------------------------ | ---------------------------------------- |
| `playwright.config.ts`   | Playwright test runner configuration     |
| `tsconfig.json`          | TypeScript compiler configuration        |
| `.env`                   | Environment variables (copy to `.env`)   |
| `.github/workflows/playwright.yml` | CI pipeline                     |

## Running Tests

```bash
# Run all tests
npx playwright test

# Run a single test file
npx playwright test src/tests/example.spec.ts

# Run in headed mode
npx playwright test --headed

# Open the HTML report
npx playwright show-report
```

## Environment Variables

Create a `.env` file in the project root:

```
BASE_URL=
USERNAME=
PASSWORD=
```

## CI/CD

A GitHub Actions workflow runs the tests on every push/PR. See `.github/workflows/playwright.yml` for details.
