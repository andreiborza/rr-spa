# React Router 7.11.0 SPA Mode Bug Reproduction

## Problem

React Router 7.11.0 has a bug where `vite preview` fails in SPA mode (`ssr: false`). 
The build process removes `build/server/index.js` but vite preview attempts to import it.

## Reproduction Steps

1. Setup SPA mode

`react-router.config.ts`:

```typescript
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,
} satisfies Config;
```

2. Build and preview

```bash
npm install
npm run build
npm run preview
```

3. Open http://localhost:4173/

Expected: App runs

Actual: 

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/rr-spa/build/server/index.js' imported from /rr-spa/node_modules/@react-router/dev/dist/vite.js
    at finalizeResolution (node:internal/modules/esm/resolve:274:11)
    at moduleResolve (node:internal/modules/esm/resolve:859:10)
    at defaultResolve (node:internal/modules/esm/resolve:983:11)
    at nextResolve (node:internal/modules/esm/hooks:748:28)
    at o (file:///Users/andrei/Desktop/rr-spa/node_modules/@tailwindcss/node/dist/esm-cache.loader.mjs:1:69)
    at nextResolve (node:internal/modules/esm/hooks:748:28)
    at Hooks.resolve (node:internal/modules/esm/hooks:240:30)
    at MessagePort.handleMessage (node:internal/modules/esm/worker:199:24)
    at [nodejs.internal.kHybridDispatch] (node:internal/event_target:827:20)
    at MessagePort.<anonymous> (node:internal/per_context/messageport:23:28)
```
