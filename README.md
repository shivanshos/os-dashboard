# os-dashboard

ShivanshOS homelab dashboard modular UI.

A modular, dark, responsive and Access-aware dashboard for the ShivanshOS homelab: hosts, services, AI models, chatbot access, resources and settings in one shell, without exposing secrets in the browser or this repository.

## Pages

- **Dashboard** — at-a-glance health, key metrics, recent activity and shortcuts.
- **AI** — AI overview, endpoints and model/service status.
- **Chatbot** — chat interface with model picker and session controls.
- **Models** — catalogue of available models, capabilities and availability.
- **Hosts** — homelab hosts, roles, reachability and tunnel state.
- **Services** — services per host, health checks and links.
- **Resources** — CPU, memory, storage, network and capacity views.
- **Settings** — preferences, appearance, data sources and access state.

## Components

`Shell`, `Nav`, `HostCard`, `ServiceCard`, `StatusBadge`, `HealthCheck`, `ModelCard`, `ChatPanel`, `ResourceGrid`, `AccessBadge`, `TunnelStatus`, `MetricTile` and `CommandPalette`.

Each component is presentational where possible, receives typed data from adapters, and renders loading, empty, degraded and error states explicitly.

## Data adapters

- **Cloudflare** — Access identity/state, Tunnel status and Worker-backed endpoints.
- **GitHub** — repository, Actions and deployment status.
- **Ollama** — local model list, model details and inference availability.
- **OpenWebUI** — chatbot entry points and model/session integration where available.
- **homelab** — hosts, services, health checks and resource metrics.

Adapters normalise external responses into small UI models, cache where safe, and never embed secrets in client code.

## UX principles

- Dark theme first, high contrast, clear status colour semantics.
- Responsive from mobile to wide desktop; navigation collapses gracefully.
- Access-aware: show identity/access state, hide or disable actions the user cannot perform, and explain why.
- Fast scanning: cards, badges, metric tiles and a command palette for keyboard navigation.
- Honest states: unknown, stale, degraded and unavailable are shown as such, not as healthy.

## Roadmap

1. Extract the dashboard into a Worker-served modular UI.
2. Build the component library listed above.
3. Add live health checks for hosts and services.
4. Add the chatbot with model picker.
5. Surface auth/Access state throughout the shell.
6. Add resource and service metrics.
7. Deploy via GitHub Actions using OIDC (no long-lived deploy secrets in the repo).

## Constraints

- No secrets in this repository, client bundles, logs or documentation.
- AIOTIZE remains a separate project/system; this dashboard only links to or reports on it where explicitly integrated.
- `aio3.cloud` and the Hostinger VPS are unavailable and must not be treated as live dependencies.

## Design plan

See [docs/design-plan.md](docs/design-plan.md) for the full modular UI/UX plan.
