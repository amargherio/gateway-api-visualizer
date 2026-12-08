# Gateway API Visualizer

Visualize relationships between Kubernetes Gateway API `Gateway` and route resources directly from local YAML you edit in the browser.

## Features

- Local multi-document YAML/JSON editor with release-specific CRD diagnostics
- Gateway API audit targets 1.3 (`v1.3.0`), 1.4 (`v1.4.1`), 1.5 (`v1.5.1`), and 1.6 (`v1.6.2`)
- Standard and experimental CRD inventories, served API versions, and published feature catalogs
- In-place version switching that preserves editor text, cursor, scroll position, and undo history
- Relationship graph for `Gateway`, `HTTPRoute`, `TLSRoute`, `TCPRoute`, and `GRPCRoute`
- Route parent-reference summary, filtering, sorting, pagination, and keyboard inspection
- Configured route and referenced-listener hostnames, HTTP path/method/header/query and gRPC service/method/header matches with dedicated filters and sortable route-table columns
- Same-origin, checked-in audit bundles; the application itself does not upload raw manifests
- Responsive light and dark engineering workbench
- Progressive WebMCP integration with user-approved manifest changes and an agent-readable `llms.txt`

CRD diagnostics check release compatibility and structural fields. They do not execute Kubernetes CEL admission rules or prove support in a specific Gateway controller. The relationship graph is a local preview; a parent reference is not proof that a controller accepted an attachment.

Potential-secret detection clears matching input before analysis. If a match is a confirmed false positive, the warning can restore the rejected input and disable detection for the current page. A persistent warning remains visible while detection is disabled, re-enabling immediately rescans the editor, and reloading the page always turns detection back on.

## Project Layout (flattened)

The project has been fully flattened. All source now resides under `src/` at the repository root. Former workspace packages were consolidated; shared types + coverage graph builder live in `src/lib/shared.ts`.

```text
src/
  App.svelte
  main.ts
  lib/
    gatewayApi.ts     # release contracts + same-origin bundle loader
    GatewayApiSupport.svelte
    shared.ts         # types + relationship graph builder
    YamlEditor.svelte
    Graph.svelte
    RouteCoverageTable.svelte
    ThemeToggle.svelte
    NotFound.svelte   # lightweight missing-page recovery
    components/
```

## Getting Started

Install dependencies with Node 24 or 26 and pnpm 12:

```bash
npm install --global "$(node -p 'require("./package.json").packageManager')" # if pnpm is not installed
pnpm install
```

Run dev (web UI):

```bash
pnpm dev
```

Web UI runs on :5173. Paste / edit YAML in the left panel and the graph updates instantly.

Regenerate the checked-in release bundles from exact upstream release assets and same-tag feature sources:

```bash
node scripts/generate-gateway-api.mjs
```

Generation verifies published asset digests where available and writes deterministic files under `public/gateway-api/`. Normal builds and application runtime do not contact GitHub.

## Container runtime

Run the production-built browser app without installing Node or pnpm on the host:

```bash
docker compose up --build
```

Open **http://127.0.0.1:8080/gateway-api-visualizer/**. The origin root redirects
there. The `web` image serves the built app, Monaco workers, pinned release
bundles, `llms.txt`, and the dedicated HTTP 404 page through unprivileged nginx;
it does not run a development server. Rebuild after changing application code.

The separate JSON API is optional. Enable its Compose profile to run both services:

```bash
docker compose --profile api up --build
curl http://127.0.0.1:3001/api/schema
curl http://127.0.0.1:3001/api/analyze \
  -H 'Content-Type: application/json' \
  --data '{"gatewayApiVersion":"1.6","resources":[]}'
```

The API image runs compiled JavaScript on Node 26 with production dependencies
and the checked-in bundles. Both services run as non-root users and publish
ports only on `127.0.0.1`. The browser continues analyzing manifests locally;
API clients use the separate port 3001, not the web origin. No manifest mounts,
cluster, credentials, or upstream bundle regeneration are required.

For occupied host ports, use `WEB_PORT=8081 API_PORT=3002 docker compose --profile
api up --build`; the ports inside the containers remain 8080 and 3001. Stop and
remove the containers with `docker compose --profile api down`.

On Linux with rootless Podman, install a Compose provider and `pasta`, then use
the supplied networking override instead of creating a bridge:

```bash
podman compose -f compose.yaml -f compose.podman.yaml --profile api up --build
podman compose -f compose.yaml -f compose.podman.yaml --profile api down
```

Without Compose, the Dockerfile's default target is the web runtime:

```bash
docker build -t gateway-api-visualizer .
docker run --rm -p 127.0.0.1:8080:8080 gateway-api-visualizer
```

Build and run the API image independently with an init process for shutdown
signal forwarding (Compose enables this automatically):

```bash
docker build --target api -t gateway-api-visualizer-api .
docker run --init --rm -p 127.0.0.1:3001:3001 gateway-api-visualizer-api
```

Image builds use the repository's pinned pnpm version, frozen lockfile, and
committed dependency patches. Build downloads require network access; normal application execution
uses only bundled release data. `.dockerignore` excludes local dependency/build
output, VCS metadata, test artifacts, and environment/registry credential files.

## Sample YAML

Examples you can copy into the editor:

- `data/sample.yaml` – Minimal example with one Gateway and a few routes (includes an orphan route)
- `data/sample-multi-gateways.yaml` – Larger scenario with 3 Gateways (multiple listeners each) and 20 routes spanning `HTTPRoute`, `TLSRoute`, and `GRPCRoute`, including multi-parent and orphaned routes to exercise coverage logic

In the UI you can use the Insert Sample dropdown to load either dataset directly without leaving the app.

## Coverage Graph Schema

```text
CoverageGraph {
  nodes: { id, type: gateway|listener|route, label }[]
  edges: { id, source, target, type: owns|routes }[]
  summary: { gateways, routes, coveredRoutes, uncoveredRoutes, coveragePercent }
  routeCoverage: {
     id, name, namespace, kind, hostnames[], listenerHostnames[], matches[], covered, parentRefs[], missingParentRefs?[]
     gatewayParentRefs[]  # unique configured Gateway namespace/name references
  }[]
}
```

The route table and relationship graph provide **Hostname** and **Route match**
filters alongside existing search and parent-reference controls. Text filters are
case-insensitive substrings and combine with AND. Search also includes hostnames
and match values. Table and graph filters remain independent, as before. Every
route-table column can be sorted ascending or descending by activating its header.
Array columns sort by normalized alphabetically ordered values; empty arrays
sort first ascending, and namespace/name break ties. Sorting resets pagination.

Select **Parent Gateway** in the route table or graph to show routes referencing
one exact `namespace/name`, including references to individual listeners.
Each option shows the full-manifest route count for that Gateway; a multi-parent
route counts once per Gateway. Loaded Gateways with no routes show zero, and
Gateway references missing from the manifest remain selectable. The table match
count and graph matching-route count reflect all active filters combined.
Graph filtering retains the selected Gateway and related context, not other
Gateways referenced by multi-parent routes. Clearing the selection restores all
Gateways; **Reset graph filters** also clears it. These are configured references,
not controller-confirmed attachments; non-Gateway parent kinds/groups are excluded.

**Hostname scope** defaults to route hostnames. Select referenced listener
hostnames or both to discover routes through Gateway listeners. Listener values
are displayed separately, respect parent namespace/section/port, and do not imply
hostname overlap, inheritance, or controller acceptance. Hostname filtering also
removes unrelated graph resources, preserving matching resources and their context.
Wildcard hostnames are displayed and searched literally, not evaluated as DNS
patterns. Unspecified hostnames are labelled explicitly and do not match a
hostname filter. TCPRoute hostnames and TCP/TLS path matches are not applicable.
HTTP rules with omitted paths display the default `PathPrefix /`; gRPC rules
with no method constraint display `Any gRPC method`. No rules are distinguished
from unconstrained rules. These values do not prove controller acceptance.
HTTP header and query constraints and gRPC header constraints are included in
match summaries and searches, including exact/regular-expression match types.
Malformed routing fields produce explicit structural diagnostics instead of
preventing the API from returning an analysis response.

## LLM and WebMCP access

Browsers and agent hosts that implement WebMCP receive five imperative tools for audit reporting, resource queries, reviewable manifest proposals, graph controls, and resource inspection. The Gateway API release selector also exposes a declarative tool. Manifest replacement is never immediate: the page shows the exact proposed YAML and target release until the user selects **Apply** or **Reject**. Declarative release changes require the visible **Apply release** button.

The integration is progressive. Browsers without `document.modelContext` keep the complete human workbench. Analysis executes in the tab and the application makes no manifest-upload request. Invoked WebMCP tools do send inputs and outputs to the selected agent host; query and inspection results can include manifest-derived values or a selected original resource. Those outputs are marked untrusted, and tools are not exposed to cross-origin frames.

The deployed agent reference is [https://amargherio.github.io/gateway-api-visualizer/llms.txt](https://amargherio.github.io/gateway-api-visualizer/llms.txt), generated from `public/llms.txt`. Because this is a GitHub project Pages deployment, the file cannot occupy the origin-root `/llms.txt`; the page advertises its base-aware location through `<link rel="llms-txt">` and a visible footer link. Origin-root discovery requires a custom domain or the `amargherio.github.io` root repository.

```bash
pnpm generate:llms
```

`pnpm build` runs this generator automatically. Update `scripts/generate-llms-txt.mjs` whenever tool contracts or supported releases change.

## Testing

Before running browser tests on a fresh machine, install Chromium and its system
dependencies with `pnpm exec playwright install --with-deps chromium`.

```bash
pnpm run typecheck
pnpm test
pnpm run test:browser
```

Typechecking uses TypeScript 7's native `tsc` executable with the existing project
configuration and `--noEmit`.

Pull requests run `.github/workflows/ci.yml` using Node 26 and the pnpm version
declared in `package.json`, with frozen-lockfile installs. Independent jobs run
lint, typecheck, and unit/API tests, plus Chromium tests against both Vite
development and the production preview. The browser harness also builds the
production application; no cluster, external API service, or secrets are needed.

The workflow rejects focused browser tests and retains the `playwright-report`
artifact for seven days, including the HTML report and failure traces when
available. New commits cancel older CI runs for the same pull request. CI can
also be run manually from Actions; GitHub Pages deployment remains separate.

### Keyboard and accessibility

- Use the first Tab stop, **Skip to main content**, to reach the workbench.
- Tab leaves the manifest editor by default. F1 opens editor commands, including
  **Toggle Tab Key Moves Focus** when indentation with Tab is preferred.
- Inspect resources through the labelled selector or route-name buttons. Escape
  or Close dismisses resource details and returns focus to the initiating control.
- Overflowing tables are labelled keyboard-focusable regions; use arrow keys to
  scroll them without moving the whole page.

The UI targets WCAG AA, including text and control-boundary contrast in both
themes, visible focus, reduced motion, and narrow-screen reflow. Browser
regressions cover keyboard navigation, expanded diagnostics, graph visibility at
320px, and input-boundary contrast. Automated checks do not establish complete
WCAG conformance; assistive-technology review remains necessary.

### YAML worker compatibility

The editor and `monaco-yaml` share the pinned `monaco-editor@0.58.0` instance.
`monaco-worker-manager@2.0.1` still calls Monaco's legacy host API, so
`patches/monaco-worker-manager@2.0.1.patch` adapts only its host worker creation
to Monaco's Worker-based API. The worker continues to use Monaco's existing
`initialize`/`createData` transport. The application imports the public,
tree-shakeable editor entry instead of Monaco's full language bundle.

Upgrade Monaco, monaco-yaml, and the manager patch together. The Playwright
suite runs against both Vite development and the production preview. It checks
worker-owned YAML syntax/schema markers, recovery after correction, a
Promise-returning worker factory, hover/completion/formatting, and the shipped
multi-gateway sample. Parser errors alone do not prove that the worker works.

### Dependency security

Vite 8 uses Rolldown and Oxc instead of Rollup and esbuild. The pnpm override
removes Vite's unused optional esbuild compatibility peer. The build retains
the previous browser targets and the separate Monaco chunk.

Monaco 0.58.0 vendors DOMPurify 3.4.17, so dependency metadata alone does not
update the sanitizer shipped to browsers. The patch in
`patches/monaco-editor@0.58.0.patch` redirects Monaco's sanitizer integration
to the DOMPurify package, which is constrained to `^3.5.1` by a scoped pnpm
override. Keep the patch while the bundled sanitizer lags the maintained
package; review the vendored code as well as the dependency version before
removing it.

After dependency changes, run `pnpm install --frozen-lockfile` before
`pnpm run typecheck`, `pnpm test`, and `pnpm run build`. Run `pnpm audit` to
check the locked dependency graph.

## Deployment (GitHub Pages)

The site is automatically deployed to GitHub Pages on pushes to `main` using the workflow in `.github/workflows/deploy.yml`.

Build output: `dist/` (Vite). The build has separate `index.html` and `404.html`
entries with base-aware asset URLs. GitHub Pages serves the dedicated recovery
document for unknown paths without loading the workbench, editor, or CRD bundles.
Its home link respects the configured base path, including project Pages
deployments. The development and preview servers use the same missing-page
document and HTTP 404 status. No index-to-404 copy step is needed.

Manual trigger:

```bash
pnpm deploy
```

If you fork the repo:

1. Enable Pages: Settings -> Pages -> Source: GitHub Actions
2. Ensure the repository name matches the `REPO` constant in `vite.config.ts` (used to set the base path). If you change it, update that constant accordingly.
3. Push to `main` or run the workflow manually.

## JSON analysis API

Run the separate Node service from the repository root with Node 20.19+ and `pnpm api` (default port 3001, override with `PORT`). Keep `public/gateway-api/` alongside the service: it reads these pinned release bundles from disk. The service exposes `POST /api/analyze` and `GET /api/schema` (OpenAPI 3.1, including request, response, and error schemas and examples). For local development, Vite proxies `/api` to the separately started service on port 3001.

```bash
curl -X POST http://127.0.0.1:3001/api/analyze \
  -H 'Content-Type: application/json' \
  --data '{"gatewayApiVersion":"1.6","resources":[{"apiVersion":"gateway.networking.k8s.io/v1","kind":"Gateway","metadata":{"name":"example"},"spec":{}}]}'
```

The JSON result includes release metadata, structural and version-specific CRD diagnostics, supported CRDs/features, and the relationship graph. The service accepts at most 1 MiB of JSON per request and does not log or store submitted manifests. The browser workbench continues analyzing manifests locally without uploading them. GitHub Pages hosts only the static browser app; deploy the API separately on a Node-capable host and use that service's origin for API clients. Pages URLs do not serve these endpoints.

Route coverage rows and route node data include `hostnames`, `listenerHostnames`,
and human-readable `matches` arrays. Route coverage rows also include
`gatewayParentRefs`, the unique configured Gateway `namespace/name` references.
Gateway/listener node data includes configured `hostnames`.
`POST /api/analyze` accepts an optional `filters` object with `search`, `hostname`,
`hostnameScope` (`ROUTE`, `LISTENER`, `ALL`; default `ROUTE`), `routeMatch`,
`kind` (`ALL`, `HTTPRoute`, `TLSRoute`, `TCPRoute`, `GRPCRoute`), and
`parentRefs` (`ALL`, `COVERED`, `UNCOVERED`), plus `parentGateway` (an exact
configured Gateway `namespace/name`; empty string clears the filter). For example:

```json
{ "gatewayApiVersion": "1.6", "resources": [], "filters": { "hostname": "example.com", "routeMatch": "/api" } }
```

Filtering narrows returned routes and their edges. With a hostname or Gateway filter,
only matching resources and related non-route context are retained for `ALL`
kinds. Without either filter, existing non-route context is preserved.
Summary counts, diagnostics, and secret detection always
describe the entire submitted manifest. Omitting filters preserves the existing
response behavior. WebMCP resource queries and graph controls accept the same
hostname, hostname-scope, route-match, and parent-Gateway fields; empty strings clear text filters.

## License

[MIT](LICENSE.md)
