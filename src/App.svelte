<script lang="ts">
  import { onDestroy, onMount } from 'svelte';
  import type { CytoscapeOptions, ElementDefinition } from 'cytoscape';
  import Graph from './lib/Graph.svelte';
  import YamlEditor from './lib/YamlEditor.svelte';
  import ThemeToggle from './lib/ThemeToggle.svelte';
  import DetailsSidebar from './lib/components/DetailsSidebar.svelte';
  import GatewayApiSupport from './lib/GatewayApiSupport.svelte';
  import RouteCoverageTable from './lib/RouteCoverageTable.svelte';
  import { theme } from './lib/theme.js';
  import {
    defaultGatewayApiVersion,
    gatewayApiReleases,
    loadGatewayApiBundle,
    type GatewayApiAuditState,
    type GatewayApiBundle,
    type GatewayApiVersion,
  } from './lib/gatewayApi.js';
  import {
    registerGatewayApiTools,
    type GraphViewInput,
    type ManifestAuditProposal,
    type ResourceQuery,
    type WebMcpRegistration,
  } from './lib/webmcp.js';
  import type {
    AnyRoute,
    CoverageGraph,
    DaemonSet,
    Deployment,
    Gateway,
    GatewayClass,
    GraphEdge,
    GraphNode,
    ReferenceGrant,
    RouteCoverageDetail,
    Service,
    StatefulSet,
  } from './lib/shared.js';
  import { buildFullGraph } from './lib/shared.js';
  import { filterResourceGraph, gatewayRouteCounts } from './lib/resourceFilters.js';

  type ParserIssue = { line: number; column: number; message: string };
  type KubernetesResource = Gateway | AnyRoute | Service | Deployment | StatefulSet | DaemonSet | GatewayClass | ReferenceGrant;
  type SelectedObject = (GraphNode | GraphEdge | RouteCoverageDetail) & { original?: KubernetesResource };
  type AgentProposal = ManifestAuditProposal & {
    replaceManifest: boolean;
    state: 'pending' | 'applying';
    settle: (result: unknown) => void;
    abortSignal?: AbortSignal;
    abortHandler?: () => void;
    documentVersion?: number;
    timeoutHandle?: ReturnType<typeof setTimeout>;
  };

  const AGENT_AUDIT_TIMEOUT_MS = 30_000;
  const llmsTxtUrl = `${import.meta.env.BASE_URL}llms.txt`;

  let graph: CoverageGraph | null = null;
  let elements: ElementDefinition[] = [];
  let searchTerm = '';
  let pendingSearch = '';
  let filterKind: NonNullable<ResourceQuery['kind']> = 'ALL';
  let filterCoverage: NonNullable<ResourceQuery['parentRefs']> = 'ALL';
  let hostnameFilter = '';
  let hostnameScope: NonNullable<ResourceQuery['hostnameScope']> = 'ROUTE';
  let routeMatchFilter = '';
  let parentGateway = '';
  let selectedId: string | null = null;
  let selectedObject: SelectedObject | null = null;
  let layoutName = 'breadthfirst';
  let layoutConfig: CytoscapeOptions['layout'] = { name: layoutName, animate: true, animationDuration: 400 };
  let sidebarOpen = false;
  let yamlErrors: ParserIssue[] = [];
  let yamlEditor: YamlEditor;
  let selectionOpener: HTMLElement | null = null;
  let webMcpStatus: 'registering' | 'available' | 'unsupported' | 'error' = 'registering';
  let webMcpRegistration: WebMcpRegistration | null = null;
  let pendingAgentProposal: AgentProposal | null = null;

  let gatewayApiVersion: GatewayApiVersion = defaultGatewayApiVersion;
  let gatewayApiBundle: GatewayApiBundle | null = null;
  let gatewayApiLoadError: string | null = null;
  let releaseRequest = 0;
  let auditState: GatewayApiAuditState = {
    version: defaultGatewayApiVersion,
    status: 'loading',
    diagnostics: [],
  };

  let rawGateways: Gateway[] = [];
  let rawRoutes: AnyRoute[] = [];
  let rawServices: Service[] = [];
  let rawDeployments: Deployment[] = [];
  let rawStatefulSets: StatefulSet[] = [];
  let rawDaemonSets: DaemonSet[] = [];
  let rawGatewayClasses: GatewayClass[] = [];
  let rawReferenceGrants: ReferenceGrant[] = [];

  onMount(() => {
    document.documentElement.setAttribute('data-theme', $theme);
    void selectGatewayApiVersion(gatewayApiVersion);

    webMcpRegistration = registerGatewayApiTools({
      getAuditReport,
      queryResources,
      proposeManifestAudit: (proposal, signal) => stageAgentProposal(proposal, true, signal),
      setGraphView,
      inspectResource,
    });
    webMcpStatus = webMcpRegistration.supported ? 'registering' : 'unsupported';
    void webMcpRegistration.ready.then(
      () => {
        if (webMcpRegistration?.supported) webMcpStatus = 'available';
      },
      () => {
        webMcpStatus = 'error';
      },
    );
  });

  onDestroy(() => {
    webMcpRegistration?.dispose();
    settleAgentProposal({ status: 'cancelled', reason: 'The page was closed.' });
  });

  async function selectGatewayApiVersion(version: GatewayApiVersion) {
    gatewayApiVersion = version;
    const request = ++releaseRequest;
    gatewayApiBundle = null;
    gatewayApiLoadError = null;
    auditState = { version, status: 'loading', diagnostics: [] };

    try {
      const bundle = await loadGatewayApiBundle(version);
      if (request !== releaseRequest || gatewayApiVersion !== version) return;
      gatewayApiBundle = bundle;
    } catch (error) {
      if (request !== releaseRequest || gatewayApiVersion !== version) return;
      const message = error instanceof Error ? error.message : String(error);
      gatewayApiLoadError = message;
      auditState = { version, status: 'error', diagnostics: [], message };
    }
  }


  function onVersionToolSubmit(event: SubmitEvent) {
    event.preventDefault();
    const form = event.currentTarget as HTMLFormElement;
    const version = new FormData(form).get('version') as GatewayApiVersion;
    const response = selectGatewayApiVersion(version).then(() => ({ status: 'applied', version }));
    event.respondWith?.(response);
  }

  function stageAgentProposal(
    proposal: ManifestAuditProposal,
    replaceManifest: boolean,
    signal?: AbortSignal,
  ): Promise<unknown> {
    if (signal?.aborted) return Promise.reject(signal.reason);
    settleAgentProposal({ status: 'superseded', reason: 'A newer proposal replaced this request.' });

    return new Promise((resolve, reject) => {
      const next: AgentProposal = {
        ...proposal,
        replaceManifest,
        state: 'pending',
        settle: resolve,
        abortSignal: signal,
      };
      if (signal) {
        next.abortHandler = () => {
          if (pendingAgentProposal !== next) return;
          pendingAgentProposal = null;
          reject(signal.reason);
        };
        signal.addEventListener('abort', next.abortHandler, { once: true });
      }
      pendingAgentProposal = next;
      requestAnimationFrame(() => document.getElementById('agent-proposal-heading')?.focus());
    });
  }

  function settleAgentProposal(result: unknown) {
    const proposal = pendingAgentProposal;
    if (!proposal) return;
    if (proposal.abortSignal && proposal.abortHandler) {
      proposal.abortSignal.removeEventListener('abort', proposal.abortHandler);
    }
    if (proposal.timeoutHandle) clearTimeout(proposal.timeoutHandle);
    pendingAgentProposal = null;
    proposal.settle(result);
  }

  async function applyAgentProposal() {
    const proposal = pendingAgentProposal;
    if (!proposal || proposal.state === 'applying') return;
    proposal.state = 'applying';
    pendingAgentProposal = proposal;
    await selectGatewayApiVersion(proposal.version);
    if (pendingAgentProposal !== proposal) return;
    if (gatewayApiLoadError) {
      settleAgentProposal({ status: 'error', version: proposal.version, message: gatewayApiLoadError });
      return;
    }
    if (proposal.replaceManifest) {
      auditState = { version: proposal.version, status: 'loading', diagnostics: [] };
      proposal.documentVersion = yamlEditor.setValue(proposal.manifest) ?? undefined;
      proposal.timeoutHandle = setTimeout(() => {
        if (pendingAgentProposal !== proposal) return;
        settleAgentProposal({
          status: 'timeout',
          version: proposal.version,
          manifestReplaced: true,
          reason: 'The manifest changed, but CRD validation did not finish within 30 seconds.',
        });
      }, AGENT_AUDIT_TIMEOUT_MS);
      pendingAgentProposal = proposal;
      return;
    }
    settleAgentProposal({
      status: 'applied',
      version: proposal.version,
      manifestReplaced: false,
      audit: getAuditReport(),
    });
  }

  function rejectAgentProposal() {
    settleAgentProposal({ status: 'rejected', reason: 'The user rejected the proposed change.' });
  }

  function getAuditReport() {
    return {
      release: {
        version: gatewayApiVersion,
        tag: gatewayApiBundle?.tag ?? null,
        status: auditState.status,
      },
      compatibility: {
        diagnosticCount: auditState.diagnostics.length,
        diagnostics: auditState.diagnostics.slice(0, 25),
        truncated: auditState.diagnostics.length > 25,
        message: auditState.message ?? null,
      },
      support: gatewayApiBundle
        ? {
            crds: gatewayApiBundle.crds.map((crd) => ({
              kind: crd.kind,
              channel: crd.channel,
              servedVersions: crd.servedVersions,
            })),
            features: gatewayApiBundle.features.map((feature) => ({
              name: feature.name,
              channel: feature.channel,
            })),
          }
        : null,
      graph: graph
        ? { summary: graph.summary, visibleNodes: visibleNodes.length, totalNodes: graph.nodes.length }
        : null,
      view: { search: searchTerm, hostname: hostnameFilter, hostnameScope, routeMatch: routeMatchFilter, parentGateway, kind: filterKind, parentRefs: filterCoverage, layout: layoutName },
      privacy: 'Manifest analysis runs locally in this browser tab.',
    };
  }

  function queryResources(input: ResourceQuery) {
    if (!graph) return { resources: [], routes: [], message: 'No valid manifest is loaded.' };
    const filtered = applyFilters(graph, input);
    const nodeIds = new Set(filtered.nodes.map((node) => node.id));
    const routes = graph.routeCoverage.filter((route) => nodeIds.has(route.id));
    return {
      resources: filtered.nodes.slice(0, 100),
      routes: routes.slice(0, 100),
      total: filtered.nodes.length,
      truncated: filtered.nodes.length > 100 || routes.length > 100,
    };
  }

  function setGraphView(input: GraphViewInput) {
    if (input.search !== undefined) searchTerm = pendingSearch = input.search;
    if (input.kind !== undefined) filterKind = input.kind;
    if (input.parentRefs !== undefined) filterCoverage = input.parentRefs;
    if (input.hostname !== undefined) hostnameFilter = input.hostname;
    if (input.hostnameScope !== undefined) hostnameScope = input.hostnameScope;
    if (input.routeMatch !== undefined) routeMatchFilter = input.routeMatch;
    if (input.parentGateway !== undefined) parentGateway = input.parentGateway;
    if (input.layout !== undefined) {
      layoutName = input.layout;
      updateLayout();
    }
    refreshFilters();
    return {
      status: 'applied',
      view: { search: searchTerm, hostname: hostnameFilter, hostnameScope, routeMatch: routeMatchFilter, parentGateway, kind: filterKind, parentRefs: filterCoverage, layout: layoutName },
      visibleNodes: graph ? applyFilters(graph).nodes.length : 0,
    };
  }

  function inspectResource(id: string) {
    if (!graph) throw new Error('No valid manifest is loaded.');
    const resource = findObject(id, graph);
    if (!resource) throw new Error(`Resource not found: ${id}`);
    selectResource(id);
    return { status: 'selected', id, resource };
  }

  function onAudit(event: CustomEvent<GatewayApiAuditState>) {
    if (event.detail.version !== gatewayApiVersion) return;
    auditState = event.detail;
    const proposal = pendingAgentProposal;
    if (
      proposal?.state === 'applying'
      && proposal.replaceManifest
      && event.detail.status === 'ready'
      && event.detail.documentVersion === proposal.documentVersion
    ) {
      settleAgentProposal({
        status: 'applied',
        version: proposal.version,
        manifestReplaced: true,
        compatibility: {
          status: event.detail.status,
          diagnosticCount: event.detail.diagnostics.length,
        },
        graphSummary: graph?.summary ?? null,
      });
    }
  }

  function createStatusCopy(state: GatewayApiAuditState, version: GatewayApiVersion, bundle: GatewayApiBundle | null) {
    if (state.status === 'loading') return `Loading CRDs for Gateway API ${version}…`;
    if (state.status === 'error') return `Could not load CRDs for Gateway API ${version}.`;
    if (state.diagnostics.length > 0) {
      return `${state.diagnostics.length} schema issue${state.diagnostics.length === 1 ? '' : 's'}`;
    }
    return `CRD schema loaded · ${bundle?.tag ?? version}`;
  }
  $: statusText = createStatusCopy(auditState, gatewayApiVersion, gatewayApiBundle);

  function applyFilters(value: CoverageGraph, requested: ResourceQuery = {}) {
    return filterResourceGraph(value, {
      search: requested.search ?? searchTerm,
      hostname: requested.hostname ?? hostnameFilter,
      hostnameScope: requested.hostnameScope ?? hostnameScope,
      routeMatch: requested.routeMatch ?? routeMatchFilter,
      parentGateway: requested.parentGateway ?? parentGateway,
      kind: requested.kind ?? filterKind,
      parentRefs: requested.parentRefs ?? filterCoverage,
    });
  }

  function toElements(value: CoverageGraph, requested: ResourceQuery = {}) {
    const { nodes, edges } = applyFilters(value, requested);
    const mappedNodes = nodes.map((node: GraphNode) => {
      const fontSize = node.type === 'gateway' ? 12 : 10;
      const minWidths: Record<string, number> = { gateway: 60, listener: 55, route: 50, gatewayclass: 60, service: 55, workload: 55, referencegrant: 70 };
      const baseHeights: Record<string, number> = { gateway: 40, listener: 34, route: 28, gatewayclass: 34, service: 32, workload: 32, referencegrant: 34 };
      const label = String(node.label ?? '');
      const width = Math.min(Math.max(label.length * fontSize * 0.6 + 16, minWidths[node.type] || 50), 240);
      return { data: { id: node.id, label, type: node.type, width, height: baseHeights[node.type] || 30 } };
    });
    const mappedEdges = edges.map((edge: GraphEdge) => ({ data: { id: edge.id, source: edge.source, target: edge.target, type: edge.type } }));
    return [...mappedNodes, ...mappedEdges];
  }

  function onYamlParse(event: CustomEvent<{
    gateways: Gateway[];
    routes: AnyRoute[];
    services: Service[];
    deployments: Deployment[];
    statefulSets: StatefulSet[];
    daemonSets: DaemonSet[];
    gatewayClasses: GatewayClass[];
    referenceGrants: ReferenceGrant[];
  }>) {
    const { gateways, routes, services, deployments, statefulSets, daemonSets, gatewayClasses, referenceGrants } = event.detail;
    rawGateways = gateways;
    rawRoutes = routes;
    rawServices = services;
    rawDeployments = deployments;
    rawStatefulSets = statefulSets;
    rawDaemonSets = daemonSets;
    rawGatewayClasses = gatewayClasses;
    rawReferenceGrants = referenceGrants;
    yamlErrors = [];

    try {
      graph = buildFullGraph({ gateways, routes, services, deployments, statefulSets, daemonSets, gatewayClasses, referenceGrants });
      elements = toElements(graph);
      if (selectedId && !graph.nodes.some((node) => node.id === selectedId) && !graph.routeCoverage.some((route) => route.id === selectedId)) {
        selectedId = null;
        selectedObject = null;
        sidebarOpen = false;
      } else if (selectedId) {
        selectedObject = findObject(selectedId, graph);
      }
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error);
      yamlErrors = [{ line: 1, column: 1, message: `Graph generation error: ${message}` }];
      graph = null;
      elements = [];
    }
  }

  function onYamlError(event: CustomEvent<ParserIssue[]>) {
    yamlErrors = event.detail;
    graph = null;
    elements = [];
  }

  function findObject(id: string, value: CoverageGraph): SelectedObject | null {
    const originalFor = (targetId: string): KubernetesResource | null => {
      if (targetId.startsWith('route:')) {
        const [namespace, name] = targetId.slice('route:'.length).split('/');
        return rawRoutes.find((route) => (route.metadata.namespace || 'default') === namespace && route.metadata.name === name) || null;
      }
      if (targetId.startsWith('gateway:')) {
        const [namespace, name] = targetId.split(':listener:')[0].slice('gateway:'.length).split('/');
        return rawGateways.find((gateway) => (gateway.metadata.namespace || 'default') === namespace && gateway.metadata.name === name) || null;
      }
      if (targetId.startsWith('service:')) {
        const [namespace, name] = targetId.slice('service:'.length).split('/');
        return rawServices.find((service) => (service.metadata.namespace || 'default') === namespace && service.metadata.name === name) || null;
      }
      if (targetId.startsWith('gatewayclass:')) {
        const name = targetId.slice('gatewayclass:'.length);
        return rawGatewayClasses.find((gatewayClass) => gatewayClass.metadata.name === name) || null;
      }
      if (targetId.startsWith('workload:')) {
        const rest = targetId.slice('workload:'.length);
        const separator = rest.indexOf(':');
        const [namespace, kind] = rest.slice(0, separator).split('/');
        const name = rest.slice(separator + 1);
        if (kind === 'deployment') return rawDeployments.find((item) => (item.metadata.namespace || 'default') === namespace && item.metadata.name === name) || null;
        if (kind === 'statefulset') return rawStatefulSets.find((item) => (item.metadata.namespace || 'default') === namespace && item.metadata.name === name) || null;
        if (kind === 'daemonset') return rawDaemonSets.find((item) => (item.metadata.namespace || 'default') === namespace && item.metadata.name === name) || null;
      }
      return null;
    };

    const coverage = value.routeCoverage.find((route) => route.id === id);
    const graphObject = coverage || value.nodes.find((node) => node.id === id) || value.edges.find((edge) => edge.id === id) || null;
    const original = originalFor(id);
    return graphObject && original ? ({ ...graphObject, original } as SelectedObject) : graphObject;
  }

  function selectResource(id: string | null, opener?: HTMLElement | null) {
    selectedId = id || null;
    selectionOpener = opener || null;
    if (!selectedId || !graph) {
      selectedObject = null;
      sidebarOpen = false;
      return;
    }
    selectedObject = findObject(selectedId, graph);
    sidebarOpen = !!selectedObject;
    if (opener) requestAnimationFrame(() => document.getElementById('resource-details-heading')?.focus());
  }

  function onGraphSelect(event: CustomEvent) {
    const id = event.detail?.id || event.detail?.target?.id?.();
    if (id) selectResource(id);
  }

  function closeSidebar() {
    sidebarOpen = false;
    requestAnimationFrame(() => selectionOpener?.focus());
  }

  let debounceHandle: ReturnType<typeof setTimeout> | null = null;
  function onSearchInput(event: Event) {
    pendingSearch = (event.target as HTMLInputElement).value;
    if (debounceHandle) clearTimeout(debounceHandle);
    debounceHandle = setTimeout(() => {
      searchTerm = pendingSearch;
      refreshFilters();
    }, 250);
  }

  function refreshFilters() {
    if (graph) elements = toElements(graph);
  }

  function resetFilters() {
    searchTerm = '';
    pendingSearch = '';
    filterKind = 'ALL';
    filterCoverage = 'ALL';
    hostnameFilter = '';
    hostnameScope = 'ROUTE';
    routeMatchFilter = '';
    parentGateway = '';
    refreshFilters();
  }

  function updateLayout() {
    const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    layoutConfig = { name: layoutName, animate: !reduceMotion, animationDuration: reduceMotion ? 0 : 180 };
  }

  $: gateways = rawGateways.map(gateway => `${gateway.metadata.namespace || 'default'}/${gateway.metadata.name}`);
  $: gatewayCounts = gatewayRouteCounts(graph?.routeCoverage || [], gateways);
  $: graphFilters = { search: searchTerm, hostname: hostnameFilter, hostnameScope, routeMatch: routeMatchFilter, parentGateway, kind: filterKind, parentRefs: filterCoverage };
  $: filteredGraph = graph ? filterResourceGraph(graph, graphFilters) : null;
  $: visibleNodes = filteredGraph?.nodes || [];
  $: elements = graph ? toElements(graph, graphFilters) : [];
</script>

<a class="skip-link" href="#main-content">Skip to main content</a>

<div class="app-shell min-h-screen">
  <header class="app-header">
    <div class="brand-lockup">
      <h1>Gateway API Visualizer</h1>
      <span class="build-badge" title={`Application version ${__APP_VERSION__}, commit ${__GIT_HASH__}`}>{__APP_VERSION__} · {__GIT_HASH__}</span>
    </div>
    <div class="header-actions">
      <span class="agent-status" data-state={webMcpStatus} aria-live="polite">
        LLM tools: {webMcpStatus === 'available' ? 'available' : webMcpStatus === 'registering' ? 'registering' : webMcpStatus === 'error' ? 'registration failed' : 'browser unsupported'}
      </span>
      <ThemeToggle />
    </div>
  </header>

  <main id="main-content" class="workbench" tabindex="-1">
    <section class="audit-panel" aria-labelledby="audit-target-title">
      <div class="audit-toolbar">
        <div class="audit-heading">
          <span class="eyebrow">Audit target</span>
          <h2 id="audit-target-title">Gateway API compatibility</h2>
        </div>
        <form
          class="form-control version-control"
          toolname="select_gateway_api_version"
          tooldescription="Prepares a Gateway API release selection for user review. The user must activate Apply release before the audit target changes."
          on:submit={onVersionToolSubmit}
        >
          <label for="gateway-api-version">Gateway API version</label>
          <div class="version-inputs">
            <select id="gateway-api-version" name="version" toolparamdescription="Gateway API release used for CRD compatibility analysis." class="select select-bordered" value={gatewayApiVersion}>
              {#each gatewayApiReleases as release}
                <option value={release.id}>{release.id} ({release.tag})</option>
              {/each}
            </select>
            <button type="submit" class="btn btn-outline">Apply release</button>
          </div>
        </form>
        <span class="channel-badge">Standard + experimental</span>
        <div
          class:status-error={auditState.status === 'error'}
          class:status-warning={auditState.status === 'ready' && auditState.diagnostics.length > 0}
          class="audit-status"
          data-testid="gateway-api-status"
          data-version={gatewayApiVersion}
          data-state={auditState.status}
          aria-live="polite"
          aria-atomic="true"
        >
          <span class:loading-dot={auditState.status === 'loading'}></span>
          <span>{statusText}</span>
          {#if auditState.status === 'error'}
            <button class="btn btn-sm btn-outline" type="button" on:click={() => selectGatewayApiVersion(gatewayApiVersion)}>Retry</button>
          {/if}
        </div>
      </div>
      {#if gatewayApiBundle && auditState.status === 'ready' && auditState.version === gatewayApiVersion}
        <GatewayApiSupport bundle={gatewayApiBundle} />
      {:else if auditState.status === 'loading'}
        <div class="support-skeleton" aria-hidden="true"><span></span><span></span><span></span></div>
      {/if}
    </section>

    {#if graph}
      <section class="resource-summary" aria-label="Resource summary">
        <dl>
          <div><dt>Gateways</dt><dd>{graph.summary.gateways}</dd></div>
          <div><dt>Routes</dt><dd>{graph.summary.routes}</dd></div>
          <div><dt>With parent refs</dt><dd>{graph.summary.coveredRoutes}</dd></div>
          <div><dt>Parent-ref coverage</dt><dd>{graph.summary.coveragePercent.toFixed(1)}%</dd></div>
        </dl>
        <p>A parent reference shows intent, not proof that a controller accepted the attachment.</p>
      </section>
    {/if}

    <div class:with-details={sidebarOpen} class="workspace-grid">
      <section class="work-region manifest-region" aria-labelledby="manifest-title">
        <header class="region-header"><h2 id="manifest-title">Manifest</h2></header>
        {#if pendingAgentProposal}
          <section class="agent-proposal" aria-labelledby="agent-proposal-heading">
            <div class="proposal-copy">
              <span class="eyebrow">LLM change request</span>
              <h3 id="agent-proposal-heading" tabindex="-1">
                {pendingAgentProposal.replaceManifest ? 'Replace manifest and audit' : 'Change audit release'}
              </h3>
              <p>
                Gateway API {pendingAgentProposal.version}
                {#if pendingAgentProposal.replaceManifest}
                  · {pendingAgentProposal.manifest.split('\n').length} lines · {new Blob([pendingAgentProposal.manifest]).size.toLocaleString()} bytes
                {/if}
              </p>
              {#if pendingAgentProposal.replaceManifest}
                <details>
                  <summary>Review proposed manifest</summary>
                  <pre>{pendingAgentProposal.manifest}</pre>
                </details>
              {/if}
            </div>
            <div class="proposal-actions">
              <button type="button" class="btn btn-outline" disabled={pendingAgentProposal.state === 'applying'} on:click={rejectAgentProposal}>Reject</button>
              <button type="button" class="btn btn-primary" disabled={pendingAgentProposal.state === 'applying'} on:click={applyAgentProposal}>
                {pendingAgentProposal.state === 'applying' ? 'Applying…' : 'Apply'}
              </button>
            </div>
          </section>
        {/if}
        <div class="region-content">
          <YamlEditor
            bind:this={yamlEditor}
            {gatewayApiVersion}
            {gatewayApiBundle}
            {gatewayApiLoadError}
            on:parse={onYamlParse}
            on:error={onYamlError}
            on:audit={onAudit}
          />
        </div>
      </section>

      <section class="work-region topology-region" aria-labelledby="relationships-title">
        <header class="region-header topology-header">
          <div><h2 id="relationships-title">Relationships</h2><span class="region-note">Local relationship preview</span></div>
          <div class="topology-controls" role="group" aria-label="Relationship graph controls">
            <label>Search <input class="input input-bordered" type="search" placeholder="Name, namespace, hostname or match" bind:value={pendingSearch} on:input={onSearchInput} /></label>
            <label>Hostname <input class="input input-bordered" type="search" placeholder="Configured hostname" bind:value={hostnameFilter} on:input={refreshFilters} /></label>
            <div class="control-group">
              <label for="graph-hostname-scope">Hostname scope</label>
              <select id="graph-hostname-scope" class="select select-bordered" bind:value={hostnameScope} on:change={refreshFilters}>
                <option value="ROUTE">Route hostnames</option><option value="LISTENER">Referenced listener hostnames</option><option value="ALL">Route and listener hostnames</option>
              </select>
            </div>
            <label>Route match <input class="input input-bordered" type="search" placeholder="Path, method, header or query" bind:value={routeMatchFilter} on:input={refreshFilters} /></label>
            <label>Kind
              <select class="select select-bordered" bind:value={filterKind} on:change={refreshFilters}>
                <option value="ALL">All kinds</option><option value="HTTPRoute">HTTPRoute</option><option value="TLSRoute">TLSRoute</option><option value="TCPRoute">TCPRoute</option><option value="GRPCRoute">GRPCRoute</option>
              </select>
            </label>
            <label>Parent refs
              <select class="select select-bordered" bind:value={filterCoverage} on:change={refreshFilters}>
                <option value="ALL">All routes</option><option value="COVERED">Has parent ref</option><option value="UNCOVERED">No parent ref</option>
              </select>
            </label>
            <div class="control-group">
              <label for="graph-parent-gateway">Parent Gateway</label>
              <select id="graph-parent-gateway" class="select select-bordered" bind:value={parentGateway} on:change={refreshFilters}>
                <option value="">All Gateways</option>
                {#if parentGateway && !gatewayCounts.some(option => option.gateway === parentGateway)}
                  <option value={parentGateway}>{parentGateway} (0 routes)</option>
                {/if}
                {#each gatewayCounts as { gateway, count }}
                  <option value={gateway}>{gateway} ({count} route{count === 1 ? '' : 's'})</option>
                {/each}
              </select>
            </div>
            <span aria-live="polite">{filteredGraph?.routeCoverage.length || 0} matching route{filteredGraph?.routeCoverage.length === 1 ? '' : 's'}</span>
            <label>Layout
              <select class="select select-bordered" bind:value={layoutName} on:change={updateLayout}>
                <option value="breadthfirst">Breadthfirst</option><option value="grid">Grid</option><option value="circle">Circle</option><option value="concentric">Concentric</option><option value="cose">CoSE</option>
              </select>
            </label>
            <div class="control-group inspect-control">
              <label for="inspect-resource">Inspect resource</label>
              <select id="inspect-resource" class="select select-bordered" value={selectedId || ''} on:change={(event) => selectResource((event.currentTarget as HTMLSelectElement).value, event.currentTarget as HTMLElement)}>
                <option value="">Choose a resource</option>
                {#each visibleNodes as node}<option value={node.id}>{node.type}: {node.label}</option>{/each}
              </select>
            </div>
            <button type="button" class="btn btn-outline" on:click={resetFilters}>Reset graph filters</button>
          </div>
        </header>
        <div class="region-content topology-canvas">
          {#if graph && elements.length > 0}
            <Graph {elements} layout={layoutConfig} on:select={onGraphSelect} externalSelect={selectedId} />
          {:else}
            <div class="empty-state">
              <h3>{yamlErrors.length ? 'Manifest parsing paused' : graph?.nodes.length ? 'No matching resources' : 'No relationships yet'}</h3>
              <p>{yamlErrors.length ? 'Correct the manifest errors to rebuild the relationship preview.' : graph?.nodes.length ? 'Change or reset the graph filters to show configured resources.' : 'Paste a manifest or insert a sample to map Gateway API resources.'}</p>
            </div>
          {/if}
        </div>
      </section>

      {#if sidebarOpen}
        <div class="details-region">
          <DetailsSidebar open={sidebarOpen} selected={selectedObject} on:close={closeSidebar} />
        </div>
      {/if}
    </div>

    {#if graph}
      <RouteCoverageTable rows={graph.routeCoverage} {gateways} on:routeSelect={(event) => selectResource(event.detail.id, event.detail.opener)} />
    {/if}
  </main>
  <footer class="app-footer">
    <span>Agent reference</span>
    <a href={llmsTxtUrl} type="text/plain">llms.txt</a>
  </footer>
</div>

<style>
  .skip-link { position: absolute; z-index: 10; top: 8px; left: 8px; padding: 8px 12px; border: 1px solid var(--color-primary); border-radius: 6px; background: var(--color-base-50); color: var(--color-base-content); transform: translateY(-150%); transition: transform 160ms ease-out; }
  .skip-link:focus-visible { transform: translateY(0); outline: 2px solid var(--color-primary); outline-offset: 2px; }
  .app-shell { color: var(--color-base-content); background: var(--color-base-100); }
  .app-header { min-height: 58px; padding: 0 24px; display: flex; align-items: center; justify-content: space-between; gap: 16px; border-bottom: 1px solid var(--color-base-300); background: var(--color-base-50); }
  .brand-lockup { min-width: 0; display: flex; align-items: baseline; gap: 12px; }
  .header-actions { display: flex; align-items: center; gap: 12px; }
  .agent-status { color: var(--color-secondary); font-size: 0.75rem; }
  .agent-status[data-state='available'] { color: var(--color-success); }
  .agent-status[data-state='error'] { color: var(--color-error); }
  .agent-proposal { padding: 12px 14px; border-bottom: 1px solid var(--color-base-300); background: color-mix(in srgb, var(--color-info) 7%, var(--color-base-50)); display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; }
  .proposal-copy { min-width: 0; }
  .proposal-copy h3 { margin: 2px 0 0; font-size: 0.875rem; font-weight: 600; }
  .proposal-copy p { margin: 2px 0 0; color: var(--color-secondary); font-size: 0.75rem; }
  .proposal-copy details { margin-top: 8px; }
  .proposal-copy summary { width: fit-content; cursor: pointer; color: var(--color-primary); font-size: 0.75rem; font-weight: 600; }
  .proposal-copy pre { max-width: min(72vw, 900px); max-height: 240px; margin: 8px 0 0; padding: 10px; overflow: auto; border: 1px solid var(--color-base-300); border-radius: 4px; background: var(--color-base-50); color: var(--color-base-content); font: 0.75rem/1.45 ui-monospace, SFMono-Regular, Consolas, monospace; white-space: pre; }
  .proposal-actions { flex: 0 0 auto; display: flex; gap: 8px; }
  .brand-lockup h1 { margin: 0; font-size: 1.125rem; font-weight: 600; letter-spacing: -0.01em; }
  .build-badge { color: var(--color-secondary); font: 0.75rem/1.2 ui-monospace, SFMono-Regular, Consolas, monospace; }
  .app-footer { min-height: 44px; padding: 8px 24px; border-top: 1px solid var(--color-base-300); display: flex; align-items: center; justify-content: flex-end; gap: 8px; color: var(--color-secondary); font-size: 0.75rem; }
  .app-footer a { color: var(--color-primary); font-weight: 600; text-underline-offset: 2px; }
  .workbench { width: min(100%, 1800px); margin: 0 auto; padding: 20px 24px 32px; display: grid; grid-template-columns: minmax(0, 1fr); gap: 16px; }
  .audit-panel, .resource-summary, .work-region, .details-region { border: 1px solid var(--color-base-300); border-radius: 6px; background: var(--color-base-50); }
  .audit-toolbar { min-height: 72px; padding: 12px 16px; display: flex; flex-wrap: wrap; align-items: center; gap: 12px 16px; }
  .audit-heading { min-width: 210px; margin-right: auto; }
  .eyebrow, .region-note { color: var(--color-secondary); font-size: 0.75rem; }
  .audit-heading h2, .region-header h2 { margin: 2px 0 0; font-size: 1rem; font-weight: 600; }
  .version-control { display: grid; grid-template-columns: auto auto; align-items: center; gap: 8px; }
  .version-inputs { display: flex; align-items: center; gap: 8px; }
  .version-control label, .topology-controls label { font-size: 0.75rem; color: var(--color-secondary); }
  .channel-badge { padding: 5px 8px; border: 1px solid var(--color-base-300); border-radius: 999px; color: var(--color-secondary); font-size: 0.75rem; }
  .audit-status { min-height: 36px; display: flex; align-items: center; gap: 8px; color: var(--color-success); font-size: 0.8125rem; }
  .status-warning { color: var(--color-warning); }
  .status-error { color: var(--color-error); }
  .loading-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--color-primary); opacity: .5; animation: pulse 1s ease-in-out infinite alternate; }
  .support-skeleton { padding: 0 16px 14px; display: flex; gap: 8px; }
  .support-skeleton span { height: 8px; border-radius: 4px; background: var(--color-base-200); }
  .support-skeleton span:nth-child(1) { width: 18%; } .support-skeleton span:nth-child(2) { width: 30%; } .support-skeleton span:nth-child(3) { width: 12%; }
  .resource-summary { padding: 12px 16px; }
  .resource-summary dl { margin: 0; display: flex; flex-wrap: wrap; gap: 12px 32px; }
  .resource-summary dl div { display: flex; align-items: baseline; gap: 8px; }
  .resource-summary dt { color: var(--color-secondary); font-size: 0.75rem; }
  .resource-summary dd { margin: 0; font-size: 1rem; font-weight: 600; }
  .resource-summary p { margin: 6px 0 0; color: var(--color-secondary); font-size: 0.75rem; }
  .workspace-grid { display: grid; grid-template-columns: minmax(360px, 1fr) minmax(420px, 1.15fr); gap: 16px; align-items: stretch; }
  .workspace-grid.with-details { grid-template-columns: minmax(360px, 1fr) minmax(420px, 1.15fr); }
  .work-region { min-width: 0; height: clamp(420px, 58vh, 760px); display: flex; flex-direction: column; overflow: hidden; }
  .region-header { flex-shrink: 0; min-height: 50px; padding: 10px 14px; border-bottom: 1px solid var(--color-base-300); display: flex; align-items: center; justify-content: space-between; gap: 12px; background: var(--color-base-100); }
  .topology-header { min-height: auto; align-items: flex-start; flex-wrap: wrap; }
  .topology-controls { display: flex; flex-wrap: wrap; align-items: end; justify-content: flex-end; gap: 8px; }
  .topology-controls label, .topology-controls .control-group { display: grid; gap: 3px; }
  .topology-controls .input, .topology-controls .select, .topology-controls .btn { min-height: 36px; height: 36px; font-size: 0.75rem; }
  .topology-controls .input { width: 150px; }
  .region-content { flex: 1; min-height: 0; min-width: 0; }
  .manifest-region { height: auto; min-height: clamp(420px, 58vh, 760px); }
  .manifest-region .region-content { display: flex; flex-direction: column; }
  .topology-region { height: auto; }
  .topology-canvas { position: relative; flex: 1 0 320px; min-height: 320px; }
  .details-region { min-width: 0; overflow: hidden; }
  .empty-state { height: 100%; display: grid; place-content: center; padding: 24px; text-align: center; color: var(--color-secondary); }
  .empty-state h3 { margin: 0 0 6px; color: var(--color-base-content); font-size: 1rem; }
  .empty-state p { max-width: 42ch; margin: 0; }
  @media (min-width: 1440px) { .workspace-grid.with-details { grid-template-columns: minmax(360px, 1fr) minmax(420px, 1.15fr) 300px; } }
  @media (min-width: 1100px) and (max-width: 1439px) { .details-region { grid-column: 2; min-height: 280px; } }
  @media (max-width: 1099px) { .workbench { padding: 16px; } .workspace-grid, .workspace-grid.with-details { grid-template-columns: minmax(0, 1fr); } .manifest-region { min-height: 420px; } .details-region { min-height: 280px; } .topology-controls { justify-content: flex-start; } }
  @media (max-width: 600px) { .app-header { padding: 0 16px; } .brand-lockup { display: grid; gap: 2px; } .audit-toolbar { align-items: flex-start; } .audit-heading { width: 100%; } .version-control { grid-template-columns: 1fr; } .audit-status { width: 100%; } .topology-controls { display: grid; grid-template-columns: 1fr 1fr; width: 100%; } .topology-controls label:first-child, .topology-controls .inspect-control, .topology-controls .btn { grid-column: 1 / -1; } .topology-controls .input, .topology-controls .select, .topology-controls .btn { width: 100%; min-height: 44px; height: 44px; } }
  @keyframes pulse { to { opacity: 1; } }
  @media (prefers-reduced-motion: reduce) { .loading-dot { animation: none; opacity: 1; } }
</style>
