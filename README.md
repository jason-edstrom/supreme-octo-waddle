# OpenMAQS TypeScript — Template Test Suites

Starter test suites built on the [OpenMAQS TypeScript framework](https://github.com/jason-edstrom). Clone this repo and use either suite as a starting point for your own test project.

## Suites

| Directory | What it shows |
|---|---|
| `core-vitest/` | Logging, config, and soft assertions via `@jason-edstrom/core` |
| `playwright-vitest/` | Browser automation via `@jason-edstrom/playwright` |

Each directory is an independent Node project with its own `package.json` and `maqs.config.json`.

## Prerequisites

- Node.js 20+
- A GitHub token with `read:packages` permission (to install from GitHub Packages)

Export the token before running `npm install`:

```bash
export GITHUB_TOKEN=ghp_your_token_here
```

## Running the tests

```bash
cd core-vitest   # or playwright-vitest
npm install
npm test
```

To run a single test file:

```bash
npx vitest run tests/example.test.ts
```

To run tests by name:

```bash
npx vitest run --reporter=verbose -t "test name pattern"
```

## Configuration

Edit `maqs.config.json` in each suite to change runtime settings (base URL, browser, timeout, etc.).

## CI

GitHub Actions runs both suites on every push and pull request to `main`. The workflow uses the built-in `GITHUB_TOKEN` secret — no additional setup required.
