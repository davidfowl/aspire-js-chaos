---
title: Publish JavaScript apps
description: Learn how to publish JavaScript applications with Aspire, including static websites with API proxies, Node.js server applications, and framework-specific deployment patterns.
---

# Publish JavaScript apps

This guide is the repo-specific validation matrix for the official Aspire JavaScript deployment guidance. The authoritative Aspire docs are:

- [Deploy JavaScript apps](https://aspire.dev/deployment/javascript-apps/)
- [JavaScript integration](https://aspire.dev/integrations/frameworks/javascript/)
- [Aspire AppHost](https://aspire.dev/fundamentals/app-host/)

The examples in this repo target **Aspire 13.3**.

When you publish a JavaScript application with Aspire, the framework generates a production-ready container image. The shape of that container depends on how your framework produces its build output. There is no single "generic JavaScript runtime" — instead, you choose the publish method that matches your framework's recommended deployment model.

## Publish methods

Aspire provides three built-in TypeScript publish methods for JavaScript applications:

| Method | Use when | Runtime image contains |
|--------|----------|----------------------|
| `publishAsStaticWebsite` | Your app builds to static HTML/CSS/JS files | YARP reverse proxy + `dist/` |
| `publishAsNodeServer` | Your build produces a self-contained Node.js server | Node.js + built artifact only |
| `publishAsNpmScript` | Your server entry point imports packages from `node_modules` at runtime | Node.js + built output + production `node_modules` |

## Publish as static website

Use `publishAsStaticWebsite` for frameworks that compile to static files during `npm run build`. The resulting container serves the files using [YARP](https://github.com/microsoft/reverse-proxy), a .NET reverse proxy.

This is the right choice for:

- **Vite** apps (React, Vue, vanilla)
- **Angular** apps
- **Astro** in default static mode
- Any SPA or static site generator that outputs to `dist/`

### Static website examples from this repo

```typescript
// Add the Docker Compose deployment target used by aspire deploy.
await builder.addDockerComposeEnvironment('compose');

// Add the shared weather API used by the static frontends.
const api = await builder.addNodeApp('api', './frameworks/api', 'server.js')
  .withHttpEndpoint({ port: 3001, env: 'PORT' })
  .withExternalHttpEndpoints();

// Vite: publish static files and proxy /api to the backend.
await builder.addViteApp('vite', './frameworks/vite', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();

// React: same static website + API proxy pattern.
await builder.addViteApp('react', './frameworks/react', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();

// Vue: same static website + API proxy pattern.
await builder.addViteApp('vue', './frameworks/vue', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();

// Astro static: build static files and proxy /api to the backend.
await builder.addViteApp('astro', './frameworks/astro', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();

// Angular: addViteApp works because Angular uses Vite internally.
await builder.addViteApp('angular', './frameworks/angular', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();
```

### With API proxy

Static sites that call a backend API face two deployment problems:

1. **CORS** — the browser is on a different origin than the API
2. **Backend URL discovery** — `VITE_*` variables are baked at build time, but the API URL isn't known until deploy time

`publishAsStaticWebsite` solves both by optionally adding a reverse proxy route to YARP. Requests matching the path prefix are proxied to the backend — same origin, no CORS, no URL discovery needed:

```typescript
// Add the Docker Compose deployment target used by aspire deploy.
await builder.addDockerComposeEnvironment('compose');

// Add the shared weather API and make it externally reachable in Docker Compose.
const api = await builder.addNodeApp('api', './frameworks/api', 'server.js')
  .withHttpEndpoint({ port: 3001, env: 'PORT' })
  .withExternalHttpEndpoints();

// Publish Vite as static files and route /api requests through YARP.
await builder.addViteApp('vite', './frameworks/vite', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();
```

The browser calls `/api/hello` on the same origin. YARP proxies it to the backend. No CORS configuration needed.

> [!TIP]
> In **dev mode**, Aspire injects the `API_HTTP` environment variable with the backend URL. Each framework needs its own dev proxy config to forward `/api` requests. For Vite-based apps, add `server.proxy` in `vite.config.ts` reading `process.env.API_HTTP`. For Angular, use a `proxy.conf.js` file reading `process.env.API_HTTP`.

### Static website proxy option

Use `apiPath` and `apiTarget` when the static frontend should proxy backend API calls through the same origin:

```typescript
// Add the Docker Compose deployment target used by aspire deploy.
await builder.addDockerComposeEnvironment('compose');

// Add the shared weather API used by the static frontend.
const api = await builder.addNodeApp('api', './frameworks/api', 'server.js')
  .withHttpEndpoint({ port: 3001, env: 'PORT' })
  .withExternalHttpEndpoints();

// React uses the same static website + API proxy pattern as the other static apps.
await builder.addViteApp('react', './frameworks/react', { runScriptName: 'dev' })
  .publishAsStaticWebsite({ apiPath: '/api', apiTarget: api })
  .withExternalHttpEndpoints();
```

## Publish as Node server

Use `publishAsNodeServer` for frameworks that produce a self-contained Node.js server artifact during the build. The resulting container runs the built entry point directly with `node` — no package manager, no `node_modules` required at runtime.

This is the right choice for:

- **SvelteKit** with [`adapter-node`](https://svelte.dev/docs/kit/adapter-node) — builds to `build/index.js`
- **TanStack Start** — builds to `.output/server/index.mjs` via [Nitro](https://nitro.build/deploy/runtimes/node)
- **Next.js** with [`output: "standalone"`](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) — use `addNextJsApp`, which validates the standalone output and deploys the required `.next/standalone`, `.next/static`, and `public` files.

### Usage

```typescript
// Add the Docker Compose deployment target used by aspire deploy.
await builder.addDockerComposeEnvironment('compose');

// Add the shared weather API and capture its HTTP endpoint for server-side fetches.
const api = await builder.addNodeApp('api', './frameworks/api', 'server.js')
  .withHttpEndpoint({ port: 3001, env: 'PORT' })
  .withExternalHttpEndpoints();
const apiEndpoint = await api.getEndpoint('http');

// SvelteKit produces a self-contained Node server in build/.
await builder.addViteApp('sveltekit', './frameworks/sveltekit', { runScriptName: 'dev' })
  .publishAsNodeServer('build/index.js', { outputPath: 'build' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();

// TanStack Start produces a self-contained Nitro Node server in .output/.
await builder.addViteApp('tanstack-start', './frameworks/tanstack-start', { runScriptName: 'dev' })
  .publishAsNodeServer('.output/server/index.mjs', { outputPath: '.output' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();

// Next.js uses its dedicated helper for standalone output validation and copy shape.
await builder.addNextJsApp('nextjs', './frameworks/nextjs', { runScriptName: 'dev' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();
```

> [!TIP]
> For **Next.js**, the standalone output bundles all dependencies into the server, so no `node_modules` are needed at runtime. See the [official Next.js Docker example](https://github.com/vercel/next.js/tree/canary/examples/with-docker). The Next.js standalone has a unique copy shape (`.next/standalone` + `.next/static` + `public`) — use `addNextJsApp` rather than a generic Vite app.

## Publish as npm script

Use `publishAsNpmScript` for frameworks where the production server depends on packages in `node_modules` at runtime. The resulting container includes the full application alongside the built output.

This is the right choice for:

- **Nuxt** — `useAsyncData`/`useFetch` needs the full Nitro environment with `node_modules` at runtime. See the [Nuxt deployment docs](https://nuxt.com/docs/getting-started/deployment).
- **Remix / React Router** — `react-router-serve` is an npm package, not a standalone binary. See the [official Dockerfile](https://github.com/remix-run/react-router-templates/tree/main/node-custom-server).
- **Astro SSR** with [`@astrojs/node`](https://docs.astro.build/en/guides/integrations-guide/node/) — the built `entry.mjs` imports unbundled `@astrojs/*` packages. See the [official Docker recipe](https://docs.astro.build/en/recipes/docker/).
- **Qwik City** — the server entry imports unbundled Qwik packages from `node_modules`.

### Usage

```typescript
// Add the Docker Compose deployment target used by aspire deploy.
await builder.addDockerComposeEnvironment('compose');

// Add the shared weather API and capture its HTTP endpoint for server-side fetches.
const api = await builder.addNodeApp('api', './frameworks/api', 'server.js')
  .withHttpEndpoint({ port: 3001, env: 'PORT' })
  .withExternalHttpEndpoints();
const apiEndpoint = await api.getEndpoint('http');

// Nuxt needs node_modules at runtime and uses the NUXT_ prefix for runtime config.
await builder.addViteApp('nuxt', './frameworks/nuxt', { runScriptName: 'dev' })
  .publishAsNpmScript({ startScriptName: 'start' })
  .withEnvironment('API_URL', apiEndpoint)
  .withEnvironment('NUXT_API_URL', apiEndpoint)
  .withExternalHttpEndpoints();

// Astro SSR imports unbundled Astro packages at runtime.
await builder.addViteApp('astro-ssr', './frameworks/astro-ssr', { runScriptName: 'dev' })
  .publishAsNpmScript({ startScriptName: 'start' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();

// Remix runs react-router-serve from node_modules and needs the assigned PORT.
await builder.addViteApp('remix', './frameworks/remix', { runScriptName: 'dev' })
  .publishAsNpmScript({ startScriptName: 'start', runScriptArguments: '-- --port "$PORT"' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();

// Qwik City also imports runtime packages from node_modules.
await builder.addViteApp('qwik', './frameworks/qwik', { runScriptName: 'dev' })
  .publishAsNpmScript({ startScriptName: 'start' })
  .withEnvironment('API_URL', apiEndpoint)
  .withExternalHttpEndpoints();
```

> [!NOTE]
> Unlike `publishAsNodeServer`, this method copies the entire application directory (including `node_modules`) into the runtime image. This results in a larger image but is required when the server entry point imports packages that aren't bundled into the build output.

> [!WARNING]
> **Nuxt appears to work with `publishAsNodeServer` in a hello-world scaffold**, because the Nitro build bundles server code into a standalone `.output/`. But once your Nuxt app does server-side data fetching with `useAsyncData` or `useFetch`, it breaks without the full `node_modules` at runtime. Always use `publishAsNpmScript` for Nuxt.

## Framework-specific gotchas

These are issues discovered during real deployment validation — not in the framework docs, and not visible with hello-world apps.

### Nuxt

- **Directory structure**: Nuxt 4 uses `app/pages/` for pages, not a root `pages/` directory. If your page isn't rendering, check that it's in the right location.
- **Environment variables**: Nuxt maps `runtimeConfig` keys to env vars with a `NUXT_` prefix. To pass `apiUrl` at runtime, set `NUXT_API_URL` in the container — not `API_URL`.
- **Server API routes**: The recommended pattern for calling external APIs from Nuxt is a [server API route](https://nuxt.com/docs/guide/directory-structure/server) (`server/api/weather.ts`) that uses `useRuntimeConfig()`, consumed by the page via `useAsyncData('/api/weather')`.
- **Publish method**: Use `publishAsNpmScript`, not `publishAsNodeServer`. The Nitro bundle appears self-contained, but server-side data fetching (`useAsyncData`, `useFetch`) fails without the full environment.

### Astro SSR

- **Pre-rendering**: Astro pre-renders pages at build time by default, even with the Node adapter. Add `export const prerender = false` to any page that needs to run at request time (e.g., fetching data from an API).
- **Environment variables**: Use `process.env.API_URL`, not `import.meta.env.API_URL`. `import.meta.env` values are resolved at build time and baked into the output.
- **Runtime dependencies**: The built `entry.mjs` imports from unbundled packages like `@astrojs/internal-helpers`. Use `publishAsNpmScript` — the [official Docker recipe](https://docs.astro.build/en/recipes/docker/#multi-stage-build-using-ssr) confirms `node_modules` must be copied into the runtime image.

### SvelteKit

- **Adapter**: The default `@sveltejs/adapter-auto` does not produce a deployable Node.js artifact. Install `@sveltejs/adapter-node` and update `svelte.config.js`:
  ```js
  // Use the Node adapter so SvelteKit emits a deployable build/index.js server.
  import adapter from '@sveltejs/adapter-node';
  export default { kit: { adapter: adapter() } };
  ```
- **Server-side data**: Use `+page.server.ts` with a `load` function for server-side fetching. The `API_URL` env var is available via `process.env` in the load function.
- **Output shape**: The `build/` directory contains everything needed — no `node_modules` required at runtime.

### Next.js

- **Standalone output**: Set `output: "standalone"` in `next.config.ts`. Without this, the build output requires `node_modules` at runtime.
- **Copy shape**: The standalone build produces three directories that must be copied separately: `.next/standalone/` (server + bundled deps), `.next/static/` (client assets), and `public/` (static files). See the [official with-docker example](https://github.com/vercel/next.js/tree/canary/examples/with-docker).
- **Server components**: Default App Router components are server components. Use `async` functions directly in the component body to fetch data — no special loader pattern needed.
- **Binding**: Set `HOSTNAME=0.0.0.0` for the standalone server to accept external connections in a container.

### TanStack Start

- **Nitro preset**: Uses Nitro with the `node-server` preset by default. The `.output/server/index.mjs` entry point is self-contained.
- **Server functions**: Use `createServerFn` for server-side data fetching in route loaders.
- **Environment variables**: `process.env.API_URL` is available at runtime in server functions.

### Remix / React Router

- **Server binary**: `react-router-serve` lives in `node_modules` — it's not bundled into the build output. This is why Remix needs `publishAsNpmScript`.
- **Port binding**: Pass `-- --port "$PORT"` as `runScriptArguments` so the server listens on Aspire's assigned port.
- **Route structure**: The default route file may be at `app/routes/home.tsx`, not `app/routes/index.tsx`. Check your route configuration.

### Vite / React / Vue (static)

- **Preview is not production**: Both [Vite](https://vite.dev/guide/cli.html#vite-preview) and framework docs explicitly state that `vite preview` is not a production server. Always use `publishAsStaticWebsite`.
- **API calls**: Use the `apiPath`/`apiTarget` option on `publishAsStaticWebsite` to proxy API calls through YARP. Do not use `VITE_*` env vars for runtime API URLs — they are baked at build time.
- **Dev proxy**: Add `server.proxy` in `vite.config.ts` reading `process.env.API_HTTP` for dev mode API forwarding.

### Angular

- **Vite-based**: Angular 17+ uses Vite internally via `@angular/build`. `addViteApp` works — Aspire correctly injects `--port` into `ng serve`.
- **Dev proxy**: Angular doesn't expose `vite.config.ts` directly. Use a `proxy.conf.js` file (not `.json`) that reads `process.env.API_HTTP`, referenced in `angular.json` under `serve.options.proxyConfig`.
- **Output path**: Set `outputPath` in `angular.json` to `{ "base": "dist", "browser": "" }` so the build output lands directly in `dist/` for `publishAsStaticWebsite`.

### Qwik City

- **Node version**: Qwik uses Vite 7 which requires Node 20+. Set `engines` in `package.json` to `"node": "^20.19.0 || ^22.13.0 || >=24"`.
- **Server adapter**: Requires a Node server adapter. Create `adaptors/node-server/vite.config.ts` with `nodeServerAdapter()` and a corresponding `src/entry.node-server.tsx`.
- **Build steps**: Requires both `npm run build.client` and `npm run build.server`. The default `npm run build` runs both via `qwik build`.
- **SSR data loading**: Use `routeLoader$` for server-side data fetching. Access the backend URL via `process.env['API_URL']`.

## How to choose the right method

1. **Does your framework build to static HTML/CSS/JS files?**
   - Yes → `publishAsStaticWebsite`
   - Does it call a backend API? → Add `apiPath` and `apiTarget`
   - Need complex routing? → Use the YARP-backed static website output.

2. **Does your framework produce a self-contained server artifact?**
   - Test: Can you run `node <entry-point>` in an empty directory with just the build output, **and** do server-side data fetching successfully?
   - Yes → `publishAsNodeServer`

3. **Does the built server import packages from `node_modules`, or does server-side data fetching fail without them?**
   - Yes → `publishAsNpmScript`

### Quick reference

| Framework | Method | Entry point | Config required |
|-----------|--------|-------------|-----------------|
| Vite / React / Vue | `publishAsStaticWebsite` | N/A (YARP) | None |
| Angular | `publishAsStaticWebsite` | N/A (YARP) | `outputPath` in `angular.json` |
| Astro (static) | `publishAsStaticWebsite` | N/A (YARP) | None |
| SvelteKit | `publishAsNodeServer` | `build/index.js` | `@sveltejs/adapter-node` |
| TanStack Start | `publishAsNodeServer` | `.output/server/index.mjs` | None |
| Next.js | `addNextJsApp` | `server.js` | `output: "standalone"` |
| Nuxt | `publishAsNpmScript` | `node .output/server/index.mjs` | `NUXT_` env prefix |
| Astro SSR | `publishAsNpmScript` | `node ./dist/server/entry.mjs` | `@astrojs/node`, `prerender: false` |
| Remix | `publishAsNpmScript` | `react-router-serve` | None |
| Qwik City | `publishAsNpmScript` | `node server/entry.node-server.js` | Node server adapter |

## Relationship to existing deployment models

The [Deploy JavaScript apps](https://aspire.dev/deployment/javascript-apps/) page describes deployment models for static frontends that call backend APIs:

| Model | Aspire pattern | Solves CORS? | Solves URL discovery? |
|-------|-----------|-------------|---------------------|
| Backend serves frontend | Backend container serves static files | ✅ | ✅ |
| Reverse proxy serves frontend | YARP via `publishAsStaticWebsite` | ✅ | ✅ |
| Standalone static site | `publishAsStaticWebsite()` | ❌ | ❌ |
| Static site + API proxy | `publishAsStaticWebsite({ apiPath, apiTarget })` | ✅ | ✅ |
| Server-rendered JS app | `publishAsNodeServer` / `publishAsNpmScript` / `addNextJsApp` | ✅ (can proxy) | ✅ (server-side) |

Server-rendered frameworks sidestep both CORS and URL discovery entirely because the server can proxy API calls or inject configuration at render time.

## See also

- [Deploy JavaScript apps](https://aspire.dev/deployment/javascript-apps/) — deployment models for static frontends
- [JavaScript integration](https://aspire.dev/integrations/frameworks/javascript/) — hosting integration reference
- [Aspire AppHost](https://aspire.dev/fundamentals/app-host/) — how AppHost projects define distributed application resources
- [Nuxt deployment docs](https://nuxt.com/docs/getting-started/deployment)
- [SvelteKit adapter-node](https://svelte.dev/docs/kit/adapter-node)
- [Next.js Docker example](https://github.com/vercel/next.js/tree/canary/examples/with-docker)
- [Astro Docker recipe](https://docs.astro.build/en/recipes/docker/)
- [Remix deployment templates](https://github.com/remix-run/react-router-templates)
