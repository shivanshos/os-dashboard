# ShivanshOS Dashboard — Modular UI/UX Design Plan

## 1. Purpose

`os-dashboard` is the modular user interface for the ShivanshOS homelab. It gives one dark, responsive, Access-aware shell for hosts, services, AI models, chatbot access, resources and settings, while keeping secrets out of the browser and out of this repository.

Design goals:

- Scan the whole homelab in seconds; drill down only when needed.
- Make health and access state honest: healthy, degraded, down, stale, unknown and unavailable look different.
- Compose pages from small reusable components fed by typed data adapters.
- Work well on mobile, tablet and wide desktop, with keyboard navigation.

## 2. Pages

| Page | Purpose | Key content |
| --- | --- | --- |
| Dashboard | At-a-glance overview | Metric tiles, host/service health summary, alerts, shortcuts |
| AI | AI overview | AI endpoints, model/service status, links to Chatbot and Models |
| Chatbot | Conversational UI | Chat panel, model picker, session controls, access state |
| Models | Model catalogue | Model cards, capabilities, size/context where known, availability |
| Hosts | Homelab machines | Host cards, role, reachability, tunnel status, resource summary |
| Services | Running services | Service cards grouped by host, health checks, links |
| Resources | Capacity and usage | CPU, memory, storage, network grids and trends |
| Settings | Preferences and sources | Appearance, refresh intervals, data sources, Access/auth state |

## 3. Components

- **Shell** — application frame: header, navigation, content region, footer/status strip, theme and layout breakpoints.
- **Nav** — primary navigation for Dashboard, AI, Chatbot, Models, Hosts, Services, Resources and Settings; collapses on small screens; shows active page and access-gated items.
- **HostCard** — one host: name, role, StatusBadge, TunnelStatus, key MetricTiles and link to detail.
- **ServiceCard** — one service: name, host, StatusBadge, HealthCheck summary, endpoint link (Access-aware).
- **StatusBadge** — shared status vocabulary: healthy, degraded, down, stale, unknown, unavailable, maintenance.
- **HealthCheck** — last check time, latency/result, check type and next scheduled check; never fabricates a pass.
- **ModelCard** — model name, provider/source (for example Ollama or OpenWebUI), capabilities, availability and select action.
- **ChatPanel** — message list, composer, model picker, streaming/pending state, error and retry states.
- **ResourceGrid** — responsive grid of resource MetricTiles and capacity bars for hosts/services.
- **AccessBadge** — Cloudflare Access/auth state: signed in, identity where appropriate, access level, or sign-in required.
- **TunnelStatus** — Cloudflare Tunnel connector state per host/service, with last-seen time.
- **MetricTile** — single metric: label, value, unit, delta/trend, freshness and status colour.
- **CommandPalette** — keyboard-first jump to pages, hosts, services and models; actions filtered by access.

Component rules: presentational by default, typed props, explicit loading/empty/error/stale states, no direct secret handling, accessible names and focus states, and status conveyed by text as well as colour.

## 4. Data adapters

Adapters isolate external systems and normalise responses into small UI models. Pages and components consume adapter output only.

- **Cloudflare** — Access identity/state, Tunnel status, Worker-backed API endpoints and deployment/runtime signals.
- **GitHub** — repositories, GitHub Actions runs and deployment status for dashboard-related projects.
- **Ollama** — local model inventory, model details and inference availability.
- **OpenWebUI** — chatbot entry points, model/session integration where available, and availability.
- **homelab** — hosts, services, health checks and resource metrics from homelab sources.

Adapter rules:

- Timeouts, retries with backoff, and per-source freshness timestamps.
- Partial failure is normal: one source failing degrades its widgets, not the whole page.
- Cache only non-sensitive data, with visible staleness.
- Credentials stay server-side (Worker/secrets store); the client receives only the data it may see.

## 5. UX principles

- **Dark first:** dark theme, high contrast, restrained accent colours, consistent status semantics.
- **Responsive:** single-column cards on mobile, multi-column grids on desktop, touch-friendly targets, no horizontal scrolling for core content.
- **Access-aware:** AccessBadge in the Shell; gated pages/actions are hidden or disabled with an explanation; deep links handle sign-in required gracefully.
- **Fast scanning:** cards, badges, metric tiles, consistent ordering (worst health first where useful) and search via CommandPalette.
- **Honest states:** unknown, stale, degraded and unavailable are first-class states with last-updated times.
- **Accessible:** keyboard navigation, visible focus, semantic headings/landmarks, text alternatives for status, reduced-motion respect.

## 6. Implementation phases

1. **Extract Worker** — move/extract the dashboard serving layer into a Cloudflare Worker with modular routes and adapter boundaries.
2. **Component library** — implement Shell, Nav, HostCard, ServiceCard, StatusBadge, HealthCheck, ModelCard, ChatPanel, ResourceGrid, AccessBadge, TunnelStatus, MetricTile and CommandPalette with story/demo states.
3. **Live health** — wire host/service HealthChecks and TunnelStatus with freshness and degraded states.
4. **Chatbot model picker** — ChatPanel with model selection from Ollama/OpenWebUI adapters and clear unavailable states.
5. **Auth state** — Cloudflare Access identity/state in the Shell, AccessBadge, and access-filtered navigation/actions.
6. **Metrics** — ResourceGrid and MetricTiles for hosts/services, with trends where data exists.
7. **Actions OIDC deploy** — GitHub Actions deployment using OIDC federation instead of long-lived deploy secrets stored in the repository.

Each phase ships behind honest feature states: unfinished or unavailable integrations are labelled as such rather than hidden or faked.

## 7. Constraints

- **No secrets** in this repository, client bundles, documentation, logs or screenshots. Use server-side secret stores and OIDC where possible.
- **AIOTIZE is separate.** It remains its own project/system; this dashboard may link to or report on it only through explicit, documented integration.
- **`aio3.cloud` and the Hostinger VPS are unavailable.** Do not design live dependencies, health checks or deployment paths that assume they are reachable; mark any related entries unavailable until that changes.
- Public repository: assume all committed content is world-readable.

## 8. Open questions

- Which homelab metrics source is authoritative for Resources?
- Should Chatbot embed OpenWebUI, call Ollama directly via the Worker, or support both behind the adapter?
- What retention/trend window is needed for metrics and health history?
