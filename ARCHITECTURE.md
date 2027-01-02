# Architecture — the core/extension boundary

This is the contribution-facing module map for Curtis: which parts of the
tree are **core** (maintainer-only until the stabilization sign-off) and
which are **extension surface** (open to community PRs through the lanes in
[CONTRIBUTING.md](CONTRIBUTING.md#contribution-lanes)). It complements
[CONTRIBUTING.md](CONTRIBUTING.md) (process and recipes) and
[DESIGN.md](DESIGN.md) (visual language). It does not repeat the
file-by-file tree — see the "Project structure" section of CONTRIBUTING.

The one-line version: **anything that runs the agent loop, talks to
Obsidian, or defines a published contract is core. Everything a user or
community member can extend without touching those — docs, styling via
Obsidian CSS tokens, gallery assets, MCP client bridges, porting spikes
against the Obsidian-free modules — is open surface.**

Provider and shared type definitions are not in this tree at all: they
live in the `@curtisai/llms` and `@curtisai/shared` packages, resolved at
build time. Changes to providers are changes in those packages, not here.

## Module map

| Path | Tier | Notes |
|---|---|---|
| `src/core/` | Core | Tool registry + built-in tools, system-prompt layering, secrets, migrations — the agent loop's foundation. |
| `src/api/public-api.ts` | Core — published contract | The surface other plugins call. Additive changes only; major-bump to change or remove (see the file header). |
| `src/mcp/server/` | Core — extension point | MCP server mode, the HTTP half. The tool surface (`agent-tools`, `vault-tools`) is a contract; see below. |
| `src/adapters/` | Core — platform seams | Vault, secret store, agent/skills/swarm/scheduler hosts, MCP sender. This is where a non-Obsidian host plugs in. |
| `src/chat/`, `src/commands/`, `src/autocomplete/`, `src/terminal/`, `src/ui/` | Core | UX engines: chat view + rendering + voice/TTS, palette/selection commands, ghost-text completion, terminal panes, modals. |
| `src/rag/`, `src/gcp/`, `src/backup/`, `src/import/`, `src/integrations/`, `src/webhook/`, `src/vault/`, `src/utils/`, `src/shims/`, `src/test/` | Core | Feature engines and their support code. |
| `src/main.ts`, `src/settings.ts`, `src/icons.ts` | Core | Entry, the declarative settings surface, icon registry. |
| `src/styles.css` | Open (co-reviewed) | The styling source (built to `styles.css` at the root). Uses real Obsidian CSS tokens; restyling contributions are the theme lane and always get maintainer co-review. |
| `docs/` | Open | User docs — everything under `docs/` is published to the site (the lint workflow's docs-hygiene step enforces what may live there). |
| `assets/` | Open | Screenshots, feature-gallery media. |
| `scripts/` | Core | Build, release, and CI tooling, including the issue-triage bot and the theme audit. |
| `manifest.json`, `versions.json`, `esbuild.config.mjs`, `tsconfig.json`, `eslint.config.mjs`, `vitest.config.ts` | Core — release contract | `manifest.json` and `versions.json` must always match reality (see AGENTS.md). |
| `package.json`, `package-lock.json` | Core (automated lane) | Dependabot owns routine bumps; the auto-merge workflow merges patch/minor when CI is green. |
| `.github/` | Core (pipeline) | Workflows and templates. Community PRs don't need to touch these; lane triage runs automatically. |

## The Obsidian-free seam (the headless boundary)

Several modules are deliberately **Obsidian-free** so they run under plain
Node and are unit-testable: the autocomplete parser/seam,
`chat/conversation-format.ts`, `chat/linkify.ts`,
`chat/tts-controller.ts`, `core/tool-schema.ts`, `terminal/vshell`, and
the agents PCP parser. Their headers carry the boundary comment;
`npm test` is the enforcement — if a change drags an `obsidian` import
into one of these modules, the seam is being eroded and the change is
core-lane by definition.

This seam is load-bearing beyond testing: it is the line a non-Obsidian
host implements against.

## Extension points — both strategic directions

Two ecosystem directions are on the table. **The choice between them is a
maintainer-level strategic decision that has deliberately not been made.**
This section records what each direction needs so the decision can land
later without rework; neither note is a commitment, and the community
lanes are chosen so both directions can receive help without touching
contracts.

### (a) Headless core — the engine on other platforms

- The Obsidian-free seam above is the porting line; the platform services
  it needs (vault, secrets, scheduling, skills, swarm) already sit behind
  `src/adapters/`.
- A platform port implements the adapter set and reuses
  `conversation-format`, `core/tool-schema`, and the provider layer.
- `src/api/public-api.ts` is the precedent for a stable programmatic
  surface — additive-only, versioned. A headless host needs the same
  discipline.
- Tripwire: `npm test` under plain Node. A port that forces Obsidian
  imports into the seam modules is re-architecting, not porting.

### (b) Curtis as an MCP server for frontier models

- `src/mcp/server/` already serves the vault on localhost: Streamable
  HTTP (stateless), bearer-token auth, desktop-only (mobile has no
  listening sockets). See [docs/MCP_SERVER.md](docs/MCP_SERVER.md).
- The extension surface is the tool set (`agent-tools`, `vault-tools`)
  and the transport — and it shares the vault port with the plugin API so
  both inbound surfaces behave identically (see the `public-api.ts`
  header). Any new tool or permission rule must land in both.
- Frontier-model bridges ride the client half: `adapters/mcp-sender.ts`
  connects Curtis to user-configured external MCP servers.

### What the contribution pipeline does about it

The open lanes feed both directions without contract risk: docs and MCP
client recipes (b); porting spikes and theme/docs work that keeps the
seam visible (a). Contract changes — `public-api.ts`, the MCP server
tool surface, the adapter interfaces — stay maintainer-only either way.

## Hard constraints every change respects

- **Zero runtime dependencies.** The plugin ships none by design; new dev
  dependencies get scrutinized, new runtime dependencies need maintainer
  sign-off. (`@curtisai/llms` / `@curtisai/shared` are build-time
  imports, bundled.)
- **`manifest.json` ↔ `versions.json` always agree**; `minAppVersion` is
  set by the declarative settings API (see AGENTS.md).
- **Zero lint warnings, `tsc -noEmit -skipLibCheck` clean, `npm test`
  green** — all required checks on every PR, plus the offline smoke
  matrix on all three OSes.
- **Mobile parity**: no listening sockets on mobile, CSS works on narrow
  viewports.
- **License**: BUSL-1.1 with an Apache-2.0 Change License per version;
  contributions land under the grant in [CONTRIBUTING.md](CONTRIBUTING.md#license).

## Ownership

[.github/CODEOWNERS](.github/CODEOWNERS) mirrors this map: core paths are
maintainer-owned; open lanes are intentionally unowned in v1 and route
through PR triage labels (`community` / `needs-review`) instead. See
CONTRIBUTING for the enforcement state and the dependabot carve-out.
