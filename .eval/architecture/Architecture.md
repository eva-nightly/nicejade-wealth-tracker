# Architecture

Wealth Tracker is a web application with a Svelte/Vite client, a Fastify and SQLite backend, and an Electron desktop wrapper that launches an embedded server. The client calls the backend REST API and includes AI advice streaming; the backend connects to an OpenAI-compatible service. Supporting tools handle desktop packaging, backup conversion, and GitHub star-history charts. The summaries describe a standalone Svelte SPA with Routify rather than a standard SvelteKit application.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `.github/scripts` | Standalone CLI that fetches GitHub star history and generates themed SVG charts. | — |
| `client` | Svelte/Vite SPA build configuration, HTML entry point, styling setup, and API development proxy. | — |
| `client/.routify` | Routify-generated route tree, router instance, route imports, and rendering/preloading utilities. | — |
| `client/src` | Frontend entry point and shared state, API, authentication, reporting, settings, chart, and AI-prompt helpers. | [AI] |
| `desktop/scripts` | Scripts for desktop staging, icon generation, cleanup, and release artifact checks. | — |
| `desktop/src` | Electron main process, secure window setup, runtime paths, preload bridge, and embedded-server lifecycle. | — |
| `scripts` | CLI utility that validates and converts Wealth Tracker or GainMore backup files. | — |
| `server` | PM2 production process configuration for the built backend. | — |
| `server/src` | Fastify REST API and SQLite persistence for application data, authentication, backups, and streamed AI advice. | [AI] |

## Module dependencies

```mermaid
graph LR
  m1["client"] --> m3["client/src"]
  m2["client/.routify"] --> m3["client/src"]
  m3["client/src"] --> m8["server/src"]
  m5["desktop/src"] --> m8["server/src"]
  m5["desktop/src"] --> m1["client"]
  m4["desktop/scripts"] --> m5["desktop/src"]
  m4["desktop/scripts"] --> m8["server/src"]
  m7["server"] --> m8["server/src"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
