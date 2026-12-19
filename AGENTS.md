# Open Design contributor instructions

Follow the nearest AGENTS.md for the area you touch. Check [the project procedures](AGENT-PROCEDURES.md) before changes to CI, release, packaging, prompts, runtime adapters, chat surfaces, UI, review or bug fixes. They hold the platform-specific commands and acceptance criteria. Use the current code and workspace manifest for the directory layout.

## Environment baseline

- Runtime target is Node `~24` and `pnpm@10.33.2`; use Corepack so the pnpm version pinned in `package.json` is selected.
- New project-owned entrypoints, modules, scripts, tests, reporters, and configs should default to TypeScript.
- Residual JavaScript is limited to generated output, vendored dependencies, explicitly documented compatibility build artifacts, and the allowlist in `scripts/guard.ts`.


## Local lifecycle

- Use `pnpm tools-dev` as the only local development lifecycle entry point.
- Do not add or restore root lifecycle aliases: `pnpm dev`, `pnpm dev:all`, `pnpm daemon`, `pnpm preview`, or `pnpm start`.
- Ports are governed by `tools-dev` flags: `--daemon-port` and `--web-port`.
- `tools-dev` exports `OD_PORT` for the web proxy target and `OD_WEB_PORT` for the web listener; do not use `NEXT_PORT`.


## Daemon data directory contract

This section is the single source of truth for storage. Link here from documentation and deployment guides. Do not publish concrete data-directory examples.

- At startup the daemon resolves `OD_DATA_DIR` once to `RUNTIME_DATA_DIR`. Use that resolved root for SQLite, configuration, memory, credentials, projects, artifacts, plugins, automation, logs and agent runtime homes. Pass it to database and registry consumers and propagate it as `OD_DATA_DIR` to subprocesses.
- Only imported-folder projects use the user-selected `metadata.baseDir`. The narrow `OD_MEDIA_CONFIG_DIR` override applies to media-config.json. Treat `OD_LEGACY_DATA_DIR` as a migration source only. External tool homes, skill staging paths, CSS identifiers and manifest namespaces do not define active storage.
- Development isolation needs an explicit data root in the daemon environment. Namespace and port selection alone cannot isolate data. Packaged launchers resolve the channel and namespace before spawning the daemon.
- Never infer storage from a working directory, app name, Electron path, port or a secondary environment lookup. If a change requires another exception, hold it for a core maintainer decision.


## Root command boundary

- Keep root scripts reserved for true repo-level checks and tools control-plane entrypoints: `pnpm guard`, `pnpm typecheck`, `pnpm tools-dev`, `pnpm tools-pack`, and `pnpm tools-serve`.
- Do not add root aggregate `pnpm build` or `pnpm test` aliases. Build/test commands must stay package-scoped (`pnpm --filter <package> ...`) or tool-scoped (`pnpm tools-pack ...`).
- Do not add root e2e aliases; e2e package commands and ownership rules live in `e2e/AGENTS.md`.


## GitHub automation boundary

Read [.github/AGENTS.md](.github/AGENTS.md) and the [automation procedure](AGENT-PROCEDURES.md#github-automation-boundary) before changing CI or follow-up operations. Keep privileged writes outside PR execution. Verify permissions, triggering revision and artifact provenance before trusting a handoff.

## Boundary constraints

- Keep app and tool tests beside their source directory in the owning tests tree. Use the shared contracts package for public DTOs and wire formats. Keep it portable and independent of runtime packages.
- Preserve one HTTP contract for UI and CLI. Use the sidecar owner for process lifecycle, transport and namespace isolation. See [boundary and exposure rules](AGENT-PROCEDURES.md#boundary-constraints) for the required checks.
- Follow [the prompt composition contract](docs/prompt-composition.md) when editing prompts. Protect customer data, integration credentials and project isolation.

## Starting a physical Run

- Every physical Run is started through `internalRunCreation.start(run, analytics, starter)` (`apps/daemon/src/services/internal-run-service.ts`). Calling the run registry's `start` directly bypasses the Run analytics lifecycle, so the Run reports no `run_created` and no `run_finished` and nothing says so. `pnpm guard`'s "run start choke point" check enforces this; the only allowed caller of `.runs.start(` is the service itself.
- The `analytics` argument is required on purpose. A caller with no identity to attribute the Run to — a scheduled Automation, a background refresh — passes `requestAnalyticsContext: null` explicitly; the lifecycle then stays silent instead of inventing one. Stating "no identity" is a decision the code has to record, not a step a caller can skip.
- A daemon-created Run that continues an existing task inherits its analytics identity and lineage from the Run that caused it, via `inheritedRunLineageHints` (`apps/daemon/src/services/run-analytics-lifecycle.ts`). Resolve lineage through that helper rather than from the source Run's `analyticsRecovery`: the lifecycle re-reads host facts before it captures, so a short Run can hand off before its own recovery record exists.


## Web component reuse

- For new `apps/web` UI, reuse a shared primitive from `@open-design/components` when one exists and the user has not named a different component source. A user order to use another library replaces this default. Do not style a plain HTML element directly when a shared primitive exists and no such order was given. For example, use `Button` for app buttons and `VisuallyHidden` for screen-reader-only text/status content.
- Do not add new raw primitive classes such as `primary`, `primary-ghost`, `ghost`, `subtle`, `icon-btn`, or `sr-only` for new UI. Those classes are legacy compatibility surface for existing markup until it is migrated.
- If a needed primitive is missing, prefer adding a small focused primitive to `packages/components` with colocated CSS Modules, then consume it from the app. Keep product-specific layout and workflow styling in the app, not in `packages/components`.
- Keep semantic plain HTML when it is content markup or a specialized control that the shared package does not model yet; do not force a migration that would hide native behavior or make a custom widget harder to reason about.
- `apps/web` transpiles `@open-design/components` from source during dev, so component and CSS Module edits should work through the normal web dev loop without rebuilding the package.


## Validation strategy

Run `pnpm guard`, `pnpm typecheck` and the owning package tests and builds. Use [the validation procedure](AGENT-PROCEDURES.md#validation-strategy) for test infrastructure, runtime, UI, namespace and packaged changes. For bug fixes show the failing behavior before the change and its passing result after it.

## Pull request expectations

Follow [the review and contribution procedure](AGENT-PROCEDURES.md#pull-request-expectations). Use the repository template, document both UI and CLI impact, and keep co-author trailers out of commits.
