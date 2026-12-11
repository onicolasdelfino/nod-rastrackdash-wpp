<p align="center">
  <img src=".github/assets/banner.png" alt="RastrackDash — Leads do WhatsApp + Meta Ads, de ponta a ponta" width="100%">
</p>

<h3 align="center">O painel self-hosted para agências que vendem pelo WhatsApp com Meta Ads.</h3>

<p align="center">
  Desempenho de campanha, leads do WhatsApp, eventos de conversão para a Meta e diagnóstico operacional,<br>
  em uma instância <strong>multi-tenant</strong> que você hospeda e opera para os seus clientes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/versão-student%20edition%20v1-42F0A8?style=flat-square" alt="Student edition v1">
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15">
  <img src="https://img.shields.io/badge/NestJS-10-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS 10">
  <img src="https://img.shields.io/badge/Prisma-6-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma 6">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/Redis-BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis e BullMQ">
  <img src="https://img.shields.io/badge/monorepo-pnpm%20%2B%20Turbo-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm e Turborepo">
  <img src="https://img.shields.io/badge/Meta-Conversions%20API-0866FF?style=flat-square&logo=meta&logoColor=white" alt="Meta Conversions API">
</p>

<p align="center">
  <a href="#-em-30-segundos">Em 30 segundos</a> ·
  <a href="#-como-funciona">Como funciona</a> ·
  <a href="#-arquitetura">Arquitetura</a> ·
  <a href="#-fluxos">Fluxos</a> ·
  <a href="#-comece-agora">Comece agora</a> ·
  <a href="#-segurança">Segurança</a> ·
  <a href="#-documentação">Documentação</a> ·
  <a href="README.en.md">English</a>
</p>

---

> [!NOTE]
> Este repositório é um **fork** de [`samoskito/nod-rastrackdash-wpp`](https://github.com/samoskito/nod-rastrackdash-wpp), o template educacional da **PalmUP**. O produto-base, a licença e o rodapé `RastrackDash · powered by PalmUP` pertencem à PalmUP.

## ✦ Em 30 segundos

| | |
|---|---|
| **O que é** | Um painel multi-tenant que liga **anúncio da Meta → conversa no WhatsApp → venda**, e devolve a conversão para a Meta otimizar as campanhas |
| **Para quem** | Agências e desenvolvedores que operam campanhas de leads via WhatsApp para vários clientes |
| **Como roda** | Você hospeda: web na Vercel, API + PostgreSQL + Redis numa VPS com Dokploy (ou tudo local com Docker) |
| **O que precisa** | Uma licença PalmUP, um token de System User da Meta e pelo menos um provedor de WhatsApp |

## ✦ Papéis

Três atores aparecem em todo o projeto. Vale fixar antes de qualquer coisa:

```mermaid
flowchart LR
    P["🏢 PalmUP<br/>produto-base, servidor de licenças<br/>e broker NOD API (opcional)"] -->|emite a licença| A["🧑‍💻 Aluno<br/>hospeda e administra a instância"]
    A -->|cria um workspace para cada| C["🏪 Cliente do aluno<br/>empresa final que anuncia"]
```

| Papel | Quem é | O que faz aqui |
|---|---|---|
| **PalmUP** | Dona do produto-base | Emite e valida licenças, opera o NOD API opcional |
| **Aluno** | Agência ou dev que comprou a licença | Hospeda a instância, cria workspaces, conecta Meta e WhatsApp |
| **Cliente do aluno** | Empresa final | Vê seus leads, eventos e relatórios dentro do próprio workspace |

## ✦ Como funciona

```mermaid
flowchart LR
    AD["📣 Anúncio<br/>Click-to-WhatsApp"] --> WA["💬 Conversa<br/>no WhatsApp"]
    WA -->|webhook do provedor| API["⚙️ RastrackDash API"]
    API --> LD["👤 Lead<br/>com origem da campanha"]
    LD --> RU{"Regras de<br/>conversão"}
    RU -->|virou etapa do funil| EV["🎯 Evento de conversão"]
    EV -->|Conversions API| META["Meta Ads<br/>otimiza a campanha"]
    META -.dados de desempenho.-> API
    API --> DASH["📊 Painel<br/>visão geral, leads, eventos, relatórios"]
```

1. O cliente clica num anúncio e abre uma conversa no WhatsApp.
2. O provedor de WhatsApp avisa a API por webhook. A mensagem vira um **lead** com a origem da campanha.
3. As **regras de conversão** decidem quando a conversa virou uma etapa do funil (`LeadSubmitted`, `QualifiedLead`, `Purchase`).
4. O evento vai para a **Meta Conversions API**, e a Meta passa a otimizar a campanha com dados reais de venda.
5. Tudo aparece no painel do workspace, junto com o desempenho das campanhas e o diagnóstico da operação.

## ✦ Recursos

<table>
<tr>
<td valign="top" width="50%">

**📊 Para o cliente (workspace)**
- **Visão geral**: campanhas, leads e conversões
- **Leads**: cada conversa com origem e etapa
- **Eventos**: o que foi enviado para a Meta, e o resultado
- **Relatórios** de desempenho
- **Integrações**: Meta e provedor de WhatsApp

**💬 Provedores de WhatsApp**
- **Uazapi** (traga a sua)
- **NOD API**: broker PalmUP, add-on licenciado
- **WAHA** e **Z-API**
- Parsers de webhook: Umbler, Gupshup, WAHA e Z-API

</td>
<td valign="top" width="50%">

**🛠️ Para o aluno (backoffice)**
- **Clientes**: criar e gerenciar workspaces
- **Checklist de onboarding** com o status real da instância
- **Licença**: aba somente leitura com o status
- **Alertas de desconexão** do WhatsApp (webhook opcional)
- **Diagnósticos** operacionais

**🎨 Whitelabel**
- Nome, logo, favicon e cor via `BRAND_*`
- Rodapé residual fixo: `RastrackDash · powered by PalmUP`

</td>
</tr>
</table>

## ✦ Arquitetura

```mermaid
flowchart TB
    subgraph VERCEL["Vercel"]
        WEB["apps/web<br/>Next.js 15 · React 19"]
    end
    subgraph VPS["VPS com Dokploy"]
        API["apps/api<br/>NestJS · Prisma"]
        Q["Filas BullMQ"]
        DB[("PostgreSQL 16")]
        RD[("Redis 7")]
        API --> DB
        API --> Q --> RD
    end
    WEB -->|NEXT_PUBLIC_API_URL| API
    WA["Provedores de WhatsApp"] -->|webhooks| API
    API <-->|Graph API · CAPI| META["Meta"]
    API <-->|ativação · heartbeat| LIC["Servidor de licenças PalmUP<br/>(privado)"]
    SH["packages/shared<br/>contratos Zod"] -.usado por.-> WEB & API
```

| Camada | Tecnologias |
|---|---|
| **Web** | Next.js 15, React 19 |
| **API** | NestJS 10, Prisma 6, Zod |
| **Dados e filas** | PostgreSQL 16, Redis 7, BullMQ |
| **Monorepo** | pnpm workspaces, Turborepo |
| **Deploy recomendado** | Vercel (web) + Dokploy numa VPS (API, banco e Redis) |

### Estrutura de pastas

```text
nod-rastrackdash-wpp/
├── apps/
│   ├── web/                     ← painel (Next.js)
│   │   └── src/app/
│   │       ├── (app)/           ← workspace: overview, leads, events, reports, integrations, settings
│   │       ├── (backoffice)/    ← área do aluno: clientes, onboarding, licença
│   │       └── login/ invite/   ← acesso, convite e recuperação de senha
│   └── api/                     ← backend (NestJS)
│       ├── prisma/              ← schema e migrations
│       └── src/
│           ├── inbound-webhooks/    ← recebe as mensagens dos provedores
│           ├── leads/               ← leads e origem da campanha
│           ├── conversion-rules/    ← decide quando a conversa vira conversão
│           ├── conversion-events/   ← monta e envia os eventos para a Meta CAPI
│           ├── integrations/        ← conexões com Meta e WhatsApp
│           ├── reporting/           ← relatórios de desempenho
│           ├── licensing-client/    ← ativação, heartbeat e soft-lock
│           ├── onboarding/          ← checklist real da instância
│           └── workspaces/ auth/ diagnostics/ ops-alerts/ ...
├── packages/shared/             ← contratos Zod usados por web e API
├── docs/                        ← guia do aluno, setup, release e guia para IA
├── scripts/setup.mjs            ← o "pnpm setup"
├── docker-compose.yml           ← Postgres + Redis para desenvolvimento
└── Dockerfile                   ← imagem da API (roda as migrations a cada deploy)
```

## ✦ Fluxos

### 1. Da compra ao primeiro workspace

```mermaid
flowchart LR
    L["🔑 Recebe a licença<br/>da PalmUP"] --> I["🖥️ Instala<br/>local ou VPS/Dokploy"]
    I --> B[("Sobe banco e Redis<br/>+ migrations")]
    B --> U["Sobe API e web<br/>/health ok"]
    U --> AD["👑 Primeiro admin<br/>por variável de ambiente"]
    AD --> AT["✅ Ativa a licença<br/>/backoffice/license"]
    AT --> WS["🏪 Cria o workspace<br/>do cliente"]
    WS --> CN["🔗 Conecta Meta<br/>e WhatsApp"]
    CN --> GO["🚀 Leads chegando"]
```

### 2. Licença: o que acontece em cada estado

O cliente de licença é **fail-closed**: na dúvida, protege a instância.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Unlicensed: instância nova
    Unlicensed --> Active: POST /license-client/activate
    Active --> Active: heartbeat em dia
    Active --> Grace: heartbeat falhou
    Grace --> Active: heartbeat voltou
    Grace --> Blocked: passou do prazo de tolerância
    Active --> Blocked: licença revogada ou expirada
    Blocked --> Active: licença regularizada e reativada
    Unlicensed: Sem licença · leitura ok, escrita 423
    Active: Ativa · tudo liberado
    Grace: Tolerância · ainda funciona
    Blocked: Soft-lock · leitura ok, escrita 423
```

### 3. De uma mensagem a um evento na Meta

```mermaid
sequenceDiagram
    autonumber
    participant W as Provedor WhatsApp
    participant API as RastrackDash API
    participant R as Regras de conversão
    participant Q as Fila (BullMQ)
    participant M as Meta CAPI
    W->>API: webhook com a mensagem
    API->>API: identifica workspace e cria/atualiza o lead
    API->>R: a conversa mudou de etapa?
    R-->>API: sim, gerar evento (ex.: LeadSubmitted, QualifiedLead, Purchase)
    API->>Q: enfileira o envio
    Q->>M: envia o evento de conversão
    M-->>API: confirmação
    API->>API: registra o resultado em Eventos e no diagnóstico
```

## ✦ Comece agora

### Com uma IA (recomendado)

1. Abra o **Claude Code**, o **Codex** ou um agente parecido numa pasta de trabalho.
2. Cole a URL do repositório e o [prompt oficial de onboarding](docs/AI_ONBOARDING_PROMPT.pt-BR.md).

A IA pergunta o alvo do deploy antes de qualquer comando, explica cada passo, valida antes de seguir e **nunca pede senha, token ou chave no chat**.

### Manual

**Pré-requisitos:** Node.js 20+, pnpm, Docker e Docker Compose.

```bash
pnpm setup -- --dry-run   # mostra o que será feito
pnpm setup                # instala, cria o .env, gera o Prisma e roda as migrations
```

Ou passo a passo:

```bash
pnpm install
docker compose up -d postgres redis
cp .env.example .env      # preencha os replace-me-* e as variáveis LICENSE_*
pnpm --filter @wpptrack/api prisma:generate
pnpm --filter @wpptrack/api exec prisma migrate deploy --schema apps/api/prisma/schema.prisma
```

Suba a API e o web em terminais separados:

```bash
pnpm --filter @wpptrack/api dev   # http://localhost:3333
pnpm --filter @wpptrack/web dev   # http://localhost:3000
```

Confira em `/backoffice` (checklist de onboarding), `/backoffice/license` e `/integrations`.

### Traga seus serviços

| Serviço | Para quê |
|---|---|
| **SMTP** | Envio de e-mails (convites, recuperação de senha) |
| **WhatsApp** | Uazapi (sua), NOD API (add-on licenciado), WAHA e/ou Z-API |
| **Meta** | Token de System User, configurado manualmente ([guia](docs/setup/meta-manual.md)) |
| **Marca** (opcional) | `BRAND_NAME`, `BRAND_LOGO_URL`, `BRAND_FAVICON_URL`, `BRAND_PRIMARY_COLOR` |

## ✦ Segurança

> [!CAUTION]
> - **Nunca** envie o arquivo `.env` para o repositório.
> - Troque todos os `replace-me-*` antes do deploy e faça rotação das chaves.
> - Credenciais de serviço e tokens da Meta ficam **só no servidor**, nunca no frontend (nunca em `NEXT_PUBLIC_*`).
> - **Nunca** remova o rodapé `RastrackDash · powered by PalmUP`.

- O servidor de licenças, o Guru e o faturamento Asaas da PalmUP são **privados** e não fazem parte deste repositório.
- 1 licença = 1 conta de aluno. Instâncias do mesmo aluno são ilimitadas.

## ✦ Documentação

| Documento | Conteúdo |
|---|---|
| [Guia do aluno](docs/GUIA-ALUNO.md) | A jornada completa, da compra ao primeiro workspace |
| [README do aluno](README.pt-BR.md) | Papéis, o que vem na v1 e início rápido detalhado |
| [Setup](docs/setup/README.md) | [Local](docs/setup/local.md) · [Dokploy](docs/setup/dokploy.md) · [VPS](docs/setup/vps.md) · [Variáveis](docs/setup/environment.md) · [Meta](docs/setup/meta-manual.md) · [WhatsApp](docs/setup/whatsapp-providers.md) · [Problemas comuns](docs/setup/troubleshooting.md) |
| [Personalização](docs/CUSTOMIZATION.md) | O que você pode editar |
| [Guia para IA](docs/AI_AGENTS.md) · [AGENTS.md](AGENTS.md) | Regras para agentes de IA neste repositório |
| [Matriz de aceite v1](docs/release/ACCEPTANCE-v1.pt-BR.md) · [Changelog](CHANGELOG.md) | O que foi entregue e testado |

---

<p align="center">
  <img src=".github/assets/icon.png" alt="RastrackDash" width="44"><br>
  <sub><strong>RastrackDash</strong> · powered by PalmUP<br>Fork de <a href="https://github.com/samoskito/nod-rastrackdash-wpp">samoskito/nod-rastrackdash-wpp</a></sub>
</p>
