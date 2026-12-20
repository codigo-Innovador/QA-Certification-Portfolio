# SauceDemo – Playwright Test Automation

## Project Overview

This project demonstrates automated end-to-end testing of the SauceDemo web application using Playwright and TypeScript.

**Application:** https://www.saucedemo.com/

## Test Coverage

### Successful Login

- Navigate to the SauceDemo login page.
- Enter valid user credentials.
- Submit the login form.
- Verify successful authentication by asserting that the Products page is displayed.

## Tools and Technologies

- Playwright
- TypeScript
- Node.js
- npm

## Project Files

- `login.spec.ts` – Automated login test script.
- `package.json` – Project configuration and dependencies.
- `package-lock.json` – Dependency version management.

## Setup and Execution

### Prerequisites

- Node.js 20 or later
- npm

### Install Dependencies

```bash
npm ci
```

### Install Playwright Browsers

```bash
npx playwright install
```

### Run Automated Tests

```bash
npx playwright test
```

### Run Tests with a Visible Browser

```bash
npx playwright test --headed
```

## Test Execution Results

- Total tests executed: 1
- Passed: 1
- Failed: 0
- Execution time: 3.1 seconds

## Skills Demonstrated

- End-to-end test automation
- Playwright locator strategies
- Automated user interactions
- Assertions and validation
- Test execution and result analysis
- Dependency management and reproducibility
