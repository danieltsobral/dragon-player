# Arquitetura de Software — DragonPlayer

> **Aviso de Confidencialidade (Freelance NDA)**
> Este documento descreve a arquitetura técnica, decisões de engenharia, modelos conceituais de dados, máquinas de estado, estratégias de resiliência e trade-offs do sistema **DragonPlayer**, desenvolvido sob contrato freelance com cláusula de confidencialidade (NDA) para o ecossistema **Dragon Play**.
> Nenhum trecho de código-fonte proprietário, credencial, token de API, URL interna de produção ou dado real de clientes/leads é reproduzido neste material. Todos os contratos, esquemas e pseudocódigos aqui apresentados são representações arquiteturais conceituais elaboradas para avaliação técnica de engenharia de software.

---

## Metadados do Documento

| Atributo | Especificação |
| :--- | :--- |
| **Sistema** | **DragonPlayer** — Plataforma de Aquisição, Funil de Vendas, Checkout & Automação Omnichannel |
| **Ecossistema / Empresa** | **Dragon Play** (ramificação estratégica de Growth, Marketing e Conversão complementar ao *Dragon Play Dashboard*) |
| **Estilo Arquitetural** | Monólito Modular Event-Driven com Persistência Embarcada (SQLite WAL), Streaming SSE e Automação Isolada de Navegador |
| **Stack Principal (Frontend)** | React 19.3, TypeScript 7.1, Vite 8.4, Tailwind CSS v4, Framer Motion 15 |
| **Stack Principal (Backend)** | Node.js 24 LTS, Express 5.3, TypeScript, `node:sqlite` (nativo), `playwright-core`, Zod v4, Multer, Helmet v9 |
| **Integrações Externas** | NixPay (Checkout & Webhooks), Telegram Bot API, WhatsApp Business Cloud API / Evolution API, Webhooks Customizados |
| **Qualidade & Empacotamento** | `oxlint`, `node --test` (suíte nativa com benchmark de 12.000+ leads), Docker Compose (porta `3001`, volume `./server/data`) |
| **Público-Alvo** | Engenheiros de Software Sênior/Staff, Arquitetos de Soluções, Tech Leads e Recrutadores Técnicos |

---

## Sumário Navegável

1. [Visão Executiva e Contexto no Ecossistema Dragon Play](#1-visão-executiva-e-contexto-no-ecossistema-dragon-play)
2. [Arquitetura C4 (Níveis 1 a 4)](#2-arquitetura-c4-níveis-1-a-4)
3. [Registros de Decisão Arquitetural (ADRs)](#3-registros-de-decisão-arquitetural-adrs)
4. [Máquinas de Estado Formais e Fluxos de Domínio](#4-máquinas-de-estado-formais-e-fluxos-de-domínio)
5. [Motor de Filas, Concorrência, Rate Limiting e Idempotência](#5-motor-de-filas-concorrência-rate-limiting-e-idempotência)
6. [Arquitetura de Streaming em Tempo Real (SSE)](#6-arquitetura-de-streaming-em-tempo-real-sse)
7. [Arquitetura Frontend e Engenharia do Funil de Conversão](#7-arquitetura-frontend-e-engenharia-do-funil-de-conversão)
8. [Modelagem de Dados Relacional, Índices e Persistência](#8-modelagem-de-dados-relacional-índices-e-persistência)
9. [Análise FMEA (Failure Mode and Effects Analysis)](#9-análise-fmea-failure-mode-and-effects-analysis)
10. [Observabilidade, SLIs/SLOs e Resiliência Operacional](#10-observabilidade-slisslos-e-resiliência-operacional)
11. [Estratégia de Testes e Qualidade Contínua](#11-estratégia-de-testes-e-qualidade-contínua)
12. [Plano de Escalabilidade Horizontal e Evolução Arquitetural](#12-plano-de-escalabilidade-horizontal-e-evolução-arquitetural)
13. [Arquitetura de Segurança em Profundidade (STRIDE & Hardening)](#13-arquitetura-de-segurança-em-profundidade-stride--hardening)
14. [Arquitetura de Integrações Externas e Contratos de API](#14-arquitetura-de-integrações-externas-e-contratos-de-api)
15. [Infraestrutura Docker Compose, Volume Persistente e Operação Dia-2](#15-infraestrutura-docker-compose-volume-persistente-e-operação-dia-2)
16. [Deep-Dive: Pipeline de Importação Gradual (12.000+ Leads) e Higienização](#16-deep-dive-pipeline-de-importação-gradual-12000-leads-e-higienização)
17. [Deep-Dive: Isolamento `playwright-core`, Sizing de Memória e Snapshots Cifrados](#17-deep-dive-isolamento-playwright-core-sizing-de-memória-e-snapshots-cifrados)
18. [Governança de Dados, Privacidade (LGPD) e Ciclo de Vida de PII](#18-governança-de-dados-privacidade-lgpd-e-ciclo-de-vida-de-pii)
19. [Convenções de Engenharia, Glossário Arquitetural e Checklist de Revisão](#19-convenções-de-engenharia-glossário-arquitetural-e-checklist-de-revisão)
20. [Envelope de Capacidade, Trade-offs de Custo e Scorecard Arquitetural](#20-envelope-de-capacidade-trade-offs-de-custo-e-scorecard-arquitetural)

---

## 1. Visão Executiva e Contexto no Ecossistema Dragon Play

### 1.1 Propósito de Negócio e Posicionamento Estratégico

O **DragonPlayer** é a plataforma especializada de **Growth Engineering, Aquisição de Leads, Funil de Vendas, Checkout e Automação de Campanhas Omnichannel** desenvolvida para a mesma organização proprietária do *Dragon Play Dashboard*. Enquanto o *Dragon Play Dashboard* concentra a operação core de atendimento, gestão de assinaturas ativas e suporte pós-venda, o **DragonPlayer** atua no topo, meio e fundo do funil de aquisição:

1. **Captura e Conversão Pública (Top & Bottom of Funnel):** Entrega uma experiência web de altíssima performance e baixa latência (landing page com `HeroSection`, provas sociais dinâmicas via `SocialProofPopups`, fluxo de qualificação em etapas `FreeTrialFunnel` e checkout integrado ao gateway **NixPay**).
2. **Ingestão e Saneamento em Larga Escala:** Permite importar, higienizar, deduplicar e classificar bases de **12.000+ leads** de forma gradual, com cursor persistido, controle de taxa, pausa/retomada segura e telemetria ao vivo.
3. **Orquestração de Campanhas Omnichannel:** Dispara sequências automatizadas de mensagens e notificações através de múltiplos canais (**Telegram Bot API**, **WhatsApp Business Cloud API / Evolution API**, **Webhooks externos** e sessões isoladas via `playwright-core`), respeitando rigorosamente limites de taxa por minuto/dia, listas de supressão (opt-out) e garantias de entrega *at-most-once* lógico por chave de idempotência (`campaign_id:lead_id`).
4. **Painel de Comando Administrativo Unificado (`AdminPanel`):** Consolida em mais de 10 abas modulares a gestão de leads, fontes de captura, jobs de importação, campanhas, instâncias de navegador, integrações, transações NixPay, logs de auditoria e saúde do sistema — tudo atualizado em tempo real via **Server-Sent Events (SSE)**.

### 1.2 Fronteiras de Domínio: DragonPlayer vs. Dragon Play Dashboard

A separação arquitetural entre o **DragonPlayer** e o **Dragon Play Dashboard** segue o princípio de *Bounded Contexts* do Domain-Driven Design (DDD), evitando que picos de tráfego de campanhas de marketing ou cargas pesadas de automação degradem a operação transacional do painel principal.

| Dimensão Arquitetural | DragonPlayer (Este Sistema) | Dragon Play Dashboard (Sistema Irmão) | Fronteira de Integração |
| :--- | :--- | :--- | :--- |
| **Missão Principal** | Aquisição, qualificação, checkout inicial e automação omnichannel | Gestão operacional de contas, retenção e administração interna | Eventos de conversão e webhooks assinados (HMAC-SHA-256) |
| **Perfil de Tráfego** | Rajadas (bursty) orientadas a campanhas pagas e disparos em lote | Estável e contínuo durante horário comercial e picos noturnos | Isolamento de runtime e banco de dados dedicado |
| **Modelo de Dados** | Leads, Funis, ImportJobs, Campanhas, Entregas, Pagamentos NixPay | Clientes ativos, planos, renovações e métricas de operação | Referência por identificadores canônicos e e-mail/telefone normalizado |
| **Criticidade de Latência** | Sub-100ms no funil público; throughput controlado em disparos | Sub-200ms em operações CRUD administrativas | Comunicação assíncrona tolerante a falhas transitórias |
| **Superfície de Exposição** | Pública (Funil/Checkout/Webhooks) + Restrita (`AdminPanel`) | Restrita a operadores autenticados | Políticas independentes de CORS, CSP e sessão |

### 1.3 Diretrizes Arquiteturais e Requisitos Não-Funcionais (RNFs)

A arquitetura do DragonPlayer foi projetada em torno de seis requisitos não-funcionais inegociáveis que orientaram todas as decisões de stack e design:

| Código | Categoria | Requisito Não-Funcional | Mecanismo Arquitetural Aplicado |
| :--- | :--- | :--- | :--- |
| **RNF-01** | **Consistência** | Zero envios duplicados (*double-send*) mesmo sob concorrência de workers ou reinício abrupto do processo | SQLite WAL + transações `BEGIN IMMEDIATE` + chave `UNIQUE(campaign_id, lead_id)` |
| **RNF-02** | **Simplicidade Operacional** | Deploy previsível em VPS/servidor único sem dependência obrigatória de clusters gerenciados externos | Monólito modular Node.js 24 + `node:sqlite` nativo + Docker Compose com volume `./server/data` |
| **RNF-03** | **Segurança em Repouso e Trânsito** | Credenciais de integrações, snapshots de sessão e webhooks protegidos contra vazamento e adulteração | Criptografia autenticada **AES-256-GCM**, assinatura **HMAC-SHA-256**, **Helmet v9**, validação **Zod v4** |
| **RNF-04** | **Resiliência de Lote** | Importação de 12.000+ leads sem bloqueio do event loop, com pausa, retomada e tolerância a restart | Job de importação gradual com cursor persistido em banco e processamento em micro-lotes |
| **RNF-05** | **Observabilidade Real-Time** | Operadores acompanham progresso de importação, campanhas e instâncias sem polling agressivo | Streaming unidirecional **SSE** (`server/events/sse.ts`) com heartbeat e limpeza automática |
| **RNF-06** | **Evolução Sem Reescrita** | Caminho limpo para escala horizontal quando o volume ultrapassar um único nó | Fronteiras explícitas de repositório, fila lógica e adaptadores de canal desacoplados |

---

## 2. Arquitetura C4 (Níveis 1 a 4)

A documentação estrutural do DragonPlayer segue o modelo **C4** (Context, Containers, Components, Code/Conceptual Contracts), permitindo navegar da visão executiva de ecossistema até os contratos internos de domínio.

### 2.1 Nível 1 — Diagrama de Contexto do Sistema

O diagrama a seguir ilustra o **DragonPlayer** como sistema central interagindo com seus dois perfis humanos (Visitante/Lead e Operador/Admin) e os sistemas externos críticos do ecossistema.

```mermaid
flowchart LR
    subgraph Personas["Atores Humanos"]
        Visitor["Visitante / Lead<br/>(Navegador Web / Mobile)"]
        Admin["Operador / Administrador<br/>(Equipe de Growth & Ops)"]
    end

    DP["DragonPlayer<br/>Monólito Modular Full-Stack<br/>Funil, Checkout & Automação"]

    subgraph External["Sistemas Externos e Ecossistema"]
        NixPay["NixPay Gateway<br/>(Pagamentos PIX / Cartão & Webhooks)"]
        Telegram["Telegram Bot API<br/>(Mensageria e Notificações)"]
        WhatsApp["WhatsApp Business Cloud API<br/>/ Evolution API"]
        ExtWebhook["Webhooks Externos<br/>(CRMs, Analytics, Automations)"]
        DragonEco["Ecossistema Dragon Play<br/>(Dragon Play Dashboard & Provisionamento)"]
    end

    Visitor -->|"Navega Landing, FreeTrialFunnel e Checkout (HTTPS)"| DP
    Admin -->|"Opera AdminPanel e monitora telemetria SSE (HTTPS)"| DP

    DP -->|"Cria cobranças e consulta status (REST/TLS)"| NixPay
    NixPay -->|"Envia eventos de pagamento assinado (Webhook HTTPS)"| DP

    DP -->|"Dispara mensagens de campanha e alertas"| Telegram
    DP -->|"Envia mensagens omnichannel com rate-limit"| WhatsApp
    DP -->|"Emite eventos de conversão e funil"| ExtWebhook
    DP -->|"Sincroniza leads convertidos e ativações"| DragonEco
```

#### Matriz de Atores e Fronteiras de Contexto

| Entidade | Tipo | Protocolo / Direção | Responsabilidade na Fronteira |
| :--- | :--- | :--- | :--- |
| **Visitante / Lead** | Ator Externo | HTTPS (Entrada) | Acessa a camada pública de alta conversão, preenche o `FreeTrialFunnel`, gera cobrança no `Checkout` e pode acionar opt-out. |
| **Operador / Admin** | Ator Interno | HTTPS + SSE (Bidirecional assimétrico) | Gerencia bases de leads, sobe CSV/JSON de 12k+ registros, configura integrações, controla instâncias `playwright-core` e acompanha campanhas. |
| **NixPay Gateway** | Sistema Externo | REST HTTPS (Saída) + Webhook (Entrada) | Processa pagamentos, emite QR Code/links de checkout e notifica confirmações, estornos ou expirações com verificação criptográfica. |
| **Telegram Bot API** | Sistema Externo | REST HTTPS (Saída) | Canal de entrega rápida para notificações operacionais e campanhas segmentadas para leads opt-in. |
| **WhatsApp Cloud / Evolution API** | Sistema Externo | REST HTTPS (Saída) + Webhook opcional | Canal primário de conversão conversacional, sujeito a políticas rígidas de rate limiting e circuit breaker. |
| **Webhooks Externos** | Sistema Externo | HTTP POST Assinado (Saída) | Integração extensível com ferramentas de terceiros, planilhas, CRMs ou pipelines de BI. |
| **Ecossistema Dragon Play** | Sistema Irmão | HTTPS Assinado / Sincronização Assíncrona | Recebe leads convertidos e pagamentos confirmados para ativação no *Dragon Play Dashboard*. |

---

### 2.2 Nível 2 — Diagrama de Contêineres

Em produção, o **DragonPlayer** opera como um runtime coeso empacotado via **Docker Compose** (exposto internamente na porta `3001`), servindo o bundle estático otimizado do frontend (compilado via Vite 8.4) e a API/Motor de Automação em **Node.js 24 + Express 5.3**, com toda a persistência concentrada no volume montado `./server/data`.

```mermaid
flowchart TD
    ClientPub["Browser Público<br/>SPA React 19.3 + Tailwind v4<br/>(Funil & Checkout)"]
    ClientAdm["Browser Operador<br/>SPA React 19.3 + adminStore<br/>(AdminPanel 10+ Abas)"]

    subgraph DockerHost["Docker Compose Runtime (Porta 3001)"]
        subgraph NodeContainer["Container: dragonplayer-app (Node.js 24 LTS)"]
            StaticAssets["Assets Estáticos Vite 8.4<br/>(HTML/JS/CSS Chunked)"]
            ExpressAPI["Express 5.3 HTTP API<br/>(Helmet v9 + Zod v4 + Multer)"]
            SSEHub["SSE Streaming Hub<br/>(server/events/sse.ts)"]
            Workers["In-Process Engines<br/>(Campaign Scheduler + Import Runner)"]
            PWManager["Playwright Instance Manager<br/>(playwright-core + Isolated Contexts)"]
        end

        subgraph VolumeData["Volume Persistente: ./server/data"]
            SQLiteDB[("SQLite Nativo (node:sqlite)<br/>Modo WAL (.db, .db-wal, .db-shm)")]
            PWProfiles["Perfis Isolados user-data/<br/>+ Snapshots Cifrados (AES-256-GCM)"]
            UploadTmp["Staging de Uploads Multer<br/>(CSV/JSON temporários)"]
        end
    end

    ClientPub -->|"HTTPS GET / (Assets)"| StaticAssets
    ClientPub -->|"HTTPS POST /api/public/*"| ExpressAPI
    ClientAdm -->|"HTTPS /api/admin/*"| ExpressAPI
    ClientAdm -->|"HTTPS GET /api/admin/events (EventSource)"| SSEHub

    ExpressAPI -->|"Leitura/Escrita Transacional"| SQLiteDB
    ExpressAPI -->|"Upload de Lotes"| UploadTmp
    ExpressAPI -->|"Publica Eventos"| SSEHub

    Workers -->|"BEGIN IMMEDIATE Claim"| SQLiteDB
    Workers -->|"Emite Progresso & Alertas"| SSEHub
    Workers -->|"Lê Staging"| UploadTmp

    PWManager -->|"Lê/Persiste Sessões"| PWProfiles
    PWManager -->|"Atualiza Status"| SQLiteDB
    PWManager -->|"Emite Status de Instância"| SSEHub
```

#### Especificação Técnica dos Contêineres e Armazenamento

| Contêiner / Artefato | Tecnologia | Porta / Caminho | Responsabilidade & Isolamento |
| :--- | :--- | :--- | :--- |
| **SPA Pública & Admin** | React 19.3 + TypeScript 7.1 + Vite 8.4 + Tailwind CSS v4 + Framer Motion 15 | Servida via Express (`dist/`) | Code-splitting rigoroso separa o bundle da landing page pública do bundle pesado do `AdminPanel` (carregado sob demanda via lazy-loading). |
| **Servidor HTTP & API** | Node.js 24 + Express 5.3 + Zod v4 + Helmet v9 + Multer | `:3001` (mapeável via proxy reverso TLS) | Expõe rotas públicas de captura/checkout, webhooks NixPay e rotas administrativas autenticadas com sessão segura. |
| **Hub SSE** | `server/events/sse.ts` (HTTP/1.1+ Keep-Alive) | `/api/admin/events` | Mantém conexões persistentes unidirecionais para streaming de progresso de importação, métricas de campanha e saúde de instâncias. |
| **Motores In-Process** | Scheduler assíncrono em Node.js 24 | Processo principal | Executa loops cooperativos de despacho de campanhas e consumo gradual de importações com yield ao event loop. |
| **Gerenciador Playwright** | `playwright-core` | Processos filhos Chromium isolados | Gerencia ciclo de vida de instâncias headless/headed com diretórios `user-data` segregados por instância e backups de sessão cifrados. |
| **Banco Relacional** | `node:sqlite` (módulo nativo Node 24) | `./server/data/dragonplayer.db` | Modo **WAL** habilitado, `busy_timeout` configurado e transações `BEGIN IMMEDIATE` para serialização determinística de escrita. |

---

### 2.3 Nível 3 — Diagrama de Componentes do Monólito Modular

Internamente, o backend é organizado em módulos coesos com fronteiras explícitas de responsabilidade, evitando acoplamento circular entre camada HTTP, regras de domínio, persistência e adaptadores externos.

```mermaid
flowchart TD
    subgraph HTTP["Camada de Borda (HTTP / Express 5.3)"]
        MW["Middlewares Globais<br/>Helmet v9 | Rate Limit | Auth | Zod v4"]
        PubRoutes["Public Funnel & Checkout Routes"]
        WebhookRoutes["NixPay & Inbound Webhooks"]
        AdminRoutes["Admin CRUD & Control Routes"]
        SSERoute["SSE Stream Endpoint<br/>(server/events/sse.ts)"]
    end

    subgraph Domain["Camada de Serviços e Motores de Domínio"]
        LeadSvc["Lead & Capture Service<br/>(Normalização, Deduplicação, Opt-Out)"]
        ImportEngine["Gradual Import Engine<br/>(Cursor, Micro-batches 12k+, Pausa/Retomada)"]
        CampaignEngine["Campaign Orchestrator<br/>(Claim Atômico, Rate Limit, Circuit Breaker)"]
        PaymentSvc["NixPay Payment Service<br/>(Criação, Reconciliação, Idempotência)"]
        BrowserSvc["Playwright Lifecycle Service<br/>(Spawn, Healthcheck, Snapshot Cifrado)"]
        CryptoSvc["Security & Crypto Service<br/>(AES-256-GCM, HMAC-SHA-256, Hashing)"]
        EventBus["Internal Domain Event Bus"]
    end

    subgraph Adapters["Camada de Adaptadores de Canal"]
        NixAdapter["NixPay HTTP Client"]
        TgAdapter["Telegram Bot Adapter"]
        WaAdapter["WhatsApp Cloud / Evolution Adapter"]
        WhAdapter["Outbound Webhook Dispatcher"]
    end

    subgraph Persistence["Camada de Persistência (node:sqlite WAL)"]
        Schema["Schema & Migrations<br/>(server/db/schema.ts)"]
        Repos["Repositórios Transacionais<br/>(BEGIN IMMEDIATE / Prepared Statements)"]
    end

    MW --> PubRoutes & WebhookRoutes & AdminRoutes & SSERoute

    PubRoutes --> LeadSvc & PaymentSvc
    WebhookRoutes --> PaymentSvc & CryptoSvc
    AdminRoutes --> LeadSvc & ImportEngine & CampaignEngine & BrowserSvc & PaymentSvc

    LeadSvc & ImportEngine & CampaignEngine & PaymentSvc & BrowserSvc --> Repos
    Repos --> Schema

    ImportEngine & CampaignEngine & BrowserSvc & PaymentSvc --> EventBus
    EventBus --> SSERoute

    CampaignEngine --> TgAdapter & WaAdapter & WhAdapter
    CampaignEngine --> LeadSvc
    PaymentSvc --> NixAdapter
    BrowserSvc --> CryptoSvc
    AdminRoutes --> CryptoSvc
```

#### Mapa de Responsabilidades dos Componentes Internos

| Componente | Responsabilidade Primária | Dependências Permitidas | Invariante Protegida |
| :--- | :--- | :--- | :--- |
| **Middlewares (`MW`)** | Segurança HTTP (Helmet v9), parsing seguro, validação de contratos (Zod v4), autenticação de sessão admin | `CryptoSvc`, `AdminSessions` repo | Nenhuma entrada não validada alcança serviços de domínio. |
| **`LeadSvc`** | Normalização de telefone/e-mail, atribuição de `CaptureSource`, gestão de tags e consulta à `SuppressionList` | `Repos`, `EventBus` | Um lead em `SuppressionList` nunca é elegível para disparo promocional. |
| **`ImportEngine`** | Leitura streaming de arquivos Multer, validação linha a linha, persistência por cursor e emissão de progresso | `LeadSvc`, `Repos`, `EventBus` | Reinício do processo retoma exatamente do último cursor confirmado sem duplicar registros. |
| **`CampaignEngine`** | Seleção atômica de entregas elegíveis, controle de janela de envio, rate limit, backoff e circuit breaker | `Repos`, `Adapters`, `LeadSvc`, `EventBus` | Cada par `(campaign_id, lead_id)` produz no máximo um envio efetivo. |
| **`PaymentSvc`** | Geração de checkout NixPay, verificação HMAC de webhooks e transição de estado de pagamento | `NixAdapter`, `CryptoSvc`, `Repos`, `EventBus` | Webhooks duplicados ou fora de ordem nunca corrompem o estado final `PAID`. |
| **`BrowserSvc`** | Gerenciamento de instâncias `playwright-core`, isolamento de diretórios `user-data` e cifragem de snapshots | `CryptoSvc`, `Repos`, `EventBus` | Credenciais de sessão nunca são armazenadas em texto plano nos snapshots de backup. |
| **`SSE Hub`** | Gerenciamento de clientes conectados, filtragem de tópicos, heartbeat periódico e descarte de sockets mortos | `EventBus` | Uma conexão lenta ou caída não bloqueia nem vaza memória no servidor. |

---

### 2.4 Nível 4 — Arquitetura Conceitual de Contratos e Interfaces de Domínio

Para sustentar o requisito de evolução futura sem reescrita (RNF-06), as fronteiras entre a orquestração de domínio e os detalhes de infraestrutura (adaptadores de canal, repositório SQLite e motor de eventos) são mediadas por contratos TypeScript estritos. O diagrama de classes conceitual abaixo ilustra os principais contratos arquiteturais (representação abstrata sob NDA).

```mermaid
classDiagram
    class ChannelDispatcher {
        <<interface>>
        +readonly channelType: ChannelType
        +send(envelope: DeliveryEnvelope): Promise~DispatchResult~
        +healthCheck(integration: DecryptedIntegration): Promise~HealthStatus~
    }

    class DeliveryQueueRepository {
        <<interface>>
        +claimNextBatch(limit: number, workerId: string): ClaimedDelivery[]
        +markSent(deliveryId: string, providerMsgId: string): void
        +scheduleRetry(deliveryId: string, nextAttemptAt: number, errorCode: string): void
        +markSuppressed(deliveryId: string, reason: string): void
        +markFailedTerminal(deliveryId: string, errorCode: string): void
    }

    class RateLimitGuard {
        <<interface>>
        +canDispatch(integrationId: string, nowMs: number): RateDecision
        +recordOutcome(integrationId: string, outcome: DispatchOutcome): CircuitState
    }

    class DomainEventPublisher {
        <<interface>>
        +publish(topic: EventTopic, payload: EventPayload): void
    }

    class CampaignOrchestrator {
        -queueRepo: DeliveryQueueRepository
        -rateGuard: RateLimitGuard
        -dispatchers: Map~ChannelType, ChannelDispatcher~
        -publisher: DomainEventPublisher
        +tick(): Promise~TickMetrics~
        +pauseCampaign(campaignId: string, reason: string): void
    }

    class TelegramChannelAdapter
    class WhatsAppChannelAdapter
    class WebhookChannelAdapter
    class SqliteDeliveryQueueRepository
    class SseEventHub

    CampaignOrchestrator --> DeliveryQueueRepository
    CampaignOrchestrator --> RateLimitGuard
    CampaignOrchestrator --> ChannelDispatcher
    CampaignOrchestrator --> DomainEventPublisher

    ChannelDispatcher <|.. TelegramChannelAdapter
    ChannelDispatcher <|.. WhatsAppChannelAdapter
    ChannelDispatcher <|.. WebhookChannelAdapter
    DeliveryQueueRepository <|.. SqliteDeliveryQueueRepository
    DomainEventPublisher <|.. SseEventHub
```

#### Princípios de Design Aplicados no Nível 4

1. **Inversão de Dependência nos Adaptadores de Canal:** O `CampaignOrchestrator` desconhece detalhes de protocolo do Telegram, Evolution API ou WhatsApp Cloud API. Ele constrói um `DeliveryEnvelope` canônico (já validado contra a lista de supressão) e delega ao `ChannelDispatcher` registrado para aquele `channelType`.
2. **Transações Explícitas no Repositório:** A semântica `BEGIN IMMEDIATE` reside encapsulada em `SqliteDeliveryQueueRepository`, garantindo que nenhuma camada superior esqueça de adquirir o lock de escrita antes de executar um *claim* de lote.
3. **Contratos Validados em Runtime com Zod v4:** Toda fronteira de entrada (HTTP público, HTTP admin, webhook NixPay, upload de importação) valida o payload contra schemas Zod v4 antes da instanciação de objetos de domínio, eliminando classes inteiras de bugs de coerção e *prototype pollution*.
4. **Imutabilidade de Eventos de Telemetria:** Os eventos publicados no `DomainEventPublisher` são payloads imutáveis e autocontidos com `eventId`, `timestamp` (UTC ISO-8601) e `topic`, permitindo que o `SseEventHub` faça broadcast para múltiplos operadores conectados sem risco de mutação concorrente.

---
## 3. Registros de Decisão Arquitetural (ADRs)

Esta seção documenta as **14 decisões arquiteturais fundamentais** que moldam o DragonPlayer. Cada ADR explicita o contexto técnico, a decisão adotada, as alternativas descartadas, os trade-offs aceitos e os mecanismos de validação contínua.

### Índice Geral de ADRs

| ID | Título da Decisão | Status | Pilar Principal |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Uso de `node:sqlite` Nativo (Node.js 24) em Modo WAL vs. PostgreSQL Externo | Aceita | Persistência & Simplicidade Operacional |
| **ADR-002** | Transações `BEGIN IMMEDIATE` para Claim Atômico de Campanhas e Filas | Aceita | Concorrência & Consistência |
| **ADR-003** | Chave de Idempotência Determinística `campaign_id:lead_id` | Aceita | Confiabilidade & Zero Double-Send |
| **ADR-004** | Server-Sent Events (SSE) vs. WebSockets para Telemetria Real-Time | Aceita | Streaming & Observabilidade |
| **ADR-005** | `playwright-core` com Perfis `user-data` Isolados e Snapshots Cifrados | Aceita | Automação & Segurança de Sessão |
| **ADR-006** | Criptografia AES-256-GCM em Repouso e Integridade HMAC-SHA-256 | Aceita | Segurança & Compliance |
| **ADR-007** | Express 5.3 + Validação Declarativa de Borda com Zod v4 | Aceita | Contrato de API & Estabilidade |
| **ADR-008** | React 19.3 + Vite 8.4 + Tailwind CSS v4 + Framer Motion 15 | Aceita | Frontend & Conversão |
| **ADR-009** | Circuit Breaker Adaptativo e Pausa Automática por Falhas Consecutivas | Aceita | Resiliência & Proteção de Conta |
| **ADR-010** | Motor de Importação Gradual com Cursor Persistido para 12.000+ Leads | Aceita | Escalabilidade de Lote |
| **ADR-011** | Verificação Síncrona da Lista de Supressão (Opt-Out) no Momento do Envio | Aceita | Conformidade & Reputação |
| **ADR-012** | Monólito Modular com Contratos Prontos para Extração Horizontal | Aceita | Evolução & Manutenibilidade |
| **ADR-013** | Qualidade Estática com `oxlint` e Suíte Nativa com `node --test` | Aceita | DX & Confiabilidade de CI |
| **ADR-014** | Deploy Containerizado Single-Node via Docker Compose e Volume `./server/data` | Aceita | Operações & Recuperação |

---

### ADR-001: Uso de `node:sqlite` Nativo (Node.js 24) em Modo WAL vs. PostgreSQL Externo

- **Status:** Aceita
- **Contexto:** O DragonPlayer precisava ser implantado de forma rápida, previsível e com baixo custo operacional para campanhas de aquisição da Dragon Play, suportando leituras concorrentes (painel admin + funil público + SSE) e escritas transacionais intensas (importação de 12k+ leads e despacho de campanhas), sem introduzir overhead de rede ou manutenção de cluster de banco externo na fase inicial.
- **Decisão:** Adotar o módulo nativo **`node:sqlite`** embarcado no **Node.js 24 LTS**, operando em modo **Write-Ahead Logging (`PRAGMA journal_mode = WAL`)** com `synchronous = NORMAL`, `foreign_keys = ON` e `busy_timeout = 5000`, persistido no volume `./server/data`.
- **Alternativas Consideradas:**
  1. *PostgreSQL 16/17 dedicado:* Excelente para escrita multi-nó, porém adiciona um segundo contêiner/serviço gerenciado, pool de conexões (`pg`), latência de rede TCP por query e maior complexidade de backup/restore para um workload que cabe confortavelmente em um único nó.
  2. *`better-sqlite3` (addon nativo C++ via node-gyp):* Maduro, mas exige compilação nativa na imagem Docker e acoplamento à ABI do V8 a cada upgrade de Node.js.
  3. *MongoDB / Document Store:* Fraco para garantias relacionais estritas de chaves compostas, joins de segmentação de campanhas e transações multi-tabela enxutas.
- **Trade-offs e Consequências:**
  - *Positivos:* Zero dependência nativa externa (sem `node-gyp`), latência de leitura sub-milissegundo (I/O local em processo), leitores nunca bloqueiam escritores no modo WAL, backup consistente via `VACUUM INTO` em arquivo único.
  - *Negativos:* Apenas um escritor simultâneo por vez (serializado pelo lock de escrita do SQLite) e acoplamento a topologia single-node até que a migração planejada (Seção 12) seja acionada.
- **Mitigação / Validação:** Todos os acessos ao banco passam por repositórios com interfaces desacopladas (`DeliveryQueueRepository`, etc.) e benchmark automatizado em `node --test` com 12.000 leads valida ausência de `SQLITE_BUSY` sob carga.

---

### ADR-002: Transações `BEGIN IMMEDIATE` para Claim Atômico de Campanhas e Filas

- **Status:** Aceita
- **Contexto:** No SQLite padrão, uma transação iniciada com `BEGIN` (equivalente a `BEGIN DEFERRED`) adquire primeiro um lock de leitura (`SHARED`) e tenta promover para lock de escrita (`RESERVED`) no primeiro `UPDATE`/`INSERT`. Quando dois fluxos concorrentes (ex.: tick do scheduler + atualização de webhook ou operação manual do admin) fazem *read-then-write* simultaneamente, ambos adquirem `SHARED` e colidem ao tentar promover para `RESERVED`, causando erro imediato `SQLITE_BUSY` (*upgrade deadlock*) que ignora o `busy_timeout`.
- **Decisão:** Todas as operações de *claim* de entregas de campanha, avanço de cursor de importação e mutações críticas de estado de pagamento utilizam explicitamente **`BEGIN IMMEDIATE`**, adquirindo o lock `RESERVED` no início da transação.
- **Alternativas Consideradas:**
  1. *`BEGIN DEFERRED` com retry em aplicação:* Gera contenção desnecessária e latência imprevisível sob picos de concorrência.
  2. *Mutex puramente em memória no Node.js:* Protege apenas fluxos que passam pelo mesmo lock em memória, mas não protege contra conexões administrativas auxiliares, scripts de manutenção ou múltiplas instâncias acidentais.
- **Trade-offs e Consequências:**
  - *Positivos:* Elimina *deadlocks* de promoção de lock; honra integralmente o `PRAGMA busy_timeout`; garante que o padrão `SELECT eligible -> UPDATE status = 'PROCESSING'` seja estritamente atômico.
  - *Negativos:* Transações de escrita precisam ser mantidas ultracurtas (nunca realizar chamadas HTTP externas dentro de um bloco `BEGIN IMMEDIATE`).
- **Regra Arquitetural Derivada:** Chamadas de rede (NixPay, Telegram, WhatsApp) **jamais** ocorrem dentro de transações SQLite. O padrão obrigatório é: `Claim (TX curta)` -> `I/O Externo (fora de TX)` -> `Ack/Retry (TX curta)`.

---

### ADR-003: Chave de Idempotência Determinística `campaign_id:lead_id`

- **Status:** Aceita
- **Contexto:** Em sistemas de mensageria omnichannel (WhatsApp/Telegram), enviar a mesma mensagem duas vezes para o mesmo lead destrói a credibilidade da marca, eleva taxas de denúncia/bloqueio e pode causar banimento de números ou bots. Falhas de rede após o provedor aceitar a mensagem, cliques duplos no painel ou reinícios durante um lote podem induzir reprocessamento.
- **Decisão:** Adotar uma chave de idempotência determinística composta **`campaign_id:lead_id`** (materializada em coluna `idempotency_key` com constraint `UNIQUE` e complementada por índice único composto em `(campaign_id, lead_id)` na tabela `campaign_deliveries`).
- **Alternativas Consideradas:**
  1. *UUID aleatório por tentativa de envio:* Não impede que a mesma campanha enfileire o mesmo lead duas vezes em re-execuções ou sobreposição de segmentos.
  2. *Deduplicação apenas em memória (`Set<string>`):* Perdida a cada restart do contêiner Docker.
- **Trade-offs e Consequências:**
  - *Positivos:* Garantia matemática em nível de banco de dados contra duplicidade de enfileiramento e disparo; operações de re-enfileiramento tornam-se `INSERT OR IGNORE` naturalmente idempotentes.
  - *Negativos:* Caso um operador queira deliberadamente reenviar uma nova abordagem ao mesmo público, deve criar uma nova campanha (ou clonar a campanha com novo `campaign_id`), o que também melhora a rastreabilidade analítica por coorte.

---

### ADR-004: Server-Sent Events (SSE) vs. WebSockets para Telemetria Real-Time

- **Status:** Aceita
- **Contexto:** O `AdminPanel` precisa exibir atualizações ao vivo de: (a) progresso de importação de 12.000+ leads, (b) status das instâncias `playwright-core`, (c) contadores de disparo de campanhas e (d) alertas de circuit breaker ou pagamentos NixPay confirmados. O fluxo de telemetria é estritamente do servidor para o navegador; comandos do operador (pausar, retomar, disparar) são ações REST discretas que exigem resposta HTTP clara e auditoria.
- **Decisão:** Implementar um hub dedicado de **Server-Sent Events (`server/events/sse.ts`)** sobre HTTP padrão (`text/event-stream`) com heartbeat periódico, controle de reconexão e limpeza de conexões inativas.
- **Alternativas Consideradas:**
  1. *WebSockets (`ws` / Socket.IO):* Adiciona protocolo stateful bidirecional, complexidade extra de autenticação de upgrade, reconexão manual e configuração adicional em proxies reversos/firewalls, sem necessidade real de canal binário bidirecional de baixíssima latência.
  2. *Short Polling (ex.: `setInterval` a cada 2s):* Gera dezenas de requisições redundantes por aba aberta, desperdício de CPU/I/O e atraso perceptível na barra de progresso de importação.
- **Trade-offs e Consequências:**
  - *Positivos:* Reconexão nativa pelo navegador (`EventSource`), compatibilidade transparente com HTTP/2 e proxies reversos, menor pegada de memória e integração trivial com Express 5.3.
  - *Negativos:* Em HTTP/1.1 sem TLS/HTTP/2, navegadores limitam a 6 conexões simultâneas por origem — mitigado usando **uma única conexão SSE multiplexada** por aba do `AdminPanel` e recomendando HTTP/2 no proxy reverso.

---

### ADR-005: `playwright-core` com Perfis `user-data` Isolados e Snapshots Cifrados

- **Status:** Aceita
- **Contexto:** Determinados fluxos de automação, validação de sessão e integração operacional exigem execução real de navegador com persistência de cookies, localStorage e estado autenticado entre reinícios, sem vazar sessões entre diferentes perfis/contas e sem expor credenciais no sistema de arquivos.
- **Decisão:** Utilizar **`playwright-core`** (sem baixar múltiplos browsers desnecessários) gerenciando instâncias isoladas, onde cada instância recebe seu próprio diretório persistente `user-data/<instance_id>` dentro de `./server/data` e gera **snapshots de sessão cifrados em AES-256-GCM** para portabilidade e recuperação controlada.
- **Alternativas Consideradas:**
  1. *Puppeteer:* Menor ergonomia nativa para contextos isolados persistentes e diagnóstico de ciclo de vida de páginas/processos comparado ao `playwright-core`.
  2. *Compartilhar um único diretório de perfil entre instâncias:* Causa corrupção de banco LevelDB/SQLite interno do Chromium e vazamento de cookies entre contas.
- **Trade-offs e Consequências:**
  - *Positivos:* Isolamento total de sessões, recuperação limpa após crash de processo filho e proteção criptográfica de backups de estado.
  - *Negativos:* Consumo relevante de RAM (~250–450 MB por instância Chromium ativa) — mitigado por limite rígido de concorrência de instâncias configurável e política de encerramento gracioso de processos ociosos.

---

### ADR-006: Criptografia AES-256-GCM em Repouso e Integridade HMAC-SHA-256

- **Status:** Aceita
- **Contexto:** O DragonPlayer armazena segredos sensíveis (tokens de bot Telegram, API keys da WhatsApp Cloud/Evolution API, chaves do NixPay, segredos de webhooks e snapshots de sessão de navegador) e recebe webhooks externos em endpoints públicos. Um vazamento acidental do arquivo `.db` ou uma requisição forjada no endpoint do NixPay teria impacto financeiro e reputacional severo.
- **Decisão:**
  1. Cifrar todos os segredos em repouso e snapshots de sessão usando **AES-256-GCM** (criptografia autenticada com IV aleatório único de 96 bits por registro e tag de autenticação de 128 bits), com chave mestra injetada exclusivamente via variável de ambiente.
  2. Validar autenticidade de webhooks de entrada (NixPay) e assinar webhooks de saída com **HMAC-SHA-256** utilizando comparação em tempo constante (`crypto.timingSafeEqual`).
- **Alternativas Consideradas:**
  1. *AES-256-CBC sem MAC:* Vulnerável a ataques de *padding oracle* e adulteração silenciosa de ciphertext.
  2. *Armazenamento em texto plano confiando apenas em criptografia de disco do host:* Insuficiente caso um backup lógico do SQLite seja copiado ou inspecionado fora do host.
- **Trade-offs e Consequências:**
  - *Positivos:* Confidencialidade + integridade verificável por registro; impossibilidade de forjar webhooks sem a chave compartilhada.
  - *Negativos:* Perda da chave mestra torna segredos irrecuperáveis; rotação de chave exige rotina controlada de re-cifragem (*key versioning* por prefixo de versão no envelope cifrado).

---

### ADR-007: Express 5.3 + Validação Declarativa de Borda com Zod v4

- **Status:** Aceita
- **Contexto:** APIs de funil público e painéis administrativos recebem payloads heterogêneos (formulários, webhooks, uploads Multer, filtros complexos). No Express 4, exceções em handlers `async` exigiam wrappers manuais para evitar *unhandled rejections* que derrubavam o processo.
- **Decisão:** Adotar **Express 5.3** (com propagação nativa de promessas rejeitadas para o *error middleware*) combinado com **Zod v4** para validação declarativa de `body`, `query` e `params` em todas as fronteiras HTTP, protegido por **Helmet v9** e **Multer** com limites estritos de tamanho e MIME-type.
- **Alternativas Consideradas:**
  1. *Fastify:* Excelente throughput bruto, mas ecossistema de middlewares tradicionais (como streaming SSE customizado e integração Multer) exigiria plugins extras sem ganho perceptível para o gargalo real do sistema (I/O externo e rate-limits de APIs de mensageria).
  2. *NestJS:* Overhead de decorators, reflexão e boilerplate excessivo para um monólito modular enxuto mantido em ritmo freelance ágil.
- **Trade-offs e Consequências:**
  - *Positivos:* Código limpo, inferência automática de tipos TypeScript a partir dos schemas Zod v4, tratamento centralizado de erros HTTP com códigos semânticos (`400`, `401`, `409`, `422`, `429`).
  - *Negativos:* Express 5 exige atenção a mudanças sutis de sintaxe de rotas wildcard em relação ao Express 4, já cobertas pelos testes de integração.

---

### ADR-008: React 19.3 + Vite 8.4 + Tailwind CSS v4 + Framer Motion 15

- **Status:** Aceita
- **Contexto:** O frontend atende a dois públicos com exigências opostas: (1) visitantes vindos de anúncios pagos em redes móveis, onde cada 100ms de LCP impacta diretamente o CAC e a taxa de conversão do `FreeTrialFunnel` e `Checkout`; e (2) operadores internos no `AdminPanel` com 10+ abas ricas em estado, tabelas, gráficos e streaming SSE.
- **Decisão:** Construir a interface em **React 19.3 + TypeScript 7.1**, empacotada com **Vite 8.4**, estilizada com **Tailwind CSS v4** (engine CSS-first de build ultrarrápido) e micro-interações seletivas com **Framer Motion 15**, aplicando *route/module code-splitting* rigoroso entre a camada pública e o `AdminPanel`.
- **Alternativas Consideradas:**
  1. *Next.js (SSR completo):* Adicionaria um segundo runtime Node ou acoplamento de roteamento SSR/API, complicando o monólito Express + SSE + Playwright no mesmo contêiner.
  2. *Dois repositórios separados (Landing vs. Admin):* Duplicaria tipos compartilhados, design tokens, pipeline de CI e deploy.
- **Trade-offs e Consequências:**
  - *Positivos:* Build extremamente rápido com Vite 8.4, bundle público enxuto (zero código de `AdminPanel` baixado pelo visitante), reutilização de contratos TypeScript entre frontend e backend.
  - *Negativos:* Exige disciplina de *lazy loading* (`React.lazy` + `Suspense`) e auditoria periódica de tamanho de chunks para impedir vazamento de dependências administrativas no bundle público.

---

### ADR-009: Circuit Breaker Adaptativo e Pausa Automática por Falhas Consecutivas

- **Status:** Aceita
- **Contexto:** Provedores externos (WhatsApp Business Cloud API, Evolution API, Telegram Bot API) aplicam sanções severas quando uma conta insiste em disparar mensagens diante de erros repetidos (`401 Unauthorized`, `403 Blocked`, `429 Too Many Requests` persistente ou `5xx` prolongado). Sem proteção automática, uma campanha de 12.000 leads pode queimar a reputação do número em poucos minutos.
- **Decisão:** Implementar um **Circuit Breaker por integração** integrado ao motor de campanhas: ao atingir um limiar configurável de falhas consecutivas (ex.: 5 erros consecutivos de provedor ou taxa de erro acima do threshold na janela deslizante), o circuito abre, a campanha associada é **pausada automaticamente** (`AUTO_PAUSED`), um evento crítico é emitido via SSE e registrado em `ActivityLogs`.
- **Alternativas Consideradas:**
  1. *Apenas retry com backoff individual por mensagem:* Não impede que as próximas centenas de leads da fila continuem batendo no provedor degradado.
- **Trade-offs e Consequências:**
  - *Positivos:* Protege contas WhatsApp/Telegram contra bloqueio em cascata, preserva o orçamento de tentativas dos leads restantes e alerta o operador instantaneamente.
  - *Negativos:* Falsos positivos em instabilidades breves podem pausar uma campanha exigindo retomada (manual ou após janela de *half-open* probe), o que é preferível a perder um canal de aquisição.

---

### ADR-010: Motor de Importação Gradual com Cursor Persistido para 12.000+ Leads

- **Status:** Aceita
- **Contexto:** Operações de Growth frequentemente importam planilhas CSV/JSON contendo **12.000 ou mais leads**. Inserir tudo em uma única transação síncrona travaria o event loop do Node.js, bloquearia requisições do funil público e faria o operador perder todo o progresso em caso de timeout HTTP ou reinício do contêiner.
- **Decisão:** Processar importações de forma assíncrona e **gradual em micro-lotes** (ex.: 100–250 registros por ciclo), persistindo o **cursor de offset/linha** na tabela `import_jobs` ao final de cada micro-lote, suportando **pausa, retomada e cancelamento** via painel e transmitindo progresso contínuo via SSE.
- **Alternativas Consideradas:**
  1. *Upload síncrono com `INSERT` em massa na requisição HTTP:* Causa timeouts de gateway (`504`), picos de memória e bloqueio prolongado de escrita no SQLite.
- **Trade-offs e Consequências:**
  - *Positivos:* Event loop permanece responsivo para o funil público; consumo constante de RAM ($O(1)$ em relação ao tamanho do arquivo); retomada exata após restart sem duplicar leads.
  - *Negativos:* Tempo total de ingestão é ligeiramente maior que um bulk insert monolítico (ainda assim completando 12k registros em poucos segundos), troca amplamente favorável pela estabilidade operacional.

---

### ADR-011: Verificação Síncrona da Lista de Supressão (Opt-Out) no Momento do Envio

- **Status:** Aceita
- **Contexto:** Um lead pode solicitar opt-out (descadastro/bloqueio) *depois* que uma campanha já foi criada e enfileirada, mas *antes* de sua mensagem ser efetivamente despachada horas depois devido ao rate limiting. Filtrar opt-outs apenas na criação da campanha cria uma janela de violação de LGPD e de políticas anti-spam.
- **Decisão:** Realizar uma **dupla verificação da `SuppressionList`**: (1) na elegibilidade inicial ao montar a campanha e (2) **obrigatoriamente em tempo de despacho**, imediatamente antes de invocar o `ChannelDispatcher`. Se o lead constar na lista (por telefone normalizado, e-mail ou identificador externo), a entrega é marcada como `SUPPRESSED` e nunca sai pela rede.
- **Trade-offs e Consequências:**
  - *Positivos:* Conformidade rigorosa com opt-out em tempo real (zero janela de corrida entre opt-out e disparo).
  - *Negativos:* Custo de uma leitura indexada adicional ($O(\log N)$) no SQLite por envio — desprezível (< 0,2ms) frente à latência de rede da API externa (150–800ms).

---

### ADR-012: Monólito Modular com Contratos Prontos para Extração Horizontal

- **Status:** Aceita
- **Contexto:** Microsserviços prematuros multiplicam custos de infraestrutura, serialização, observabilidade distribuída e tempo de entrega. Por outro lado, um monólito desestruturado ("big ball of mud") impede a evolução futura quando o volume de leads e campanhas crescer 10x–50x.
- **Decisão:** Adotar um **Monólito Modular** com fronteiras estritas de domínio (`Lead`, `Import`, `Campaign`, `Payment`, `Browser`, `Events`), comunicação interna por interfaces e barramento de eventos, proibindo acesso direto de um domínio às tabelas privadas de outro domínio fora de sua camada de serviço/repositório.
- **Trade-offs e Consequências:**
  - *Positivos:* Velocidade máxima de desenvolvimento, refatoração segura com TypeScript 7.1, deploy atômico e caminho de migração documentado (Seção 12) para extrair `CampaignEngine` e `PlaywrightManager` para workers independentes sobre PostgreSQL + Redis/BullMQ.
  - *Negativos:* Exige disciplina arquitetural em revisões de código para manter as fronteiras de módulos intactas.

---

### ADR-013: Qualidade Estática com `oxlint` e Suíte Nativa com `node --test`

- **Status:** Aceita
- **Contexto:** Manter ciclos rápidos de feedback em um projeto full-stack TypeScript com testes de carga de 12.000 leads requer ferramentas rápidas e com baixa sobrecarga de configuração.
- **Decisão:** Adotar **`oxlint`** (linter em Rust da família Oxc, ordens de grandeza mais rápido que ESLint tradicional) para análise estática e o test runner nativo **`node --test`** (com `node:assert`) para testes unitários, de integração SQLite/API e testes de estresse de 12.000 leads.
- **Trade-offs e Consequências:**
  - *Positivos:* Execução de lint em milissegundos, zero dependência de frameworks pesados de teste (Jest/Babel), compatibilidade direta com ESM e `node:sqlite` do Node.js 24.
  - *Negativos:* Menor ecossistema de plugins de nicho comparado ao ESLint — compensado pela tipagem estrita do TypeScript 7.1 e validação Zod v4.

---

### ADR-014: Deploy Containerizado Single-Node via Docker Compose e Volume `./server/data`

- **Status:** Aceita
- **Contexto:** O ambiente precisa reproduzir de forma idêntica as dependências do Chromium (`playwright-core`), a versão exata do Node.js 24 (`node:sqlite`) e a persistência de dados entre recriações de contêineres.
- **Decisão:** Empacotar o DragonPlayer via **Docker Compose**, expondo a aplicação na porta **`3001`** e montando o diretório host **`./server/data`** como volume persistente contendo o banco SQLite WAL, perfis `user-data` do Playwright, snapshots cifrados e staging temporário de uploads.
- **Trade-offs e Consequências:**
  - *Positivos:* Portabilidade total entre ambientes, rollback simples de imagem preservando estado no volume, backup direto do diretório `./server/data` (respeitando snapshot quente do SQLite).
  - *Negativos:* Atenção redobrada às permissões de UID/GID do volume montado e ao `stop_grace_period` no Compose para garantir conclusão do *graceful shutdown* (Seção 10.3).

---
## 4. Máquinas de Estado Formais e Fluxos de Domínio

Um dos principais vetores de bugs silenciosos em plataformas de automação e checkout é a mutação ad-hoc de strings de status sem validação de transição. No DragonPlayer, os cinco agregados críticos do domínio obedecem a **Máquinas de Estado Finitas (FSM)** explícitas, cujas transições válidas são enforçadas na camada de serviço e refletidas em restrições `CHECK` no schema SQLite.

---

### 4.1 Ciclo de Vida do Lead (`Lead`)

O agregado `Lead` representa um contato capturado via landing page (`FreeTrialFunnel`), importação gradual (CSV/JSON) ou webhook externo. Ele transita desde a captura bruta até conversão paga ou supressão definitiva (opt-out).

```mermaid
stateDiagram-v2
    [*] --> NEW : Captura pública / Importação / Webhook
    NEW --> QUALIFIED : Completou FreeTrialFunnel / Score >= limiar
    NEW --> NURTURING : Entrou em campanha omnichannel
    NEW --> SUPPRESSED : Opt-out imediato / Número inválido permanente

    QUALIFIED --> CHECKOUT_STARTED : Iniciou checkout NixPay
    QUALIFIED --> NURTURING : Abandono de funil (reativação)
    QUALIFIED --> SUPPRESSED : Solicitou opt-out

    NURTURING --> QUALIFIED : Interação positiva / Retorno ao funil
    NURTURING --> CHECKOUT_STARTED : Clicou link de pagamento
    NURTURING --> UNREACHABLE : Falhas permanentes de canal (bounce/invalid)
    NURTURING --> SUPPRESSED : Opt-out / Bloqueio reportado

    CHECKOUT_STARTED --> CONVERTED : Webhook NixPay PAID confirmado
    CHECKOUT_STARTED --> NURTURING : Cobrança expirada (recuperação de carrinho)
    CHECKOUT_STARTED --> SUPPRESSED : Opt-out explícito

    UNREACHABLE --> NEW : Re-higienização manual com novo contato válido
    CONVERTED --> SUPPRESSED : Opt-out de comunicações promocionais
    SUPPRESSED --> [*] : Estado terminal de marketing (bloqueia envios)
```

#### Matriz de Transições, Guardas e Efeitos Colaterais (`Lead`)

| Origem | Destino | Evento Disparador | Condição de Guarda | Efeito Colateral |
| :--- | :--- | :--- | :--- | :--- |
| `[*]` | `NEW` | `LEAD_CAPTURED` | Telefone ou e-mail normalizado válido | Deduplica por chave canônica; vincula `CaptureSource` |
| `NEW` | `QUALIFIED` | `FUNNEL_COMPLETED` | Campos obrigatórios do `FreeTrialFunnel` validados | Atualiza score e dispara evento `lead.qualified` no SSE |
| `QUALIFIED` / `NURTURING` | `CHECKOUT_STARTED` | `PAYMENT_CREATED` | Registro `NixPayPayment` em estado `PENDING` | Cancela fluxos de qualificação; agenda régua de abandono |
| `CHECKOUT_STARTED` | `CONVERTED` | `PAYMENT_PAID` | Webhook NixPay verificado via HMAC-SHA-256 | Cancela campanhas de cobrança; notifica ecossistema Dragon Play |
| Qualquer estado | `SUPPRESSED` | `OPT_OUT_RECEIVED` | Ação do usuário, resposta de descadastro ou admin | Insere na `SuppressionList`; aborta entregas pendentes em tempo de despacho |
| `NURTURING` | `UNREACHABLE` | `HARD_BOUNCE` | Provedor retornou número inexistente/inválido | Interrompe retries naquele canal; preserva registro para auditoria |

---

### 4.2 Ciclo de Vida da Instância de Navegador (`BrowserInstance` — `playwright-core`)

Cada instância gerenciada via `playwright-core` possui seu próprio diretório `user-data/<instance_id>` isolado e pode gerar snapshots cifrados de sessão (AES-256-GCM). A FSM abaixo previne processos zumbis de Chromium e corrupção de perfil.

```mermaid
stateDiagram-v2
    [*] --> CREATED : Admin registra nova instância
    CREATED --> STARTING : Comando START (spawn playwright-core)

    STARTING --> AUTH_REQUIRED : Perfil sem sessão válida (QR / Login necessário)
    STARTING --> READY : Sessão restaurada do user-data ou snapshot cifrado
    STARTING --> ERROR : Falha de spawn / Timeout de inicialização

    AUTH_REQUIRED --> READY : Autenticação concluída + Snapshot cifrado salvo
    AUTH_REQUIRED --> STOPPED : Timeout de pareamento / Cancelado pelo operador
    AUTH_REQUIRED --> ERROR : Crash do contexto durante autenticação

    READY --> BUSY : Executando tarefa / automação ativa
    BUSY --> READY : Tarefa concluída com sucesso
    READY --> SNAPSHOTTING : Backup cifrado de estado de sessão
    SNAPSHOTTING --> READY : Snapshot AES-256-GCM persistido

    READY --> DEGRADED : Falha de healthcheck / Desconexão detectada
    BUSY --> DEGRADED : Timeout de página ou desconexão abrupta
    DEGRADED --> STARTING : Auto-recovery (se tentativas < max_restarts)
    DEGRADED --> ERROR : Excedeu limite de auto-recovery

    READY --> STOPPING : Comando STOP ou Graceful Shutdown
    BUSY --> STOPPING : Drenagem controlada solicitada
    STOPPING --> STOPPED : Processo Chromium encerrado + lock liberado

    ERROR --> STARTING : Reinício manual pelo operador
    STOPPED --> STARTING : Comando START
    STOPPED --> [*] : Exclusão da instância (purge seguro de user-data)
```

#### Garantias Operacionais do Ciclo de Vida `playwright-core`

- **Lock Exclusivo por Diretório `user-data`:** Antes de transicionar de `CREATED`/`STOPPED` para `STARTING`, o `BrowserSvc` valida se não existe PID órfão associado ao diretório `user-data/<instance_id>`, prevenindo erro `SingletonLock` do Chromium.
- **Snapshotting Atômico e Cifrado:** Na transição `READY -> SNAPSHOTTING`, o estado serializável da sessão (`storageState` / cookies / tokens de origem) é cifrado em memória com AES-256-GCM e gravado via *write-to-temp + rename* atômico dentro de `./server/data`.
- **Telemetria Contínua:** Toda mudança de estado emite imediatamente um evento `browser.instance.status` no `SseEventHub`, refletindo no `AdminPanel` sem refresh de página.

---

### 4.3 Ciclo de Vida do Job de Importação Gradual (`ImportJob` — 12.000+ Registros)

O motor de importação foi projetado especificamente para ingerir planilhas/JSONs massivos (12.000+ linhas) sem degradar o funil público e com suporte completo a pausa, retomada e recuperação pós-restart.

```mermaid
stateDiagram-v2
    [*] --> QUEUED : Upload Multer validado (CSV/JSON em staging)
    QUEUED --> RUNNING : Worker adquire job e inicializa cursor = 0

    RUNNING --> RUNNING : Micro-lote processado (cursor += batch_size)
    RUNNING --> PAUSED : Operador clica Pausar (salva cursor exato)
    RUNNING --> COMPLETED : Cursor == total_rows (staging removido)
    RUNNING --> FAILED : Erro fatal de I/O / Arquivo corrompido
    RUNNING --> CANCELLED : Operador cancela job

    PAUSED --> RUNNING : Operador clica Retomar (lê a partir do cursor)
    PAUSED --> CANCELLED : Operador descarta job pausado

    FAILED --> RUNNING : Retomada manual a partir do último cursor seguro
    COMPLETED --> [*]
    CANCELLED --> [*]
```

#### Semântica do Cursor e Garantias de Retomada

| Atributo do Cursor | Comportamento | Benefício Arquitetural |
| :--- | :--- | :--- |
| **`cursor_row`** | Índice inteiro da última linha comitada em transação `BEGIN IMMEDIATE` | Em caso de crash no meio do lote 45 (linhas 4.401–4.500), o restart retoma exatamente na linha 4.401; deduplicação por chave canônica garante idempotência. |
| **`batch_size`** | Configurável (padrão 100–250 registros por ciclo) com `setImmediate` entre ciclos | Mantém latência de event loop (Event Loop Lag) abaixo de 20ms mesmo durante ingestão de 12.000+ leads. |
| **Contadores Granulares** | `processed_rows`, `inserted_rows`, `updated_rows`, `skipped_duplicates`, `invalid_rows` | Visibilidade exata em tempo real via SSE no `AdminPanel`, com relatório de linhas rejeitadas sem abortar o arquivo inteiro. |
| **Limpeza de Staging** | Arquivo temporário Multer é removido automaticamente em `COMPLETED` ou `CANCELLED` | Evita crescimento descontrolado de disco no volume `./server/data`. |

---

### 4.4 Ciclo de Vida da Campanha (`Campaign`) e do Disparo (`CampaignDelivery`)

A orquestração omnichannel separa o estado macro da **Campanha** (controle de janela, pausa manual, circuit breaker) do estado micro de cada **Entrega Individual** (`campaign_id:lead_id`).

#### Máquina de Estado da Campanha (`Campaign`)

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Criação e configuração de segmento/template
    DRAFT --> SCHEDULED : Agendada para data/hora futura
    DRAFT --> RUNNING : Disparo imediato (materializa deliveries)

    SCHEDULED --> RUNNING : Scheduler atinge scheduled_at
    SCHEDULED --> CANCELLED : Cancelada antes do início

    RUNNING --> PAUSED : Pausa manual pelo operador
    RUNNING --> AUTO_PAUSED : Circuit Breaker aberto (N falhas consecutivas)
    RUNNING --> COMPLETED : Todas deliveries em estado terminal
    RUNNING --> CANCELLED : Cancelamento manual

    PAUSED --> RUNNING : Operador retoma campanha
    PAUSED --> CANCELLED : Operador encerra campanha

    AUTO_PAUSED --> RUNNING : Operador valida integração e retoma
    AUTO_PAUSED --> CANCELLED : Operador aborta campanha

    COMPLETED --> [*]
    CANCELLED --> [*]
```

#### Máquina de Estado do Disparo Individual (`CampaignDelivery`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Enfileirado com UNIQUE(campaign_id:lead_id)
    PENDING --> PROCESSING : Claim atômico via BEGIN IMMEDIATE

    PROCESSING --> SUPPRESSED : Lead encontrado na SuppressionList no despacho
    PROCESSING --> SENT : Provedor confirmou aceitação (provider_msg_id salvo)
    PROCESSING --> RETRY_SCHEDULED : Erro transitório (429 / 5xx / timeout) e attempts < max
    PROCESSING --> FAILED_PERMANENT : Erro 4xx definitivo (número inválido) ou attempts == max

    RETRY_SCHEDULED --> PROCESSING : now >= next_attempt_at (backoff exponencial + jitter)
    RETRY_SCHEDULED --> CANCELLED : Campanha cancelada antes da retentativa
    PENDING --> CANCELLED : Campanha cancelada antes do claim

    SENT --> DELIVERED : Callback/webhook opcional de entrega do provedor
    SENT --> [*]
    DELIVERED --> [*]
    SUPPRESSED --> [*]
    FAILED_PERMANENT --> [*]
    CANCELLED --> [*]
```

#### Classificação de Erros para Decisão de Transição

| Classe de Erro do Provedor | Exemplos (Telegram / WhatsApp / Webhook) | Transição de `CampaignDelivery` | Impacto no Circuit Breaker |
| :--- | :--- | :--- | :--- |
| **Transitório de Rede / Rate Limit** | `429 Too Many Requests`, `502/503/504`, `ETIMEDOUT`, `ECONNRESET` | `PROCESSING -> RETRY_SCHEDULED` (backoff exponencial) | Incrementa contador de falhas consecutivas da integração |
| **Falha de Credencial / Conta** | `401 Unauthorized`, `403 Forbidden`, sessão Evolution desconectada | `PROCESSING -> RETRY_SCHEDULED` (longo) ou pausa imediata | Abre Circuit Breaker imediatamente (`Campaign -> AUTO_PAUSED`) |
| **Erro de Destinatário (Hard Bounce)** | Número não existe no WhatsApp, `chat_id` bloqueou o bot | `PROCESSING -> FAILED_PERMANENT` | **Não** abre Circuit Breaker (erro do lead, não da conta); marca lead como `UNREACHABLE` |
| **Supressão / Opt-Out** | Lead consta na `SuppressionList` na checagem pré-envio | `PROCESSING -> SUPPRESSED` | Neutro (comportamento esperado de compliance) |

---

### 4.5 Ciclo de Vida da Transação de Pagamento NixPay (`NixPayPayment`)

O módulo de checkout do DragonPlayer integra-se ao gateway **NixPay** com semântica estritamente idempotente, garantindo que reenvios de webhook ou atrasos de rede nunca gerem dupla ativação ou regressão de estado.

```mermaid
stateDiagram-v2
    [*] --> CREATED : Visitante submete Checkout (plano selecionado)
    CREATED --> PENDING : NixPay retorna cobrança/QR Code/link + external_id
    CREATED --> FAILED : Erro ao comunicar com API NixPay

    PENDING --> PAID : Webhook NixPay confirmado (HMAC válido)
    PENDING --> EXPIRED : TTL da cobrança atingido (PIX/boleto expirado)
    PENDING --> CANCELLED : Cancelamento antes do pagamento
    PENDING --> FAILED : Pagamento recusado pelo emissor

    PAID --> REFUNDED : Webhook de estorno / chargeback confirmado
    PAID --> [*] : Conversão finalizada e sincronizada
    EXPIRED --> [*]
    CANCELLED --> [*]
    FAILED --> [*]
    REFUNDED --> [*]
```

#### Fluxo Temporal de Checkout, Webhook Assinado e Reconciliação (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    actor Lead as Visitante (Checkout)
    participant API as DragonPlayer API (Express 5)
    participant DB as SQLite WAL (BEGIN IMMEDIATE)
    participant Nix as NixPay Gateway
    participant SSE as SSE Hub (AdminPanel)
    participant Eco as Ecossistema Dragon Play

    Lead->>API: POST /api/public/checkout (plano + dados validados Zod v4)
    API->>DB: BEGIN IMMEDIATE -> upsert Lead + INSERT NixPayPayment (CREATED)
    API->>Nix: POST /charges (idempotency_key externa)
    Nix-->>API: 201 Created (external_id, pix_qr_code, expires_at)
    API->>DB: UPDATE NixPayPayment -> PENDING (external_id)
    API-->>Lead: 200 OK (QR Code + payment_id para polling leve/status)

    Note over Lead,Nix: Visitante efetua pagamento PIX / Cartão

    Nix->>API: POST /api/webhooks/nixpay (payload + X-Signature HMAC-SHA-256)
    API->>API: Verifica assinatura com crypto.timingSafeEqual
    API->>DB: BEGIN IMMEDIATE -> busca external_id e verifica estado atual
    alt Estado atual == PENDING
        API->>DB: UPDATE NixPayPayment -> PAID + UPDATE Lead -> CONVERTED + ActivityLog
        DB-->>API: COMMIT
        API->>SSE: Publica evento payment.confirmed (atualiza AdminPanel)
        API->>Eco: Dispara sincronização assíncrona de ativação
        API-->>Nix: 200 OK (processed)
    else Estado já == PAID (Webhook duplicado)
        DB-->>API: ROLLBACK / NO-OP
        API-->>Nix: 200 OK (idempotent_ack)
    end
```

#### Regras de Invariância Financeira no Checkout NixPay

1. **Monotonicidade de Estado:** Uma vez em `PAID`, uma transação **nunca** pode regredir para `PENDING`, `EXPIRED` ou `FAILED` mesmo que um webhook atrasado chegue fora de ordem. A única transição permitida a partir de `PAID` é `REFUNDED`.
2. **Segurança Criptográfica Obrigatória:** Webhooks sem header de assinatura válido ou com falha na comparação em tempo constante (`timingSafeEqual`) são rejeitados com `401 Unauthorized` e registrados em `ActivityLogs` para detecção de tentativas de spoofing.
3. **Reconciliação Ativa (Fallback):** Caso um webhook do NixPay se perca por indisponibilidade temporária de rede, um job periódico de reconciliação consulta transações `PENDING` próximas da expiração diretamente na API do NixPay, garantindo consistência eventual mesmo sem entrega do webhook.

---
## 5. Motor de Filas, Concorrência, Rate Limiting e Idempotência

O coração operacional do DragonPlayer é seu motor de despacho omnichannel. Diferente de arquiteturas que dependem imediatamente de brokers distribuídos (RabbitMQ, Kafka ou Redis/BullMQ), o DragonPlayer implementa uma **fila transacional persistente sobre SQLite WAL (`node:sqlite`)** com garantias estritas de atomicidade, controle de concorrência, proteção contra *double-send* e governança de reputação de canais.

---

### 5.1 Anatomia do Scheduler e Loop de Despacho sobre SQLite WAL

O `CampaignOrchestrator` opera em um loop cooperativo temporizado (*polling interval* configurável, ex.: 500ms–1000ms) com controle de reentrância (*non-overlapping tick*). Cada ciclo executa quatro fases bem delimitadas: **Reaper de Leases Expirados**, **Claim Atômico**, **Execução Concorrente Controlada (fora de TX)** e **Commit de Resultado + Telemetria**.

```mermaid
sequenceDiagram
    autonumber
    participant Tick as Scheduler Tick (Node 24)
    participant DB as SQLite WAL (node:sqlite)
    participant Guard as RateLimit & CircuitBreaker
    participant Supp as SuppressionList Check
    participant Ext as Provedor (WhatsApp / Telegram / Webhook)
    participant SSE as SSE Hub

    Tick->>DB: BEGIN IMMEDIATE
    Note over DB: 1. Recupera leases órfãos (PROCESSING com lease_expires_at < now)
    Tick->>DB: SELECT deliveries elegíveis (PENDING / RETRY_SCHEDULED) LIMIT N
    Tick->>DB: UPDATE status = 'PROCESSING', lease_expires_at = now + 60s, worker_id = W1
    DB-->>Tick: COMMIT (retorna lote reivindicado)

    loop Para cada delivery no lote (respeitando concorrência por integração)
        Tick->>Supp: Verifica SuppressionList (phone/email/external_id)
        alt Lead está na SuppressionList
            Tick->>DB: BEGIN IMMEDIATE -> UPDATE status = 'SUPPRESSED' -> COMMIT
        else Lead elegível
            Tick->>Guard: canDispatch(integration_id, now)
            alt Rate limit atingido ou Circuit OPEN
                Tick->>DB: BEGIN IMMEDIATE -> devolve para RETRY_SCHEDULED (next_attempt_at) -> COMMIT
            else Permitido
                Tick->>Ext: Envia payload (com timeout estrito, FORA de transação SQLite)
                alt Sucesso (2xx)
                    Tick->>Guard: recordOutcome(SUCCESS) -> zera falhas consecutivas
                    Tick->>DB: BEGIN IMMEDIATE -> UPDATE status = 'SENT', provider_msg_id -> COMMIT
                else Falha Transitória (429 / 5xx / timeout)
                    Tick->>Guard: recordOutcome(TRANSIENT_ERROR)
                    alt Circuit Breaker abriu (consecutive_failures >= threshold)
                        Tick->>DB: BEGIN IMMEDIATE -> Campaign AUTO_PAUSED + delivery RETRY_SCHEDULED -> COMMIT
                        Tick->>SSE: Emite alerta campaign.auto_paused
                    else Circuito permanece fechado
                        Tick->>DB: BEGIN IMMEDIATE -> UPDATE RETRY_SCHEDULED (backoff + jitter) -> COMMIT
                    end
                else Falha Permanente (4xx hard bounce)
                    Tick->>DB: BEGIN IMMEDIATE -> UPDATE FAILED_PERMANENT + Lead UNREACHABLE -> COMMIT
                end
            end
        end
        Tick->>SSE: Emite métrica incremental campaign.progress
    end
```

---

### 5.2 Protocolo de Claim Atômico com `BEGIN IMMEDIATE` e Prevenção de Double-Send

Para garantir **zero envios duplicados** mesmo sob concorrência de múltiplos workers lógicos, requisições simultâneas no painel ou reinício inesperado do processo, o motor combina **quatro camadas ortogonais de defesa**:

1. **Idempotência de Enfileiramento (`UNIQUE`):**
   - Ao ativar uma campanha para um segmento de leads, cada linha inserida em `campaign_deliveries` recebe `idempotency_key = "${campaign_id}:${lead_id}"`.
   - A constraint `UNIQUE(idempotency_key)` impede em nível de engine de banco que o mesmo lead entre duas vezes na mesma campanha.
2. **Serialização Determinística de Claim (`BEGIN IMMEDIATE`):**
   - O claim de entregas disponíveis ocorre exclusivamente dentro de uma transação `BEGIN IMMEDIATE`.
   - A seleção filtra apenas registros com `status IN ('PENDING', 'RETRY_SCHEDULED')`, `next_attempt_at <= :now` e cuja campanha pai esteja em `status = 'RUNNING'`.
   - Na mesma transação, o registro é marcado como `PROCESSING`, recebe um `worker_id` e um `lease_expires_at` (ex.: `now + 60_000ms`), tornando-o invisível para qualquer outro ciclo de claim.
3. **Transações Ultracurtas (Separação Estrita de I/O):**
   - O tempo médio de retenção do lock `RESERVED` no SQLite durante o claim ou commit de status é inferior a **2 milissegundos**, pois nenhuma chamada de rede ocorre enquanto a transação está aberta.
4. **Recuperação Segura de Leases Órfãos (Crash Recovery):**
   - Se o contêiner sofrer um `SIGKILL` (OOM ou queda de energia) enquanto um registro estava em `PROCESSING`, o campo `lease_expires_at` permite que o *Reaper* no próximo boot identifique o estado inconsistente.
   - Antes de reenfileirar um registro órfão cujo envio pode ter chegado ao provedor, o sistema avalia a política de segurança do canal (`at_most_once` vs. `at_least_once` configurável por campanha), preferindo encaminhar para revisão/reconciliação em canais sensíveis a spam quando o `dispatch_started_at` já foi gravado.

#### Fluxo SQL Conceitual do Claim Atômico (Ilustrativo sob NDA)

```sql
-- Representação conceitual do padrão de claim atômico em node:sqlite (WAL)
BEGIN IMMEDIATE;

-- Seleciona e trava logicamente o próximo lote elegível com lease
UPDATE campaign_deliveries
SET
  status           = 'PROCESSING',
  worker_id        = :worker_id,
  lease_expires_at = :now_ms + :lease_ttl_ms,
  updated_at       = :now_ms
WHERE id IN (
  SELECT d.id
  FROM campaign_deliveries d
  INNER JOIN campaigns c ON c.id = d.campaign_id
  WHERE c.status = 'RUNNING'
    AND d.status IN ('PENDING', 'RETRY_SCHEDULED')
    AND d.next_attempt_at <= :now_ms
  ORDER BY d.priority DESC, d.next_attempt_at ASC
  LIMIT :batch_limit
)
RETURNING id, campaign_id, lead_id, idempotency_key, attempts;

COMMIT;
```

> **Nota de Engenharia:** O uso de `UPDATE ... RETURNING` (suportado nativamente pelo SQLite moderno embarcado no Node.js 24) dentro de `BEGIN IMMEDIATE` reduz o claim completo a uma única ida e volta atômica ao engine SQLite, eliminando *round-trips* extras e janelas de corrida.

---

### 5.3 Estratégia de Retry, Backoff Exponencial com Jitter e Fila de Falhas Terminais

Falhas transitórias de rede ou *throttling* temporário (HTTP `429` / `503`) são tratadas por uma função de **Backoff Exponencial Truncado com Full Jitter**, evitando o efeito *thundering herd* (quando centenas de mensagens falhas acordam no mesmo segundo e sobrecarregam novamente a API externa):

$$\text{delay}_{\text{base}}(a) = \min\left(\text{base\_ms} \times 2^{a - 1},\ \text{max\_delay\_ms}\right)$$

$$\text{next\_attempt\_at} = \text{now} + \text{random}\left(0.5 \times \text{delay}_{\text{base}},\ 1.0 \times \text{delay}_{\text{base}}\right)$$

| Tentativa (`attempts`) | Atraso Base (`base_ms = 5s`) | Faixa Efetiva com Jitter | Ação do Motor |
| :---: | :---: | :---: | :--- |
| **1ª falha** | 5 s | 2,5 s – 5 s | Agenda `RETRY_SCHEDULED`; registra `last_error_code` |
| **2ª falha** | 10 s | 5 s – 10 s | Agenda `RETRY_SCHEDULED` |
| **3ª falha** | 20 s | 10 s – 20 s | Agenda `RETRY_SCHEDULED` |
| **4ª falha** | 40 s | 20 s – 40 s | Agenda `RETRY_SCHEDULED` |
| **5ª falha (teto)** | — | — | Transiciona para `FAILED_PERMANENT` (Dead-Letter lógica) + log de auditoria |

Quando o provedor devolve o cabeçalho padrão `Retry-After` (comum na Telegram Bot API e WhatsApp Cloud API), o motor respeita `max(retry_after_ms, backoff_calculado)`, evitando penalidades adicionais.

---

### 5.4 Rate Limiting Hierárquico e Circuit Breaker por Integração

Para proteger a saúde dos números WhatsApp, bots Telegram e endpoints de webhooks parceiros, cada integração cadastrada em `integrations` possui **dois níveis de cota** verificados em conjunto com um **Circuit Breaker de 3 estados** (`CLOSED`, `OPEN`, `HALF_OPEN`):

| Mecanismo de Proteção | Escopo | Parâmetros Configuráveis | Comportamento ao Atingir Limite |
| :--- | :--- | :--- | :--- |
| **Cota por Minuto (`rpm_limit`)** | Por `integration_id` | Janela deslizante de 60s (ex.: 20–60 msg/min) | Devolve entrega para `RETRY_SCHEDULED` com atraso até liberação da janela (não conta como falha) |
| **Cota Diária (`daily_limit`)** | Por `integration_id` | Janela diária (UTC / fuso operacional) | Pausa envios daquela integração até virada da janela; emite aviso informativo via SSE |
| **Pacing / Intervalo Humanizado** | Por campanha | `min_delay_ms` / `max_delay_ms` (ex.: 1.5s–4s) | Espaça envios consecutivos para reduzir padrão robótico em canais conversacionais |
| **Circuit Breaker (`consecutive_failures`)** | Por `integration_id` | Limiar padrão (ex.: 5 falhas consecutivas de provedor) | Abre o circuito, transiciona campanhas ativas vinculadas para `AUTO_PAUSED` e dispara alerta crítico SSE |

#### Diferenciação Crítica: Cota vs. Falha

Um erro comum em motores de disparo é contabilizar o *throttling* interno (rate limit atingido) como uma tentativa falha (`attempts += 1`), esgotando prematuramente o orçamento de retries de leads saudáveis. No DragonPlayer, adiamentos por **cota interna** ou **janela de horário permitido** (*quiet hours*) **não incrementam** `attempts` nem alimentam o contador de falhas do Circuit Breaker.

---

### 5.5 Governança de Opt-Out e Lista de Supressão em Tempo de Despacho

Em conformidade com boas práticas anti-spam e LGPD, a tabela `suppression_list` atua como barreira soberana de proteção ao destinatário:

1. **Chaves Canônicas Normalizadas:** Telefones são normalizados para formato **E.164** (ex.: `+5511999999999`) e e-mails em *lowercase trimmed* antes da inserção e da consulta, impedindo bypass por formatação divergente (`(11) 99999-9999` vs `5511999999999`).
2. **Checagem Dupla (Enfileiramento + Despacho):**
   - Na criação da campanha, leads já suprimidos sequer são materializados em `campaign_deliveries`.
   - No instante exato do despacho (após o claim e imediatamente antes do HTTP request), o motor reconsulta `suppression_list`. Caso o lead tenha feito opt-out enquanto a campanha estava em andamento, o disparo é abortado, o status vira `SUPPRESSED` e o motivo (`reason`, ex.: `USER_OPT_OUT`, `ADMIN_BLOCK`, `HARD_BOUNCE`) é preservado para auditoria.

---

## 6. Arquitetura de Streaming em Tempo Real (SSE — `server/events/sse.ts`)

Para oferecer uma experiência de centro de comando em tempo real no `AdminPanel` sem a complexidade de WebSockets nem o desperdício de polling constante, o DragonPlayer implementa um hub dedicado de **Server-Sent Events** em `server/events/sse.ts`.

---

### 6.1 Topologia do Event Bus Interno e Multiplexação de Tópicos

Todos os serviços de domínio (`ImportEngine`, `CampaignOrchestrator`, `BrowserSvc`, `PaymentSvc`) publicam eventos no **Internal Domain Event Bus** sem conhecer quantos operadores estão conectados ou como os eventos são serializados na rede. O `SseEventHub` assina esse barramento e multiplexa todos os tópicos em **uma única conexão HTTP persistente por aba autenticada**.

```mermaid
flowchart LR
    subgraph Producers["Produtores de Domínio"]
        Imp["ImportEngine<br/>(Progresso 12k+ leads)"]
        Camp["CampaignOrchestrator<br/>(Envios, Rate Limit, Circuit Breaker)"]
        PW["BrowserSvc<br/>(Status playwright-core / QR)"]
        Pay["PaymentSvc<br/>(NixPay PAID / EXPIRED)"]
        Sys["System Health<br/>(Alertas & Graceful Shutdown)"]
    end

    Bus["Internal Domain Event Bus<br/>(In-Process Pub/Sub)"]

    subgraph SSE["SSE Hub (server/events/sse.ts)"]
        Reg["Client Registry<br/>(Map<clientId, SseClient>)"]
        HB["Heartbeat Timer<br/>(Comentário ': ping' a cada 25s)"]
        Ring["Ring Buffer Recente<br/>(Últimos N eventos p/ Last-Event-ID)"]
    end

    subgraph Clients["Operadores Autenticados (AdminPanel)"]
        Adm1["Operador 1<br/>(EventSource + adminStore)"]
        Adm2["Operador 2<br/>(EventSource + adminStore)"]
    end

    Imp & Camp & PW & Pay & Sys --> Bus
    Bus --> Reg
    Bus --> Ring
    HB --> Reg
    Reg -->|"text/event-stream (Multiplexado)"| Adm1 & Adm2
```

---

### 6.2 Taxonomia de Eventos, Payloads e Versionamento de Contratos

Cada evento transmitido pelo `server/events/sse.ts` segue estritamente a especificação W3C Server-Sent Events (`id`, `event`, `data`) com envelope JSON versionado (`v: 1`), permitindo que o `adminStore` no frontend despache atualizações cirúrgicas apenas para as abas interessadas:

| Nome do Evento (`event:`) | Produtor | Frequência / Gatilho | Campos Principais do `data` (Conceitual) | Consumo no `AdminPanel` |
| :--- | :--- | :--- | :--- | :--- |
| `system.connected` | `SseEventHub` | Na abertura do stream | `clientId`, `serverTime`, `version` | Confirma indicador "Ao Vivo" na barra superior |
| `import.progress` | `ImportEngine` | A cada micro-lote (throttled ~250ms) | `jobId`, `status`, `cursorRow`, `totalRows`, `inserted`, `duplicates`, `invalid` | Atualiza barra de progresso e ETA na aba de Importações |
| `import.completed` | `ImportEngine` | Ao finalizar/pausar/falhar | `jobId`, `finalStatus`, `summary`, `durationMs` | Exibe toast de conclusão e recarrega lista de leads |
| `campaign.metrics` | `CampaignOrchestrator` | Agregado em janela curta | `campaignId`, `sent`, `pending`, `retrying`, `suppressed`, `failed` | Atualiza contadores e barras de progresso da campanha |
| `campaign.alert` | `CampaignOrchestrator` | Abertura de Circuit Breaker / Cota | `campaignId`, `integrationId`, `severity`, `reason`, `actionTaken` | Exibe banner crítico de pausa automática |
| `browser.status` | `BrowserSvc` | Mudança de estado FSM | `instanceId`, `status`, `health`, `qrAvailable`, `updatedAt` | Atualiza cards das instâncias `playwright-core` |
| `payment.updated` | `PaymentSvc` | Webhook NixPay processado | `paymentId`, `leadId`, `status`, `amountCents`, `paidAt` | Atualiza tabela de transações e KPI de receita |
| `system.shutdown` | `Lifecycle` | Recebimento de `SIGTERM` | `reason`, `gracePeriodMs` | Notifica operadores sobre reinício planejado |

---

### 6.3 Heartbeat, Reconexão Resiliente, Backpressure e Limpeza de Conexões

Conexões HTTP de longa duração são notoriamente suscetíveis a encerramentos silenciosos por proxies reversos (Nginx/Cloudflare/ALB) e vazamentos de memória quando abas são fechadas abruptamente. O `server/events/sse.ts` aplica cinco controles defensivos:

1. **Headers Anti-Buffering Obrigatórios:**
   - `Content-Type: text/event-stream; charset=utf-8`
   - `Cache-Control: no-cache, no-transform`
   - `Connection: keep-alive`
   - `X-Accel-Buffering: no` (desabilita buffering em proxies Nginx para entrega instantânea).
2. **Heartbeat Periódico (Keep-Alive):**
   - A cada **25 segundos**, o hub envia uma linha de comentário SSE (`: heartbeat <timestamp>\n\n`), mantendo túneis TCP/HTTP ativos através de proxies com idle timeout de 60s sem poluir os listeners de eventos no cliente.
3. **Reconexão com `retry:` e `Last-Event-ID`:**
   - O servidor informa `retry: 3000` na abertura do stream e mantém um *ring buffer* enxuto em memória (ex.: últimos 200 eventos) indexado por sequência monotônica `id`.
   - Ao reconectar automaticamente após uma micro-queda de rede, o navegador envia o cabeçalho `Last-Event-ID`, permitindo o replay dos eventos perdidos naquele intervalo sem precisar recarregar todo o estado do painel.
4. **Proteção contra Backpressure (Slow Consumers):**
   - Ao chamar `res.write(chunk)`, se o buffer do socket retornar `false` repetidamente (cliente congelado ou sem rede), a conexão é encerrada proativamente e removida do `Client Registry`, impedindo crescimento ilimitado de heap no Node.js.
5. **Limpeza Garantida de Recursos:**
   - Listeners nos eventos `req.on('close')`, `res.on('error')` e `res.on('finish')` removem o cliente do `Map` de conexões ativas, decrementam a métrica de conexões abertas e encerram timers associados.

---
## 7. Arquitetura Frontend e Engenharia do Funil de Conversão

O frontend do DragonPlayer (React 19.3 + TypeScript 7.1 + Vite 8.4 + Tailwind CSS v4 + Framer Motion 15) resolve um desafio arquitetural dual: entregar uma **landing page e funil de vendas ultrarrápidos** para tráfego pago mobile e, simultaneamente, hospedar um **centro de operações administrativo completo (`AdminPanel`)** sem que um contamine a performance ou a superfície de segurança do outro.

---

### 7.1 Segregação Estrutural: Camada Pública vs. Camada Administrativa

A árvore de componentes e o grafo de módulos do Vite 8.4 são divididos em duas zonas isoladas com *lazy boundaries* rígidos:

```mermaid
flowchart TD
    Entry["App Shell (src/App.tsx)<br/>Roteamento & Error Boundaries"]

    subgraph PublicZone["Zona Pública (Chunk Crítico — Alta Conversão)"]
        Hero["HeroSection<br/>(Above-the-fold LCP otimizado)"]
        Social["SocialProofPopups<br/>(Prova social cadenciada não-intrusiva)"]
        Funnel["FreeTrialFunnel<br/>(Qualificação multi-etapas + Validação)"]
        Check["Checkout<br/>(Seleção de plano + NixPay PIX/Cartão)"]
        PubApi["Public Funnel Client<br/>(POST /api/public/*)"]
    end

    subgraph AdminZone["Zona Administrativa (Lazy Chunk — Carregado sob Autenticação)"]
        Guard["AdminAuthGate<br/>(Sessão HTTP-Only + CSRF/Origin Check)"]
        Panel["AdminPanel<br/>(10+ Abas Modulares)"]
        Store["adminStore<br/>(Estado reativo + Hidratação SSE)"]
        AutoApi["automationApi<br/>(Cliente tipado REST + EventSource)"]
    end

    Entry -->|"Visitante (rota pública)"| PublicZone
    Entry -->|"Operador (React.lazy)"| Guard
    Guard --> Panel
    Panel <--> Store
    Store <--> AutoApi
    Hero & Funnel & Check --> PubApi
```

---

### 7.2 Arquitetura da Camada Pública e Engenharia de Conversão

Cada componente da zona pública foi projetado com metas explícitas de UX, taxa de conversão e orçamento de performance:

| Componente Público | Papel no Funil | Decisões de Engenharia e UX |
| :--- | :--- | :--- |
| **`HeroSection`** | Captura de atenção imediata (0–3s) e proposta de valor | Prioriza renderização do elemento LCP sem bloqueio de JS; animações Framer Motion 15 restritas a propriedades GPU-composited (`transform`, `opacity`) e respeitando `prefers-reduced-motion`. |
| **`FreeTrialFunnel`** | Qualificação progressiva do lead (reduz fricção de formulários longos) | Máquina de etapas local com validação progressiva, máscaras de telefone E.164/BR, persistência de rascunho em `sessionStorage` para evitar perda em refresh mobile e envio idempotente com captura automática de parâmetros UTM (`utm_source`, `utm_campaign`, `utm_medium`). |
| **`Checkout`** | Conversão financeira integrada ao **NixPay** | Exibe resumo de oferta, cria cobrança via backend (nunca expõe chaves NixPay no cliente), renderiza QR Code PIX com botão "copiar código" e feedback de confirmação em tempo real via polling leve com backoff ou redirecionamento pós-confirmação. |
| **`SocialProofPopups`** | Reforço de confiança e urgência controlada | Agendador cadenciado com pausa automática quando a aba está inativa (`document.hidden`), respeitando área segura mobile para nunca obstruir CTAs primários ou botões do `Checkout`. |

---

### 7.3 Arquitetura do Painel Administrativo (`AdminPanel`), `adminStore` e `automationApi`

O `AdminPanel` concentra toda a operação de Growth, Automação e Governança em **10+ abas modulares**, cada uma encapsulada em seu próprio sub-módulo com *error boundary* independente (uma exceção na aba de Logs não derruba a aba de Campanhas):

| # | Aba Modular do `AdminPanel` | Funcionalidades Principais | Fonte de Dados / Real-Time |
| :---: | :--- | :--- | :--- |
| **1** | **Overview / Dashboard** | KPIs de conversão, leads capturados, receita NixPay, saúde das integrações | REST inicial + deltas SSE (`payment.updated`, `campaign.metrics`) |
| **2** | **Leads (CRM Light)** | Busca paginada, filtros por status/origem/tag, edição e histórico do lead | `automationApi` (paginação cursor/offset) |
| **3** | **Fontes de Captura (`CaptureSources`)** | Gestão de origens, UTMs, endpoints de captura e taxa de conversão por canal | `automationApi` |
| **4** | **Importação Gradual (12k+)** | Upload CSV/JSON (Multer), mapeamento de colunas, barra ao vivo, Pausar/Retomar/Cancelar | Upload REST + SSE (`import.progress`, `import.completed`) |
| **5** | **Campanhas Omnichannel** | Criação, segmentação, agendamento, templates, pausa manual e retomada pós-circuit breaker | `automationApi` + SSE (`campaign.metrics`, `campaign.alert`) |
| **6** | **Fila & Entregas (`Deliveries`)** | Inspeção de entregas `PENDING`, `RETRY_SCHEDULED`, `SUPPRESSED` e `FAILED_PERMANENT` | `automationApi` com filtros de status e erro |
| **7** | **Lista de Supressão (Opt-Out)** | Consulta, adição manual, importação de blocklist e auditoria de motivos | `automationApi` |
| **8** | **Instâncias de Navegador (`playwright-core`)** | Start/Stop, pareamento/QR, status de saúde, disparo de snapshot cifrado | `automationApi` + SSE (`browser.status`) |
| **9** | **Integrações & Rate Limits** | Configuração cifrada (Telegram, WhatsApp Cloud/Evolution, Webhooks), limites RPM/diário | `automationApi` (segredos mascarados na leitura) |
| **10** | **Pagamentos NixPay** | Listagem de cobranças, status, reconciliação manual e rastreio de webhooks | `automationApi` + SSE (`payment.updated`) |
| **11** | **Auditoria & Logs (`ActivityLogs`)** | Trilha cronológica de ações administrativas, alertas de segurança e falhas de sistema | `automationApi` + filtros por severidade/ator |

#### Papel do `adminStore` e `automationApi`

- **`automationApi`:** Camada cliente HTTP tipada (TypeScript 7.1) responsável por serialização padronizada, injeção de credenciais de sessão (`credentials: 'include'`), normalização de erros HTTP estruturados do Express/Zod v4, cancelamento de requisições obsoletas via `AbortController` e gerenciamento do ciclo de vida do `EventSource` SSE.
- **`adminStore`:** Store centralizado de estado do painel administrativo que mantém o cache normalizado das entidades ativas, aplica *optimistic updates* apenas onde seguro (ex.: alternância visual de estado com rollback em erro) e consome o stream SSE de forma centralizada — garantindo que **apenas uma conexão SSE** exista por aba do navegador, redistribuindo atualizações por seletor para evitar re-renders desnecessários em React 19.3.

---

### 7.4 Pipeline de Build Vite 8.4, Tailwind CSS v4 e Metas de Core Web Vitals

| Dimensão de Performance | Estratégia Aplicada | Meta de Engenharia |
| :--- | :--- | :--- |
| **Code-Splitting (Vite 8.4)** | `manualChunks` separa `vendor-react`, `vendor-motion` e lazy-chunk completo para `AdminPanel` | Visitante do funil baixa **0 KB** de código administrativo ou `adminStore` |
| **CSS Engine (Tailwind v4)** | Compilação CSS-first com tree-shaking automático de utilitários não utilizados | CSS crítico comprimido (Brotli/Gzip) < 18 KB |
| **LCP (Largest Contentful Paint)** | Pré-carregamento seletivo de fontes/mídia do `HeroSection`, zero waterfall de API antes do primeiro paint | **LCP ≤ 2,0s** em 4G mobile simulado |
| **CLS (Cumulative Layout Shift)** | Dimensões explícitas (`aspect-ratio`) em imagens e reserva de espaço para banners dinâmicos | **CLS ≤ 0,05** |
| **INP (Interaction to Next Paint)** | React 19.3 transitions para filtros pesados no `AdminPanel` e handlers leves no `FreeTrialFunnel` | **INP ≤ 150ms** |

---

## 8. Modelagem de Dados Relacional, Índices e Persistência (`server/db/schema.ts`)

O banco de dados embarcado em **`node:sqlite` (modo WAL)** é estruturado em **11 entidades relacionais principais** que cobrem captura, ingestão em massa, automação omnichannel, pagamentos NixPay, instâncias `playwright-core`, segurança e auditoria.

---

### 8.1 Diagrama Entidade-Relacionamento Conceitual (`erDiagram`)

```mermaid
erDiagram
    CAPTURE_SOURCES ||--o{ LEADS : "origina"
    IMPORT_JOBS ||--o{ LEADS : "ingere"
    LEADS ||--o{ CAMPAIGN_DELIVERIES : "recebe"
    LEADS ||--o{ NIXPAY_PAYMENTS : "realiza"
    LEADS ||--o| SUPPRESSION_LIST : "pode_constar_em"

    INTEGRATIONS ||--o{ CAMPAIGNS : "despacha_via"
    BROWSER_INSTANCES |o--o{ INTEGRATIONS : "suporta_sessao"
    CAMPAIGNS ||--o{ CAMPAIGN_DELIVERIES : "contem"

    ADMIN_SESSIONS ||--o{ ACTIVITY_LOGS : "audita_acoes"

    CAPTURE_SOURCES {
        text id PK
        text name
        text source_type
        text utm_defaults_json
        integer is_active
        integer created_at
    }

    LEADS {
        text id PK
        text canonical_phone UK
        text canonical_email
        text full_name
        text status
        text capture_source_id FK
        text import_job_id FK
        text tags_json
        integer created_at
        integer updated_at
    }

    IMPORT_JOBS {
        text id PK
        text filename
        text status
        integer total_rows
        integer cursor_row
        integer inserted_rows
        integer duplicate_rows
        integer invalid_rows
        integer created_at
        integer updated_at
    }

    INTEGRATIONS {
        text id PK
        text name
        text channel_type
        text credentials_enc
        integer rpm_limit
        integer daily_limit
        text circuit_state
        integer consecutive_failures
        text browser_instance_id FK
    }

    CAMPAIGNS {
        text id PK
        text name
        text integration_id FK
        text status
        text template_json
        integer scheduled_at
        integer created_at
        integer updated_at
    }

    CAMPAIGN_DELIVERIES {
        text id PK
        text campaign_id FK
        text lead_id FK
        text idempotency_key UK
        text status
        integer attempts
        integer next_attempt_at
        integer lease_expires_at
        text worker_id
        text provider_msg_id
        text last_error_code
    }

    SUPPRESSION_LIST {
        text id PK
        text identifier_type
        text canonical_value UK
        text reason
        integer created_at
    }

    BROWSER_INSTANCES {
        text id PK
        text label
        text status
        text user_data_dir UK
        text snapshot_enc_path
        integer pid
        integer restart_count
        integer last_health_at
    }

    NIXPAY_PAYMENTS {
        text id PK
        text lead_id FK
        text external_id UK
        text status
        integer amount_cents
        text plan_code
        integer paid_at
        integer expires_at
        integer created_at
    }

    ACTIVITY_LOGS {
        integer id PK
        text actor_type
        text actor_id
        text action
        text entity_type
        text entity_id
        text severity
        text metadata_json
        integer created_at
    }

    ADMIN_SESSIONS {
        text id PK
        text token_hash UK
        text admin_subject
        text ip_hash
        integer expires_at
        integer revoked_at
        integer created_at
    }
```

---

### 8.2 Dicionário Completo das 11 Entidades Principais (`server/db/schema.ts`)

| # | Tabela / Entidade | Propósito de Domínio | Chaves & Invariantes Críticas |
| :---: | :--- | :--- | :--- |
| **1** | **`leads`** | Cadastro mestre de contatos capturados ou importados | `PK(id)`, `UNIQUE(canonical_phone)` (parcial quando não nulo), normalização E.164, `CHECK(status IN (...))` |
| **2** | **`capture_sources`** | Cataloga origens de aquisição (Landing, FreeTrial, Webhook, Planilha) | `PK(id)`, permite atribuição de ROI e conversão por canal de entrada |
| **3** | **`import_jobs`** | Estado persistente dos lotes de importação gradual (12k+ registros) | `PK(id)`, `cursor_row` monotônico para pausa/retomada segura após restart |
| **4** | **`campaigns`** | Definição, segmentação, agendamento e status macro das campanhas | `PK(id)`, `FK(integration_id)`, suporta `AUTO_PAUSED` acionado pelo Circuit Breaker |
| **5** | **`campaign_deliveries`** | Fila transacional e histórico de cada envio individual | `PK(id)`, `UNIQUE(idempotency_key)` (`campaign_id:lead_id`), `lease_expires_at` para claim atômico |
| **6** | **`suppression_list`** | Lista soberana de opt-out / blocklist verificada em tempo de despacho | `PK(id)`, `UNIQUE(identifier_type, canonical_value)`, consultada antes de todo envio |
| **7** | **`browser_instances`** | Inventário e ciclo de vida de instâncias isoladas `playwright-core` | `PK(id)`, `UNIQUE(user_data_dir)`, rastreia PID, contagem de restarts e caminho do snapshot cifrado |
| **8** | **`integrations`** | Credenciais cifradas (AES-256-GCM) e limites RPM/diário dos canais | `PK(id)`, `credentials_enc` nunca armazenada em texto plano, estado do Circuit Breaker persistido |
| **9** | **`nixpay_payments`** | Transações de checkout e reconciliação de webhooks NixPay | `PK(id)`, `UNIQUE(external_id)`, monotonicidade para `PAID` garantida via transação `BEGIN IMMEDIATE` |
| **10** | **`activity_logs`** | Trilha imutável (append-only) de auditoria operacional e segurança | `PK(id AUTOINCREMENT)`, registra ações admin, aberturas de circuit breaker e falhas de assinatura |
| **11** | **`admin_sessions`** | Sessões autenticadas do `AdminPanel` | `PK(id)`, armazena apenas `token_hash` (SHA-256/HMAC), nunca o token bruto; suporta revogação imediata |

---

### 8.3 Estratégia de Índices Compostos, Parciais e Chaves Únicas

Como o SQLite executa em processo local, a diferença entre uma query de **0,3ms** e um *full table scan* de **180ms** sobre centenas de milhares de registros de entregas está diretamente ligada ao desenho de índices compostos e parciais (*covering/partial indexes*):

| Tabela | Índice Conceitual | Colunas / Condição `WHERE` | Consulta Otimizada |
| :--- | :--- | :--- | :--- |
| **`campaign_deliveries`** | `idx_deliveries_claim` (Parcial) | `(status, next_attempt_at, priority DESC) WHERE status IN ('PENDING', 'RETRY_SCHEDULED')` | Acelera o *claim* atômico do scheduler para $O(\log N)$ ignorando milhões de linhas já `SENT` |
| **`campaign_deliveries`** | `idx_deliveries_lease` (Parcial) | `(lease_expires_at) WHERE status = 'PROCESSING'` | Permite ao *Reaper* localizar leases órfãos instantaneamente |
| **`campaign_deliveries`** | `uq_deliveries_idempotency` | `UNIQUE(idempotency_key)` | Garante zero duplicidade de `campaign_id:lead_id` em nível de engine |
| **`campaign_deliveries`** | `idx_deliveries_campaign_status` | `(campaign_id, status)` | Agrega contadores de progresso de campanha em milissegundos |
| **`leads`** | `uq_leads_phone` (Parcial) | `UNIQUE(canonical_phone) WHERE canonical_phone IS NOT NULL` | Deduplicação instantânea durante importação gradual de 12.000+ leads |
| **`leads`** | `idx_leads_status_created` | `(status, created_at DESC)` | Listagem paginada e filtros rápidos no `AdminPanel` |
| **`suppression_list`** | `uq_suppression_lookup` | `UNIQUE(identifier_type, canonical_value)` | Checagem síncrona sub-milissegundo no momento do despacho |
| **`nixpay_payments`** | `idx_payments_pending_exp` (Parcial) | `(expires_at) WHERE status = 'PENDING'` | Job de reconciliação ativa de cobranças próximas da expiração |
| **`activity_logs`** | `idx_logs_created_sev` | `(created_at DESC, severity)` | Paginação cronológica e filtragem de incidentes no painel |

---

### 8.4 PRAGMAs SQLite de Produção, Migrações Forward-Only e Backup Quente

#### Configuração de PRAGMAs na Inicialização da Conexão

| PRAGMA | Valor Adotado | Justificativa de Engenharia |
| :--- | :--- | :--- |
| `journal_mode` | `WAL` | Permite leitores concorrentes sem bloquear escritores e reduz drasticamente `fsync` por commit |
| `synchronous` | `NORMAL` | Seguro contra corrupção de banco em modo WAL com ganho substancial de throughput em lotes de 12k leads |
| `busy_timeout` | `5000` (ms) | Evita falhas transitórias `SQLITE_BUSY` durante picos curtos de contenção de escrita |
| `foreign_keys` | `ON` | Enforça integridade referencial em nível de banco (desligada por padrão no SQLite) |
| `temp_store` | `MEMORY` | Mantém ordenações temporárias e subqueries em RAM, reduzindo I/O em disco |
| `cache_size` | `-32000` (~32 MB) | Mantém índices quentes de `campaign_deliveries` e `suppression_list` residentes em memória |
| `wal_autocheckpoint` | `1000` páginas | Controla crescimento do arquivo `.db-wal` sem pausas longas de I/O |

#### Migrações e Estratégia de Backup Quente

- **Migrações Forward-Only Idempotentes (`server/db/schema.ts`):** Cada alteração de schema é versionada sequencialmente e aplicada dentro de uma transação na inicialização, registrando a versão aplicada em uma tabela de controle (`schema_migrations`).
- **Backup Quente sem Downtime:** Copiar um arquivo `.db` em modo WAL via `cp` simples durante escritas ativas pode gerar um arquivo corrompido caso `.db-wal` e `.db-shm` fiquem dessincronizados. A rotina operacional recomendada utiliza `VACUUM INTO './server/data/backups/dragonplayer-YYYYMMDD-HHMM.db'` (ou API de online backup do SQLite), produzindo um snapshot transacionalmente consistente sem interromper o funil público nem o motor de campanhas.

---
## 9. Análise FMEA (Failure Mode and Effects Analysis)

A análise FMEA abaixo avalia **20 modos de falha críticos** ao longo de toda a arquitetura do DragonPlayer — cobrindo persistência SQLite WAL, motor de campanhas, `playwright-core`, integrações externas (Telegram, WhatsApp, NixPay), importação de 12.000+ leads, SSE, segurança e infraestrutura Docker.

### 9.1 Metodologia de Pontuação

Cada modo de falha é pontuado em uma escala de **1 a 10** em três dimensões:
- **S (Severidade):** Impacto no negócio, receita, integridade de dados ou reputação de canais (1 = desprezível, 10 = perda financeira/banimento/vazamento crítico).
- **O (Ocorrência):** Probabilidade histórica/esperada em operação real (1 = quase impossível, 10 = frequente).
- **D (Detecção):** Dificuldade de detectar antes de afetar o usuário/operador (1 = detecção automática instantânea, 10 = silencioso/indetectável).
- **RPN (Risk Priority Number):** $\text{RPN} = S \times O \times D$. Itens com $\text{RPN} \ge 100$ possuem mitigação estrutural obrigatória e runbook dedicado.

---

### 9.2 Matriz FMEA Completa (20 Modos de Falha)

| ID | Componente | Modo de Falha | Efeito Potencial | S | O | D | RPN | Mitigação Arquitetural Implementada |
| :---: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| **F-01** | `node:sqlite` (WAL) | Contenção de lock de escrita (`SQLITE_BUSY`) sob picos simultâneos | Falha na captura de lead ou atraso no claim de campanha | 7 | 4 | 3 | **84** | `BEGIN IMMEDIATE` em todas escritas, `busy_timeout = 5000`, transações ultracurtas sem I/O externo |
| **F-02** | `node:sqlite` (WAL) | Crescimento excessivo do arquivo `.db-wal` por leitor travado | Degradação progressiva de leitura e aumento de uso de disco | 7 | 3 | 4 | **84** | `wal_autocheckpoint = 1000`, consultas paginadas com tempo limitado, checkpoint `TRUNCATE` no graceful shutdown |
| **F-03** | Motor de Campanhas | Disparo duplicado (*double-send*) sob concorrência ou restart | Spam ao lead, perda de confiança, risco de banimento WhatsApp | 9 | 3 | 2 | **54** | `UNIQUE(campaign_id:lead_id)` + claim atômico `BEGIN IMMEDIATE` + lease explícito |
| **F-04** | Motor de Campanhas | Rajada contínua contra API externa degradada (`401`/`403`/`429`) | Suspensão da conta WhatsApp Business / bloqueio de bot Telegram | 10 | 4 | 2 | **80** | Circuit Breaker por integração com pausa automática (`AUTO_PAUSED`) após N falhas consecutivas + alerta SSE |
| **F-05** | Motor de Campanhas | Lead faz opt-out após campanha enfileirada | Envio indevido após descadastro (risco LGPD e denúncia) | 9 | 4 | 2 | **72** | Verificação síncrona da `SuppressionList` (E.164/email normalizado) imediatamente antes do despacho |
| **F-06** | `playwright-core` | Crash do processo filho Chromium ou vazamento de memória (OOM) | Instância indisponível; risco de derrubar contêiner Docker | 8 | 5 | 2 | **80** | Monitoramento de processo/healthcheck, limite rígido de instâncias ativas, auto-recovery limitado e `DEGRADED -> STARTING` |
| **F-07** | `playwright-core` | Trava `SingletonLock` órfã em `user-data/<id>` após `SIGKILL` | Instância falha ao reiniciar após queda abrupta do host | 7 | 4 | 3 | **84** | Verificação de PID e saneamento controlado de lock órfão no `user-data` isolado antes do spawn |
| **F-08** | `playwright-core` | Sessão expirada ou desconectada pelo provedor | Falha silenciosa em automações dependentes da sessão | 7 | 5 | 2 | **70** | Transição automática para `AUTH_REQUIRED`, restauração via snapshot AES-256-GCM e notificação SSE no `AdminPanel` |
| **F-09** | Gateway NixPay | Webhook duplicado ou entregue fora de ordem (`PENDING` após `PAID`) | Dupla ativação no Dragon Play ou regressão de pagamento pago | 9 | 6 | 2 | **108** | Idempotência em `BEGIN IMMEDIATE` por `external_id` + máquina de estado monotônica (`PAID` nunca regride) |
| **F-10** | Gateway NixPay | Webhook perdido por queda temporária de rede ou timeout | Cliente paga PIX, mas conversão não é confirmada automaticamente | 9 | 4 | 4 | **144** | Job periódico de reconciliação ativa consultando cobranças `PENDING` na API NixPay + ação manual no painel |
| **F-11** | Gateway NixPay | Tentativa de spoofing / webhook forjado no endpoint público | Ativação fraudulenta de acesso sem pagamento real | 10 | 3 | 2 | **60** | Validação obrigatória de assinatura **HMAC-SHA-256** com `crypto.timingSafeEqual` + log de segurança |
| **F-12** | Importação (12k+) | Reinício do servidor no meio da importação de 12.000 leads | Perda de progresso ou duplicação massiva de contatos | 7 | 4 | 2 | **56** | Cursor persistido (`cursor_row`) por micro-lote + retomada exata + deduplicação por chave canônica |
| **F-13** | Importação (12k+) | Arquivo CSV malformado, encoding misto ou linhas gigantes | Travamento do parser ou rejeição total do lote de 12k registros | 6 | 6 | 2 | **72** | Parser streaming com validação Zod v4 linha a linha; linhas inválidas contabilizadas sem abortar o job |
| **F-14** | Importação (12k+) | Saturação do event loop durante ingestão de 12k registros | Aumento de latência no `FreeTrialFunnel` e `Checkout` públicos | 8 | 4 | 3 | **96** | Micro-lotes (100–250 registros) com yield cooperativo (`setImmediate`) entre lotes mantendo lag < 20ms |
| **F-15** | Streaming SSE | Proxy reverso (Nginx/Cloudflare) encerra conexão SSE por idle timeout | Operador vê painel congelado sem perceber desconexão | 5 | 6 | 3 | **90** | Heartbeat SSE a cada 25s + `X-Accel-Buffering: no` + `retry: 3000` + indicador de status de conexão no topo |
| **F-16** | Streaming SSE | Vazamento de memória por clientes lentos ou desconexões abruptas | Crescimento contínuo de RAM do processo Node.js | 7 | 3 | 4 | **84** | Detecção de backpressure (`res.write() === false`), encerramento proativo de slow consumers e cleanup em `close`/`error` |
| **F-17** | Integrações / Cripto | Vazamento do arquivo SQLite ou snapshot de sessão em backup | Exposição de tokens Telegram, WhatsApp, NixPay e cookies | 10 | 2 | 5 | **100** | Criptografia **AES-256-GCM** de todas as credenciais e snapshots em repouso; chave mestra apenas em variável de ambiente |
| **F-18** | Segurança HTTP | Ataque de força bruta ou abuso de formulário público (bot spam) | Poluição da base de leads e exaustão de cota de APIs externas | 7 | 6 | 3 | **126** | Rate limiting por IP na borda Express 5 + Helmet v9 + validação estrita Zod v4 + normalização/deduplicação |
| **F-19** | Infraestrutura Docker | Disco cheio no volume `./server/data` (uploads + logs + WAL) | Erro `SQLITE_FULL` e indisponibilidade total de escrita | 9 | 3 | 4 | **108** | Remoção automática de arquivos de staging Multer pós-job, retenção configurável de `ActivityLogs` e alerta de disco |
| **F-20** | Ciclo de Vida Processo | Encerramento abrupto (`docker compose down` sem grace period) | Transações interrompidas, processos Chromium órfãos, SSE abrupto | 8 | 4 | 3 | **96** | Handler de **Graceful Shutdown** (`SIGTERM`/`SIGINT`) + `stop_grace_period` configurado no Docker Compose |

---

### 9.3 Runbooks de Resposta para Modos de Maior RPN

1. **F-10 (RPN 144 — Webhook NixPay Perdido):**
   - *Detecção:* Alerta de taxa elevada de cobranças `PENDING` > 15 min ou relato de cliente.
   - *Resposta Automática:* Reconciliador ativo consulta status na API NixPay e executa a mesma transição transacional idempotente do webhook.
   - *Resposta Manual:* Operador aciona botão "Reconciliar" na aba *Pagamentos NixPay* do `AdminPanel`, gerando registro auditável em `ActivityLogs`.
2. **F-18 (RPN 126 — Abuso / Bot Spam no Funil Público):**
   - *Detecção:* Pico anômalo de requisições `429` ou taxa súbita de leads inválidos na mesma `CaptureSource`.
   - *Resposta:* Ajuste imediato de threshold de rate limit na borda HTTP/proxy reverso e quarentena da `CaptureSource` sem afetar leads orgânicos já qualificados.
3. **F-19 (RPN 108 — Exaustão de Disco em `./server/data`):**
   - *Detecção:* Monitoramento de uso do volume montado (> 80% warning, > 90% crítico).
   - *Resposta:* Executar rotina de expurgo de `activity_logs` antigos (arquivando antes), rodar `PRAGMA wal_checkpoint(TRUNCATE)` e verificar resíduos em `./server/data/uploads`.
4. **F-17 (RPN 100 — Suspeita de Comprometimento de Chave ou Backup):**
   - *Detecção:* Auditoria de acesso ao host ou alerta de uso anômalo de API externa.
   - *Resposta:* Rotacionar credenciais nos provedores (NixPay, Telegram, WhatsApp), revogar todas as sessões em `admin_sessions` e executar rotina de rotação da chave mestra AES-256-GCM.

---

## 10. Observabilidade, SLIs/SLOs e Resiliência Operacional

### 10.1 Pilares de Telemetria, Logging Estruturado e Auditoria

Em um monólito modular single-node, observabilidade eficaz não exige uma pilha pesada de agentes distribuídos para entregar alta visibilidade:

1. **Logs Estruturados em JSON (`stdout`):** Todas as requisições HTTP, ticks de campanha com erro, eventos de circuit breaker, transições de `playwright-core` e reconciliações NixPay são emitidos em JSON estruturado com `timestamp`, `level`, `module`, `correlationId` e `durationMs` (nunca logando tokens, senhas ou PII completa — telefones são mascarados em logs de aplicação).
2. **Trilha de Auditoria Persistente (`activity_logs`):** Ações de negócio e segurança (login/logout admin, pausa/retomada de campanha, alteração de rate limit, confirmação de pagamento, bloqueio por opt-out, rejeição de HMAC) são gravadas de forma durável no SQLite e consultáveis diretamente no `AdminPanel`.
3. **Telemetria Real-Time (SSE) + Health Endpoint (`/api/health`):** O endpoint de saúde reporta conectividade SQLite (execução de `SELECT 1`), tamanho do arquivo WAL, número de clientes SSE conectados, contagem de instâncias `playwright-core` saudáveis e estado dos circuitos das integrações.

---

### 10.2 Definição de SLIs, SLOs e Error Budgets

| Domínio | SLI (Indicador de Nível de Serviço) | SLO (Objetivo) | Janela | Ação ao Consumir > 50% do Error Budget |
| :--- | :--- | :---: | :---: | :--- |
| **Funil Público & Checkout** | % de requisições `/api/public/*` com status `< 500` e latência `p95 < 250ms` | **99,9%** | 30 dias | Congelar novas features visuais; revisar Event Loop Lag e contenção SQLite |
| **Integridade de Despacho** | % de entregas em `campaign_deliveries` sem *double-send* lógico | **100,0%** | Contínuo | Incidente P0 imediato; auditoria de claim e constraints `UNIQUE` |
| **Conformidade Opt-Out** | % de leads em `suppression_list` bloqueados antes do envio | **100,0%** | Contínuo | Incidente P0 imediato; auditoria de normalização E.164 |
| **Webhooks NixPay** | % de webhooks válidos processados e persistidos em `< 500ms` | **99,95%** | 30 dias | Revisar latência de `BEGIN IMMEDIATE` e ativar reconciliação mais frequente |
| **Importação 12.000+ Leads** | Throughput sustentado sem travar funil público (`Event Loop Lag p99 < 50ms`) | **≥ 1.000 linhas/s** | Por job | Ajustar `batch_size` e intervalo de yield cooperativo |
| **Stream SSE (`AdminPanel`)** | Tempo de entrega de evento de domínio até escrita no socket SSE (`p95`) | **< 200ms** | 7 dias | Inspecionar backpressure de clientes lentos e frequência de broadcast |

---

### 10.3 Protocolo de Graceful Shutdown (`SIGTERM` / `SIGINT`)

Em atualizações via `docker compose up -d --build`, encerrar o processo abruptamente deixaria entregas presas em `PROCESSING`, processos Chromium órfãos e páginas pendentes no WAL. O DragonPlayer implementa uma sequência ordenada de **Graceful Shutdown** em 6 estágios:

```mermaid
flowchart TD
    Sig["Recebe SIGTERM / SIGINT<br/>(Marca isShuttingDown = true)"]
    S1["1. Para HTTP Server de aceitar novas conexões<br/>(mantém in-flight até concluir)"]
    S2["2. Pausa Scheduler de Campanhas e ImportEngine<br/>(aguarda micro-lote/envio in-flight concluir e grava cursor)"]
    S3["3. Emite evento SSE 'system.shutdown'<br/>e encerra conexões EventSource limpas"]
    S4["4. Encerra instâncias playwright-core ativas<br/>(salva snapshot se aplicável e fecha Chromium)"]
    S5["5. Executa PRAGMA wal_checkpoint(TRUNCATE)<br/>e fecha conexão node:sqlite"]
    S6["6. Encerra processo com exit(0)<br/>(Fail-safe timer força exit(1) se exceder grace period)"]

    Sig --> S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

---

## 11. Estratégia de Testes e Qualidade Contínua

### 11.1 Pirâmide de Testes com `node --test` e Qualidade Estática com `oxlint`

A estratégia de verificação do DragonPlayer prioriza **velocidade de feedback** e **fidelidade ao ambiente real** (usando o próprio `node:sqlite` em memória ou diretório temporário isolado em vez de mocks artificiais de banco de dados):

| Camada da Pirâmide | Ferramenta | Escopo Coberto | Tempo Alvo |
| :--- | :--- | :--- | :---: |
| **Análise Estática & Tipos** | `oxlint` + `tsc --noEmit` (TypeScript 7.1) | Regras de correção, imports mortos, segurança básica e checagem estrita de tipos full-stack | < 3 s |
| **Testes Unitários** | `node --test` + `node:assert` | Normalização E.164, cálculo de backoff+jitter, AES-256-GCM, HMAC-SHA-256, transições FSM | < 2 s |
| **Testes de Integração** | `node --test` + `node:sqlite` real | Claim atômico `BEGIN IMMEDIATE`, idempotência `campaign_id:lead_id`, supressão, webhooks NixPay, contratos Zod v4 | < 8 s |
| **Teste de Carga / Estresse** | `node --test` (suíte de stress 12k) | Ingestão gradual de **12.000+ leads**, pausa/retomada de cursor, concorrência de leitura/escrita e ausência de `SQLITE_BUSY` | < 15 s |

---

### 11.2 Cenário de Referência: Teste de Carga com 12.000 Leads

Para validar empiricamente os requisitos RNF-01 e RNF-04, a suíte automatizada inclui um cenário reproduzível de carga elevada com **12.000 registros sintéticos**:

1. **Geração Determinística:** Cria um lote sintético de 12.000 leads contendo propositalmente: registros válidos, telefones em formatos mistos (para testar normalização E.164), ~8% de duplicatas internas, ~3% de linhas malformadas e ~2% de contatos presentes na `SuppressionList`.
2. **Ingestão Gradual com Interrupção Simulada:** Inicia o `ImportJob`, aciona `PAUSE` no cursor ~4.000, valida que o progresso para exatamente no limite do micro-lote, executa `RESUME` e verifica integridade exata dos contadores finais (`inserted + duplicates + invalid == 12.000`).
3. **Concorrência de Campanha + Leitura Pública:** Dispara múltiplos ciclos concorrentes de claim atômico sobre os leads importados (com adaptador de canal mockado em memória) enquanto requisições concorrentes consultam rotas públicas e `suppression_list`, validando:
   - **Zero** erros `SQLITE_BUSY` não tratados;
   - **Zero** entregas duplicadas para o mesmo `campaign_id:lead_id`;
   - **100%** dos leads na `SuppressionList` marcados como `SUPPRESSED`;
   - Abertura exata do Circuit Breaker ao injetar sequência controlada de erros `429`/`503`.

---

## 12. Plano de Escalabilidade Horizontal e Evolução Arquitetural

### 12.1 Limites do Monólito Single-Node e Gatilhos Objetivos de Migração

A arquitetura single-node sobre `node:sqlite` WAL atende com folga a operação atual e de médio prazo (dezenas a centenas de milhares de leads e centenas de requisições/segundo em leitura). Em vez de escalar por especulação, o DragonPlayer define **gatilhos objetivos baseados em métricas reais** para iniciar a evolução horizontal:

| Métrica Observada | Limiar de Alerta | Limiar de Migração Arquitetural | Gargalo Indicado |
| :--- | :---: | :---: | :--- |
| **Escritas Transacionais/s no SQLite** | > 300 writes/s sustentados | > 800 writes/s com aumento de p95 > 100ms | Contenção de escritor único do SQLite |
| **Tamanho do Banco (`dragonplayer.db`)** | > 5 GB | > 15 GB | Tempo de `VACUUM INTO` e pressão de page cache |
| **Instâncias `playwright-core` Simultâneas** | > 6 instâncias ativas | > 10 instâncias ativas | Pressão de RAM/CPU do Chromium competindo com a API |
| **Disponibilidade Multi-AZ (HA Ativo-Ativo)** | Exigência contratual de 99,95%+ | Zero-downtime deploy obrigatório | Limitação inerente a nó único com volume local |

---

### 12.2 Roadmap de Evolução Sem Quebra de Contratos

Graças às fronteiras de interface definidas no Nível 4 (Seção 2.4) e na ADR-012, a migração para uma topologia distribuída ocorre em **3 fases incrementais**, preservando intactas as regras de domínio do `CampaignOrchestrator`, `ImportEngine`, `PaymentSvc` e todo o frontend React 19.3:

```mermaid
flowchart LR
    subgraph Phase0["Estado Atual (Single-Node Modular)"]
        P0App["DragonPlayer App<br/>Express 5 + Workers + Playwright"]
        P0DB[("node:sqlite WAL<br/>./server/data")]
        P0App --> P0DB
    end

    subgraph Phase1["Fase 1: Isolamento de Playwright"]
        P1App["DragonPlayer Core<br/>API + Scheduler + SQLite WAL"]
        P1PW["Playwright Worker Pool<br/>(Contêineres dedicados)"]
        P1App -->|"HTTP/gRPC Interno"| P1PW
    end

    subgraph Phase2["Fase 2: PostgreSQL + Redis/BullMQ"]
        P2API["API Stateless (N réplicas)<br/>Express 5 + SSE via Redis Pub/Sub"]
        P2Wrk["Campaign & Import Workers<br/>(BullMQ + Concorrência Horizontal)"]
        P2PG[("PostgreSQL 17<br/>FOR UPDATE SKIP LOCKED")]
        P2Red[("Redis 7+<br/>BullMQ + Rate Limit + Pub/Sub")]
        P2API & P2Wrk --> P2PG & P2Red
    end

    Phase0 -->|"Gatilho RAM/Chromium"| Phase1
    Phase1 -->|"Gatilho Write Throughput / HA"| Phase2
```

#### Mapeamento Direto de Contratos na Migração (SQLite -> PostgreSQL + Redis/BullMQ)

| Contrato Atual (Monólito) | Implementação Atual (`node:sqlite`) | Implementação Futura (Distribuída) | Impacto no Domínio / Frontend |
| :--- | :--- | :--- | :--- |
| **`DeliveryQueueRepository`** | `BEGIN IMMEDIATE` + `UPDATE ... RETURNING` | PostgreSQL `SELECT ... FOR UPDATE SKIP LOCKED` ou fila **BullMQ** | **Zero** alteração na assinatura do contrato |
| **`RateLimitGuard`** | Janela deslizante em memória + estado em `integrations` | **Redis** (Sliding Window Lua Script / Token Bucket distribuído) | **Zero** alteração no `CampaignOrchestrator` |
| **`DomainEventPublisher` / SSE** | Event Bus in-process -> `SseEventHub` local | **Redis Pub/Sub** -> fan-out para múltiplas réplicas SSE | **Zero** alteração no `adminStore` ou `EventSource` |
| **`BrowserSvc`** | Spawn local `playwright-core` em `./server/data` | Pool remoto de workers Chromium com storage cifrado em S3/MinIO | Mesmo contrato de estados FSM e eventos `browser.status` |
| **`SuppressionList` & Idempotência** | `UNIQUE(campaign_id:lead_id)` e índice SQLite | Mesmas constraints `UNIQUE` no PostgreSQL + cache L1/Redis | Invariantes de zero *double-send* preservadas integralmente |

---


## 13. Arquitetura de Segurança em Profundidade (STRIDE & Hardening)

Como o DragonPlayer expõe simultaneamente uma **superfície pública de aquisição e webhooks financeiros (NixPay)** e uma **superfície administrativa privilegiada** capaz de disparar campanhas em massa e operar instâncias autenticadas `playwright-core`, a segurança é tratada como propriedade estrutural em múltiplas camadas (*Defense-in-Depth*).

---

### 13.1 Modelagem de Ameaças (STRIDE)

A tabela abaixo mapeia sistematicamente as ameaças do modelo **STRIDE** aplicadas aos limites de confiança do DragonPlayer:

| Categoria STRIDE | Ameaça Concreta no DragonPlayer | Vetor de Ataque | Controle Arquitetural de Mitigação |
| :--- | :--- | :--- | :--- |
| **S — Spoofing** | Forjar webhook do NixPay simulando pagamento `PAID` | POST direto em `/api/webhooks/nixpay` sem assinatura legítima | Verificação obrigatória de **HMAC-SHA-256** sobre o *raw body* usando `crypto.timingSafeEqual`; rejeição imediata (`401`) com log em `activity_logs` |
| **S — Spoofing** | Sequestro de sessão do `AdminPanel` | Roubo de cookie via XSS ou vazamento de token no banco | Cookies `HttpOnly`, `SameSite=Strict/Lax`, `Secure` (em HTTPS); tabela `admin_sessions` armazena apenas `token_hash` (nunca o token em texto plano) |
| **T — Tampering** | Adulteração de credenciais cifradas ou snapshots `playwright-core` em `./server/data` | Modificação de bits no arquivo SQLite ou no arquivo de snapshot | **AES-256-GCM** (criptografia autenticada AEAD): qualquer adulteração invalida a *Auth Tag* de 128 bits e aborta a descriptografia |
| **T — Tampering** | Manipulação de preço/plano no payload do `Checkout` público | Visitante altera `amount_cents` no corpo JSON da requisição | Backend ignora valores monetários vindos do cliente; o valor é resolvido exclusivamente no servidor pelo `plan_code` validado com Zod v4 |
| **R — Repudiation** | Operador contesta pausa de campanha, exclusão de opt-out ou alteração de integração | Ação administrativa sem rastreabilidade | Tabela append-only `activity_logs` registra `actor_id`, `action`, `entity_type`, `entity_id`, `metadata_json` e timestamp UTC em toda mutação sensível |
| **I — Information Disclosure** | Vazamento de tokens Telegram/WhatsApp/NixPay via resposta da API admin ou logs | Serialização acidental de objeto de banco em resposta REST ou `console.error` | DTOs de saída mascaram segredos (`***last4`); logs estruturados redigem chaves, headers `Authorization` e mascaram PII de leads |
| **I — Information Disclosure** | Exposição de código administrativo ou rotas internas ao visitante público | Bundle monolítico baixado na landing page | Code-splitting no Vite 8.4 isola o chunk do `AdminPanel` atrás de lazy-loading; todas as rotas `/api/admin/*` exigem sessão validada no backend |
| **D — Denial of Service** | Flood de formulários no `FreeTrialFunnel` ou upload de arquivo gigante no Multer | Botnet enviando milhares de POSTs ou CSV de 2 GB | Rate limiting por IP na borda Express 5, limites rígidos de payload JSON/Multer (`fileSize` e `fields`), processamento streaming em micro-lotes |
| **D — Denial of Service** | Exaustão de RAM por abertura excessiva de instâncias `playwright-core` ou SSE | Múltiplas abas SSE ou spawn descontrolado de Chromium | Limite rígido de instâncias Playwright concorrentes, detecção de *slow consumers* SSE com desconexão proativa e cleanup de sockets |
| **E — Elevation of Privilege** | SSRF via configuração de URL de webhook externo apontando para rede interna (`127.0.0.1`, `169.254.169.254`) | Operador ou conta comprometida cadastra webhook apontando para metadata cloud/localhost | Validador de URL de saída bloqueia esquemas não-HTTP(S), IPs privados/loopback/link-local e resolve DNS antes da conexão |

---

### 13.2 Envelope Criptográfico AES-256-GCM e Gestão de Chaves

Todos os segredos persistidos em `integrations.credentials_enc` e os arquivos de snapshot de sessão do `playwright-core` adotam um formato de envelope versionado e autodescritivo:

```text
Formato Conceitual do Envelope Cifrado (NDA-safe):
<key_version>:<iv_base64url_12bytes>:<auth_tag_base64url_16bytes>:<ciphertext_base64url>
```

#### Propriedades Criptográficas Garantidas

1. **Unicidade Absoluta de Nonce/IV:** Cada operação de cifragem gera um IV criptograficamente aleatório de **96 bits (12 bytes)** via `crypto.randomBytes(12)`. Jamais há reutilização de par `(chave, IV)`, preservando a segurança formal do modo GCM.
2. **AAD (Additional Authenticated Data):** O `integration_id` ou `instance_id` é vinculado como AAD na operação GCM, impedindo ataques de transplante de ciphertext (*ciphertext swapping* entre registros distintos do banco).
3. **Versionamento para Rotação Sem Downtime:** O prefixo `<key_version>` (ex.: `v1`, `v2`) permite manter simultaneamente a chave antiga (apenas para leitura durante a janela de migração) e a nova chave (para todas as novas escritas), permitindo rotação progressiva sem indisponibilidade.
4. **Higiene de Chave Mestra:** A chave mestra de 256 bits (`ENCRYPTION_MASTER_KEY`) é injetada exclusivamente via ambiente de runtime/secret manager, validada no boot do servidor (fail-fast se ausente ou com entropia insuficiente) e nunca gravada no repositório ou em `./server/data`.

---

### 13.3 Hardening HTTP (Helmet v9), Sessões Admin e Segurança de Uploads (Multer)

| Camada | Configuração de Hardening Aplicada | Proteção Alcançada |
| :--- | :--- | :--- |
| **Helmet v9 (Headers HTTP)** | `Content-Security-Policy` restritiva, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`, remoção de `X-Powered-By` | Mitiga XSS, clickjacking, MIME sniffing e fingerprinting de versão do Express |
| **Autenticação `AdminSessions`** | Token opaco de 256 bits de entropia -> armazenado como `HMAC-SHA-256(token)` em `admin_sessions`; expiração deslizante com teto absoluto (`max_lifetime`) e revogação instantânea | Impede uso de tokens em caso de leitura indevida do banco e garante logout efetivo em todos os dispositivos |
| **Uploads de Importação (Multer)** | Armazenamento em disco temporário dentro de `./server/data/uploads` com nome gerado via UUID (nunca usando `originalname` no path), filtro estrito de extensão/MIME (`text/csv`, `application/json`) e teto de tamanho | Elimina *Path Traversal*, *memory exhaustion* por buffer em RAM e upload de executáveis |
| **Validação de Borda (Zod v4)** | `.strict()` em payloads administrativos e coerção controlada em query params; stripping automático de campos desconhecidos | Previne *Mass Assignment* e poluição de propriedades |

---

## 14. Arquitetura de Integrações Externas e Contratos de API

### 14.1 Matriz Comparativa dos Adaptadores Externos

Cada adaptador implementa isolamento de falhas, timeouts explícitos via `AbortSignal.timeout(ms)` nativo do Node.js 24 e tradução padronizada de erros HTTP para a taxonomia interna do motor de campanhas (`TRANSIENT`, `AUTH_ERROR`, `HARD_BOUNCE`, `RATE_LIMITED`).

| Adaptador | Protocolo & Auth | Timeout Padrão | Política de Idempotência | Erros que Abrem Circuit Breaker | Erros de Hard Bounce (Não Abrem Circuito) |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`NixPayAdapter`** | HTTPS REST + Bearer/API Key (AES-256-GCM) + Webhook HMAC-SHA-256 | 10 s | `idempotency_key` no header de criação de cobrança + `external_id` no webhook | `5xx` sustentado, `401/403` | `400/422` (CPF/dados inválidos do pagador) |
| **`TelegramChannelAdapter`** | HTTPS REST (`Bot API` com token cifrado) | 8 s | `campaign_id:lead_id` no banco; respeita `retry_after` em `429` | `401` (token revogado), `429` persistente, `5xx` | `403` (`bot was blocked by the user`), `400` (`chat not found`) |
| **`WhatsAppChannelAdapter`** | HTTPS REST (WhatsApp Business Cloud API / Evolution API) | 12 s | `campaign_id:lead_id` + checagem de estado da instância conectada | `401/403`, instância desconectada, `429` persistente, `5xx` | Número sem conta WhatsApp / formato rejeitado |
| **`WebhookChannelAdapter`** | HTTPS POST + `X-DragonPlayer-Signature` (HMAC-SHA-256) + `X-DragonPlayer-Timestamp` | 8 s | Header `X-Idempotency-Key: <campaign_id>:<lead_id>` enviado ao receptor | `5xx` consecutivo, timeout persistente, DNS failure | `400/410` (endpoint receptor rejeitou permanentemente) |

---

### 14.2 Catálogo Conceitual de Contratos de API (Express 5.3 + Zod v4)

O resumo abaixo apresenta a organização conceitual das rotas expostas pelo backend na porta `3001` (rotas e campos simplificados sob NDA):

#### A. Rotas Públicas (Funil de Conversão & Checkout)

| Método | Rota Conceitual | Validação / Proteção | Responsabilidade |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/health` | Rate limit leve | Healthcheck para Docker/Load Balancer (SQLite WAL, SSE, Playwright) |
| `POST` | `/api/public/leads` | Zod v4 + Rate limit IP | Captura de lead do `FreeTrialFunnel` com normalização E.164 e atribuição UTM |
| `POST` | `/api/public/checkout` | Zod v4 + Rate limit IP | Cria transação `NixPayPayment` (`PENDING`) a partir de `plan_code` server-side |
| `GET` | `/api/public/checkout/:id/status` | Token de consulta efêmero | Permite à tela `Checkout` confirmar pagamento sem expor PII do lead |
| `POST` | `/api/public/opt-out` | Zod v4 + Rate limit IP | Registra descadastro imediato na `suppression_list` e atualiza status do lead |

#### B. Rotas de Webhooks de Entrada

| Método | Rota Conceitual | Validação / Proteção | Responsabilidade |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/webhooks/nixpay` | Raw body + HMAC-SHA-256 (`timingSafeEqual`) | Processa `PAID`, `EXPIRED`, `REFUNDED` de forma idempotente em `BEGIN IMMEDIATE` |
| `POST` | `/api/webhooks/inbound/:sourceId` | Secret por `CaptureSource` + Zod v4 | Ingestão programática de leads provenientes de anúncios/parceiros externos |

#### C. Rotas Administrativas (`AdminPanel` — Sessão Autenticada)

| Método | Rota Conceitual | Middleware | Responsabilidade |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/admin/auth/login` & `/logout` | Rate limit estrito + Zod v4 | Emissão e revogação de `AdminSessions` |
| `GET` | `/api/admin/events` | Auth Session | Stream **SSE** multiplexado (`server/events/sse.ts`) |
| `GET/POST/PATCH` | `/api/admin/leads` | Auth Session + Zod v4 | Listagem paginada, filtros, tags e gestão manual de leads |
| `POST/GET` | `/api/admin/imports` | Auth + Multer + Zod v4 | Upload de arquivo 12k+ leads e criação de `ImportJob` |
| `POST` | `/api/admin/imports/:id/{pause,resume,cancel}` | Auth Session | Controle fino do cursor do motor de importação gradual |
| `GET/POST/PATCH` | `/api/admin/campaigns` | Auth Session + Zod v4 | CRUD de campanhas, segmentação, disparo, pausa e retomada pós-circuit breaker |
| `GET/POST/DELETE` | `/api/admin/suppression` | Auth Session + Zod v4 | Gestão auditada da `SuppressionList` |
| `GET/POST` | `/api/admin/browsers/:id/{start,stop,snapshot}` | Auth Session | Controle de ciclo de vida das instâncias `playwright-core` |
| `GET/POST/PATCH` | `/api/admin/integrations` | Auth Session + AES-256-GCM | Gestão cifrada de integrações e limites RPM/diário |
| `GET/POST` | `/api/admin/payments` & `/:id/reconcile` | Auth Session | Auditoria e reconciliação ativa de cobranças NixPay |
| `GET` | `/api/admin/logs` | Auth Session | Consulta paginada da trilha `ActivityLogs` |

---

### 14.3 Padrão de Segurança em Webhooks de Saída (Anti-Replay & Anti-SSRF)

Quando o DragonPlayer envia eventos para webhooks externos ou para o *Dragon Play Dashboard*, o `WebhookChannelAdapter` aplica três garantias de produção:

1. **Assinatura Anti-Replay:** Calcula `HMAC-SHA-256(secret, "${timestamp}.${rawJsonBody}")` e envia nos cabeçalhos `X-DragonPlayer-Timestamp` e `X-DragonPlayer-Signature`. Receptores validam a assinatura e rejeitam timestamps com desvio superior a 300 segundos.
2. **Idempotência Explícita:** Envia `X-Idempotency-Key: <campaign_id>:<lead_id>` (ou `payment:<payment_id>`) para permitir deduplicação trivial no sistema receptor.
3. **Prevenção de SSRF:** Antes de disparar a requisição, o adaptador resolve o hostname e bloqueia endereços em faixas reservadas (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `::1`, `fc00::/7`), impedindo acesso indevido a serviços internos do host Docker ou metadados de nuvem.

---

## 15. Infraestrutura Docker Compose, Volume Persistente e Operação Dia-2

### 15.1 Topologia de Deploy em Produção

Em produção, o contêiner `dragonplayer-app` (porta interna `3001`) é posicionado atrás de um proxy reverso com terminação TLS (ex.: Nginx ou Caddy) habilitado para **HTTP/2**, garantindo que múltiplas abas do `AdminPanel` compartilhem o mesmo túnel TCP sem atingir o limite de conexões SSE do HTTP/1.1.

```mermaid
flowchart LR
    Internet["Internet<br/>(Visitantes, Operadores, Webhooks NixPay)"]
    Proxy["Reverse Proxy TLS 1.3 / HTTP/2<br/>(Caddy / Nginx)<br/>X-Accel-Buffering: no p/ SSE"]

    subgraph Docker["Docker Compose Network"]
        App["Container: dragonplayer-app<br/>Node.js 24 LTS | Porta 3001<br/>Express 5.3 + Vite Dist + Playwright"]
    end

    Vol[("Host Volume Mount<br/>./server/data")]

    Internet -->|"HTTPS :443"| Proxy
    Proxy -->|"HTTP :3001 (keep-alive)"| App
    App <-->|"Bind Mount R/W"| Vol
```

---

### 15.2 Anatomia do Volume Persistente `./server/data` e Política de Backup (RPO / RTO)

Todo o estado durável do DragonPlayer concentra-se sob `./server/data`, simplificando snapshots, auditorias e migrações de servidor:

```text
./server/data/
├── dragonplayer.db            # Banco principal node:sqlite (modo WAL)
├── dragonplayer.db-wal        # Write-Ahead Log ativo (checkpoint automático)
├── dragonplayer.db-shm        # Índice de memória compartilhada WAL
├── backups/                   # Snapshots quentes consistentes (VACUUM INTO)
│   └── dragonplayer-YYYYMMDD-HHMM.db
├── browser-profiles/          # Diretórios isolados user-data/<instance_id> (playwright-core)
│   └── <instance_id>/
├── browser-snapshots/         # Snapshots de sessão cifrados em AES-256-GCM
│   └── <instance_id>.enc
└── uploads/                   # Staging temporário Multer (limpo após ImportJob)
```

#### Metas de Recuperação de Desastres (DR)

| Parâmetro | Meta Operacional | Procedimento |
| :--- | :---: | :--- |
| **RPO (Recovery Point Objective)** | **≤ 1 hora** (ou ≤ 15 min com cron frequente) | Rotina agendada executa `VACUUM INTO` para `./server/data/backups/` seguido de sincronização cifrada offsite (ex.: S3/R2/Backblaze) |
| **RTO (Recovery Time Objective)** | **≤ 15 minutos** | Provisionar imagem Docker, restaurar arquivo `.db` + diretório `browser-snapshots/` + variáveis `.env` (incluindo `ENCRYPTION_MASTER_KEY`) e subir `docker compose up -d` |
| **Validação de Backup** | **Semanal** | Teste automatizado executa `PRAGMA integrity_check;` no backup restaurado em contêiner efêmero |

---

### 15.3 Variáveis de Ambiente Críticas (Sem Segredos)

| Variável | Obrigatória | Propósito Arquitetural |
| :--- | :---: | :--- |
| `PORT` | Não (padrão `3001`) | Porta de escuta HTTP do Express 5.3 |
| `NODE_ENV` | Sim (`production`) | Ativa otimizações de cache estático, cookies seguros e supressão de stack traces na borda |
| `DATA_DIR` | Não (`./server/data`) | Raiz do volume persistente para SQLite, perfis Playwright, snapshots e uploads |
| `ENCRYPTION_MASTER_KEY` | **Sim** | Chave mestra 256-bit para AES-256-GCM de credenciais e snapshots de navegador |
| `SESSION_HMAC_SECRET` | **Sim** | Segredo para hashing de tokens em `admin_sessions` |
| `NIXPAY_WEBHOOK_SECRET` | **Sim** | Chave compartilhada para validação HMAC-SHA-256 dos webhooks NixPay |
| `MAX_BROWSER_INSTANCES` | Não (padrão `4`) | Teto de concorrência de instâncias Chromium para proteção de RAM |
| `SHUTDOWN_GRACE_MS` | Não (padrão `15000`) | Tempo máximo de drenagem no Graceful Shutdown (alinhado ao `stop_grace_period` do Compose) |

---

### 15.4 Matriz de Diagnóstico Rápido em Produção (Operação Dia-2)

| Sintoma Observado | Causa Provável | Verificação Imediata | Ação Corretiva |
| :--- | :--- | :--- | :--- |
| **Campanha mudou para `AUTO_PAUSED`** | Circuit Breaker atingiu N falhas consecutivas do provedor | Consultar `activity_logs` e aba *Integrações* para código HTTP (`401`/`403`/`429`) | Renovar credencial/sessão ou reduzir `rpm_limit`; clicar em *Retomar* |
| **Barra de progresso SSE congelada no `AdminPanel`** | Buffering no proxy reverso ou idle timeout < 25s | Inspecionar headers da resposta `/api/admin/events` (`X-Accel-Buffering: no`) | Desativar `proxy_buffering` no Nginx e confirmar HTTP/2 ativo |
| **Importação de 12k leads pausada após deploy** | Graceful shutdown salvou `cursor_row` antes do restart | Verificar status e `cursor_row` na aba *Importação* | Acionar *Retomar* (continua exatamente da linha seguinte sem duplicar) |
| **Instância `playwright-core` em `ERROR` após queda** | `SingletonLock` órfão ou sessão expirada | Verificar `last_health_at` e logs do `BrowserSvc` | Reiniciar instância (limpa lock órfão) ou restaurar snapshot cifrado / refazer pareamento |
| **Cliente pagou PIX NixPay mas status segue `PENDING`** | Webhook perdido por instabilidade de rede externa | Checar `activity_logs` por falhas HMAC ou ausência de POST | Aguardar reconciliador automático ou acionar *Reconciliar* na aba *Pagamentos* |
| **Crescimento acelerado de `./server/data`** | Arquivo `.db-wal` não checkpointado ou resíduos de upload | Verificar tamanho de `.db-wal` e `./server/data/uploads` | Executar `PRAGMA wal_checkpoint(TRUNCATE)` e expurgar staging órfão |

---


## 16. Deep-Dive: Pipeline de Importação Gradual (12.000+ Leads) e Higienização

A ingestão de bases externas de leads (exportadas de planilhas Excel, CRMs legados, formulários de anúncios ou parceiros) é uma das operações mais críticas para a equipe de Growth da Dragon Play. Diferente de um simples endpoint `POST /import` síncrono, o **Gradual Import Engine** do DragonPlayer foi projetado como um **pipeline streaming resiliente com estado persistido por cursor**, capaz de ingerir **12.000+ registros** sem degradar a experiência do visitante no `HeroSection`, `FreeTrialFunnel` ou `Checkout`.

---

### 16.1 Arquitetura do Pipeline em Estágios

```mermaid
flowchart LR
    Upload["1. Upload Multer<br/>(Disk Staging UUID)<br/>MIME & Size Guard"]
    Stream["2. Streaming Parser<br/>(CSV / JSON Line-by-Line)<br/>Skip até cursor_row"]
    Norm["3. Normalização<br/>(UTF-8 BOM, E.164 BR,<br/>Email Trim/Lower)"]
    Valid["4. Validação Zod v4<br/>(Schema por Registro)<br/>Separa Inválidos"]
    Batch["5. Buffer Micro-Lote<br/>(100–250 registros)<br/>Deduplicação Intra-Lote"]
    Commit["6. TX BEGIN IMMEDIATE<br/>Upsert Leads +<br/>cursor_row += N"]
    Yield["7. Yield Cooperativo<br/>(setImmediate) +<br/>SSE Throttled (250ms)"]

    Upload --> Stream --> Norm --> Valid --> Batch --> Commit --> Yield
    Yield -->|"Próximo micro-lote (se status == RUNNING)"| Stream
```

#### Garantias Estruturais de Cada Estágio

1. **Estágio 1 — Staging Seguro em Disco (`Multer`):** O arquivo nunca é carregado integralmente em `Buffer` na RAM. Ele é gravado em `./server/data/uploads/<uuid>.tmp` e o registro `import_jobs` é criado com `status = 'QUEUED'`, `cursor_row = 0` e `total_rows` calculado por leitura streaming leve. A resposta HTTP retorna `202 Accepted` imediatamente com o `jobId`.
2. **Estágio 2 — Leitura Streaming com Posicionamento por Cursor:** Ao iniciar ou retomar (`PAUSED -> RUNNING`), o parser lê o arquivo em fluxo constante ($O(1)$ de memória), descartando rapidamente linhas anteriores a `cursor_row` já comitadas.
3. **Estágio 3 — Normalização Canônica:** Antes de qualquer validação ou consulta ao SQLite, cada campo passa por regras determinísticas de limpeza (detalhadas na Seção 16.3).
4. **Estágio 4 — Isolamento de Registros Inválidos:** Falhas de validação Zod v4 em uma linha específica **nunca** abortam o lote de 12.000 registros. O registro é contabilizado em `invalid_rows` e uma amostra estruturada dos motivos de rejeição (ex.: `INVALID_PHONE_LENGTH`, `MISSING_CONTACT`) é preservada para diagnóstico no `AdminPanel`.
5. **Estágio 5 — Deduplicação Intra-Lote e Inter-Base:** Duplicatas presentes dentro do próprio arquivo CSV são filtradas em memória antes do commit do micro-lote; duplicatas já existentes na tabela `leads` são resolvidas via política configurável do job (`SKIP_EXISTING` ou `MERGE_TAGS_ONLY`), respeitando a constraint `UNIQUE(canonical_phone)`.
6. **Estágio 6 — Atomicidade de Lote + Cursor:** A gravação dos 100–250 leads válidos e a atualização `UPDATE import_jobs SET cursor_row = :new_cursor, inserted_rows = ...` ocorrem **na mesma transação `BEGIN IMMEDIATE`**. Isso garante a invariante fundamental: o cursor jamais avança sem os dados estarem duravelmente no WAL, e os dados jamais são comitados sem o cursor avançar.
7. **Estágio 7 — Yield Cooperativo e Telemetria Throttled:** Entre um micro-lote e o próximo, o motor cede o controle ao event loop do Node.js (`setImmediate`) e verifica se o operador acionou `PAUSED` ou `CANCELLED` (ou se o servidor entrou em `isShuttingDown`). Eventos `import.progress` são agregados com *throttle* mínimo de 250ms para não inundar o stream SSE.

---

### 16.2 Comparativo de Engenharia: Bulk Insert Monolítico vs. Micro-Lotes com Cursor

| Dimensão | Bulk Insert Monolítico (Descartado) | Micro-Lotes Graduais com Cursor (Adotado) |
| :--- | :--- | :--- |
| **Impacto no Event Loop** | Congela o processo por vários segundos durante parsing + TX única | Event Loop Lag mantido abaixo de **20ms** (`p99 < 50ms`) |
| **Impacto no Funil Público** | Requisições `POST /api/public/checkout` sofrem timeout ou `SQLITE_BUSY` | Funil público mantém latência `p95 < 100ms` durante importação |
| **Consumo de Memória (RAM)** | Proporcional ao tamanho do arquivo ($O(N)$) | Constante ($O(1)$, proporcional apenas ao `batch_size`) |
| **Tolerância a Restart / Deploy** | Perde 100% do progresso ou exige reprocessamento manual completo | Retoma exatamente da linha `cursor_row + 1` sem duplicar |
| **Controle Operacional** | Impossível pausar no meio da operação | Suporte nativo a **Pausar**, **Retomar** e **Cancelar** ao vivo |
| **Experiência no `AdminPanel`** | Spinner travado até timeout ou conclusão abrupta | Barra de progresso fluida via SSE com contadores e ETA em tempo real |

---

### 16.3 Matriz de Higienização e Tratamento de Casos de Borda Reais

Planilhas reais de marketing digital contêm inconsistências severas de formatação. O estágio de normalização do DragonPlayer trata sistematicamente os seguintes cenários:

| Caso de Borda Real | Exemplo de Entrada Bruta | Transformação Canônica Aplicada | Resultado / Ação |
| :--- | :--- | :--- | :--- |
| **UTF-8 BOM do Excel** | `\uFEFFnome;telefone;email` | Remoção automática de BOM no primeiro chunk e detecção de delimitador (`,` vs `;`) | Mapeamento correto da primeira coluna sem corromper o header |
| **Telefone BR sem DDI** | `(11) 98765-4321` ou `11987654321` | Remoção de não-dígitos + prefixo `+55` (quando DDI padrão BR habilitado) | `+5511987654321` (E.164 válido) |
| **Telefone BR com DDI sem `+`** | `5511987654321` | Normalização para prefixo `+` quando comprimento corresponde ao padrão E.164 BR | `+5511987654321` |
| **Celular BR antigo (8 dígitos)** | `+55 11 8765-4321` | Sinalização controlada conforme regra de DDD/região ou validação estrita | Normalizado ou marcado como `INVALID_PHONE_FORMAT` conforme política |
| **Notação Científica do Excel** | `5,51199E+12` | Detectado como corrupção irreversível de dígitos pelo validador | Rejeitado em `invalid_rows` com motivo `EXCEL_SCIENTIFIC_NOTATION` |
| **E-mail com espaços/maiúsculas** | `  Cliente.VIP@Gmail.COM ` | `trim().toLowerCase()` + validação RFC simplificada via Zod v4 | `cliente.vip@gmail.com` |
| **Lead já na `SuppressionList`** | Telefone presente na blocklist | Lead pode ser armazenado para histórico, mas mantém flag/status `SUPPRESSED` | Bloqueado automaticamente em qualquer campanha futura |
| **Linhas em branco / rodapé** | `;;;` ou `Total: 12000` | Filtradas silenciosamente como linhas vazias/não-contato | Não geram erro fatal nem poluem a base |

---

## 17. Deep-Dive: Isolamento `playwright-core`, Sizing de Memória e Snapshots Cifrados

Executar instâncias reais de navegador Chromium via **`playwright-core`** dentro do mesmo ambiente containerizado de uma API Node.js exige rigor de engenharia de sistemas: o Chromium é um aplicativo multiprocesso faminto por RAM e `/dev/shm` que, sem governança estrita, pode causar *OOM Kill* do contêiner ou corrupção de perfis de usuário.

---

### 17.1 Fluxo Completo de Inicialização, Restauração de Snapshot e Auto-Recovery

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Operador (AdminPanel)
    participant API as Express 5.3 API
    participant Svc as BrowserSvc (playwright-core)
    participant Crypto as CryptoSvc (AES-256-GCM)
    participant FS as Volume ./server/data
    participant Chrome as Processo Chromium Isolado
    participant SSE as SSE Hub

    Admin->>API: POST /api/admin/browsers/:id/start
    API->>Svc: startInstance(instanceId)
    Svc->>Svc: Verifica teto MAX_BROWSER_INSTANCES e limpa SingletonLock órfão
    Svc->>SSE: Emite browser.status = STARTING

    alt Snapshot cifrado existe e user-data precisa hidratação
        Svc->>FS: Lê browser-snapshots/<id>.enc
        Svc->>Crypto: decrypt(envelope, AAD = instanceId)
        Crypto-->>Svc: Estado de sessão restaurado em memória
    end

    Svc->>Chrome: launchPersistentContext(user-data/<id>, hardenedFlags)
    Chrome-->>Svc: Contexto pronto (PID registrado no SQLite)

    Svc->>Chrome: Executa probe de sessão autenticada
    alt Sessão válida
        Svc->>SSE: Emite browser.status = READY
    else Sessão ausente ou expirada
        Svc->>SSE: Emite browser.status = AUTH_REQUIRED (aguarda pareamento/login)
        Note over Admin,Chrome: Operador conclui autenticação no painel
        Svc->>Chrome: Extrai storageState serializável
        Svc->>Crypto: encrypt(storageState, AAD = instanceId)
        Crypto-->>Svc: Envelope v1:<iv>:<tag>:<ciphertext>
        Svc->>FS: Write-to-temp + rename atômico -> browser-snapshots/<id>.enc
        Svc->>SSE: Emite browser.status = READY
    end
```

---

### 17.2 Orçamento de Memória e Sizing do Contêiner Docker Compose

Para garantir previsibilidade operacional em VPS ou servidores dedicados rodando Docker Compose na porta `3001`, o dimensionamento de memória e memória compartilhada (`/dev/shm`) segue a matriz abaixo:

| Componente no Contêiner | Consumo Base (Idle) | Consumo Sob Pico (Carga) | Recomendação de Provisionamento |
| :--- | :---: | :---: | :--- |
| **Node.js 24 + Express 5.3 + SSE** | ~90 MB | ~220 MB (importação 12k + campanhas) | `--max-old-space-size=512` a `1024` |
| **`node:sqlite` (Page Cache + WAL)** | ~32 MB | ~64 MB | `PRAGMA cache_size = -32000` |
| **Cada Instância `playwright-core`** | ~220 MB | ~450 MB (dependendo da página ativa) | Limitar `MAX_BROWSER_INSTANCES` (ex.: 2–4 por nó de 4 GB) |
| **Memória Compartilhada (`/dev/shm`)** | — | Crítico p/ renderização Chromium | Configurar `shm_size: '512m'` ou `'1gb'` no Docker Compose (evita crash `Aw, Snap!` do padrão 64 MB do Docker) |

#### Tabela de Sizing Recomendado por Perfil de Operação

| Perfil Operacional | Leads na Base | Instâncias Playwright Ativas | vCPU Recomendada | RAM Recomendada | Disco (`./server/data`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Growth Inicial** | Até 50.000 | 1 – 2 | 2 vCPUs | 2 GB – 4 GB | 20 GB SSD |
| **Operação Padrão Dragon Play** | 50.000 – 250.000 | 2 – 4 | 4 vCPUs | 4 GB – 8 GB | 50 GB NVMe |
| **Alto Volume (Pré-Migração Fase 1)** | 250.000 – 1.000.000 | 4 – 6 | 4 – 8 vCPUs | 8 GB – 16 GB | 100 GB NVMe |

---

### 17.3 Hardening de Flags Chromium e Manutenção de Diretórios `user-data`

1. **Flags de Estabilidade em Contêiner Linux:** O spawn via `playwright-core` utiliza flags ajustadas para ambientes containerizados sem display físico (headless por padrão, desativação de GPU por hardware quando ausente, proteção contra exaustão de `/dev/shm` e isolamento de processo por instância).
2. **Higienização Seletiva de Cache (`user-data`):** Perfis persistentes do Chromium acumulam centenas de megabytes em subdiretórios temporários (`Cache/`, `Code Cache/`, `GPUCache/`, `Service Worker/CacheStorage/`). Durante o ciclo de parada limpa (`STOPPED`), uma rotina controlada pode purgar esses caches descartáveis preservando integralmente os bancos de autenticação (`Cookies`, `Local Storage`, `IndexedDB`), mantendo o volume `./server/data` enxuto ao longo de meses de operação.
3. **Expurgo Seguro na Exclusão de Instância:** Quando uma instância é removida permanentemente no `AdminPanel`, o `BrowserSvc` garante o encerramento do PID, remove recursivamente o diretório `browser-profiles/<instance_id>` e exclui o snapshot `browser-snapshots/<instance_id>.enc`, registrando a operação em `activity_logs`.

---


## 18. Governança de Dados, Privacidade (LGPD) e Ciclo de Vida de PII

Por operar diretamente com dados pessoais de potenciais clientes (nome, telefone, e-mail, origem UTM e histórico de pagamento NixPay), o DragonPlayer incorpora princípios de **Privacy by Design** diretamente no modelo de dados e nos fluxos operacionais.

---

### 18.1 Inventário de Dados Sensíveis (PII) e Classificação

| Entidade / Campo | Classificação | Proteção em Repouso | Proteção em Logs & SSE | Retenção Recomendada |
| :--- | :---: | :--- | :--- | :--- |
| `leads.full_name`, `canonical_phone`, `canonical_email` | **PII Padrão** | Volume `./server/data` com permissão restrita; deduplicação canônica | Mascaramento parcial em logs JSON (`+5511****4321`) | Enquanto houver base legal ou até pedido de exclusão/anonimização |
| `suppression_list.canonical_value` | **PII de Compliance** | Armazenada para impedir re-contato indevido | Apenas contagem e ID em métricas SSE | **Permanente** (obrigatória para honrar opt-out mesmo em futuras importações de 12k leads) |
| `integrations.credentials_enc` | **Segredo Crítico** | **AES-256-GCM** com AAD + chave mestra em env | **Nunca** logada; mascarada na API admin | Revogada/excluída imediatamente ao remover integração |
| `browser-snapshots/*.enc` | **Sessão Crítica** | **AES-256-GCM** com AAD + write-rename atômico | Apenas `instanceId` e `status` no SSE | Excluída no purge da instância |
| `nixpay_payments` | **Dado Financeiro** | Sem dados de cartão (tokenização exclusiva no NixPay) | Apenas `paymentId`, `status` e `amountCents` | 5 anos (auditoria fiscal/financeira) |
| `admin_sessions.token_hash` | **Credencial** | Apenas hash **HMAC-SHA-256** (token bruto nunca persistido) | Nunca emitida em logs ou SSE | Expurgo automático após expiração/revogação |

---

### 18.2 Fluxo de Direitos do Titular (Opt-Out e Anonimização Segura)

Um dilema clássico de engenharia em sistemas de marketing sob LGPD é conciliar o **direito ao esquecimento (anonimização/exclusão)** com a **garantia de não voltar a contatar o titular** caso o telefone dele apareça em uma planilha importada 3 meses depois.

No DragonPlayer, esse requisito é resolvido por **separação estrutural entre cadastro de marketing (`leads`) e barreira de bloqueio (`suppression_list`)**:

1. **Solicitação de Opt-Out (`POST /api/public/opt-out` ou ação administrativa):**
   - Insere imediatamente a chave normalizada (E.164 / e-mail) em `suppression_list` dentro de `BEGIN IMMEDIATE`.
   - Atualiza `leads.status = 'SUPPRESSED'`.
   - Qualquer entrega em `campaign_deliveries` ainda pendente ou agendada será bloqueada na checagem síncrona em tempo de despacho (`SUPPRESSED`).
2. **Solicitação de Anonimização / Exclusão de PII:**
   - Remove `full_name`, `tags_json` e metadados de perfil do registro em `leads`, substituindo identificadores por marcadores anonimizados.
   - Mantém o registro financeiro mínimo em `nixpay_payments` (quando houver obrigação legal/fiscal) desvinculado de dados promocionais.
   - Preserva o bloqueio mínimo necessário na `suppression_list` (ou seu hash HMAC determinístico quando a política exigir bloqueio *zero-PII*) para impedir reimportação futura.

---

### 18.3 Segregação de Dados de Telemetria vs. Dados Pessoais

- Eventos transmitidos via **SSE (`server/events/sse.ts`)** carregam prioritariamente contadores agregados, identificadores UUID e estados de máquina (`jobId`, `campaignId`, `instanceId`, `paymentId`), evitando trafegar listas completas de PII desnecessariamente no stream contínuo.
- O `AdminPanel` realiza busca paginada sob demanda via `automationApi` apenas quando o operador abre explicitamente a aba de *Leads* ou inspeciona um registro específico, reduzindo a exposição de dados em memória no navegador.

---

## 19. Convenções de Engenharia, Glossário Arquitetural e Checklist de Revisão

Para manter a coerência arquitetural do monólito modular ao longo de novas entregas e facilitar o onboarding de engenheiros sêniores, o DragonPlayer adota um conjunto objetivo de invariantes verificáveis em toda revisão de código (*Pull Request*).

---

### 19.1 Checklist Arquitetural de Revisão de PR (Invariantes Não-Negociáveis)

| # | Invariante Arquitetural | Como Verificar na Revisão de Código | Consequência se Violada |
| :---: | :--- | :--- | :--- |
| **1** | **Zero I/O Externo dentro de Transação SQLite** | Confirmar que nenhum `fetch`, chamada Playwright ou I/O de disco ocorre entre `BEGIN IMMEDIATE` e `COMMIT` | Bloqueio do escritor único (`SQLITE_BUSY`) e travamento do funil público |
| **2** | **`BEGIN IMMEDIATE` em Todo Read-Then-Write** | Verificar se claims de fila, avanços de cursor e transições de pagamento usam explicitamente `BEGIN IMMEDIATE` | Deadlock silencioso de promoção de lock (`SHARED -> RESERVED`) |
| **3** | **Validação Zod v4 em Toda Fronteira HTTP** | Confirmar schema Zod v4 para `body`, `query` e `params` em todas as rotas Express 5.3 | Risco de *Mass Assignment*, erros `500` não tratados e dados corrompidos |
| **4** | **Checagem de `SuppressionList` Antes do Envio** | Garantir que nenhum adaptador de canal é invocado sem passar pelo guard de supressão | Violação de opt-out/LGPD e risco de bloqueio de conta WhatsApp/Telegram |
| **5** | **Chave `campaign_id:lead_id` Preservada** | Verificar que novos fluxos de disparo respeitam `UNIQUE(idempotency_key)` | Risco de *double-send* sob concorrência ou restart |
| **6** | **Isolamento de Bundle Público vs. Admin** | Validar no build Vite 8.4 que componentes de `AdminPanel`/`adminStore` não entram no chunk inicial | Degradação de LCP/INP no funil pago e aumento do CAC |
| **7** | **Segredos Sempre Cifrados e Mascarados** | Verificar uso de `CryptoSvc` (AES-256-GCM) na persistência e ausência de segredos em logs/DTOs | Exposição crítica de credenciais NixPay/Telegram/WhatsApp |
| **8** | **Verificação Estática + Testes Verdes** | `oxlint` sem erros, `tsc --noEmit` limpo e `node --test` (incluindo suíte 12k) passando | Regressões de contrato e quebra de garantias de concorrência |

---

### 19.2 Glossário Arquitetural do Sistema

| Termo | Definição no Contexto do DragonPlayer |
| :--- | :--- |
| **AAD (Additional Authenticated Data)** | Metadado não cifrado, porém autenticado criptograficamente no AES-256-GCM (ex.: `integration_id`), impedindo troca de ciphertexts entre registros. |
| **Atomic Claim (`BEGIN IMMEDIATE`)** | Padrão transacional SQLite em modo WAL que seleciona e marca entregas como `PROCESSING` com `lease_expires_at` em uma única operação indivisível. |
| **Circuit Breaker (`AUTO_PAUSED`)** | Mecanismo de proteção por integração que interrompe automaticamente campanhas após N falhas consecutivas de provedor, preservando a reputação do canal. |
| **Cursor Persistido (`cursor_row`)** | Ponteiro inteiro salvo atomicamente em `import_jobs` a cada micro-lote, permitindo pausa, retomada e recuperação exata pós-restart em importações de 12.000+ leads. |
| **Dragon Play Dashboard** | Sistema irmão da mesma organização focado na operação core pós-venda e administração de clientes ativos, desacoplado do funil de aquisição do DragonPlayer. |
| **Full Jitter Backoff** | Estratégia de retentativa exponencial com aleatorização controlada que espalha reenvios no tempo, evitando picos simultâneos (*thundering herd*) nas APIs externas. |
| **Idempotency Key (`campaign_id:lead_id`)** | Chave determinística única que garante matematicamente no banco de dados que um lead receba no máximo um disparo efetivo por campanha. |
| **Lease Reaper** | Rotina executada no ciclo do scheduler que detecta registros presos em `PROCESSING` após expiração de `lease_expires_at` (ex.: após `SIGKILL`). |
| **NixPay** | Gateway de pagamento integrado ao `Checkout` do DragonPlayer, com confirmação assíncrona via webhooks assinados em HMAC-SHA-256 e reconciliação ativa. |
| **Snapshot Cifrado** | Backup atômico em AES-256-GCM do estado autenticado de uma instância `playwright-core`, armazenado fora do diretório `user-data` vivo para portabilidade e recuperação. |
| **SSE Multiplexado (`server/events/sse.ts`)** | Canal único HTTP `text/event-stream` por aba do `AdminPanel` que transporta múltiplos tópicos de telemetria com heartbeat de 25s e replay via `Last-Event-ID`. |
| **Suppression List (Opt-Out)** | Tabela soberana de bloqueio normalizada em E.164/e-mail consultada tanto no enfileiramento quanto sincronamente no instante do despacho. |
| **WAL (Write-Ahead Logging)** | Modo de jornalamento do `node:sqlite` que permite leituras concorrentes não-bloqueantes simultâneas a escritas transacionais de baixa latência. |

---


## 20. Envelope de Capacidade, Trade-offs de Custo e Scorecard Arquitetural

Uma decisão arquitetural madura é medida não apenas pela elegância dos diagramas, mas pelo **retorno sobre investimento em engenharia (ROI técnico)**: entregar garantias de nível *enterprise* (idempotência estrita, AES-256-GCM, HMAC-SHA-256, SSE em tempo real, circuit breaker, importação gradual de 12k+ leads) sem impor o custo financeiro e cognitivo de infraestrutura distribuída prematura.

---

### 20.1 Comparativo de Custo e Complexidade: Monólito Modular vs. Stack Distribuída Prematura

| Dimensão Operacional | DragonPlayer Atual (Monólito Modular Single-Node) | Stack Distribuída Prematura (K8s + RDS + Redis + Broker) | Impacto Prático para o Negócio |
| :--- | :--- | :--- | :--- |
| **Componentes em Produção** | 1 contêiner Docker Compose (`:3001`) + Reverse Proxy TLS | 6+ serviços (API, Workers, Playwright Pool, Postgres, Redis, Ingress) | Redução drástica de pontos de falha e tempo de diagnóstico |
| **Latência de Persistência** | Sub-milissegundo (chamada local em processo `node:sqlite`) | 1–5 ms por round-trip TCP (rede interna + pool) | Queries de supressão e claim atômico instantâneas |
| **Custo Mensal Estimado de Infra** | Baixo (1 VPS 4 vCPU / 8 GB RAM NVMe + backup offsite) | 6x–12x maior (instâncias gerenciadas multi-AZ + egress + observabilidade) | Preserva margem de ROI de campanhas de aquisição paga |
| **Tempo de Onboarding / Setup Local** | `docker compose up` ou `npm run dev` em < 2 minutos | Orquestração local pesada com múltiplos contêineres e seeds | Alta velocidade de iteração em entregas freelance |
| **Caminho de Evolução** | Interfaces desacopladas (`DeliveryQueueRepository`, `RateLimitGuard`, `DomainEventPublisher`) | Já distribuído desde o Dia 0 (pagando o custo antes da demanda) | Migração acionada apenas pelos gatilhos objetivos da Seção 12.1 |

---

### 20.2 Envelope de Capacidade e Performance de Referência (Single-Node 4 vCPU / 8 GB NVMe)

Os números abaixo sintetizam o envelope operacional esperado para a topologia padrão do DragonPlayer rodando em Node.js 24 + `node:sqlite` WAL + Docker Compose:

| Operação / Workload | Latência Esperada (`p50` / `p95`) | Capacidade Sustentada | Fator Limitante Principal |
| :--- | :---: | :---: | :--- |
| **Captura Pública (`POST /api/public/leads`)** | 4 ms / 18 ms | ~300 req/s (com rate limit por IP) | Lock de escrita SQLite (`BEGIN IMMEDIATE`) |
| **Criação de Checkout (`POST /api/public/checkout`)** | 180 ms / 450 ms | Limitado pela API externa NixPay | Latência RTT do gateway NixPay |
| **Webhook NixPay (`POST /api/webhooks/nixpay`)** | 6 ms / 25 ms | ~200 eventos/s | Verificação HMAC + TX `BEGIN IMMEDIATE` |
| **Consulta `SuppressionList` no Despacho** | 0,15 ms / 0,4 ms | > 10.000 lookups/s | Índice único em RAM (`cache_size`) |
| **Importação Gradual (12.000 Leads)** | Micro-lote: 8–15 ms | ~1.000–2.500 registros/s (total ~5–12s) | Yield cooperativo intencional (`setImmediate`) |
| **Claim Atômico de Campanha (`UPDATE ... RETURNING`)** | 1,2 ms / 4 ms | > 100 lotes/s | Índice parcial `idx_deliveries_claim` |
| **Broadcast SSE (`server/events/sse.ts`)** | < 5 ms / 20 ms | 100+ operadores simultâneos | Escrita assíncrona nos sockets HTTP/2 |
| **Inicialização de Instância `playwright-core`** | 1,5 s / 4,0 s | 2–4 instâncias simultâneas (8 GB RAM) | Memória RAM e `/dev/shm` do Chromium |

---

### 20.3 Scorecard de Maturidade Arquitetural

| Pilar Arquitetural | Nível Atual | Evidências Concretas no Design do DragonPlayer | Próximo Marco Evolutivo (Fase 2) |
| :--- | :---: | :--- | :--- |
| **Consistência & Idempotência** | **Alto** | `node:sqlite` WAL, `BEGIN IMMEDIATE`, `UNIQUE(campaign_id:lead_id)`, FSM monotônica NixPay | `FOR UPDATE SKIP LOCKED` em PostgreSQL 17 |
| **Segurança & Privacidade** | **Alto** | AES-256-GCM com AAD, HMAC-SHA-256 (`timingSafeEqual`), Helmet v9, Zod v4, `SuppressionList` dupla | KMS gerenciado + rotação automatizada de chave mestra |
| **Resiliência de Automação** | **Alto** | Circuit Breaker com `AUTO_PAUSED`, backoff com full jitter, cursor persistido 12k+, Graceful Shutdown | Workers isolados em BullMQ com autoscaling |
| **Observabilidade Real-Time** | **Médio-Alto** | SSE multiplexado (`server/events/sse.ts`), heartbeat 25s, `Last-Event-ID`, `ActivityLogs`, `/api/health` | Exportação OpenTelemetry (OTLP) + dashboards Prometheus/Grafana |
| **Performance de Conversão** | **Alto** | React 19.3 + Vite 8.4 code-splitting estrito, Tailwind v4, Framer Motion 15 otimizado, LCP ≤ 2,0s | Edge caching de assets estáticos via CDN global |
| **Qualidade & Manutenibilidade** | **Alto** | TypeScript 7.1 estrito, `oxlint`, `node --test` com stress de 12.000 leads, fronteiras modulares limpas | Testes E2E automatizados de funil + chaos testing de restart |

---

### 20.4 Conclusão Arquitetural

A arquitetura do **DragonPlayer** demonstra como princípios rigorosos de sistemas distribuídos — **idempotência determinística, transações atômicas livres de deadlock, máquinas de estado formais, circuit breakers adaptativos, criptografia autenticada e streaming reativo** — podem ser aplicados com maestria em um **monólito modular enxuto sobre Node.js 24 e `node:sqlite` WAL**.

Ao separar claramente a camada pública de alta conversão da camada administrativa em tempo real, isolar instâncias `playwright-core` com snapshots cifrados e manter contratos desacoplados prontos para evolução horizontal, o sistema entrega hoje máxima velocidade operacional para o ecossistema **Dragon Play** sem acumular dívida arquitetural para o crescimento futuro.

---

## Apêndice A — Referência Rápida de Configuração Operacional e Tuning

Este apêndice consolida os parâmetros arquiteturais de referência do DragonPlayer para consulta rápida durante revisões de infraestrutura, auditorias técnicas e onboarding de engenheiros.

### A.1 Resumo de Tuning do Motor `node:sqlite` (WAL)

| Parâmetro / Prática | Valor de Referência | Impacto Direto |
| :--- | :--- | :--- |
| `PRAGMA journal_mode` | `WAL` | Leituras concorrentes sem bloqueio durante importação de 12k leads |
| `PRAGMA synchronous` | `NORMAL` | Equilíbrio ótimo entre durabilidade WAL e throughput de escrita |
| `PRAGMA busy_timeout` | `5000` (ms) | Absorve micro-contenções de escrita sem erros espúrios |
| `PRAGMA foreign_keys` | `ON` | Garante integridade referencial entre leads, campanhas e entregas |
| `PRAGMA cache_size` | `-32000` (~32 MB) | Mantém índices quentes de fila e supressão em memória |
| `PRAGMA temp_store` | `MEMORY` | Elimina I/O temporário em disco em ordenações e agregações |
| `PRAGMA wal_autocheckpoint` | `1000` páginas | Evita crescimento descontrolado do `.db-wal` |
| Tipo de Transação de Escrita | `BEGIN IMMEDIATE` | Elimina *upgrade deadlocks* em padrões read-then-write |
| Backup Quente Consistente | `VACUUM INTO '<path>'` | Gera snapshot íntegro sem interromper tráfego nem campanhas |

### A.2 Resumo de Parâmetros do Motor de Campanhas, SSE e Playwright

| Subsistema | Parâmetro Conceitual | Faixa Recomendada | Objetivo |
| :--- | :--- | :---: | :--- |
| **Scheduler de Campanhas** | Intervalo de Tick (`tick_ms`) | 500 – 1.000 ms | Baixa latência de despacho sem consumir CPU em idle |
| **Scheduler de Campanhas** | TTL de Lease (`lease_ttl_ms`) | 60.000 ms | Tempo seguro acima dos timeouts HTTP externos (8–12s) |
| **Retry Engine** | Máximo de Tentativas (`max_attempts`) | 5 tentativas | Equilíbrio entre resiliência transitória e detecção de falha terminal |
| **Retry Engine** | Backoff Base / Teto (`base` / `max`) | 5 s / 300 s (Full Jitter) | Evita *thundering herd* após instabilidades de API externa |
| **Circuit Breaker** | Limiar de Falhas Consecutivas | 5 falhas de provedor | Pausa automática (`AUTO_PAUSED`) protegendo reputação de conta |
| **Importação Gradual** | Tamanho do Micro-Lote (`batch_size`) | 100 – 250 linhas | Mantém Event Loop Lag < 20ms durante cargas de 12.000+ leads |
| **SSE (`server/events/sse.ts`)** | Intervalo de Heartbeat | 25 s | Mantém conexão ativa através de proxies com timeout de 60s |
| **SSE (`server/events/sse.ts`)** | Diretiva de Reconexão (`retry:`) | 3.000 ms | Reconexão suave com replay via `Last-Event-ID` |
| **Playwright (`playwright-core`)** | `MAX_BROWSER_INSTANCES` | 2 – 4 (em 8 GB RAM) | Previne pressão de memória e *OOM Kill* do contêiner |
| **Docker Compose** | `shm_size` & `stop_grace_period` | `512m–1gb` / `20s` | Evita crash do Chromium e garante conclusão do Graceful Shutdown |

### A.3 Resumo de Camadas de Proteção de Segurança

| Superfície | Controles Primários | Verificação Contínua |
| :--- | :--- | :--- |
| **Borda HTTP (Express 5.3)** | Helmet v9, CORS estrito, rate limit por IP, validação Zod v4 | Testes de contrato de borda em `node --test` |
| **Webhooks NixPay** | HMAC-SHA-256 sobre raw body + `crypto.timingSafeEqual` + FSM monotônica | Testes de assinatura inválida, replay e duplicidade |
| **Segredos & Snapshots** | AES-256-GCM com IV 96-bit único, Auth Tag 128-bit e AAD por registro | Testes unitários de adulteração (bit-flip) e rotação de versão |
| **Sessões `AdminPanel`** | Cookies `HttpOnly`/`Secure`/`SameSite`, hash HMAC em `admin_sessions` | Testes de revogação imediata e expiração |
| **Uploads de Importação** | Multer em disco com nome UUID, filtro MIME/extensão e teto de tamanho | Testes de payload malformado e limpeza de staging pós-job |
| **Webhooks de Saída** | Assinatura anti-replay (`Timestamp` + HMAC) + bloqueio SSRF de IPs privados | Testes de bloqueio de loopback/link-local/RFC1918 |

---

*Documento elaborado sob cláusula de confidencialidade (Freelance NDA) para fins de portfólio técnico e avaliação de arquitetura de software do sistema **DragonPlayer** (ecossistema **Dragon Play**).*
