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
  🌐 <a href="README.md">English</a> | Português
</p>

## 📋 Conteúdos

- [Sobre o Projeto](#1-sobre-o-projeto)
- [Serviço Proposto](#2-serviço-proposto)
- [Funcionalidades](#3-funcionalidades)
- [Tecnologias Utilizadas](#4-tecnologias-utilizadas)
- [Arquitetura da Aplicação](#5-arquitetura-da-aplicação)
- [Estratégia de Branches e Versionamento](#6-estratégia-de-branches-e-versionamento)
- [Pipeline CI/CD](#7-pipeline-cicd)
- [Testes Automatizados](#8-testes-automatizados)
- [Qualidade de Código](#9-qualidade-de-código)
- [Segurança](#10-segurança)
- [Build e Artefatos](#11-build-e-artefatos)
- [Deploy](#12-deploy)
- [Monitoramento e Observabilidade](#13-monitoramento-e-observabilidade)
- [Evidências](#14-evidências)
- [Licença](#15-licença)

---

## 1. Sobre o Projeto

Uma aplicação web que permite visualizar e renderizar Helm charts diretamente no navegador, sem necessidade de um cluster Kubernetes ou ferramentas CLI instaladas localmente.

A aplicação utiliza WebAssembly para executar o engine de templates do Helm v3 no browser, permitindo visualizar os manifestos que serão gerados a partir de um Helm chart antes de aplicá-los. Criei como ferramenta para me ajudar nos vários erros que eu tinha ao tentar alterar aplicações de produção no ArgoCD de minha empresa (a maioria era erro de sintaxe no helm chart).

Com ela dá de:

1. **Fazer upload** de um Helm chart empacotado (`.tgz`)
2. **Editar** os valores (`values.yaml`) em tempo real
3. **Visualizar** os manifestos Kubernetes renderizados instantaneamente
4. **Explorar** a arquitetura do chart através de um grafo interativo
5. **Baixar** os manifestos e values para uso posterior

---

## 3. Funcionalidades

| Funcionalidade             | Descrição                                           |
| -------------------------- | --------------------------------------------------- |
| Upload de Charts           | Suporta arquivos `.tar.gz` com até 50MB             |
| Editor YAML                | Editor com syntax highlighting e tema Tokyo Night   |
| Renderização em tempo real | Atualiza os manifests conforme você edita os values |
| Visualização em Grafo      | Exibe os recursos Kubernetes e suas relações        |
| Download de Arquivos       | Permite baixar values e manifests renderizados      |
| Customização de Release    | Define nome da release e namespace                  |

---

## 4. Tecnologias Utilizadas

### Frontend

| Tecnologia | Versão | Propósito               |
| ---------- | ------ | ----------------------- |
| Svelte     | 5.x    | Framework reativo       |
| SvelteKit  | 3.x    | Meta-framework para SSG |
| TypeScript | 6.x    | Tipagem estática        |
| Vite       | 8.x    | Build tool              |

### Componentes de UI

| Tecnologia     | Propósito                   |
| -------------- | --------------------------- |
| CodeMirror 6   | Editor de código YAML       |
| @xyflow/svelte | Visualização de grafos      |
| Dagre          | Layout automático de grafos |
| Shoelace       | Componentes de UI           |
| Lucide         | Ícones                      |

### Core

| Tecnologia       | Propósito                      |
| ---------------- | ------------------------------ |
| WebAssembly (Go) | Renderização de templates Helm |
| js-yaml          | Parsing de YAML                |
| fflate           | Descompressão gzip             |
| modern-tar       | Extração de arquivos tar       |

---

## 5. Arquitetura da Aplicação

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Upload    │───▶│  Extrator   │───▶│   Validador     │  │
│  │  (.tar.gz)  │    │  (fflate)   │    │  (Chart.yaml)   │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│         │                                       │           │
│         ▼                                       ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Editor    │───▶│    WASM     │───▶│   Manifests     │  │
│  │  (values)   │    │  (Helm v3)  │    │   Renderizados  │  │
│  └─────────────┘    └─────────────┘    └─────────────────┘  │
│                                                 │           │
│                                                 ▼           │
│                              ┌──────────────────────────┐   │
│                              │    Visualização          │   │
│                              │  (YAML / Grafo)          │   │
│                              └──────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

A aplicação é 100% client-side (SPA), sem necessidade de backend.

---

## 6. Branches

O projeto utiliza [Conventional Commits](https://www.conventionalcommits.org/) com os seguintes tipos:

```
feat:     Nova funcionalidade
fix:      Correção de bug
docs:     Documentação
style:    Formatação (sem mudança de código)
refactor: Refatoração de código
perf:     Melhoria de performance
test:     Adição ou correção de testes
chore:    Tarefas de build, configs, etc
ci:       Mudanças em CI/CD
revert:   Reversão de commit
```

---

## 7. Pipeline CI/CD

O projeto utiliza GitHub Actions com os seguintes workflows:

### CI (`ci.yml`)

Executado em Pull Requests para `master`:

```yaml
Jobs:
  ├── build        # Verifica se a aplicação compila
  ├── security     # Análise de segurança
  ├── lint         # Linting e type checking
  └── tests        # Testes unitários e de componente
```

### Deploy (`deploy.yml`)

Executado em push para `master`:

```yaml
Jobs:
  ├── build        # Compila a aplicação
  └── deploy       # Deploy para GitHub Pages
```

### Healthcheck (`healthcheck.yml`)

Executado a cada 6 horas:

```yaml
Jobs: └── healthcheck # Verifica se a aplicação está online
```

---

## 8. Testes Automatizados

### Configuração

O projeto utiliza **Vitest** com dois ambientes de teste:

| Ambiente | Propósito                    | Arquivos           |
| -------- | ---------------------------- | ------------------ |
| `client` | Testes de componentes Svelte | `*.svelte.test.ts` |
| `server` | Testes unitários             | `*.test.ts`        |

### Cobertura de Código

Thresholds configurados:

- **Lines:** 80%
- **Functions:** 90%
- **Branches:** 75%
- **Statements:** 70%

### Executando os testes

```bash
pnpm test              # Executa todos os testes
pnpm test:unit         # Executa em modo watch
pnpm test:coverage     # Gera relatório de cobertura
```

---

## 9. Qualidade de Código

### Ferramentas

| Ferramenta   | Propósito                        |
| ------------ | -------------------------------- |
| ESLint       | Linting de JavaScript/TypeScript |
| Prettier     | Formatação de código             |
| svelte-check | Verificação de tipos Svelte      |
| commitlint   | Validação de mensagens de commit |
| Husky        | Git hooks                        |

### Scripts disponíveis

```bash
pnpm lint              # Verifica linting
pnpm format            # Formata o código
pnpm check             # Verificação de tipos
```

---

## 10. Segurança

### Verificações no CI

| Ferramenta   | Propósito                                 |
| ------------ | ----------------------------------------- |
| `pnpm audit` | Verifica vulnerabilidades em dependências |
| Semgrep      | Análise estática de código (SAST)         |
| Gitleaks     | Detecção de secrets no código             |

### Validações na Aplicação

- Limite de tamanho de upload (50MB)
- Limite de tamanho descomprimido (100MB)
- Limite de quantidade de arquivos (1000)
- Validação de estrutura de Helm chart

---

## 11. Build e Artefatos

### Build Local

```bash
pnpm install           # Instala dependências
pnpm build             # Gera build de produção
pnpm preview           # Preview local do build
```

### Artefatos Gerados

```
build/
├── _app/              # Assets da aplicação
├── img/               # Imagens estáticas
├── wasm/              # Binários WebAssembly
│   ├── helm-template.wasm
│   └── wasm_exec.js
└── index.html         # Entry point
```

---

## 12. Deploy

### Ambiente

A aplicação é deployada no **GitHub Pages** automaticamente após merge na branch `master`.

### URL de Produção (atual)

```
https://matheus-merlos.github.io/Interactive-Helm-Parser/
```

### Processo

1. Push/merge para `master`
2. GitHub Actions executa o workflow `deploy.yml`
3. Build é gerado com `BASE_PATH` configurado
4. Artefatos são enviados para GitHub Pages
5. Deploy é finalizado

---

## 13. Monitoramento e Observabilidade

### Healthcheck

Um workflow de healthcheck é executado a cada 6 horas para verificar se a aplicação está online:

- **Frequência:** A cada 6 horas (`0 */6 * * *`)
- **Verificação:** Requisição HTTP + validação de conteúdo
- **Retries:** 3 tentativas com 5 segundos de delay

### Alertas

Falhas no healthcheck aparecem como workflow failures no GitHub Actions.

---

## 14. Evidências

### Estrutura do Projeto

```
Interactive-Helm-Parser/
├── .github/workflows/     # CI/CD pipelines
├── src/
│   ├── lib/
│   │   ├── components/    # Componentes Svelte
│   │   ├── wasm/          # Integração WebAssembly
│   │   └── types.ts       # Tipos TypeScript
│   ├── routes/            # Páginas SvelteKit
│   └── tests/             # Configuração de testes
├── static/
│   ├── wasm/              # Binários WASM
│   └── img/               # Assets estáticos
├── package.json
├── vite.config.ts
└── tsconfig.json
```

### Badges de Status

[![CI](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/ci.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/ci.yml)
[![Deploy](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/deploy.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/deploy.yml)
[![Healthcheck](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/healthcheck.yml/badge.svg)](https://github.com/Matheus-Merlos/Interactive-Helm-Parser/actions/workflows/healthcheck.yml)

---

## 15. Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
Você é livre para usar, modificar e distribuir este software de acordo com os termos da licença.
