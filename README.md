
# SauceDemo - Playwright E2E Automation

An end-to-end test automation project for [SauceDemo](https://www.saucedemo.com/) using **Playwright** and **TypeScript**.

This project demonstrates practical QA Automation skills, including Page Object Model (POM), reusable fixtures, cross-browser testing, test data management, automated test execution, and test reporting with Allure.

## Tech Stack

- **Language:** TypeScript
- **Automation Framework:** Playwright
- **Test Runner:** Playwright Test
- **Design Pattern:** Page Object Model (POM)
- **Test Reporting:** Allure Report, Playwright HTML Report
- **Browsers:** Chromium, Firefox, WebKit
- **Version Control:** Git & GitHub
- **CI/CD:** GitHub Actions
- **Runtime:** Node.js
- **Package Manager:** npm

## Test Coverage

This project includes **31 end-to-end test scenarios** covering five main modules.

| Module | Test Scenarios |
|---|---:|
| Login | 6 |
| Inventory | 12 |
| Cart | 4 |
| Checkout | 8 |
| Logout | 1 |
| **Total** | **31** |

### Cross-Browser Testing

All 31 test scenarios are configured to run on:

- Chromium
- Firefox
- WebKit

**Total configured test executions: 93**

### Covered Scenarios

**Login**
- Successful login
- Invalid password
- Empty username
- Empty password
- Locked-out user validation
- Empty username and password

**Inventory**
- Inventory page validation
- Product count verification
- Product sorting by name (A to Z)
- Product sorting by name (Z to A)
- Product sorting by price (low to high)
- Product sorting by price (high to low)
- Add product to cart
- Remove product from cart
- Add multiple products to cart
- Verify multiple products in cart
- Remove one product from cart
- Remove all products from cart

**Cart**
- Verify added products
- Remove products from cart
- Continue shopping
- Proceed to checkout

**Checkout**
- Checkout information page validation
- Empty first name validation
- Empty last name validation
- Empty postal code validation
- Successful order completion
- Cancel checkout
- Order total calculation
- Product price verification

**Logout**
- Successful logout

## Project Structure

```text
saucedemo-qa/
│
├── pages/
│   ├── LoginPage.ts
│   ├── InventoryPage.ts
│   ├── CartPage.ts
│   └── CheckoutPage.ts
│
├── fixtures/
│   └── test-fixtures.ts
│
├── test-data/
│   └── users.ts
│
├── tests/
│   ├── login.spec.ts
│   ├── inventory.spec.ts
│   ├── cart.spec.ts
│   ├── checkout.spec.ts
│   └── logout.spec.ts
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── playwright.config.ts
├── tsconfig.json
├── package.json
├── package-lock.json
└── README.md
```

## Installation

### Prerequisites

- Node.js (LTS)
- npm
- Git
- Java 17 (required for Allure Report)

### Clone the repository

```bash
git clone https://github.com/MaryamKordi-Qa/saucedemo-playwright-e2e.git saucedemo-qa
cd saucedemo-qa
```

### Install dependencies

```bash
npm ci
```

### Install Playwright browsers

```bash
npx playwright install
```

## Running Tests

### Run all tests

```bash
npm test
```

### Run tests in a specific browser

**Chromium**

```bash
npm run test:chromium
```

**Firefox**

```bash
npm run test:firefox
```

**WebKit**

```bash
npm run test:webkit
```

### Run a specific test file

```bash
npx playwright test tests/login.spec.ts
```

### Run tests in headed mode

```bash
npx playwright test --headed
```

### List all tests without running them

```bash
npx playwright test --list
```

### TypeScript Type Check

```bash
npm run typecheck
```

## Test Reports

### Playwright HTML Report

After test execution, open the HTML report using:

```bash
npm run report
```

### Allure Report

Generate the Allure report:

```bash
npm run allure:generate
```

Open the report:

```bash
npm run allure:open
```

Allure reports provide test categorization using:

- Epic
- Feature
- Story
- Severity

## CI/CD

GitHub Actions is configured to automatically execute the Playwright test suite on every push and pull request targeting the `main` and `master` branches.

The workflow performs the following steps:

- Checks out the repository.
- Sets up Node.js and Java 17.
- Installs project dependencies using `npm ci`.
- Runs TypeScript type checking.
- Installs Playwright browsers and system dependencies.
- Executes the automated test suite across Chromium, Firefox, and WebKit.
- Generates the Allure test report when test results are available.
- Uploads Playwright HTML and Allure reports as workflow artifacts.

The workflow also uses retries in CI to help handle intermittent test failures.

This setup supports automated cross-browser testing and provides reports for reviewing test execution results.

## Test Configuration

The Playwright configuration includes:

- Fully parallel test execution.
- CI-specific retry settings.
- Single worker execution in CI.
- Custom action and navigation timeouts.
- Automatic screenshots on test failure.
- Video recording retained on failure.
- Trace collection retained on failure.
- Multiple browser projects.

These settings help improve test execution reliability and simplify debugging.

## Key Automation Concepts

- Page Object Model (POM)
- Reusable custom fixtures
- Cross-browser testing
- Test data management
- UI assertions and validations
- Test categorization and reporting
- TypeScript type checking
- Automated CI execution

## Project Screenshots

### GitHub Repository

![GitHub Repository](screenshots/github-repository.png)

### GitHub Actions - Successful Execution

![GitHub Actions Success](screenshots/github-actions-success.png)

### Allure Report - Overview

![Allure Overview](screenshots/allure-overview.png)

### Allure Report - Features

![Allure Features](screenshots/allure-features.png)

## Project Goal

The goal of this project is to demonstrate practical QA Automation skills using Playwright and TypeScript, with a focus on maintainable test architecture, reusable components, reliable test execution, cross-browser testing, CI/CD integration, and clear test reporting.
