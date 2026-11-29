<h1 align="center"> 🌌 Interactive Helm Parser ☸️ </h1>

<p align="center">
  <a href="https://forthebadge.com">
    <img src="https://forthebadge.com/badges/built-with-love.svg" alt="Badge 1" height=32 />
  </a>
  <a href="https://forthebadge.com">
    <img src="https://forthebadge.com/badges/contains-17-coffee-cups.svg" alt="Badge 2" height=32.5 />
  </a>
</p>

<p align="center">
  🌐 English | <a href="README.pt-BR.md">Português</a>
</p>

## 📋 Contents

- [About the Project](#1-about-the-project)
- [Features](#3-features)
- [Technologies Used](#4-technologies-used)
- [Application Architecture](#5-application-architecture)
- [Branches](#6-branches)
- [CI/CD Pipeline](#7-cicd-pipeline)
- [Automated Testing](#8-automated-testing)
- [Code Quality](#9-code-quality)
- [Security](#10-security)
- [Build and Artifacts](#11-build-and-artifacts)
- [Deploy](#12-deploy)
- [Monitoring and Observability](#13-monitoring-and-observability)
- [Evidence](#14-evidence)
- [License](#15-license)

---

## 1. About the Project

A web application that allows you to visualize and render Helm charts directly in the browser, without needing a Kubernetes cluster or locally installed CLI tools.

The application uses WebAssembly to run the Helm v3 template engine in the browser, allowing you to visualize the manifests that will be generated from a Helm chart before applying them. I created it as a tool to help me with the many errors I had when trying to modify production applications in my company's ArgoCD (most were syntax errors in the helm chart).

With it you can:

1. **Upload** a packaged Helm chart (`.tgz`)
2. **Edit** the values (`values.yaml`) in real time
3. **Visualize** the rendered Kubernetes manifests instantly
4. **Explore** the chart architecture through an interactive graph
5. **Download** the manifests and values for later use

---

## 3. Features

| Feature               | Description                                           |
| --------------------- | ----------------------------------------------------- |
| Chart Upload          | Supports `.tar.gz` files up to 50MB                   |
| YAML Editor           | Editor with syntax highlighting and Tokyo Night theme |
| Real-time Rendering   | Updates manifests as you edit the values              |
| Graph Visualization   | Displays Kubernetes resources and their relationships |
| File Download         | Allows downloading rendered values and manifests      |
| Release Customization | Set release name and namespace                        |

---

## 4. Technologies Used

### Frontend

| Technology | Version | Purpose                |
| ---------- | ------- | ---------------------- |
| Svelte     | 5.x     | Reactive framework     |
| SvelteKit  | 3.x     | Meta-framework for SSG |
| TypeScript | 6.x     | Static typing          |
| Vite       | 8.x     | Build tool             |

### UI Components

| Technology     | Purpose                |
| -------------- | ---------------------- |
| CodeMirror 6   | YAML code editor       |
| @xyflow/svelte | Graph visualization    |
| Dagre          | Automatic graph layout |
| Shoelace       | UI components          |
| Lucide         | Icons                  |

### Core

| Technology       | Purpose                 |
| ---------------- | ----------------------- |
| WebAssembly (Go) | Helm template rendering |
| js-yaml          | YAML parsing            |
| fflate           | Gzip decompression      |
| modern-tar       | Tar file extraction     |

---

## 5. Application Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Upload    │───▶│  Extractor  │───▶│   Validator     │  │
│  │  (.tar.gz)  │    │  (fflate)   │    │  (Chart.yaml)   │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│         │                                       │           │
│         ▼                                       ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Editor    │───▶│    WASM     │───▶│   Rendered      │  │
│  │  (values)   │    │  (Helm v3)  │    │   Manifests     │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│                                                 │           │
│                                                 ▼           │
│                              ┌──────────────────────────┐   │
│                              │    Visualization         │   │
│                              │  (YAML / Graph)          │   │
│                              └──────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

The application is 100% client-side (SPA), no backend required.

---

## 6. Branches

The project uses [Conventional Commits](https://www.conventionalcommits.org/) with the following types:

```
feat:     New feature
fix:      Bug fix
docs:     Documentation
style:    Formatting (no code change)
refactor: Code refactoring
perf:     Performance improvement
test:     Adding or fixing tests
chore:    Build tasks, configs, etc
ci:       CI/CD changes
revert:   Revert previous commit
```

---

## 7. CI/CD Pipeline

The project uses GitHub Actions with the following workflows:

### CI (`ci.yml`)

Runs on Pull Requests to `master`:

```yaml
Jobs:
  ├── build        # Verifies the application compiles
  ├── security     # Security analysis
  ├── lint         # Linting and type checking
  └── tests        # Unit and component tests
```

### Deploy (`deploy.yml`)

Runs on push to `master`:

```yaml
Jobs:
  ├── build        # Builds the application
  └── deploy       # Deploy to GitHub Pages
```

### Healthcheck (`healthcheck.yml`)

Runs every 6 hours:

```yaml
Jobs: └── healthcheck # Verifies the application is online
```

---

## 8. Automated Testing

### Configuration

The project uses **Vitest** with two test environments:

| Environment | Purpose                | Files              |
| ----------- | ---------------------- | ------------------ |
| `client`    | Svelte component tests | `*.svelte.test.ts` |
| `server`    | Unit tests             | `*.test.ts`        |

### Code Coverage

Configured thresholds:

- **Lines:** 80%
- **Functions:** 90%
- **Branches:** 75%
- **Statements:** 70%

### Running tests

```bash
pnpm test              # Run all tests
pnpm test:unit         # Run in watch mode
pnpm test:coverage     # Generate coverage report
```

---

## 9. Code Quality

### Tools

| Tool         | Purpose                       |
| ------------ | ----------------------------- |
| ESLint       | JavaScript/TypeScript linting |
| Prettier     | Code formatting               |
| svelte-check | Svelte type checking          |
| commitlint   | Commit message validation     |
| Husky        | Git hooks                     |

### Available scripts

```bash
pnpm lint              # Check linting
pnpm format            # Format code
pnpm check             # Type checking
```

---

## 10. Security

### CI Checks

| Tool         | Purpose                               |
| ------------ | ------------------------------------- |
| `pnpm audit` | Checks for dependency vulnerabilities |
| Semgrep      | Static code analysis (SAST)           |
| Gitleaks     | Secret detection in code              |

### Application Validations

- Upload size limit (50MB)
- Uncompressed size limit (100MB)
- File count limit (1000)
- Helm chart structure validation

---

## 11. Build and Artifacts

### Local Build

```bash
pnpm install           # Install dependencies
pnpm build             # Generate production build
pnpm preview           # Local preview of the build
```

### Generated Artifacts

```
build/
├── _app/              # Application assets
├── img/               # Static images
├── wasm/              # WebAssembly binaries
│   ├── helm-template.wasm
│   └── wasm_exec.js
└── index.html         # Entry point
```

---

## 12. Deploy

### Environment

The application is deployed to **GitHub Pages** automatically after merging to the `master` branch.

### Production URL (current)

```
https://matheus-merlos.github.io/Interactive-Helm-Parser/
```

### Process

1. Push/merge to `master`
2. GitHub Actions runs the `deploy.yml` workflow
3. Build is generated with `BASE_PATH` configured
4. Artifacts are sent to GitHub Pages
5. Deploy is finalized

---

## 13. Monitoring and Observability

### Healthcheck

A healthcheck workflow runs every 6 hours to verify the application is online:

- **Frequency:** Every 6 hours (`0 */6 * * *`)
- **Verification:** HTTP request + content validation
- **Retries:** 3 attempts with 5 seconds delay

### Alerts

Healthcheck failures appear as workflow failures in GitHub Actions.

---

## 14. Evidence

### Project Structure

```
Interactive-Helm-Parser/
├── .github/workflows/     # CI/CD pipelines
├── src/
│   ├── lib/
│   │   ├── components/    # Svelte components
│   │   ├── wasm/          # WebAssembly integration
│   │   └── types.ts       # TypeScript types
│   ├── routes/            # SvelteKit pages
│   └── tests/             # Test configuration
├── static/
│   ├── wasm/              # WASM binaries
│   └── img/               # Static assets
├── package.json
├── vite.config.ts
└── tsconfig.json
```

### Status Badges

[![CI](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/ci.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/ci.yml)
[![Deploy](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/deploy.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/deploy.yml)
[![Healthcheck](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/healthcheck.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/healthcheck.yml)

---

## 15. License

This project is licensed under the [MIT License](LICENSE).
You are free to use, modify, and distribute this software in accordance with the terms of the license.
