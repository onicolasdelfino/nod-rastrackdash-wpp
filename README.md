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
  <a href="#-aplique-em-outro-sistema">Aplique em outro sistema</a> ·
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

## ✦ Aplique em outro sistema

Quer a **inteligência** do RastrackDash dentro de um sistema que já existe, como o seu próprio hub, CRM ou painel, **sem copiar a interface dele**? Use o prompt abaixo.

Ele faz a IA estudar o seu sistema **antes** de escrever qualquer linha, mapear onde cada peça se encaixa e implementar seguindo o padrão de back-end e de front-end que você já usa.

```mermaid
flowchart LR
    P1["1 · Estudo<br/>do seu sistema"] --> P2["2 · Mapa<br/>conceito → onde encaixa"]
    P2 --> P3["3 · Plano<br/>arquivos, dados e telas"]
    P3 --> OK{"Você<br/>aprova?"}
    OK -->|sim| P4["4 · Implementação<br/>em etapas pequenas"]
    OK -->|ajustar| P3
    P4 --> P5["5 · Validação<br/>evento de teste na Meta"]
```

**Como usar:**

1. Abra o projeto onde você quer implementar: no **Google AI Studio** (modo Build), no **Claude Code** ou em outro agente que enxergue o código.
2. Clique no botão de copiar, no canto do bloco abaixo, e cole o prompt no chat.
3. Troque o que está entre `[colchetes]`. Se não souber alguma resposta, deixe em branco: a IA vai perguntar.
4. Leia o relatório e o plano que a IA entregar. Ela só começa a programar depois do seu "pode implementar".

> [!IMPORTANT]
> O prompt usa este repositório **só como referência de arquitetura e de fluxo**. O código e a interface do RastrackDash são da PalmUP e não devem ser copiados. A implementação nasce no seu sistema, com as APIs oficiais da Meta.

````markdown
# Missão
Você é um engenheiro sênior integrando um módulo novo em um sistema que JÁ EXISTE.
O módulo é o rastreamento de conversões do WhatsApp vindas de anúncios Click-to-WhatsApp (CTWA)
da Meta: capturar a origem de cada conversa, acompanhar o lead no funil e devolver as conversões
para a Meta pela Conversions API, mostrando tudo num painel.

Sistema alvo: [nome do sistema, ex.: meu hub de gestão]
Onde quero isso na interface: [ex.: seção Dashboard / tela de Integrações / ficha do cliente]
Provedor de WhatsApp: [WhatsApp Cloud API oficial / Uazapi / WAHA / Z-API / ainda não sei]
Etapas do funil que quero medir: [ex.: Lead, Lead qualificado, Venda]

# Regras inegociáveis
1. NÃO escreva código antes de eu aprovar o plano. Trabalhe em fases e pare ao fim de cada uma.
2. Siga 100% os padrões do sistema existente: arquitetura, pastas, nomes, ORM, validação,
   autenticação, permissões, filas, tratamento de erro, testes e design system.
   Reaproveite componentes, tokens, layouts e padrões de tela que já existem.
   Não crie um visual paralelo.
3. Use o repositório "nod-rastrackdash-wpp" apenas como REFERÊNCIA CONCEITUAL do fluxo.
   Não copie código nem interface dele.
4. Respeite o que estiver travado ou protegido no projeto (AGENTS.md, CLAUDE.md, regras de
   preservação, telas finalizadas). Se precisar mexer em algo travado, peça antes.
5. Segredos (tokens da Meta, chaves do provedor) ficam só no servidor, criptografados ou em
   variáveis de ambiente. Nunca no front-end, nunca em variáveis públicas, nunca no chat.
6. Se um comando ou teste falhar, pare e diagnostique antes de seguir.

# Fase 0 — Estude o sistema (somente leitura)
Leia o código e me entregue um relatório curto com:
- Stack: front-end, back-end, banco, ORM, filas/jobs, autenticação, deploy.
- Estrutura de pastas e o padrão de um módulo completo (rota, serviço, validação, modelo, tela).
- Modelo de multi-cliente: como o sistema separa os dados de cada cliente/empresa/workspace.
- Design system: componentes de card, tabela, gráfico, formulário, filtros e estados vazios.
- Integrações e webhooks que já existem (para reaproveitar o padrão).
- Regras do projeto que encontrou (arquivos de instrução, telas travadas).

# Fase 1 — Mapa "conceito → onde encaixa no meu sistema"
Monte uma tabela com cada peça abaixo, dizendo se JÁ EXISTE algo parecido (reaproveitar),
se precisa ADAPTAR ou se é NOVO, e em qual arquivo/tela ficaria:

1. Conexão do WhatsApp por cliente: escolha do provedor, credenciais, status (conectado/
   desconectado) e alerta de desconexão.
2. Webhook de entrada: endpoint por provedor, verificação de assinatura/handshake
   (na Cloud API: hub.verify_token no GET e X-Hub-Signature-256 no POST), idempotência por
   id da mensagem e resposta rápida (processar em fila).
3. Captura da origem CTWA: na primeira mensagem vinda de anúncio, ler o objeto "referral"
   do webhook e guardar ctwa_clid, source_id (id do anúncio), source_type, source_url,
   headline e body. Guardar o primeiro toque e não sobrescrever.
4. Lead: telefone (normalizado E.164 e também em hash SHA-256 para a Meta), cliente,
   anúncio/campanha, ctwa_clid, etapa atual, histórico de etapas e datas.
5. Regras de conversão: quando uma conversa vira etapa do funil. Pode ser por ação manual na
   tela (ex.: botão "marcar como venda" com valor), por mudança de etapa no CRM ou por
   palavra-chave. Configurável por cliente.
6. Envio para a Meta (Conversions API para mensagens de negócios):
   - POST https://graph.facebook.com/{versão atual}/{DATASET_ID}/events
   - action_source: "business_messaging", messaging_channel: "whatsapp"
   - user_data: whatsapp_business_account_id + ctwa_clid (sem ctwa_clid: dados do cliente
     em hash, como o telefone)
   - event_name entre os aceitos pela Meta para mensagens: LeadSubmitted, QualifiedLead,
     Purchase, InitiateCheckout, AddToCart, ViewContent, OrderCreated, entre outros
   - event_id único por evento (deduplicação), value e currency quando houver venda
   - Envio em fila, com retentativa e registro do resultado. Suporte a test_event_code
     para testar no Gerenciador de Eventos.
   - Antes de implementar, confira a documentação oficial atual da Meta
     ("Conversions API for Business Messaging") e me avise se algo mudou.
7. Configuração da Meta por cliente: token de System User, dataset_id e
   whatsapp_business_account_id, guardados com segurança, com botão "testar conexão".
8. Painel: conversas iniciadas por anúncio, leads, qualificados, vendas, taxa de conversão
   por etapa, valor vendido e, se houver dados de custo da Meta, custo por lead e ROAS.
   Filtros por período, cliente e campanha. Usar os componentes de gráfico e card que já
   existem no sistema.
9. Diagnóstico: últimos webhooks recebidos, eventos enviados e falhas, por cliente.
10. Privacidade (LGPD): só o necessário, hash do telefone no envio, controle de acesso por
    cliente e prazo de retenção.

# Fase 2 — Plano de implementação
Entregue:
- Lista de arquivos a CRIAR e a ALTERAR, com o motivo de cada um.
- Modelo de dados (tabelas/coleções, campos, índices, migrations).
- Endpoints (método, rota, quem pode chamar, entrada e saída).
- Telas: onde ficam, quais componentes existentes serão usados, estados vazio/carregando/erro.
- Ordem de entrega em etapas pequenas que funcionam sozinhas.
- Riscos e o que ainda depende de mim (contas, tokens, permissões na Meta).
Depois PARE e espere o meu "pode implementar".

# Fase 3 — Implementação
Uma etapa por vez. Em cada etapa: código, testes, como eu valido e o que mudou.
Não altere nada fora do escopo combinado.

# Fase 4 — Validação final
Checklist ponta a ponta:
- Webhook recebe uma mensagem de teste e cria o lead com a origem do anúncio.
- Uma mudança de etapa gera o evento, que aparece em "Testar eventos" no Gerenciador de
  Eventos da Meta (com test_event_code).
- O painel mostra os números certos para o cliente certo, e um cliente não vê dados de outro.
- Nenhum segredo aparece no front-end, nos logs ou no repositório.

Comece agora pela Fase 0.
````

---

<p align="center">
  <img src=".github/assets/icon.png" alt="RastrackDash" width="44"><br>
  <sub><strong>RastrackDash</strong> · powered by PalmUP<br>Fork de <a href="https://github.com/samoskito/nod-rastrackdash-wpp">samoskito/nod-rastrackdash-wpp</a></sub>
</p>
