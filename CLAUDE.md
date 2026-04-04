# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo contains two example test suites that consume the [OpenMAQS TypeScript framework](https://github.com/jason-edstrom) packages (`@jason-edstrom/core` and `@jason-edstrom/playwright`). The framework packages are installed via `file:` paths and resolved as symlinks under each suite's `node_modules/@jason-edstrom/`.

## Commands

Both test suites (`core-vitest/` and `playwright-vitest/`) have the same scripts. Run them from within the relevant directory:

```bash
npm test              # Run tests once
npm run test:watch    # Run in watch mode
```

To run a single test file:
```bash
npx vitest run tests/example.test.ts
```

To run a single test by name:
```bash
npx vitest run --reporter=verbose -t "test name pattern"
```

## Architecture

### Test Suite Structure

There is no root `package.json` or NPM workspace — each directory is an independent Node project:

- **`core-vitest/`** — uses only `@jason-edstrom/core` (logging, config, soft assertions, driver management)
- **`playwright-vitest/`** — uses both `@jason-edstrom/core` and `@jason-edstrom/playwright` (browser automation)

### Framework Packages (published to GitHub Packages)

Both suites install `@jason-edstrom/*` from the GitHub Packages registry (`npm.pkg.github.com`). Each directory has a `.npmrc` that scopes `@jason-edstrom` to that registry and reads the auth token from `$GITHUB_TOKEN`.

`@jason-edstrom/core` provides:
- **Adapters** (`src/adapters/vitest.ts`) — `useMaqs()` composable hook that sets up a `BaseTestObject` per test
- **TestObject** — holds logger, soft assertions, config, and driver managers for a test run
- **SoftAssert** — collects failures and throws at the end of the test rather than immediately
- **MaqsConfig** — reads `maqs.config.json` from the project root

`@jason-edstrom/playwright` extends core with:
- **`useMaqsPlaywright()`** adapter — equivalent of `useMaqs()` but injects a Playwright `Page` instance
- **PlaywrightDriverManager** — manages browser/page lifecycle (initialized lazily, cleaned up after each test)

### Integration Pattern

Tests use the adapter hooks to get a `testObject` bound to the current Vitest test context:

```typescript
// core
import { useMaqs } from '@jason-edstrom/core/adapters/vitest';
const { testObject } = useMaqs();

// playwright
import { useMaqsPlaywright } from '@jason-edstrom/playwright/adapters/vitest';
const { testObject } = useMaqsPlaywright();
// testObject.page → Playwright Page instance
```

### Configuration

Each suite has a `maqs.config.json` that the framework reads at runtime. The Playwright suite's config controls browser type, headless mode, timeout, and base URL.

### TypeScript

Both suites use `"module": "NodeNext"` with `"verbatimModuleSyntax": true`, so all imports must include explicit `.js` extensions when importing local TypeScript files.
