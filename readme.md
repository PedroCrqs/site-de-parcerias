# site-de-parcerias

**Vitrine Web B2B de Imóveis para Corretores Parceiros do Ecossistema Majesto — Arquitetura Zero-Build Acessível, API Express 5 sobre PostgreSQL 16 e Galerias Dinâmicas via Google Drive API v3.**

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### Visão Geral

O **site-de-parcerias** (`majesto-parcerias.com.br`) é a vitrine web pública de imóveis próprios voltada a corretores parceiros do ecossistema imobiliário **Majesto**.

Nascido originalmente como uma tabela HTML estática atualizada manualmente a cada venda ou mudança de preço (`planilha-de-opcoes`), o projeto evoluiu para uma aplicação dinâmica conectada em tempo real ao banco **PostgreSQL 16** central. Sempre que a carteira própria é alterada no sistema de gestão, os imóveis disponíveis, valores e galerias de fotos no Google Drive refletem-se instantaneamente no portal — entregue através de uma interface desenhada com foco explícito em **legibilidade e acessibilidade para corretores parceiros 50+ em uso móvel**.

---

### Papel no Ecossistema Majesto

O `site-de-parcerias` atua como a **camada de apresentação B2B somente leitura** sobre a mesma base canônica (`public.imoveis`) e as mesmas pastas de mídia no Google Drive compartilhadas por todo o ecossistema:

```mermaid
flowchart LR
    DB[("PostgreSQL 16 (imoveis, bairros, condominios)")] -->|"SQL Live Read"| API["Express 5 (server.js - 127.0.0.1:3000)"]
    GD["Google Drive API v3 (drive.readonly)"] -->|"IDs de Imagem (Cache TTL 12h)"| API
    API -->|"Cloudflare Tunnel (HTTPS)"| WEB["SPA Vanilla Zero-Build (majesto-parcerias.com.br)"]
    CDN["Google CDN (thumbnail sz=w1200)"] -.->|"Carregamento Direto de Fotos"| WEB
```

- **`imoveis-database`:** Escritor primário da base; qualquer transição de status (`Disponível` → `Vendido`/`Alugado`/`Retirado de Venda`), ajuste de preço ou geração de `LinkPublico` via `rclone` reflete imediatamente no portal.
- **`wpp-scheduler` & `sentinel_bot`:** Consumidores irmãos da mesma tabela `public.imoveis` — enquanto o `wpp-scheduler` empurra ofertas ativas em grupos e o `sentinel_bot` cruza demandas em tempo real, o `site-de-parcerias` provê um catálogo persistente consultável sob demanda.
- **`planilha-de-opcoes`:** Antecessor histórico baseado em tabela HTML originado do mesmo repositório; o `site-de-parcerias` (v2.x) é sua evolução estrutural em produção.

---

### Arquitetura e Fluxo de Dados

A aplicação (~2.621 linhas totais entre backend, HTML, CSS modular e JS puro) adota uma separação minimalista entre servidor de API/estáticos e cliente CSR sem etapas de *build*:

```text
site-de-parcerias/
├── server.js                      # Servidor Express 5, 2 rotas GET, cliente Drive API v3 e cache TTL 12h
└── public/
    ├── index.html                 # Shell HTML5 semântico (landmarks, skip-link, aria-live)
    └── src/
        ├── scripts/
        │   ├── db.js              # Pool de conexões PostgreSQL (pg)
        │   ├── data.js            # Consumo de /api/imoveis, Title Case e normalização de tipologias
        │   ├── state.js           # Store central AppState (padrão Observer), filtros e ordenação client-side
        │   ├── utils.js           # Debounce 250ms, normalização Unicode NFD e formatação BRL
        │   ├── components.js      # Construtores DOM seguros contra XSS (cards, carrossel assíncrono, filtros)
        │   └── app.js             # Controlador MajestoApp, cache de referências DOM e ciclo de renderização
        └── styles/
            ├── variables.css      # Design tokens (paleta alto contraste, tipografia base 18px, espaçamentos)
            ├── base.css           # Reset, foco visível (:focus-visible) e tipografia base
            ├── components.css     # Header, hero, busca, pílulas de filtro, barra de ordenação e cards
            ├── layout.css         # Sticky-footer flexbox e grid responsivo de imóveis
            └── responsive.css     # Breakpoints (420–1100px), alvos 56px em telas touch e reduced-motion
```

#### Camada Backend (`server.js`)

O servidor Express 5 serve os ativos estáticos de `public/` e expõe exclusivamente dois endpoints JSON somente leitura:

1. **`GET /api/imoveis`:** Executa consulta ao vivo no PostgreSQL (`imoveis INNER JOIN bairros LEFT JOIN condominios WHERE imovelstatus = 'Disponível' ORDER BY b.nome, c.nome`). Os aliases em *TitleCase* (`AS "ImovelID"`, `AS "NomeImovel"`, etc.) mantêm o contrato JSON inalterado após a migração do SQLite para identificadores minúsculos do PostgreSQL.
2. **`GET /api/imoveis/:id/fotos`:** Valida o ID numérico, consulta o cache em memória `fotosCache` (`Map` com TTL de 12 horas e expiração sob leitura) e, em caso de *cache miss*, lê `linkpublico` via query parametrizada (`$1`), extrai o `folderId` por regex e lista até 100 imagens (`mimeType contains 'image/' and trashed = false`) na Google Drive API v3 (`drive.readonly`). A resposta devolve URLs de miniaturas redimensionadas diretamente da CDN do Google (`sz=w1200`), falhando de forma graciosa (`[]`) se a pasta estiver indisponível.

#### Camada Frontend (`public/`)

- **Estado e Filtragem em Memória (`state.js` + `utils.js`):** Um singleton `AppState` implementa o padrão **Observer** (`subscribe`/`notifyListeners`). A busca utiliza *debounce* de 250ms com remoção de acentos via Unicode `NFD` (`normalizeText`), pesquisando simultaneamente nome, bairro, quartos, tipologia, valor formatado em BRL e valor numérico bruto. Filtros rápidos segmentam por tipologia (`Casas`, `Apartamentos`, `Coberturas`) e dormitórios (`1`, `2`, `3+`), combinados com ordenação em português (`localeCompare("pt-BR")`).
- **Normalização de Domínio Imobiliário (`data.js`):** Aplica *Title Case* aos nomes e prefixa automaticamente `Casa - ` ou `Cobertura - ` com base na tipologia, preservando o nome limpo do condomínio para apartamentos.
- **Renderização Segura e Galerias Assíncronas (`components.js`):** Todos os dados provenientes do banco são montados exclusivamente via `document.createElement` e `.textContent` (zero `innerHTML`), eliminando superfície de XSS. Cada card solicita `/api/imoveis/:id/fotos` de forma assíncrona, exibindo carrossel com `loading="lazy"` e `decoding="async"` mais link direto (`rel="noopener noreferrer"`) para a pasta completa no Google Drive.
- **Design Orientado à Persona (WCAG 2.1):** Construído explicitamente para corretores parceiros na faixa 50+ em campo: fonte base de `18px`, paleta de alto contraste (dourado `#8A6A2F` e grafite `#1F2933` sobre fundo quente `#F8F5EF`), áreas de toque de `52–60px` (`min-height: 56px` em `@media (pointer: coarse)`), *skip-link*, `aria-pressed`, `aria-live="polite"` e suporte a `prefers-reduced-motion`.

---

### Stack Tecnológica

| Camada | Tecnologia | Versão | Papel no Projeto |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js | `v24.15.0` (VPS) / `v22` (local) | Servidor HTTP e integração com PostgreSQL e Google Drive. |
| **API / Servidor Web** | `express` | `5.2.1` | Entrega de ativos estáticos e endpoints REST somente leitura. |
| **Banco de Dados** | PostgreSQL + `pg` | PostgreSQL 16 / `pg` `8.22.0` | Leitura ao vivo da carteira disponível via `pg.Pool`. |
| **Mídia Cloud** | `googleapis` (Drive API v3) | `173.0.0` | Listagem de imagens das pastas públicas via Service Account `drive.readonly`. |
| **Frontend** | HTML5, CSS3 & Vanilla JS | Zero dependências / Zero bundler | Interface leve CSR com design tokens e gerenciamento de estado Observer. |
| **Produção & Borda** | PM2 + Cloudflare Tunnel | Debian 13 (`trixie`) | Supervisão de processo em loopback e ingresso HTTPS sem portas abertas. |

---

### Ambiente de Produção e Operação

- **Execução e Supervisão:** O processo Node.js roda em uma VPS **Debian 13** sob supervisão do **PM2** (`pm2-pedrocrqs.service`), escutando exclusivamente em `127.0.0.1:3000` e conectando-se via loopback (`127.0.0.1:5432`) ao container PostgreSQL 16 do `imoveis-database`.
- **Ingresso *Zero-Trust* via Cloudflare Tunnel:** O tráfego público em `https://majesto-parcerias.com.br` chega através do daemon `cloudflared`, eliminando a necessidade de expor portas da aplicação no firewall UFW (restrito a 22/80/443) e delegando terminação TLS e proteção de borda à Cloudflare.
- **Offloading Total de Banda de Imagens:** O servidor Node nunca armazena nem faz proxy de binários de imagem. Ele consulta apenas metadados de IDs no Google Drive (cacheados em memória por 12 horas por imóvel), enquanto os navegadores baixam miniaturas de `1200px` diretamente da CDN do Google.
- **Postura de Segurança:** Superfície estritamente somente leitura (apenas `GET`), queries SQL parametrizadas com validação prévia de inteiros e credencial de Service Account isolada com escopo mínimo `drive.readonly`.

---

### Decisões de Engenharia e Trade-offs

1. **Frontend Vanilla sem Framework e sem Bundler:** Para um catálogo de página única de leitura rápida, dispensar frameworks SPA e *toolchains* de build eliminou overhead de hidratação, dependências transitivas e manutenção de empacotadores — mantendo o bundle integralmente auditável em 5 scripts diretos.
2. **Consultas ao Vivo vs. Snapshot de Inicialização (`v2.1.2`):** Uma versão inicial lia o banco apenas no boot do servidor, exigindo reinício para retirar imóveis vendidos. Migrar para consultas por requisição sobre o pool do PostgreSQL garantiu refletir vendas em tempo real.
3. **Cache em Memória de 12h + Miniaturas da CDN do Google (`v2.2.0`):** Protege a cota da Google Drive API contra rajadas de acesso, reduz latência na abertura dos cards e mantém consumo de memória e banda da VPS desprezível.
4. **Migração Não-Destrutiva SQLite → PostgreSQL (`v2.3.0`):** A preservação dos nomes de campo em *TitleCase* via aliases SQL permitiu trocar integralmente o motor de banco de dados sem alterar uma única linha do frontend.
5. **Acessibilidade como Requisito de Negócio:** Tipografia ampliada, contraste elevado e alvos táteis generosos foram codificados diretamente nos *design tokens* (`variables.css`), reduzindo atrito para corretores parceiros apresentarem imóveis no celular durante visitas.
6. **Trade-offs e Refinamentos Mapeados:** O módulo backend `db.js` ainda reside sob `public/src/scripts/` (devendo ser movido para fora da raiz estática, ainda que credenciais venham de ambiente); as classes CSS do carrossel criadas em `components.js` ainda carecem de estilização dedicada; re-renderizações completas da lista ao filtrar refazem chamadas client-side de `/fotos` (mitigadas no servidor pelo cache de 12h); permanecem dois arquivos legados não carregados da v1 (`script.js` e `style.css`) e uma imagem hero de `2,14 MB` candidata a compressão WebP/AVIF; e ainda não há endpoint `/health` nem middleware de cabeçalhos de segurança HTTP explícitos no Express.

---

### Estratégia de Testes e Qualidade

O repositório atualmente **não possui suíte de testes automatizados nem pipeline de CI**. A confiabilidade é sustentada por:

- **Superfície Reduzida e Somente Leitura:** Ausência de mutações de banco e validação estrita de parâmetros no Express.
- **Prevenção Estrutural de XSS:** Manipulação de DOM exclusivamente via `textContent`/`createElement`.
- **Fluxo de Validação em Estágios:** Desenvolvimento e validação manual isolados na branch `dev` antes da promoção para `main` e geração de tags semânticas.

---

### Fases de Evolução

| Fase | Período / Versões | Marco Técnico |
| :--- | :--- | :--- |
| **Fase 1 — Planilha HTML Estática** | Jun 2025 – Mai 2026 (~118 commits) | Início como `planilha-de-opcoes`, com inventário mantido diretamente em tabela HTML versionada. |
| **Fase 2 — Redesign Frontend & Acessibilidade** | Jun 2026 (`v2.0.0`) | Reconstrução completa por Karla Renata: grid de cards, design tokens CSS, store Observer, busca debounced e ergonomia WCAG 2.1 para corretores 50+. |
| **Fase 3 — Backend Express & Banco Dinâmico** | Jun 2026 (`v1.0.0-backend` – `v2.1.2`) | Introdução do `server.js` em Express, eliminação de dados hardcoded e transição para consultas ao vivo por requisição. |
| **Fase 4 — Google Drive API v3 & Cache TTL** | Jun 2026 (`v2.1.0` – `v2.2.0`) | Integração com pastas de fotos via Service Account, carrossel assíncrono nos cards, cache em memória com TTL de 12h e ampliação para 100 fotos por imóvel. |
| **Fase 5 — Unificação PostgreSQL 16 & Rebrand** | Jul – Nov 2026 (`v2.3.0`) | Migração de SQLite para o PostgreSQL 16 compartilhado do ecossistema (`pg.Pool`) e consolidação sob o nome `site-de-parcerias`. |

---

### Créditos

- **Pedro Cerqueira** ([PedroCrqs](https://github.com/PedroCrqs)) — Arquitetura, backend Express, integração PostgreSQL/Google Drive e infraestrutura de produção.
- **Karla Renata** ([karlarenatadev](https://github.com/karlarenatadev)) — Arquitetura de frontend `v2.0`, sistema de design modular e acessibilidade.

---

### Licença

Copyright (c) 2024-2026 Pedro Cerqueira ([PedroCrqs](https://github.com/PedroCrqs)). Todos os direitos reservados (*All Rights Reserved*).

Este repositório é público exclusivamente para fins de portfólio e avaliação técnica. Nenhuma licença é concedida para copiar, modificar, redistribuir ou utilizar este software sem autorização prévia por escrito. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🇺🇸 English

### Overview

**site-de-parcerias** (`majesto-parcerias.com.br`) is the public B2B partner property showcase of the **Majesto** real estate ecosystem.

Originally created as a static HTML table updated manually on every sale or price change (`planilha-de-opcoes`), the system evolved into a live web portal backed directly by the central **PostgreSQL 16** inventory database. Any status transition, price update, or Google Drive gallery update performed in the management core immediately propagates to partner brokers—delivered through a zero-build frontend explicitly engineered for **mobile readability and WCAG 2.1 accessibility for brokers aged 50+**.

---

### Role in the Majesto Ecosystem

`site-de-parcerias` operates as the **read-only B2B presentation storefront** sharing the exact same canonical inventory (`public.imoveis`) and Google Drive media folders with its sibling services:

```mermaid
flowchart LR
    DB[("PostgreSQL 16 (imoveis, bairros, condominios)")] -->|"Live SQL Read"| API["Express 5 (server.js - 127.0.0.1:3000)"]
    GD["Google Drive API v3 (drive.readonly)"] -->|"Image File IDs (12h TTL Cache)"| API
    API -->|"Cloudflare Tunnel (HTTPS)"| WEB["Zero-Build Vanilla SPA (majesto-parcerias.com.br)"]
    CDN["Google CDN (thumbnail sz=w1200)"] -.->|"Direct Image Loading"| WEB
```

- **`imoveis-database`:** Upstream writer; status changes (`Disponível` → `Vendido`/`Alugado`/`Retirado de Venda`), pricing edits, and `rclone`-generated `LinkPublico` URLs reflect in the portal immediately.
- **`wpp-scheduler` & `sentinel_bot`:** Sibling read consumers of `public.imoveis`—while `wpp-scheduler` broadcasts listings to WhatsApp groups and `sentinel_bot` matches real-time buyer demands, `site-de-parcerias` offers a persistent, searchable web catalog on demand.
- **`planilha-de-opcoes`:** Legacy HTML-table predecessor sharing the same git ancestry; `site-de-parcerias` (v2.x) is its evolved production successor.

---

### Architecture & Data Flow

The codebase (~2,621 total LOC across backend, HTML, modular CSS, and vanilla JS) separates a lean read-only Express server from a zero-build CSR frontend:

```text
site-de-parcerias/
├── server.js                      # Express 5 server, 2 GET routes, Drive API v3 client & 12h TTL cache
└── public/
    ├── index.html                 # Semantic HTML5 shell (landmarks, skip-link, aria-live)
    └── src/
        ├── scripts/
        │   ├── db.js              # PostgreSQL connection pool (pg)
        │   ├── data.js            # /api/imoveis loader, Title Case & typology normalization
        │   ├── state.js           # Observer-pattern AppState store, client-side filtering & sorting
        │   ├── utils.js           # 250ms debounce, Unicode NFD search normalization, BRL formatting
        │   ├── components.js      # XSS-safe imperative DOM builders (cards, async carousel, filters)
        │   └── app.js             # MajestoApp controller, DOM caching & render loop
        └── styles/
            ├── variables.css      # Design tokens (high-contrast palette, 18px base font, spacing)
            ├── base.css           # Reset, :focus-visible rings & typography
            ├── components.css     # Header, hero, search, filter pills, sorting toolbar & property cards
            ├── layout.css         # Sticky-footer flex layout & responsive property grid
            └── responsive.css     # Breakpoints (420–1100px), 56px coarse touch targets & reduced-motion
```

#### Backend Layer (`server.js`)

Express 5 serves `public/` statically and exposes strictly two read-only JSON endpoints:

1. **`GET /api/imoveis`:** Runs a live PostgreSQL query (`imoveis INNER JOIN bairros LEFT JOIN condominios WHERE imovelstatus = 'Disponível' ORDER BY b.nome, c.nome`). TitleCase SQL column aliases (`AS "ImovelID"`, `AS "NomeImovel"`, etc.) preserve the exact frontend JSON contract across the SQLite-to-PostgreSQL migration.
2. **`GET /api/imoveis/:id/fotos`:** Validates numeric `:id`, checks an in-memory `fotosCache` (`Map` with a 12-hour TTL and lazy expiry on read), and on cache miss fetches `linkpublico` via parameterized SQL (`$1`), parses the Drive folder ID via regex, and queries Google Drive API v3 (`drive.readonly`, up to 100 images sorted by name). It returns direct Google CDN resized thumbnail URLs (`sz=w1200`), gracefully degrading to `[]` if Drive is unreachable.

#### Frontend Layer (`public/`)

- **In-Memory State & Search (`state.js` + `utils.js`):** A singleton `AppState` implements the **Observer pattern** (`subscribe`/`notifyListeners`). Search uses a 250ms debounce and Unicode `NFD` diacritic stripping (`normalizeText`) across display name, neighborhood, bedrooms, typology, formatted BRL currency, and raw numeric price. Quick filters cover typology (`Casas`, `Apartamentos`, `Coberturas`) and bedroom tiers (`1`, `2`, `3+`), paired with `pt-BR` collation sorting (`localeCompare`).
- **Real Estate Domain Formatting (`data.js`):** Normalizes names to Title Case and prefixes `Casa - ` or `Cobertura - ` based on typology while keeping condominium names clean for apartments.
- **XSS-Safe DOM & Async Galleries (`components.js`):** All database-backed fields render strictly through `document.createElement` and `.textContent` (never `innerHTML`). Each card asynchronously calls `/api/imoveis/:id/fotos` to mount a lazy-loaded image carousel (`loading="lazy"`, `decoding="async"`) alongside a deep link (`rel="noopener noreferrer"`) to the full Google Drive folder.
- **Persona-Driven WCAG 2.1 Accessibility:** Engineered for partner brokers aged 50+ browsing on mobile: `18px` base body font, high-contrast gold (`#8A6A2F`) and dark slate (`#1F2933`) palette on warm off-white (`#F8F5EF`), `52–60px` touch targets (`min-height: 56px` on `@media (pointer: coarse)`), skip link, `aria-pressed`, `aria-live="polite"`, and `prefers-reduced-motion` support.

---

### Tech Stack

| Layer | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js | `v24.15.0` (VPS) / `v22` (local) | HTTP server and PostgreSQL / Google Drive integration. |
| **Web Server / API** | `express` | `5.2.1` | Static asset delivery and read-only JSON REST endpoints. |
| **Database** | PostgreSQL + `pg` | PostgreSQL 16 / `pg` `8.22.0` | Live inventory reads through `pg.Pool`. |
| **Cloud Media** | `googleapis` (Drive API v3) | `173.0.0` | Listing Drive folder images via `drive.readonly` Service Account. |
| **Frontend** | HTML5, CSS3 & Vanilla JS | Zero npm deps / Zero bundler | Lightweight CSR interface with CSS design tokens and Observer store. |
| **Production & Edge** | PM2 + Cloudflare Tunnel | Debian 13 (`trixie`) | Loopback process supervision and zero-port HTTPS ingress. |

---

### Production Environment & Operational Design

- **Supervision & Network Boundary:** Runs on a **Debian 13** VPS under **PM2** (`pm2-pedrocrqs.service`), bound strictly to `127.0.0.1:3000` and connecting over loopback (`127.0.0.1:5432`) to `imoveis-database`'s Dockerized PostgreSQL 16 instance.
- **Zero-Trust Ingress via Cloudflare Tunnel:** Public traffic to `https://majesto-parcerias.com.br` routes through `cloudflared`, avoiding open application ports on the host UFW firewall (limited to 22/80/443) while offloading TLS termination and edge protection to Cloudflare.
- **Zero-Bandwidth Image Offloading:** The Node server never stores or proxies image bytes. It caches Drive file IDs in memory for 12 hours per property while browsers load `1200px` thumbnails directly from Google's CDN.
- **Security Posture:** Strictly read-only (`GET`-only) API surface, parameterized SQL (`$1`) with numeric ID validation, and least-privilege `drive.readonly` Service Account credentials.

---

### Engineering Choices & Trade-offs

1. **Zero-Framework, Zero-Build Frontend:** For a focused read-only catalog, skipping heavy frontend frameworks and build pipelines eliminated hydration overhead, dependency churn, and build complexity while keeping the client fully inspectable across 5 vanilla scripts.
2. **Live Per-Request Queries Over Startup Snapshots (`v2.1.2`):** Early backend code cached inventory at process startup, requiring restarts after sales. Switching to pooled per-request SQL queries ensures sold listings disappear immediately when updated in `imoveis-database`.
3. **12h In-Memory TTL Cache + Direct Google CDN Thumbnails (`v2.2.0`):** Protects Google Drive API quotas, lowers card load latency, and keeps VPS memory and egress bandwidth minimal.
4. **Zero-Diff SQLite → PostgreSQL Migration (`v2.3.0`):** Preserving TitleCase response keys via SQL aliases decoupled the database engine migration from frontend code entirely.
5. **Accessibility as a Core Domain Feature:** Large typography, high contrast, and oversized touch targets are encoded directly into design tokens (`variables.css`) to support brokers presenting properties on mobile during visits.
6. **Transparent Trade-offs & Backlog:** `db.js` currently sits inside `public/src/scripts/` (should be relocated outside the static root even though credentials come from environment variables); carousel classes created in `components.js` await dedicated CSS rules; full grid re-renders on filter changes re-trigger client `/fotos` requests (mitigated server-side by the 12h cache); legacy unused v1 files (`script.js`, `style.css`) and a `2.14 MB` hero PNG remain to be cleaned up/compressed; and explicit `/health` and HTTP security-header middleware are not yet implemented.

---

### Testing & Quality Strategy

This repository does **not currently include an automated test suite or CI workflow**. Reliability relies on:

- **Minimal Read-Only Surface:** No write endpoints and strict numeric validation on route parameters.
- **Structural XSS Prevention:** DOM construction restricted strictly to `createElement`/`textContent`.
- **Staged Promotion:** Manual verification on the `dev` branch before merging into `main` and tagging releases.

---

### Project Evolution & Phases

| Phase | Period / Versions | Technical Milestone |
| :--- | :--- | :--- |
| **Phase 1 — Static HTML Spreadsheet** | Jun 2025 – May 2026 (~118 commits) | Originated as `planilha-de-opcoes`, maintaining listings inside a version-controlled HTML table. |
| **Phase 2 — Frontend Overhaul & Accessibility** | Jun 2026 (`v2.0.0`) | Ground-up redesign by Karla Renata: card grid, CSS design tokens, Observer state store, debounced search, and WCAG 2.1 ergonomics for 50+ brokers. |
| **Phase 3 — Express Backend & Live DB** | Jun 2026 (`v1.0.0-backend` – `v2.1.2`) | Introduced `server.js` on Express, removed hardcoded listings, and switched to live per-request queries. |
| **Phase 4 — Google Drive API v3 & TTL Cache** | Jun 2026 (`v2.1.0` – `v2.2.0`) | Integrated Drive folder galleries via Service Account, card carousels, 12h TTL cache, and `pageSize` expansion to 100 images per listing. |
| **Phase 5 — PostgreSQL 16 Unification & Rebrand** | Jul – Nov 2026 (`v2.3.0`) | Migrated from SQLite to the ecosystem's shared PostgreSQL 16 database (`pg.Pool`) and consolidated branding as `site-de-parcerias`. |

---

### Credits

- **Pedro Cerqueira** ([PedroCrqs](https://github.com/PedroCrqs)) — System architecture, Express backend, PostgreSQL/Google Drive integration, and production infrastructure.
- **Karla Renata** ([karlarenatadev](https://github.com/karlarenatadev)) — `v2.0` frontend architecture, modular design system, and accessibility.

---

### License

Copyright (c) 2024-2026 Pedro Cerqueira ([PedroCrqs](https://github.com/PedroCrqs)). All Rights Reserved.

This repository is publicly visible solely for portfolio and technical evaluation purposes. No license is granted to copy, modify, redistribute, or use this software without prior written permission. See [LICENSE](LICENSE) for details.
