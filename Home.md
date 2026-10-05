# Welcome to the Ranu.js Wiki 🚀

Welcome to the official technical wiki for **Ranu.js** — a TypeScript-first, full-stack React 19 web framework engineered for maximum developer velocity, deterministic builds, and modular deployment.

---

## 📚 Wiki Navigation & Documentation Index

### 1. 🏗️ Architecture & Core Concepts
* **[Runtime Architecture](Runtime-Architecture)**: Deep dive into the `@ranu/runtime` engine, SSR contracts, and request lifecycles.
* **[Compiler & Build Pipeline](Compiler-Pipeline)**: How Ranu leverages `esbuild`, `tsup`, and tree-shaking for blazing fast builds.
* **[React 19 & Client Hydration](React-Hydration)**: Server Components integration, streaming SSR, and client hydration boundaries.

### 2. 🔌 Adapters & Deployment Targets
* **[Vercel Adapter Guide](Adapter-Vercel)**: Serverless functions, Edge Middleware, and build output API v3 configuration.
* **[Authoring Custom Adapters](Authoring-Adapters)**: How to write deployment adapters for Cloudflare, Node.js, Docker, or AWS.
* **[Adapter Versioning Policy](Adapter-Versioning)**: Independent version lifecycle and peer dependency contracts.

### 3. 🛠️ Development & Contributing
* **[Monorepo Architecture](Monorepo-Guide)**: Working with pnpm workspaces, internal packages (`@ranu/*`), and public packages (`@ranujs/*`).
* **[Running Tests & Benchmarks](Testing-Guide)**: Vitest unit suites, Playwright E2E testing, and performance profiling.
* **[Release Workflow & Changesets](Release-Workflow)**: Automated releases, version locking, and npm publishing rules.

---

## ⚡ Quick Start Cheat Sheet

### Scaffolding a New Application
```bash
npx create-ranujs my-app
cd my-app
pnpm dev
---
### Monorepo Local Commands
# Install all dependencies across workspaces
pnpm install

# Run local development typecheck and lint
pnpm typecheck
pnpm lint

# Run the test suite
pnpm test
pnpm test:unit

# Verify documentation version sync
pnpm sync:docs --check
---
🌐 Community & Ecosystem Links
Repository: [hoslift/ranu.js](https://github.com/hoslift/ranu.js)
npm Registry: [@ranujs/core](https://www.npmjs.com/package/@ranujs/core)
 | [create-ranujs](https://www.npmjs.com/package/create-ranujs)
 | [@ranujs/adapter-vercel](https://www.npmjs.com/package/@ranujs/adapter-vercel)
Security Policy: [SECURITY.md](https://github.com/hoslift/ranu.js/blob/main/SECURITY.md)
Contributing Guidelines: [CONTRIBUTING.md](https://github.com/hoslift/ranu.js/blob/main/CONTRIBUTING.md)