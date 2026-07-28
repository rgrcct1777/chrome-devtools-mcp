This repository contains an MCP server and CLI for Chrome DevTools.

# Instructions

- Use only scripts from `package.json` to run commands.
- Use `npm run build` to run tsc and test build.
- Use `npm run test` to build and run tests, run all tests to verify correctness.
- Use `npm run test path-to-test.ts` to build and run a single test file, for example, `npm run test tests/McpContext.test.ts`.
- Use `npm run format` to fix formatting and get linting errors.

## Rules for TypeScript

- Do not use `any` type.
- Do not use `as` keyword for type casting.
- Do not use `!` operator for type assertion.
- Do not use `// @ts-ignore` comments.
- Do not use `// @ts-nocheck` comments.
- Do not use `// @ts-expect-error` comments.
- Prefer `for..of` instead of `forEach`.

## Cursor Cloud specific instructions

- **Node 24 is required.** The `package.json` scripts (e.g. `prepare`, `post-build.ts`) run `.ts` files directly via `node`, which needs native type stripping (Node 22.18+/24, per `.nvmrc`). In this VM the default `node` is already Node 24 (via symlinks in `/usr/local/cargo/bin` that shadow an older Node on `PATH`). If `npm ci`/`npm run build` ever fail with `ERR_UNKNOWN_FILE_EXTENSION` for a `.ts` file, the active `node` is too old — use the Node 24 from nvm.
- **Chrome is provided by Puppeteer.** `npm ci` auto-downloads a matching Chrome into `~/.cache/puppeteer`. Tests and the CLI launch it headless and work as the non-root `ubuntu` user without `--no-sandbox`. A system Google Chrome is also installed (`google-chrome`).
- **Running the app:** standard scripts in `package.json`. After `npm run build`, run the CLI with `node build/src/bin/chrome-devtools.js <tool>` (e.g. `new_page <url>`, `take_screenshot --filePath ...`) — it auto-starts the MCP server daemon + a headless browser. The raw MCP server (stdio) runs via `npm run start`. Lint/test/build are `npm run check-format` / `npm run test` / `npm run build`.
