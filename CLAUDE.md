# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

GSD Pi is a local-first coding agent CLI. It orchestrates AI coding sessions through a terminal UI, with project planning, Git worktree isolation, and an extension-based architecture. The monorepo uses npm workspaces and ships as `@opengsd/gsd-pi`.

## Common Commands

### Setup and Build

```bash
npm ci                              # Install dependencies and workspace symlinks (required first)
npm run secret-scan:install-hook    # One-time: install pre-commit secret-scan hook
npm run build                       # Full build: core + web host
npm run build:core                  # Build without web (faster for CLI-only changes)
npm run dev                         # tsc --watch + resource watcher in parallel
```

### Development Entry Points

```bash
node scripts/dev-cli.js             # Run local GSD CLI from source (npm run gsd)
node scripts/dev-cli.js --web       # Run with web UI enabled (npm run gsd:web)
```

### Testing

Tests use Node.js built-in `node:test` and `node:assert/strict`. They are compiled to `dist-test/` with esbuild before running.

```bash
npm run test:compile                # Compile tests (required before running compiled tests)
npm run test:unit:compiled          # Run compiled unit tests
npm run test:unit                   # Compile + run unit tests
npm run test:integration            # Run integration tests (uses --experimental-strip-types)
npm run test:packages               # Run workspace package tests
npm run test:e2e                    # End-to-end tests
npm test                            # Full suite: unit + integration + packages
```

Running a single test file:

```bash
# Unit tests (compiled)
npm run test:compile && node --import ./scripts/dist-test-resolve.mjs --experimental-test-isolation=process --test dist-test/src/tests/<name>.test.js

# Integration tests (strip-types)
node --import ./src/resources/extensions/gsd/tests/resolve-ts.mjs --experimental-strip-types --test src/tests/integration/<name>.test.ts
```

### CI Gates (run before PR)

```bash
npm run verify:fast                 # ~1-3 min: secret scans, docs injection scan, skill refs
npm run verify:pr                   # ~5-15 min: build:core → typecheck:extensions → test:unit
npm run verify:full                 # verify:pr + integration + e2e (closest to full CI)
```

### Troubleshooting

If `npm run build` or tests fail with `Cannot find module '@gsd/*'` or `@opengsd/*`, run `npm ci` first. Workspace symlinks in `node_modules/` are required for builds and tests to resolve packages correctly.

## Architecture

### Entry Point and Boot Flow

`src/loader.ts` is the CLI entry point (published as `dist/loader.js`, bin: `gsd`). It:

1. Handles `--version` and `--help` fast-paths before heavy imports.
2. Validates Node.js version and Git availability.
3. Resolves the `@gsd/pi-coding-agent` workspace package and delegates to `src/cli.ts`.

`src/cli.ts` bootstraps the session: onboarding, credential migration, resource loading, extension discovery, and then hands off to the coding agent or headless mode.

### Headless Mode

`src/headless.ts` and `src/headless-*.ts` implement non-interactive execution. Used for CI pipelines, automation, and the web API surface. Headless runs share the same extension registry and tool system as interactive mode but pipe I/O through structured events instead of a TUI.

### Workspace Packages (`packages/`)

| Package | Role |
|---------|------|
| `@gsd/pi-tui` | Terminal UI components, themes, rendering |
| `@gsd/pi-ai` | Unified LLM API and provider integrations (Anthropic, OpenAI, Bedrock, etc.) |
| `@gsd/pi-agent-core` | Agent orchestration primitives |
| `@gsd/pi-coding-agent` | Main coding agent CLI logic consumed by `src/cli.ts` |
| `@opengsd/contracts` | Shared public contracts for workspace boundaries |
| `@opengsd/rpc-client` | Standalone RPC client SDK (zero internal dependencies) |
| `@opengsd/mcp-server` | MCP server exposing GSD orchestration tools |
| `@opengsd/cloud-mcp-gateway` | Cloud-hosted MCP gateway for remote clients |
| `@opengsd/daemon` | Background process for project monitoring |
| `@gsd/native` | TypeScript bindings for Rust native engine (N-API) |

Build order matters: `contracts` → `native` → `pi-tui` → `pi-ai` → `pi-agent-core` → `pi-coding-agent`. Use `npm run build:core` rather than building packages individually.

### Extension System (`src/resources/extensions/`)

GSD is extension-first. Capabilities are added via extensions, not core changes.

Extensions are discovered from:
- `src/resources/extensions/` (bundled, shipped with the package)
- `~/.gsd/agent/extensions/` (user-installed)
- `.gsd/extensions/` (project-local)

Each extension directory must contain an `extension-manifest.json` declaring its tier (`core`, `bundled`, or `community`), provided tools/commands/hooks/shortcuts, and dependencies. Entry points are resolved via `package.json` `pi.extensions` array, or fallback to `index.ts`/`index.js`.

The `gsd` extension (`src/resources/extensions/gsd/`) is the core workflow engine and handles milestone planning, auto-mode orchestration, worktree management, and state reconciliation. It is tier `core` and cannot be disabled.

### Native Engine (`native/`)

Rust N-API modules for high-performance operations: fast grep, process management, AST parsing, and Git operations. Built with `npm run build:native` or `npm run build:native:dev`. Optional platform packages (`@opengsd/engine-*`) are published as optionalDependencies.

### Resource Loader (`src/resource-loader.ts`)

At startup, GSD copies managed resources (themes, bundled extension code, HTML exports) from the install tree into the user's agent directory (`~/.gsd/agent/`). The resource loader version-checks these to decide whether to re-copy on upgrade. Extensions reference bundled resources through `bundled-resource-path.ts` resolution.

### Web Interface (`web/`)

Next.js app serving the web dashboard and API. Built separately with `npm run build:web-host`. The CLI can launch it in `--web` mode for a browser-based session surface.

## Testing Conventions

- **Framework**: `node:test` and `node:assert/strict` only. Do not introduce Jest or Vitest.
- **Cleanup**: Use `beforeEach`/`afterEach` for shared fixtures, or `t.after()` for per-test cleanup. Never use `try`/`finally` in test bodies.
- **No source-grep tests**: Do not read source files and assert against their text. Tests must execute the code under test. CI enforces this.
- **Template literals**: When constructing multi-line fixture content inside indented blocks, use array join (`["line1", "line2"].join("\n")`) to avoid indentation leakage.
- **Regression tests**: Bug fixes must include a test that fails before the fix.

## TypeScript Configuration

- Root `tsconfig.json` compiles `src/` (excluding `src/resources`, `src/tests`, `src/web`) to `dist/`.
- `tsconfig.extensions.json` typechecks extension code in `src/resources/extensions/`.
- `tsconfig.test.json` covers test files.
- Packages have their own `tsconfig.json` files.
- Module: `NodeNext`. Target: `ES2022`. Node >= 22 required.

## Commit and Branch Conventions

- Branch naming: `<type>/<short-description>` (e.g., `fix/pi-ai-null-response`).
- Commit messages: Conventional Commits (`type(scope): summary`). Valid types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `infra`, `ci`, `perf`, `build`, `revert`.
- Rebase onto `main` — do not merge `main` into feature branches.

## Important Notes

- **Node version**: Requires Node.js >= 22.0.0.
- **Secret scanning**: The pre-commit hook blocks commits containing hardcoded secrets. It is installed via `npm run secret-scan:install-hook`.
- **Extension-first**: Ask whether a change can be an extension before modifying core. Core changes to auto-mode, agent-core, or orchestration require an RFC/ADR.
- **Simplicity over abstraction**: Three similar lines of code is better than a premature abstraction. Do not add helpers for one-time operations.
