<div align="center">

# 🐉 DragonPlayer — Plataforma Full-Stack de Growth, Funil de Conversão, Checkout & Automação Multicanal

### Ramificação Estratégica de Aquisição, Captação de Leads, Pagamentos Pix e Disparo em Escala do Ecossistema **Dragon Play**

[![Status](https://img.shields.io/badge/Status-100%25%20Conclu%C3%ADdo%20%7C%20Em%20Produ%C3%A7%C3%A3o-10B981?style=for-the-badge&logo=statuspage&logoColor=white)](#status-do-projeto-e-evolu%C3%A7%C3%A3o-cont%C3%ADnua)
[![NDA](https://img.shields.io/badge/Licen%C3%A7a-Contrato%20de%20Sigilo%20(NDA)-DC2626?style=for-the-badge&logo=shield&logoColor=white)](#aviso-de-confidencialidade-nda)
[![Engagement](https://img.shields.io/badge/Modalidade-Freelance%20Full--Stack%20End--to--End-7C3AED?style=for-the-badge&logo=briefcase&logoColor=white)](#vis%C3%A3o-executiva-e-ecossistema-dragon-play)
[![Maintenance](https://img.shields.io/badge/Manuten%C3%A7%C3%A3o-Evolutiva%20Ativa-2563EB?style=for-the-badge&logo=dependabot&logoColor=white)](#changelog-e-roadmap-de-melhorias-cont%C3%ADnuas)

<br />

[![TypeScript](https://img.shields.io/badge/TypeScript-7.1-3178C6?style=flat-square&logo=typescript&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![React](https://img.shields.io/badge/React-19.3-61DAFB?style=flat-square&logo=react&logoColor=0B1120)](#stack-tecnol%C3%B3gica-e-linguagens)
[![Vite](https://img.shields.io/badge/Vite-8.4-646CFF?style=flat-square&logo=vite&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![Framer Motion](https://img.shields.io/badge/Framer%20Motion-15-0055FF?style=flat-square&logo=framer&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![Node.js](https://img.shields.io/badge/Node.js-24%20LTS-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![Express](https://img.shields.io/badge/Express-5.3-000000?style=flat-square&logo=express&logoColor=white)](#stack-tecnol%C3%B3gica-e-linguagens)
[![SQLite WAL](https://img.shields.io/badge/node%3Asqlite-WAL%20Mode-003B57?style=flat-square&logo=sqlite&logoColor=white)](#modelagem-de-dados-e-engenharia-sqlite-wal)
[![Playwright](https://img.shields.io/badge/Playwright%20Core-Isolated%20Sessions-2EAD33?style=flat-square&logo=playwright&logoColor=white)](#4-inst%C3%A2ncias-isoladas-de-navegador-instancestab--playwright-core)
[![Zod](https://img.shields.io/badge/Zod-v4-3E67B1?style=flat-square&logo=zod&logoColor=white)](#arquitetura-de-seguran%C3%A7a-criptografia-e-compliance)
[![Docker](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](#topologia-docker-infraestrutura-e-opera%C3%A7%C3%A3o)
[![Oxlint](https://img.shields.io/badge/Oxlint-Static%20Analysis-F59E0B?style=flat-square&logo=rust&logoColor=white)](#qualidade-testes-de-integra%C3%A7%C3%A3o-e-benchmarks)

<br />

> **Documentação Arquitetural & Estudo de Caso de Engenharia** — Projeto proprietário desenvolvido sob contrato freelance com acordo de confidencialidade (NDA). Este repositório apresenta a arquitetura, decisões técnicas, modelagem de dados, garantias de segurança, contratos conceituais e resultados de performance sem expor código-fonte proprietário, credenciais, tokens de API ou dados reais de leads e clientes.

</div>

---

## 🔒 Aviso de Confidencialidade (NDA)

> [!CAUTION]
> **Propriedade Intelectual & Restrição de Código-Fonte**
>
> O **DragonPlayer** é um sistema comercial em operação contínua, desenvolvido sob **Contrato de Sigilo (Non-Disclosure Agreement — NDA)** para a mesma empresa contratante do ecossistema **Dragon Play**. Em estrita conformidade com as cláusulas contratuais:
> - **Nenhum trecho de código-fonte proprietário** de produção é reproduzido neste repositório.
> - **Nenhuma credencial, chave criptográfica, token de bot, endpoint privado, webhook real ou dado pessoal (PII)** de leads ou assinantes é divulgado.
> - Todos os contratos de API, diagramas de banco de dados, eventos SSE e payloads apresentados nesta documentação são **representações conceituais e sanitizadas**, preservando integralmente a fidelidade arquitetural e os padrões de engenharia efetivamente implementados e validados em produção.

---

## 📌 Status do Projeto e Evolução Contínua

| Dimensão | Situação Atual | Detalhamento |
| :--- | :--- | :--- |
| **Entrega Principal** | **100% Concluída e em Produção** | Todos os 9 módulos (Site Institucional de Alta Conversão, Checkout Pix NixPay, Portal do Assinante e Painel Administrativo de Growth/Automação com 10+ abas) foram entregues, homologados e operam em ambiente produtivo. |
| **Ciclo de Vida** | **Manutenção Evolutiva Ativa** | O projeto segue recebendo melhorias contínuas focadas em **otimização de taxa de conversão (CRO)**, **redução de latência e consumo de memória**, **hardening de segurança** e **expansão de integrações multicanal**. |
| **Capacidade Comprovada** | **12.000+ Leads em Lote** | Validado por suíte automatizada de testes de integração reais (`node:test`) cobrindo importação gradual, concorrência transacional, Playwright headless/isolado e notificações Telegram. |
| **Papel do Engenheiro** | **Arquiteto & Desenvolvedor Full-Stack** | Responsável end-to-end por levantamento de requisitos, UX/UI orientada à conversão, arquitetura backend/frontend, modelagem SQLite WAL, criptografia, motor de filas idempotente, testes e empacotamento Docker. |

---

## 🧭 Sumário

1. [Visão Executiva e Ecossistema Dragon Play](#vis%C3%A3o-executiva-e-ecossistema-dragon-play)
2. [Objetivos de Negócio e Métricas Arquiteturais](#objetivos-de-neg%C3%B3cio-e-m%C3%A9tricas-arquiteturais)
3. [Arquitetura de Alto Nível do Sistema](#arquitetura-de-alto-n%C3%ADvel-do-sistema)
4. [Stack Tecnológica e Linguagens](#stack-tecnol%C3%B3gica-e-linguagens)
5. [Mergulho Profundo nos 9 Módulos da Plataforma](#mergulho-profundo-nos-9-m%C3%B3dulos-da-plataforma)
   - [1. Vitrine Pública & Funil de Divulgação](#1-vitrine-p%C3%BAblica--funil-de-divulga%C3%A7%C3%A3o)
   - [2. Checkout & Pagamentos (NixPay Pix)](#2-checkout--pagamentos-checkout-qrcode-nixpaysection-paymentstab)
   - [3. Portal do Usuário (`UserDashboard`, `LoginModal`)](#3-portal-do-usu%C3%A1rio-userdashboard-loginmodal)
   - [4. Instâncias Isoladas de Navegador (`InstancesTab` + `playwright-core`)](#4-inst%C3%A2ncias-isoladas-de-navegador-instancestab--playwright-core)
   - [5. Captação & Importação em Larga Escala (12.000+ Registros)](#5-capta%C3%A7%C3%A3o--importa%C3%A7%C3%A3o-em-larga-escala-capturetab-extratortab-extractedtabletab)
   - [6. Gestão de Leads (`LeadsTab`)](#6-gest%C3%A3o-de-leads-leadstab)
   - [7. Mensagens, Campanhas & Motor de Envio Idempotente](#7-mensagens-campanhas--motor-de-envio-messagestab-enviotab-whatsapptab)
   - [8. Integrações Multicanal (`IntegrationsTab`)](#8-integra%C3%A7%C3%B5es-multicanal-integrationstab)
   - [9. Histórico, KPIs Executivos & Auditoria (`HistoryTab`, `DashboardTab`)](#9-hist%C3%B3rico-kpis-executivos--auditoria-historytab-dashboardtab)
6. [Modelagem de Dados e Engenharia SQLite WAL](#modelagem-de-dados-e-engenharia-sqlite-wal)
7. [Contratos Conceituais de API REST, Webhooks e SSE](#contratos-conceituais-de-api-rest-webhooks-e-sse)
8. [Arquitetura de Segurança, Criptografia e Compliance](#arquitetura-de-seguran%C3%A7a-criptografia-e-compliance)
9. [Qualidade, Testes de Integração e Benchmarks](#qualidade-testes-de-integra%C3%A7%C3%A3o-e-benchmarks)
10. [Topologia Docker, Infraestrutura e Operação](#topologia-docker-infraestrutura-e-opera%C3%A7%C3%A3o)
11. [Estudos de Caso de Engenharia e Trade-Offs Arquiteturais](#estudos-de-caso-de-engenharia-e-trade-offs-arquiteturais)
12. [Changelog e Roadmap de Melhorias Contínuas](#changelog-e-roadmap-de-melhorias-cont%C3%ADnuas)
13. [FAQ Técnico e Arquitetural](#faq-t%C3%A9cnico-e-arquitetural)
14. [Apêndices Técnicos](#ap%C3%AAndices-t%C3%A9cnicos)
15. [Autor e Contato](#autor-e-contato)

---

## 🏢 Visão Executiva e Ecossistema Dragon Play

O **DragonPlayer** nasceu como uma **ramificação estratégica para a mesma empresa contratante do ecossistema Dragon Play**, desenhada especificamente para separar responsabilidades críticas entre **operação interna (back-office)** e **crescimento comercial (growth, aquisição e conversão)**.

Enquanto o **Dragon Play Dashboard** concentra a operação interna da empresa — CRM de assinantes ativos, gestão de DNS, monitoramento de servidores e controle financeiro recorrente —, o **DragonPlayer** atua como a **frente pública de aquisição e a máquina de growth marketing** da organização:

| Pilar do Ecossistema | **Dragon Play Dashboard** *(Back-Office)* | **DragonPlayer** *(Growth & Aquisição — Este Projeto)* |
| :--- | :--- | :--- |
| **Foco Principal** | Retenção, operação técnica e governança interna | Atração, conversão, checkout Pix, captação de leads e disparo multicanal |
| **Público-Alvo** | Equipe interna de suporte, operação e financeiro | Visitantes orgânicos/pagos, leads em funil, novos compradores e equipe de Growth |
| **Superfície Pública** | Acesso restrito / rede administrativa | Vitrine de alta conversão, prova social, funil de teste grátis, checkout e portal do cliente |
| **Motor de Dados** | CRM operacional, DNS, servidores e faturamento | Base de leads (12k+ em lote), filas de campanhas idempotentes, sessões isoladas e webhooks |
| **Integrações-Chave** | Infraestrutura de servidores e faturamento interno | Gateway Pix **NixPay**, **WhatsApp Cloud API / Evolution API**, **Telegram Bot**, **Playwright**, **Webhooks** |

### Por que uma arquitetura dedicada para Growth?

Em operações digitais de alto volume, acoplar páginas de captura, checkout de pico de tráfego, importações massivas de CSV/JSON e motores de disparo de campanhas ao mesmo runtime do CRM operacional cria riscos graves de **blast radius** (um pico de campanha ou importação de 12.000 leads degradando o suporte de assinantes ativos).

O **DragonPlayer** foi arquitetado como uma **plataforma autônoma, resiliente e self-contained**, combinando:
1. **Frontend React 19 + Vite 8 + Tailwind v4 + Framer Motion 15**: experiência visual imersiva orientada à conversão (animações GPU-accelerated, prova social dinâmica, checkout Pix sem fricção) acoplada a um **AdminPanel** denso com 10+ abas operacionais.
2. **Backend Node.js 24 + Express 5 + `node:sqlite` (WAL)**: zero dependência de compilação nativa frágil (N-API/node-gyp), utilizando o driver SQLite nativo do Node 24 com modo **Write-Ahead Logging (WAL)** e transações atômicas `BEGIN IMMEDIATE` para garantir concorrência segura entre leituras do dashboard, ingestão de webhooks e workers de envio.
3. **Tempo Real via Server-Sent Events (SSE)**: feedback instantâneo no painel administrativo para progresso de importações, mudança de status de instâncias Playwright, confirmação de pagamentos Pix e métricas de entrega de campanhas.
4. **Segurança Defense-in-Depth**: criptografia autenticada **AES-256-GCM** em repouso para credenciais e snapshots de sessão, tokens administrativos **HMAC-SHA-256**, proteção contra **CSV Formula Injection**, enforcement estrito de **Opt-Out / Lista de Supressão** e camada client-side de proteção (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`).

---

## 🎯 Objetivos de Negócio e Métricas Arquiteturais

O projeto foi guiado por requisitos mensuráveis tanto de **produto/conversão** quanto de **engenharia de sistemas**:

- **Conversão sem Fricção (CRO)**: reduzir o caminho entre a chegada na landing page (`HeroSection`) até a solicitação de teste grátis (`FreeTrialFunnel`) ou pagamento via Pix (`Checkout` + `QrCode` + `NixPay`) para poucos cliques, com feedback visual imediato e prova social contextual (`SocialProofPopups`, `BenefitsAndProofSection`).
- **Ingestão Massiva sem Travamento**: suportar importação de planilhas CSV e arquivos JSON com **12.000+ registros** em lotes configuráveis, com **pausa e retomada determinística** via cursor persistido — sem estourar memória RAM e sem bloquear o Event Loop do Node.js.
- **Zero Duplicidade em Disparos (Exactly-Once Efetivo)**: impedir que um mesmo lead receba a mesma mensagem de campanha duas vezes, mesmo diante de reinicializações abruptas do container ou múltiplas tentativas de worker, usando chave composta de idempotência (`campaign_id:lead_id`) + claim atômico `BEGIN IMMEDIATE`.
- **Resiliência contra Instabilidade de Provedores Externos**: isolar falhas transitórias de WhatsApp, Telegram, NixPay ou Webhooks de terceiros através de **retries com backoff exponencial** e **circuit breaker automático** após falhas consecutivas.
- **Isolamento de Sessões de Navegador**: gerenciar múltiplas instâncias `playwright-core` com diretórios `user-data` completamente separados, snapshots cifrados em AES-256-GCM e recuperação automática de estado pós-reinício.
- **Compliance e Higienização de Dados**: respeitar rigorosamente opt-in/opt-out antes de cada disparo e neutralizar vetores de ataque em exportações CSV (`=`, `+`, `-`, `@`, `\t`, `\r`).

---

## 🏗️ Arquitetura de Alto Nível do Sistema

A arquitetura do **DragonPlayer** organiza-se em quatro camadas desacopladas dentro de uma topologia containerizada de alta coesão: **Camada de Apresentação Pública & Administrativa**, **Camada de API & Orquestração em Tempo Real**, **Camada de Workers & Automação Isolada** e **Camada de Persistência Transacional & Segurança**.

### Diagrama de Componentes e Fluxo de Dados

```mermaid
flowchart TD
    subgraph ClientLayer["Camada de Apresentacao - React 19.3 + Vite 8.4 + Tailwind v4"]
        PublicSite["Vitrine Publica e Funil de Conversao (Hero, Releases, Plans, FreeTrialFunnel)"]
        CheckoutUI["Checkout Pix e QR Code (Checkout, QrCode, NixPaySection)"]
        UserPortal["Portal do Assinante (UserDashboard, LoginModal, SupportWidget)"]
        AdminUI["Painel Administrativo Growth (AdminPanel - 10+ Abas)"]
        ClientSec["Camada Client-Side Security (e2ee.ts, secureStorage.ts, securityGuard.ts)"]
    end

    subgraph APILayer["Backend API e Tempo Real - Node.js 24 + Express 5.3"]
        SecMW["Middlewares de Seguranca (Helmet v9, CORS, HMAC-SHA-256 Auth, Zod v4)"]
        REST["Rotas REST e Upload (Leads, Campanhas, Pagamentos, Multer CSV/JSON)"]
        WebhookIn["Ingestao de Webhooks (/api/webhooks/capture/:sourceId e NixPay)"]
        SSEHub["Barramento Server-Sent Events (server/events/sse.ts)"]
    end

    subgraph EngineLayer["Motores Assincronos e Integracoes"]
        BatchImporter["Importador Gradual em Lotes (Cursor Persistido 12k+ Leads)"]
        CampaignWorker["Motor de Campanhas (Claim Atomico, Idempotencia, Backoff, Circuit Breaker)"]
        PlaywrightMgr["Orquestrador Playwright-Core (user-data Isolados + Snapshots Cifrados)"]
        ChannelAdapters["Adaptadores Multicanal (Telegram Bot, WhatsApp Cloud/Evolution, Webhook HTTP)"]
    end

    subgraph DataLayer["Persistencia e Criptografia"]
        CryptoMod["Modulo Criptografico (AES-256-GCM - server/security/crypto.ts)"]
        SQLiteWAL[("node:sqlite em Modo WAL (Transacoes BEGIN IMMEDIATE)")]
        PersistVol[("Volume Persistente ./server/data (DB, user-data, snapshots)")]
    end

    PublicSite --> ClientSec
    CheckoutUI --> ClientSec
    UserPortal --> ClientSec
    AdminUI --> ClientSec

    ClientSec -->|"HTTPS / JSON"| SecMW
    AdminUI <-->|"EventSource (SSE)"| SSEHub
    SecMW --> REST
    SecMW --> WebhookIn

    REST --> BatchImporter
    REST --> CampaignWorker
    REST --> PlaywrightMgr
    REST --> SQLiteWAL
    WebhookIn --> SQLiteWAL

    BatchImporter --> SQLiteWAL
    BatchImporter --> SSEHub
    CampaignWorker --> SQLiteWAL
    CampaignWorker --> ChannelAdapters
    CampaignWorker --> SSEHub
    PlaywrightMgr --> CryptoMod
    PlaywrightMgr --> SSEHub
    ChannelAdapters --> CryptoMod

    CryptoMod --> SQLiteWAL
    SQLiteWAL --> PersistVol
    PlaywrightMgr --> PersistVol
```

### Fluxo End-to-End: Do Visitante ao Lead Convertido e Notificado

O diagrama de sequência abaixo ilustra a orquestração completa desde o momento em que um visitante interage com a vitrine pública até a confirmação do pagamento Pix ou captação no funil, refletindo em tempo real no `AdminPanel` via SSE e disparando alertas operacionais via Telegram:

```mermaid
sequenceDiagram
    autonumber
    actor Visitante
    participant SPA as Frontend SPA (React 19)
    participant API as Backend Express 5 + Zod v4
    participant DB as node:sqlite (WAL / BEGIN IMMEDIATE)
    participant NixPay as Gateway NixPay (Pix)
    participant SSE as Barramento SSE (sse.ts)
    participant Admin as AdminPanel (Operador)
    participant TG as Telegram Bot Notes

    Visitante->>SPA: Acessa Vitrine, seleciona Plano ou FreeTrialFunnel
    SPA->>API: POST /api/checkout/pix ou /api/capture/funnel (payload validado)
    API->>API: Valida schema (Zod v4) e sanitiza entrada
    API->>DB: BEGIN IMMEDIATE -> Deduplica lead e registra intencao/pedido
    DB-->>API: lead_id + order_id confirmados

    opt Fluxo de Pagamento Pix (Checkout)
        API->>NixPay: Solicita geracao de cobranca Pix (chaves decifradas via AES-256-GCM)
        NixPay-->>API: Retorna copia-e-cola + payload QR Code + txid
        API->>DB: Persiste transacao pendente (txid)
        API-->>SPA: Retorna dados do QR Code
        SPA-->>Visitante: Renderiza QrCode e instrucoes de pagamento
        NixPay->>API: Webhook de confirmacao de pagamento (assinatura verificada)
        API->>DB: BEGIN IMMEDIATE -> Atualiza status para PAGO (idempotente)
    end

    API->>SSE: Publica evento em tempo real (payment.confirmed / lead.captured)
    SSE-->>Admin: Atualiza DashboardTab, LeadsTab e PaymentsTab sem reload
    API->>TG: Envia nota estruturada de conversao/alerta operacional
```

---

## 🛠️ Stack Tecnológica e Linguagens

A seleção tecnológica do **DragonPlayer** priorizou **recursos nativos modernos da plataforma** (reduzindo dependências frágeis de terceiros), **segurança de tipos ponta a ponta** e **desempenho previsível** em containers Linux leves.

### Distribuição de Linguagens

| Linguagem | Papel no Projeto | Escopo de Uso |
| :--- | :--- | :--- |
| **TypeScript 7.1** | Linguagem principal (Full-Stack) | 100% do Frontend (`src/`), Backend (`server/`), contratos de validação, adaptadores de canais e testes de integração (`--experimental-strip-types`). |
| **SQL (SQLite Dialect)** | Persistência transacional | DDL de tabelas, índices compostos, triggers/constraints de unicidade, queries paginadas, busca full-text e transações `BEGIN IMMEDIATE`. |
| **HTML5 / JSX** | Marcação semântica e acessibilidade | Estrutura SEO-friendly da vitrine pública, meta tags sociais, modais acessíveis e formulários de conversão. |
| **CSS3 (Tailwind CSS v4)** | Design System & Estilização | Tokens de tema, glassmorphism, gradientes temáticos Dragon, responsividade mobile-first e utilitários compilados via `@tailwindcss/vite`. |
| **Bash / Dockerfile / YAML** | Infraestrutura & Automação | Build multi-stage Docker, composição de serviços com volume persistente (`./server/data`) e rotinas operacionais. |

### Matriz Detalhada de Tecnologias e Dependências

#### Frontend (`src/`)

| Tecnologia | Versão | Responsabilidade & Justificativa Arquitetural |
| :--- | :--- | :--- |
| **React** | `19.3` | Renderização reativa da vitrine pública, checkout, portal do assinante e `AdminPanel` de 10+ abas com gerenciamento eficiente de estado e transições. |
| **Vite** | `8.4` | Bundler ultrarrápido com HMR instantâneo, code-splitting inteligente (separando bundle público do bundle administrativo) e otimização de assets. |
| **Tailwind CSS** | `v4` (`@tailwindcss/vite`) | Motor CSS de última geração integrado diretamente ao pipeline do Vite, garantindo bundle CSS mínimo e consistência visual absoluta. |
| **Framer Motion** | `15` | Animações fluidas de alta conversão (`FloatingEmbers`, `DragonArt`, microinterações de planos, transições de modais e popups de prova social). |
| **Lucide React** | Atual | Biblioteca vetorial leve e consistente para ícones de UI no funil, dashboard executivo e controles administrativos. |
| **QRCode** | Atual | Geração client-side determinística de QR Codes Pix de alta legibilidade na etapa de `Checkout` e `QrCode`. |
| **SSE Client (EventSource)** | Nativo | Consumo de stream persistente com reconexão automática para telemetria de importação, instâncias Playwright e entregas de campanhas. |
| **Client Security Layer** | Proprietária | Módulos `e2ee.ts`, `secureStorage.ts` e `securityGuard.ts` para proteção de estado sensível no navegador, sanitização e integridade de sessão. |

#### Backend (`server/`)

| Tecnologia | Versão | Responsabilidade & Justificativa Arquitetural |
| :--- | :--- | :--- |
| **Node.js** | `24` | Runtime moderno com suporte nativo a `node:sqlite`, `node:test`, `--experimental-strip-types` e Web Crypto / Node Crypto de alta performance. |
| **Express** | `5.3` | Framework HTTP enxuto com suporte nativo a erros assíncronos em handlers, roteamento modular e middlewares componíveis. |
| **`node:sqlite` (WAL)** | Nativo Node 24 | Banco relacional embarcado em modo **Write-Ahead Logging (WAL)**, eliminando latência de rede de banco externo e compilação nativa (`node-gyp`), com transações atômicas `BEGIN IMMEDIATE`. |
| **Playwright Core** | Atual | Orquestração headless/isolada de instâncias de navegador com diretórios `user-data` individuais e persistência cifrada de estado de sessão. |
| **Zod** | `v4` | Validação estrita de schemas em runtime na fronteira de todas as rotas REST, webhooks de entrada, formulários de captura e configurações de canais. |
| **Helmet** | `v9` | Hardening automático de cabeçalhos HTTP (CSP, HSTS, X-Content-Type-Options, Referrer-Policy, prevenção de clickjacking). |
| **Multer** | Atual | Recepção segura de uploads CSV e JSON de grande porte com validação de MIME type, limites de tamanho e isolamento temporário antes do parsing em lotes. |
| **SSE Hub (`server/events/sse.ts`)** | Proprietário | Multiplexação de eventos do servidor para clientes administrativos autenticados, com heartbeat periódico e limpeza automática de conexões encerradas. |
| **tsx / dotenv / cors** | Atuais | Execução ágil de TypeScript em desenvolvimento, gestão de variáveis de ambiente e política restritiva de Cross-Origin Resource Sharing. |

#### Qualidade, Linting e Infraestrutura

| Ferramenta | Finalidade |
| :--- | :--- |
| **`node:test` (`--experimental-strip-types`)** | Suíte nativa de testes de integração reais (`server/tests/integration.test.ts`) sem overhead de frameworks pesados, testando 12.000+ leads, concorrência, Playwright e Telegram. |
| **Oxlint** | Análise estática ultrarrápida escrita em Rust para detecção imediata de anti-patterns, variáveis não utilizadas, riscos de segurança e problemas de lógica em TypeScript/React. |
| **Docker & Docker Compose** | Empacotamento reproduzível de produção com suporte a dependências de sistema do Playwright e persistência garantida via volume `./server/data`. |

---
## 🧩 Mergulho Profundo nos 9 Módulos da Plataforma

O **DragonPlayer** não é apenas uma landing page nem apenas um disparador de mensagens — é uma **suíte vertical integrada** onde cada etapa do ciclo de vida do cliente (atração → prova social → teste grátis ou checkout Pix → portal do assinante → nutrição e campanhas multicanal → auditoria) compartilha o mesmo modelo de dados transacional e o mesmo barramento de eventos em tempo real.

Abaixo, o detalhamento arquitetural de cada um dos **9 módulos completos** entregues em produção.

---

### 1. Vitrine Pública & Funil de Divulgação

A camada pública foi projetada sob princípios rigorosos de **Conversion Rate Optimization (CRO)**, **Core Web Vitals** e identidade visual marcante da marca **Dragon Play**. Cada componente foi modularizado para permitir testes iterativos de copy, ordem de seções e ofertas sem impactar a lógica de negócio.

#### Mapa de Componentes da Vitrine Pública

| Componente | Responsabilidade Funcional | Decisões Técnicas de Engenharia |
| :--- | :--- | :--- |
| **`HeroSection`** | Primeira dobra de alto impacto com proposta de valor imediata, CTAs primários (Teste Grátis / Ver Planos) e badges de confiança. | Priorização de LCP (Largest Contentful Paint), carregamento imediato do conteúdo crítico e animações GPU-accelerated (`transform`/`opacity`) via Framer Motion 15. |
| **`FloatingEmbers`** | Efeito atmosférico de brasas flutuantes que reforça a identidade visual temática do dragão sem comprometer a legibilidade. | Renderização leve com respeito a `prefers-reduced-motion` e controle de partículas para manter 60 FPS mesmo em dispositivos móveis intermediários. |
| **`DragonArt`** | Ilustração/arte visual central responsiva integrada à narrativa da marca. | Composição adaptativa por breakpoint, evitando layout shift (CLS próximo de zero) e preservando nitidez em telas HiDPI/Retina. |
| **`ReleasesSection`** | Vitrine dinâmica de lançamentos e catálogo em destaque para gerar desejo imediato e demonstrar atualização constante. | Cards otimizados com lazy loading de imagens fora da dobra, transições suaves e hierarquia tipográfica escaneável. |
| **`StreamingPlatformsSection`** | Seção de compatibilidade multiplataforma e ecossistema de dispositivos suportados (Smart TVs, Mobile, TV Box, Web). | Grid responsivo em Tailwind CSS v4 com ícones vetoriais e comunicação visual clara para reduzir objeções técnicas antes do checkout. |
| **`BenefitsAndProofSection`** | Pilares de diferenciação (estabilidade, suporte, qualidade, ativação rápida) combinados com indicadores de prova social. | Estruturação semântica orientada à escaneabilidade rápida, reforçando credibilidade antes da apresentação de preços. |
| **`SocialProofPopups`** | Notificações discretas e periódicas de atividade recente (ex.: ativações e solicitações de teste) para reforço de urgência e validação social. | Temporizador controlado com limpeza adequada de efeitos no unmount, posicionamento não intrusivo no mobile e respeito à hierarquia de z-index. |
| **`PlansAndHowItWorksSection`** | Matriz comparativa de planos, ciclo de cobrança, destaque do plano recomendado e passo a passo visual de ativação. | Integração direta com o estado do fluxo de `Checkout`, pré-selecionando o plano escolhido e eliminando etapas redundantes. |
| **`FreeTrialFunnel`** | Funil guiado de solicitação de teste grátis com captura estruturada de dados de contato e consentimento (opt-in). | Validação client-side + validação estrita server-side (Zod v4), prevenção contra duplo envio, deduplicação automática na base de leads e disparo imediato de evento SSE. |
| **`FaqAndFooter`** | Acordeão interativo de objeções frequentes, links institucionais, políticas e informações de suporte. | Animações acessíveis (ARIA attributes, navegação por teclado) reduzindo o volume de tickets repetitivos no atendimento. |
| **`SupportWidget`** | Widget flutuante persistente para acionamento rápido de suporte humano/canais oficiais durante qualquer etapa da navegação. | Estado desacoplado do roteamento principal, permitindo que o visitante tire dúvidas no meio do funil sem perder os dados preenchidos. |

#### Arquitetura de Conversão do Funil Público

```mermaid
flowchart LR
    A["Trafego Organico / Pago"] --> B["HeroSection + DragonArt + FloatingEmbers"]
    B --> C["ReleasesSection + StreamingPlatformsSection"]
    C --> D["BenefitsAndProofSection + SocialProofPopups"]
    D --> E{"Decisao do Visitante"}
    E -->|"Experimentar Primeiro"| F["FreeTrialFunnel (Captura + Opt-In)"]
    E -->|"Assinar Agora"| G["PlansAndHowItWorksSection"]
    E -->|"Duvidas / Objecoes"| H["FaqAndFooter / SupportWidget"]
    F --> I["API /capture/funnel -> LeadsTab + SSE + Telegram"]
    G --> J["Checkout + QrCode + NixPay Pix"]
    H --> E
```

---

### 2. Checkout & Pagamentos (`Checkout`, `QrCode`, `NixPaySection`, `PaymentsTab`)

O módulo de pagamentos foi desenhado para maximizar a conversão via **Pix** — o meio de pagamento instantâneo dominante no Brasil — oferecendo experiência fluida no frontend e **reconciliação transacional rigorosa** no backend integrado ao gateway **NixPay**.

#### Componentes Envolvidos

- **`Checkout` (Frontend)**: orquestra a seleção do plano, preenchimento mínimo de identificação do comprador, validação instantânea de campos e criação segura da intenção de pagamento no backend.
- **`QrCode` (Frontend)**: renderiza o QR Code Pix vetorial/canvas em alta nitidez, disponibiliza botão de **Pix Copia e Cola** com feedback visual de cópia, contador regressivo de expiração e monitoramento em tempo real do status da transação.
- **`NixPaySection` (Admin / Config)**: interface administrativa dedicada à configuração segura das credenciais do gateway NixPay, ambiente operacional, URL de webhook e diagnóstico de conectividade — com armazenamento cifrado em **AES-256-GCM** no backend.
- **`PaymentsTab` (Admin)**: painel operacional completo de gestão financeira da frente de aquisição, exibindo lista paginada de cobranças, filtros por status (`PENDENTE`, `PAGO`, `EXPIRADO`, `FALHA`), reconciliação manual/automática, auditoria de webhooks recebidos e métricas de receita convertida.

#### Fluxo Transacional de Pagamento e Reconciliação Pix

```mermaid
sequenceDiagram
    autonumber
    actor Comprador
    participant Checkout as Checkout + QrCode (React)
    participant API as Express 5 API
    participant Crypto as AES-256-GCM (crypto.ts)
    participant DB as node:sqlite (WAL)
    participant NixPay as Gateway NixPay
    participant SSE as SSE Hub (sse.ts)
    participant Admin as PaymentsTab (Admin)

    Comprador->>Checkout: Seleciona plano e confirma dados
    Checkout->>API: POST /api/payments/pix/create (Zod v4)
    API->>Crypto: Decifra credenciais NixPay em memoria
    API->>NixPay: Cria cobranca Pix com correlation_id unico
    NixPay-->>API: Retorna txid, payload EMV (copia-e-cola) e expiracao
    API->>DB: BEGIN IMMEDIATE -> Insere registro em payments (status: pending)
    DB-->>API: Registro confirmado
    API-->>Checkout: Retorna txid + payload EMV + expiresAt
    Checkout-->>Comprador: Exibe QrCode + botao Copia e Cola

    Comprador->>NixPay: Efetua pagamento Pix no app bancario
    NixPay->>API: POST /api/webhooks/nixpay (notificacao de liquidacao)
    API->>API: Valida autenticidade da origem/assinatura e schema
    API->>DB: BEGIN IMMEDIATE -> Verifica se txid ja foi liquidado (idempotencia)
    alt Ainda nao liquidado
        API->>DB: Atualiza payment para paid, registra paid_at e vincula ao lead
        API->>SSE: Emite evento payment.paid
        SSE-->>Checkout: Atualiza tela do comprador para Confirmado
        SSE-->>Admin: Atualiza PaymentsTab e KPIs do DashboardTab
    else Reentrega duplicada do webhook
        API-->>NixPay: Retorna 200 OK (no-op idempotente)
    end
```

#### Garantias de Confiabilidade Financeira

1. **Idempotência de Webhooks**: reenvios de notificação pelo gateway NixPay nunca geram duplicação de pedidos, ativações duplicadas ou distorção nos KPIs de faturamento.
2. **Isolamento de Credenciais**: chaves de API da NixPay jamais trafegam para o navegador e nunca são gravadas em texto plano no SQLite — são cifradas com **AES-256-GCM** (IV único + Authentication Tag).
3. **Resiliência a Falhas de Rede**: caso o comprador feche a aba após pagar, o webhook server-to-server garante a liquidação no banco e a atualização imediata na `PaymentsTab` e no `UserDashboard`.

---

### 3. Portal do Usuário (`UserDashboard`, `LoginModal`)

O **Portal do Usuário** oferece uma área autenticada limpa e responsiva para que leads convertidos e assinantes acompanhem o status de seus testes grátis, planos adquiridos, histórico de pagamentos Pix e acessem canais de suporte sem depender de atendimento manual para consultas básicas.

#### Principais Capacidades

- **`LoginModal`**: fluxo de autenticação enxuto, integrado à camada de segurança client-side (`secureStorage.ts` e `securityGuard.ts`), com feedback claro de erros, proteção contra submissões repetidas e transição suave via Framer Motion.
- **`UserDashboard`**: painel pessoal exibindo:
  - Resumo do plano atual / teste grátis ativo e status de liberação;
  - Histórico de transações Pix vinculadas à conta, com acesso rápido a comprovantes/status;
  - Atalhos contextuais para renovação, upgrade de plano e abertura de suporte integrado (`SupportWidget`);
  - Proteção de dados sensíveis em armazenamento local e limpeza segura de sessão no logout.

---

### 4. Instâncias Isoladas de Navegador (`InstancesTab` + `playwright-core`)

Um dos maiores diferenciais de engenharia do **DragonPlayer** é o subsistema de **orquestração de instâncias isoladas de navegador** baseado em `playwright-core`, gerenciado em tempo real pela aba `InstancesTab` do `AdminPanel`.

#### Por que Isolamento Real de Sessões?

Em operações de automação e atendimento multicanal, compartilhar cookies, `localStorage`, IndexedDB ou diretórios de perfil entre sessões causa contaminação cruzada, desconexões frequentes e perda de autenticação a cada restart do servidor.

O **DragonPlayer** resolve isso com uma arquitetura de **isolamento em 3 níveis**:

1. **Diretórios `user-data` Isolados por Instância**: cada instância possui seu próprio diretório persistente dentro do volume `./server/data/instances/<instanceId>/user-data`, garantindo separação completa de cache, cookies, tokens de sessão e storage do Chromium.
2. **Snapshot Cifrado de Sessão (`AES-256-GCM`)**: o estado crítico de autenticação da sessão é serializado e armazenado de forma cifrada utilizando `server/security/crypto.ts`, impedindo exposição em texto plano no disco ou em backups.
3. **Recuperação Automática Pós-Reinício**: ao inicializar o container Docker ou reiniciar o processo Node.js, o orquestrador inspeciona as instâncias previamente ativas, restaura o contexto a partir do diretório `user-data` / snapshot cifrado e revalida a saúde da sessão, notificando o frontend via SSE.

#### Máquina de Estados das Instâncias (Telemetria em Tempo Real via SSE)

```mermaid
stateDiagram-v2
    [*] --> Desconectada: Instancia criada
    Desconectada --> AutenticacaoNecessaria: Iniciar sessao (sem credencial valida)
    Desconectada --> AtivaConectada: Restaurar user-data / snapshot cifrado valido

    AutenticacaoNecessaria --> AtivaConectada: Autenticacao concluida + snapshot AES-256-GCM salvo
    AutenticacaoNecessaria --> Erro: Timeout ou falha ao inicializar contexto Chromium

    AtivaConectada --> Desconectada: Parada solicitada pelo operador
    AtivaConectada --> AutenticacaoNecessaria: Sessao expirada ou revogada externamente
    AtivaConectada --> Bloqueada: Restricao / desafio detectado no canal
    AtivaConectada --> Erro: Crash de processo ou falha de rede critica

    Bloqueada --> AutenticacaoNecessaria: Intervencao do operador / nova validacao
    Bloqueada --> Desconectada: Encerramento manual

    Erro --> Desconectada: Reset / limpeza de processo zumbi
    Erro --> AtivaConectada: Recuperacao automatica pos-reinicio bem-sucedida
```

#### Mapeamento dos Estados Exibidos na `InstancesTab`

| Estado na UI | Significado Operacional | Ação Automatizada / Disponível ao Operador |
| :--- | :--- | :--- |
| **`Ativa / Conectada`** | Contexto Playwright operacional e sessão autenticada validada. | Pronta para operação; snapshot cifrado atualizado periodicamente. |
| **`Desconectada`** | Instância parada de forma limpa ou ainda não inicializada. | Operador pode iniciar, reconfigurar ou remover com limpeza de artefatos. |
| **`Autenticação necessária`** | Navegador iniciado, mas exige validação/login interativo para estabelecer sessão. | Notificação imediata via SSE + alerta no painel para ação do operador. |
| **`Bloqueada`** | Comportamento anômalo ou restrição detectada na sessão alvo. | Interrompe automaticamente ações nessa instância para proteger a conta e emite alerta. |
| **`Erro`** | Falha de inicialização do binário, crash de página ou exceção irrecuperável. | Log estruturado gravado na `HistoryTab`, sincronizado com Telegram e opção de restart seguro. |

---
### 5. Captação & Importação em Larga Escala (`CaptureTab`, `ExtratorTab`, `ExtractedTableTab`)

A aquisição moderna de leads acontece em múltiplas frentes simultâneas. O **DragonPlayer** unifica **quatro canais oficiais de entrada** sob um único pipeline normalizado, deduplicado e rastreável por origem (`source_id`):

1. **Landing Page & Funil Integrado (`FreeTrialFunnel` / Formulários Web)**: captura nativa da vitrine pública com atribuição automática de origem e registro de opt-in.
2. **Webhooks Autenticados (`/api/webhooks/capture/:sourceId`)**: endpoints parametrizados por fonte externa (ex.: ferramentas de anúncio, formulários de parceiros, CRMs externos), protegidos por segredo/assinatura validada no backend e schema Zod v4.
3. **Integrações com APIs Oficiais & Extrator Estruturado (`ExtratorTab` + `ExtractedTableTab`)**: coleta e pré-visualização tabular controlada de contatos antes da consolidação definitiva na base principal, permitindo revisão, higienização e mapeamento de colunas.
4. **Importação Gradual de Arquivos CSV e JSON (12.000+ Registros)**: motor dedicado para bases volumosas via upload `multer`, processado em **lotes configuráveis (chunked batching)** com **cursor persistido em SQLite**.

#### Engenharia da Importação Gradual de 12.000+ Registros

Importar 12.000+ linhas em uma única transação síncrona travaria o Event Loop, causaria timeouts HTTP e desperdiçaria todo o progresso em caso de pausa ou reinício. O pipeline do **DragonPlayer** resolve isso com:

- **Upload Assíncrono & Staging Seguro (`multer`)**: validação de extensão, tamanho máximo e parsing incremental sem carregar estruturas redundantes na memória.
- **Lotes Configuráveis com Cursor Persistido**: o job de importação grava o índice do último registro consolidado (`cursor_offset`) em banco a cada lote (`batch_size` configurável).
- **Pausa e Retomada Determinística**: o operador pode pausar uma importação de 12.000 leads no registro `4.500` pela `CaptureTab` e retomá-la posteriormente exatamente do registro `4.501`, sem reprocessar registros anteriores e sem perder o cursor.
- **Normalização & Deduplicação Inline**: cada registro passa por normalização de telefone (formato E.164 / dígitos limpos), normalização de e-mail (`lowercase` + `trim`), validação de formato e detecção automática de duplicidades antes do commit do lote.
- **Progresso em Tempo Real via SSE**: a cada lote concluído, o backend emite eventos `import.progress` contendo processados, inseridos, duplicados ignorados, inválidos e percentual concluído.

```mermaid
flowchart LR
    Upload["Upload CSV / JSON via Multer (12.000+ linhas)"] --> JobInit["Cria Import Job (status: running, cursor: 0)"]
    JobInit --> CheckPause{"Job Pausado pelo Operador?"}
    CheckPause -->|"Sim"| Paused["Estado: paused (cursor persistido no SQLite)"]
    Paused -->|"Retomar"| CheckPause
    CheckPause -->|"Nao"| ReadBatch["Le proximo lote (batch_size configuravel)"]
    ReadBatch --> Normalize["Normaliza telefone/email + Valida Zod"]
    Normalize --> TxBatch["BEGIN IMMEDIATE -> Upsert/Deduplica Lote + Atualiza cursor"]
    TxBatch --> EmitSSE["Emite evento SSE (import.progress) para CaptureTab"]
    EmitSSE --> MoreRows{"Existem mais registros?"}
    MoreRows -->|"Sim"| CheckPause
    MoreRows -->|"Nao"| Completed["Estado: completed + Relatorio final na HistoryTab"]
```

---

### 6. Gestão de Leads (`LeadsTab`)

Com bases ultrapassando dezenas de milhares de registros, a renderização client-side ingênua colapsa o navegador. A **`LeadsTab`** foi arquitetada como uma interface de alta densidade orientada a **server-side processing**:

| Funcionalidade | Implementação Técnica | Benefício Operacional |
| :--- | :--- | :--- |
| **Paginação Server-Side** | Consultas SQL parametrizadas com `LIMIT` / `OFFSET` e contagem otimizada de totais filtrados. | Tempo de resposta sub-50ms mesmo com 12.000+ leads armazenados. |
| **Busca Full-Text & Filtros Combinados** | Pesquisa por nome, telefone, e-mail e metadados combinada com filtros por `source` (origem), `status`, status de `opt_in` / `suppressed` e janela temporal. | Segmentação cirúrgica para auditoria e disparo direcionado. |
| **Detecção de Duplicidades** | Identificação determinística por telefone normalizado e/ou e-mail normalizado, com sinalização visual e consolidação segura. | Mantém a base higienizada e evita fadiga de contato. |
| **Exclusão em Lote (Bulk Delete)** | Seleção múltipla com execução transacional atômica e registro em trilha de auditoria (`HistoryTab`). | Limpeza ágil de listas obsoletas com rastreabilidade. |
| **Exportação CSV Protegida contra Formula Injection** | Sanitização rigorosa de toda célula iniciada por `=`, `+`, `-`, `@`, `\t` ou `\r` (neutralizando payloads DDE/Excel) + streaming controlado. | Segurança corporativa ao abrir exportações em Excel, LibreOffice ou Google Sheets. |
| **Modal de Histórico + Gestão de Opt-Out** | Inspeção detalhada de um lead individual: origem de captura, histórico completo de entregas/campanhas, pagamentos associados e botão de **Opt-Out / Lista de Supressão** imediato. | Compliance com boas práticas de privacidade (LGPD) e atendimento ágil. |

---

### 7. Mensagens, Campanhas & Motor de Envio (`MessagesTab`, `EnvioTab`, `WhatsAppTab`)

O núcleo de automação de growth do **DragonPlayer** é o seu **Motor de Campanhas e Fila de Envio Transacional**, operado através de três abas integradas:
- **`MessagesTab`**: biblioteca de templates reutilizáveis, editor rico com interpolação segura de variáveis dinâmicas (`{{nome}}`, `{{email}}`, `{{telefone}}`), pré-visualização renderizada com dados reais/fictícios e **envio de teste real** antes de disparar para a base.
- **`EnvioTab`**: criação, segmentação, agendamento e monitoramento ao vivo de campanhas em lote, com controles de pausa, retomada, cancelamento e visualização de taxa de entrega/falha via SSE.
- **`WhatsAppTab`**: gestão operacional dedicada ao canal WhatsApp, integrando status de conexão, templates/mensagens diretas e roteamento para WhatsApp Business Cloud API (Meta) ou Evolution API.

#### Arquitetura de Confiabilidade do Motor de Fila

Para garantir comportamento de nível industrial mesmo rodando em SQLite embarcado dentro de um único container ou múltiplos workers concorrentes, o motor implementa **cinco salvaguardas fundamentais**:

1. **Claim Atômico Transacional (`BEGIN IMMEDIATE`)**:
   Antes de despachar qualquer item da fila (`campaign_queue`), o worker abre uma transação `BEGIN IMMEDIATE` no `node:sqlite`, seleciona os próximos registros elegíveis (`status = 'queued' AND next_attempt_at <= NOW()`) e atualiza-os atomicamente para `processing` com carimbo de worker (`claimed_by`, `claimed_at`). Isso elimina *race conditions* e *double-processing* sob concorrência.
2. **Chave de Idempotência Composta (`campaign_id:lead_id`)**:
   Cada entrega possui uma restrição `UNIQUE` em `idempotency_key = "${campaign_id}:${lead_id}"`. Mesmo que uma campanha seja reprocessada ou um worker tente enfileirar o mesmo público novamente, o banco impede estruturalmente o disparo duplicado.
3. **Verificação Obrigatória de Opt-In & Lista de Supressão**:
   No momento exato do despacho (e não apenas na criação da campanha), o motor valida se o lead possui `opt_in = true` e **não** consta na tabela de supressão (`suppression_list`). Se o lead solicitou opt-out segundos antes do envio, o item é automaticamente marcado como `suppressed` e bloqueado.
4. **Retries com Backoff Exponencial**:
   Falhas transitórias (ex.: HTTP `429 Too Many Requests`, `502/503/504`, timeout de rede) não abortam a entrega imediatamente. O motor calcula `next_attempt_at` com backoff exponencial + jitter até atingir `max_retries`, preservando o motivo técnico de cada tentativa no histórico.
5. **Circuit Breaker Automático em Falhas Consecutivas**:
   Se um canal (WhatsApp, Webhook HTTP ou Telegram) acumular um limiar configurável de falhas consecutivas (ex.: token expirado, API fora do ar ou rate limit severo), o **Circuit Breaker** abre automaticamente, pausando a campanha com alerta imediato via SSE e Telegram — evitando queimar toda a fila de leads contra um provedor indisponível.

#### Máquina de Estados de um Item na Fila de Envio

```mermaid
stateDiagram-v2
    [*] --> Queued: Campanha iniciada / agendada (idempotency_key = campaign_id:lead_id)
    Queued --> Processing: Claim Atomico via BEGIN IMMEDIATE
    Processing --> Suppressed: Lead sem opt-in ou presente na Lista de Supressao
    Processing --> Sent: Adaptador de canal retorna sucesso (HTTP 2xx / provider_msg_id)
    Processing --> RetryScheduled: Erro transitorio (429/5xx/timeout) e tentativas < max_retries
    RetryScheduled --> Processing: Backoff exponencial expirado (novo Claim Atomico)
    Processing --> Failed: Erro permanente (4xx invalido) ou tentativas esgotadas
    Processing --> CircuitOpenPaused: Limiar de falhas consecutivas atingido (Circuit Breaker)
    CircuitOpenPaused --> Queued: Operador reabilita canal e retoma campanha
    Sent --> [*]
    Suppressed --> [*]
    Failed --> [*]
```

---

### 8. Integrações Multicanal (`IntegrationsTab`)

A **`IntegrationsTab`** centraliza a configuração, validação em tempo real e governança de limites de todos os adaptadores externos do **DragonPlayer**. Todas as credenciais sensíveis (tokens de bot, Bearer tokens, secrets de webhook) são cifradas com **AES-256-GCM** antes da persistência.

| Canal / Adaptador | Capacidades Implementadas | Governança & Segurança |
| :--- | :--- | :--- |
| **Telegram / Bot Notes** | Validação real de token chamando o endpoint oficial `getMe` da Telegram Bot API; envio automático de notas operacionais, resumos de importação, alertas de pagamentos Pix, erros críticos e disparos de circuit breaker. | Token cifrado em AES-256-GCM; validação ativa de `chat_id`; fallback gracioso caso o Telegram esteja inacessível para não bloquear o core. |
| **WhatsApp Business Cloud API (Meta) & Evolution API (`whatsappEvolution.ts`)** | Abstração unificada de envio de mensagens via API oficial da Meta ou via instância Evolution API configurável, suportando normalização automática de telefone, envio de teste real e rastreamento do `provider_message_id`. | Rate limits configuráveis **por minuto** e **diários**; validação de número; circuit breaker dedicado para proteger a reputação da conta. |
| **Webhook HTTP Autenticado** | Despacho outbound de payloads estruturados para sistemas externos (ex.: CRMs, automações n8n/Make, ERP do ecossistema Dragon Play) com cabeçalhos de autenticação configuráveis e timeout estrito. | Rate limits por minuto e diários configuráveis; retries com backoff exponencial; registro completo de status HTTP e latência na `HistoryTab`. |

#### Controle de Rate Limiting em Dois Níveis

Para evitar bloqueios por abuso em APIs externas e manter a entregabilidade elevada, cada integração suporta janelas independentes de throttling:
- **Rate Limit por Minuto (`max_per_minute`)**: suaviza picos de disparo (*burst control*), distribuindo a carga de campanhas de milhares de leads ao longo do tempo.
- **Rate Limit Diário (`max_per_day`)**: impõe um teto rígido por janela de 24h alinhado aos tiers de mensageria da Meta / provedores, pausando automaticamente a fila até a renovação da janela quando atingido.

---

### 9. Histórico, KPIs Executivos & Auditoria (`HistoryTab`, `DashboardTab`)

Observabilidade prática é essencial para times de Growth operarem com autonomia e confiança. O **DragonPlayer** entrega visibilidade completa em duas camadas complementares:

#### `DashboardTab` — Painel Executivo em Tempo Real
- **KPIs Consolidados**: total de leads captados (por origem e período), taxa de conversão do funil de teste grátis, volume e receita de pagamentos Pix confirmados (NixPay), entregas concluídas vs. falhas/suprimidas e saúde das instâncias Playwright.
- **Atualização Reativa via SSE**: cartões de métricas e status operacionais reagem instantaneamente a eventos do backend sem polling agressivo.

#### `HistoryTab` — Trilha de Auditoria & Logs Estruturados
- **Logs Estruturados de Atividades**: registra ações críticas (importações iniciadas/pausadas/concluídas, exclusões em lote, alterações de integrações, mudanças de estado de instâncias, disparos de teste e campanhas).
- **Logs Estruturados de Erros Sincronizados com Telegram**: falhas relevantes (ex.: erro em webhook NixPay, abertura de circuit breaker, instância bloqueada/erro) são simultaneamente persistidas no SQLite e replicadas como notas estruturadas no Telegram Bot configurado.
- **Histórico Detalhado de Entregas**: rastreabilidade item a item (`campaign_id`, `lead_id`, canal utilizado, número de tentativas, código de resposta do provedor, latência e timestamp exato).

---
## 🗄️ Modelagem de Dados e Engenharia SQLite WAL

O **DragonPlayer** utiliza o módulo nativo **`node:sqlite`** do Node.js 24 configurado em modo **WAL (Write-Ahead Logging)**, combinando simplicidade operacional (zero daemon de banco externo, zero latência de rede, backup atômico em arquivo) com **garantias ACID reais** e alta concorrência de leitura/escrita.

### Diagrama Entidade-Relacionamento (Conceitual)

```mermaid
erDiagram
    LEADS ||--o{ PAYMENTS : "realiza"
    LEADS ||--o{ CAMPAIGN_DELIVERIES : "recebe"
    LEADS ||--o| SUPPRESSION_LIST : "pode_constar_em"
    CAPTURE_SOURCES ||--o{ LEADS : "origina"
    IMPORT_JOBS ||--o{ LEADS : "importa_em_lotes"
    MESSAGE_TEMPLATES ||--o{ CAMPAIGNS : "define_conteudo"
    INTEGRATION_CHANNELS ||--o{ CAMPAIGNS : "despacha_via"
    CAMPAIGNS ||--o{ CAMPAIGN_DELIVERIES : "enfileira"
    BROWSER_INSTANCES ||--o{ AUDIT_LOGS : "registra_eventos"
    CAMPAIGNS ||--o{ AUDIT_LOGS : "registra_auditoria"

    LEADS {
        string id PK
        string name
        string email_normalized
        string phone_normalized
        string source_id FK
        string import_job_id FK
        string status
        boolean opt_in
        datetime created_at
        datetime updated_at
    }

    CAPTURE_SOURCES {
        string id PK
        string name
        string type
        string webhook_secret_enc
        boolean active
        datetime created_at
    }

    IMPORT_JOBS {
        string id PK
        string filename
        string format
        string status
        int total_rows
        int cursor_offset
        int batch_size
        int inserted_count
        int duplicate_count
        int invalid_count
        datetime updated_at
    }

    SUPPRESSION_LIST {
        string id PK
        string lead_id FK
        string identifier_normalized
        string reason
        string channel_scope
        datetime suppressed_at
    }

    PAYMENTS {
        string id PK
        string lead_id FK
        string txid UK
        string plan_code
        int amount_cents
        string status
        string gateway
        datetime expires_at
        datetime paid_at
        datetime created_at
    }

    MESSAGE_TEMPLATES {
        string id PK
        string name
        string channel_type
        string body_template
        string variables_json
        datetime updated_at
    }

    CAMPAIGNS {
        string id PK
        string name
        string template_id FK
        string channel_id FK
        string status
        int consecutive_failures
        boolean circuit_open
        datetime scheduled_at
        datetime created_at
    }

    CAMPAIGN_DELIVERIES {
        string id PK
        string campaign_id FK
        string lead_id FK
        string idempotency_key UK
        string status
        int attempt_count
        datetime next_attempt_at
        string claimed_by
        string provider_msg_id
        string last_error
        datetime updated_at
    }

    INTEGRATION_CHANNELS {
        string id PK
        string provider
        string config_encrypted_gcm
        int rate_limit_per_min
        int rate_limit_per_day
        boolean enabled
        datetime last_verified_at
    }

    BROWSER_INSTANCES {
        string id PK
        string label
        string status
        string user_data_path
        string session_snapshot_enc
        datetime last_heartbeat_at
        datetime updated_at
    }

    AUDIT_LOGS {
        string id PK
        string level
        string category
        string action
        string entity_id
        string metadata_json
        boolean synced_telegram
        datetime created_at
    }
```

### Engenharia de Performance e Concorrência no `node:sqlite`

| Configuração / Prática | Por que foi adotada no DragonPlayer? |
| :--- | :--- |
| **`PRAGMA journal_mode = WAL`** | Permite que leitores simultâneos (ex.: paginação na `LeadsTab`, KPIs no `DashboardTab` e exportações CSV) executem **sem serem bloqueados** por escritas concorrentes de webhooks, importações em lote ou workers de campanha. |
| **`PRAGMA synchronous = NORMAL`** | Em modo WAL, oferece o melhor equilíbrio entre durabilidade contra falhas de processo/sistema e throughput de escrita em importações de **12.000+ leads**. |
| **`PRAGMA busy_timeout`** | Configura espera controlada para contenção momentânea de escrita, evitando falhas abruptas de `SQLITE_BUSY` sob picos concorrentes. |
| **`PRAGMA foreign_keys = ON`** | Garante integridade referencial nativa no banco entre leads, pagamentos, entregas e campanhas. |
| **Transações `BEGIN IMMEDIATE`** | Adquire o lock de escrita logo no início da transação (antes da leitura do próximo lote da fila), prevenindo deadlocks de upgrade `SHARED -> RESERVED` e assegurando **claim atômico** no motor de envios. |
| **Índices Compostos Estratégicos** | Índices dedicados em `(phone_normalized)`, `(email_normalized)`, `(status, next_attempt_at)` na fila de entregas, `(source_id, created_at)` para filtros e `UNIQUE(idempotency_key)` para garantia estrutural de exactly-once. |

---

## 🔌 Contratos Conceituais de API REST, Webhooks e SSE

> [!NOTE]
> Os endpoints e payloads abaixo são **representações conceituais sanitizadas** que documentam a arquitetura de contratos do sistema sob NDA, sem expor URLs internas, chaves ou dados reais.

### Mapa de Rotas por Domínio

| Domínio | Método & Rota Conceitual | Autenticação | Responsabilidade |
| :--- | :--- | :--- | :--- |
| **Saúde & Infra** | `GET /api/health` | Pública | Verificação de liveness do runtime Node.js 24, status do SQLite WAL e uptime. |
| **Funil Público** | `POST /api/public/trial` | Pública + Zod v4 | Submissão do `FreeTrialFunnel` com registro de opt-in, deduplicação e notificação SSE. |
| **Checkout Pix** | `POST /api/payments/pix` | Pública/Sessão + Zod | Criação de cobrança Pix no gateway NixPay e retorno de `txid` + payload QR Code. |
| **Checkout Pix** | `GET /api/payments/:txid/status` | Sessão | Consulta de status de liquidação para atualização na tela `QrCode` / `UserDashboard`. |
| **Webhook Pix** | `POST /api/webhooks/nixpay` | Assinatura NixPay | Reconciliação idempotente de pagamento confirmado, liberação e alerta Telegram. |
| **Webhook Captação** | `POST /api/webhooks/capture/:sourceId` | Segredo da Fonte | Ingestão externa autenticada de leads com normalização e deduplicação automática. |
| **Admin Auth** | `POST /api/admin/auth/login` | Credenciais Admin | Emissão de token administrativo assinado via **HMAC-SHA-256** (`authMiddleware.ts`). |
| **Leads** | `GET /api/admin/leads` | HMAC-SHA-256 | Listagem paginada server-side, busca full-text, filtros por origem/status/duplicidade. |
| **Leads** | `DELETE /api/admin/leads/bulk` | HMAC-SHA-256 | Exclusão em lote transacional com registro em `AUDIT_LOGS`. |
| **Leads** | `GET /api/admin/leads/export.csv` | HMAC-SHA-256 | Exportação CSV sanitizada contra **CSV Formula Injection**. |
| **Leads / Opt-Out** | `POST /api/admin/leads/:id/suppress` | HMAC-SHA-256 | Inclusão imediata na Lista de Supressão e bloqueio de envios pendentes. |
| **Importação 12k+** | `POST /api/admin/imports` | HMAC-SHA-256 + Multer | Upload de CSV/JSON e criação de job gradual com `batch_size` configurável. |
| **Importação 12k+** | `POST /api/admin/imports/:id/pause` / `resume` | HMAC-SHA-256 | Pausa e retomada determinística sem perda de cursor (`cursor_offset`). |
| **Templates** | `GET/POST/PUT /api/admin/templates` | HMAC-SHA-256 | CRUD de templates com variáveis `{{nome}}`, `{{email}}`, `{{telefone}}` e envio de teste real. |
| **Campanhas** | `POST /api/admin/campaigns` | HMAC-SHA-256 | Criação/agendamento de campanha, geração de fila com `idempotency_key` e início do worker. |
| **Integrações** | `PUT /api/admin/integrations/:provider` | HMAC-SHA-256 | Gravação cifrada (AES-256-GCM) de credenciais, validação `getMe` (Telegram) e rate limits. |
| **Instâncias** | `POST /api/admin/instances/:id/start` / `stop` | HMAC-SHA-256 | Controle do ciclo de vida de instâncias `playwright-core` com `user-data` isolado. |
| **Tempo Real** | `GET /api/admin/events/stream` | HMAC-SHA-256 | Conexão **Server-Sent Events (SSE)** (`server/events/sse.ts`) com heartbeat automático. |

### Exemplos Conceituais de Contratos (Sanitizados)

#### 1. Payload Conceitual de Webhook de Captação (`/api/webhooks/capture/:sourceId`)

```json
{
  "name": "Lead Exemplo",
  "phone": "+5511999990000",
  "email": "lead.exemplo@dominio-ficticio.com",
  "optIn": true,
  "tags": ["campanha-lancamento", "teste-gratis"],
  "metadata": {
    "utm_source": "meta_ads",
    "utm_campaign": "dragon_growth_q4"
  }
}
```

#### 2. Resposta Conceitual de Status de Importação em Lote (12.000+ Registros)

```json
{
  "jobId": "imp_01J9EXAMPLE98765",
  "status": "paused",
  "format": "csv",
  "batchSize": 500,
  "cursorOffset": 4500,
  "totalRows": 12480,
  "metrics": {
    "inserted": 4210,
    "duplicatesSkipped": 275,
    "invalidRows": 15
  },
  "progressPercent": 36.06,
  "resumable": true
}
```

#### 3. Catálogo de Eventos Server-Sent Events (`server/events/sse.ts`)

| Tipo de Evento SSE | Consumidor no Frontend | Conteúdo Resumido |
| :--- | :--- | :--- |
| `system.heartbeat` | `AdminPanel` (SSE Client) | Timestamp de keep-alive para detecção imediata de queda de rede e reconexão. |
| `import.progress` | `CaptureTab` | `jobId`, `cursorOffset`, `totalRows`, `inserted`, `duplicates`, `status`. |
| `instance.status` | `InstancesTab` | `instanceId`, `status` (`Ativa/Conectada`, `Desconectada`, `Autenticação necessária`, `Bloqueada`, `Erro`), `updatedAt`. |
| `campaign.progress` | `EnvioTab`, `DashboardTab` | `campaignId`, `sent`, `failed`, `suppressed`, `queued`, `circuitOpen`. |
| `payment.updated` | `PaymentsTab`, `DashboardTab` | `txid`, `status`, `amountCents`, `planCode`, `paidAt`. |
| `lead.captured` | `LeadsTab`, `DashboardTab` | `leadId`, `sourceId`, `isDuplicate`, `createdAt`. |
| `audit.alert` | `HistoryTab` | `level`, `category`, `message`, `syncedTelegram`. |

---

## 🛡️ Arquitetura de Segurança, Criptografia e Compliance

Por operar simultaneamente uma **superfície pública exposta à internet** (vitrine, checkout, webhooks) e um **painel administrativo com credenciais de gateways, bots e bases de 12.000+ leads**, o **DragonPlayer** foi construído sob uma estratégia rigorosa de **Defense-in-Depth** em ambas as pontas (Backend e Frontend).

### Pilares de Segurança Implementados

#### 1. Criptografia Autenticada em Repouso — **AES-256-GCM** (`server/security/crypto.ts`)
- Todas as credenciais sensíveis armazenadas no banco — tokens do Telegram Bot, credenciais WhatsApp Cloud API / Evolution API, chaves do gateway **NixPay**, segredos de webhooks e **snapshots de sessão do Playwright** — são cifradas com **AES-256-GCM**.
- Cada operação gera um **Vetor de Inicialização (IV) aleatório único** (96 bits) e armazena a **Authentication Tag (128 bits)**, garantindo simultaneamente **confidencialidade** e **integridade/autenticidade** (qualquer adulteração no ciphertext falha na decifragem).
- As chaves mestras são injetadas exclusivamente via variáveis de ambiente de runtime e nunca versionadas ou expostas em logs.

#### 2. Autenticação Administrativa Assinada — **HMAC-SHA-256** (`authMiddleware.ts`)
- O acesso ao `AdminPanel` e às rotas `/api/admin/*` (incluindo o stream SSE) é protegido por tokens assinados criptograficamente com **HMAC-SHA-256**, validados com comparação em tempo constante (`crypto.timingSafeEqual`) para prevenir *timing attacks*.
- Inclui expiração rigorosa, revogação de sessão e validação de integridade do payload do token a cada requisição.

#### 3. Camada de Segurança Client-Side (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`)
- **`e2ee.ts`**: camada dedicada de proteção criptográfica ponta a ponta para tráfego/payloads sensíveis suportados pela aplicação.
- **`secureStorage.ts`**: encapsula a persistência no navegador evitando armazenamento trivial em texto plano de metadados sensíveis de sessão, com expiração e higienização garantida no logout.
- **`securityGuard.ts`**: guardas defensivas de runtime no cliente para integridade de sessão, sanitização preventiva e controle de acesso entre rotas públicas, portal do assinante e `AdminPanel`.

#### 4. Proteção contra **CSV Formula Injection** (Exportação Segura)
Planilhas exportadas de sistemas de CRM/Leads são um vetor clássico de ataque quando um lead malicioso cadastra o nome como `=cmd|' /C calc'!A0` ou `+HYPERLINK(...)`.
- O exportador da `LeadsTab` inspeciona toda célula antes da serialização CSV: qualquer valor iniciado por `=`, `+`, `-`, `@`, `\t` (tab) ou `\r` (CR) é neutralizado de forma segura (prefixação defensiva + escape RFC 4180), protegendo a estação de trabalho dos operadores ao abrir o arquivo no Excel ou Google Sheets.

#### 5. Compliance de Opt-In & Lista de Supressão Obrigatória
- Nenhum disparo sai do motor de campanhas sem passar por uma verificação síncrona de última milha contra `opt_in` e `suppression_list`.
- A inclusão de um contato na lista de supressão (via modal de histórico na `LeadsTab` ou fluxo de descadastro) tem efeito imediato, bloqueando inclusive itens que já estavam previamente enfileirados em campanhas agendadas.

#### 6. Hardening HTTP & Validação Estrita de Fronteira
- **`helmet` v9**: aplica cabeçalhos de segurança modernos (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`).
- **`zod` v4**: 100% dos corpos de requisição, query strings, parâmetros de rota e payloads de webhooks passam por validação estrita com rejeição de campos inesperados e coerção controlada antes de atingir qualquer regra de negócio.
- **`cors` restritivo & `multer` controlado**: controle explícito de origens permitidas e validação rigorosa de tamanho/tipo de arquivos em uploads CSV/JSON.

### Matriz de Ameaças e Mitigações

| Vetor de Ameaça | Risco Potencial | Mitigação Implementada no DragonPlayer |
| :--- | :--- | :--- |
| **Exposição de banco SQLite / backup** | Vazamento de tokens NixPay, Telegram, WhatsApp e sessões Playwright | Criptografia **AES-256-GCM** com IV único e Auth Tag em `server/security/crypto.ts`. |
| **Forja de token administrativo** | Acesso não autorizado ao `AdminPanel` e disparo de campanhas | Tokens assinados **HMAC-SHA-256** + verificação `timingSafeEqual` em `authMiddleware.ts`. |
| **CSV Formula Injection (DDE)** | Execução de fórmulas/comandos na máquina do operador ao abrir CSV | Sanitização obrigatória de prefixos perigosos (`=`, `+`, `-`, `@`, `\t`, `\r`) na exportação. |
| **Replay / Duplicidade de Webhook** | Liquidação duplicada de Pix ou leads repetidos em massa | Verificação de assinatura + transações `BEGIN IMMEDIATE` + chaves `UNIQUE` idempotentes. |
| **Disparo duplicado em concorrência** | Spam para leads e bloqueio de conta WhatsApp | Chave composta `campaign_id:lead_id` + claim atômico transacional + Circuit Breaker. |
| **Envio a lead que pediu Opt-Out** | Violação de privacidade (LGPD) e denúncias de spam | Gate obrigatório de verificação de `opt_in` e `suppression_list` no momento do despacho. |
| **DoS por upload gigante ou payload malformado** | Exaustão de RAM ou crash do Event Loop | Limites estritos no `multer`, parsing gradual em lotes com cursor e validação **Zod v4**. |

---
## 🧪 Qualidade, Testes de Integração e Benchmarks

Em sistemas que combinam **pagamentos Pix**, **importações massivas de 12.000+ leads**, **concorrência transacional** e **automação de navegador**, testes unitários superficiais com mocks excessivos não bastam. O **DragonPlayer** adota uma estratégia de **testes de integração reais** acoplada à análise estática ultrarrápida.

### Suíte de Testes de Integração Reais (`node:test`)

Executada diretamente sobre o runtime nativo do Node.js 24 com suporte a TypeScript sem etapa prévia de transpilação:

```bash
# Execução da suíte de integração real (Node.js 24 nativo)
node --experimental-strip-types --test server/tests/integration.test.ts

# Análise estática ultrarrápida em Rust (Frontend + Backend)
npx oxlint
```

#### Cenários Validados pela Suíte `server/tests/integration.test.ts`

| Suíte / Cenário de Teste | O que é Validado de Forma Real | Garantia de Produção |
| :--- | :--- | :--- |
| **Carga & Importação Gradual (12.000+ Leads)** | Ingestão real de massa com **12.000+ registros** em lotes configuráveis, testando pausa no meio do processamento, persistência do cursor, retomada sem perda de registros e deduplicação exata. | Comprova estabilidade de memória, ausência de travamento do Event Loop e consistência do cursor. |
| **Concorrência Transacional & Claim Atômico** | Disputa simultânea de múltiplos workers sobre a mesma fila de campanha usando `BEGIN IMMEDIATE` + `idempotency_key = campaign_id:lead_id`. | Garante **zero envios duplicados** e ausência de erros `SQLITE_BUSY` não tratados sob alta contenção. |
| **Opt-Out, Lista de Supressão & CSV Seguro** | Inserção na lista de supressão após o enfileiramento e exportação de leads contendo payloads de fórmula (`=cmd...`, `+1+1`). | Valida bloqueio imediato no despacho e neutralização completa de **CSV Formula Injection**. |
| **Orquestração `playwright-core` Isolada** | Criação de instância com diretório `user-data` dedicado, persistência de snapshot cifrado (AES-256-GCM), encerramento e recuperação de estado pós-reinício. | Garante que instâncias não vazam cookies entre si e sobrevivem a restarts do container. |
| **Integração Telegram Bot (`getMe` & Alertas)** | Validação real de credenciais via endpoint `getMe`, cifragem/decifragem do token em banco e disparo de notas/erros estruturados. | Confirma conectividade real, falha graciosa com token inválido e integridade da auditoria. |
| **Segurança de Rotas & Webhooks** | Rejeição de tokens HMAC inválidos/expirados, validação Zod v4 de payloads malformados e idempotência de webhooks de captura/pagamento. | Previne regressões de segurança a cada ciclo de evolução contínua. |

### Análise Estática com `oxlint`

A adoção do **`oxlint`** (linter escrito em Rust) no pipeline de desenvolvimento entrega feedback em milissegundos sobre todo o monorepo TypeScript (`src/` e `server/`), capturando precocemente:
- Promises não aguardadas em handlers Express 5 e workers assíncronos;
- Dependências faltantes ou vazamentos de memória em hooks do React 19 (ex.: `EventSource` SSE ou timers do `SocialProofPopups`);
- Variáveis mortas, comparações inseguras e anti-patterns de tipagem.

---

## 🐳 Topologia Docker, Infraestrutura e Operação

O **DragonPlayer** foi empacotado para deploy previsível, portável e de baixa manutenção via **Docker** e **`docker-compose.yml`**, encapsulando o runtime Node.js 24, o bundle estático otimizado do Vite 8.4 e as dependências de sistema necessárias para o `playwright-core`.

### Diagrama de Topologia de Produção

```mermaid
flowchart LR
    Internet(("Internet / Usuarios / Webhooks")) --> ReverseProxy["Proxy Reverso TLS / HTTPS (Nginx / Caddy / Cloudflare)"]

    subgraph DockerHost["Host Docker - docker-compose.yml"]
        subgraph AppContainer["Container DragonPlayer (Node.js 24 + Playwright Deps)"]
            StaticAssets["Frontend SPA Compilado (Vite 8.4 + Tailwind v4)"]
            ExpressApp["Servidor Express 5.3 + SSE Hub + Workers"]
            PWRuntime["Instancias Chromium Isoladas (playwright-core)"]
        end

        subgraph VolumeMount["Volume Persistente ./server/data"]
            SQLiteFiles[("dragonplayer.sqlite + -wal + -shm")]
            UserDataDirs[("instances/*/user-data + snapshots AES-256-GCM")]
            StagingUploads[("uploads/ temporario Multer")]
        end
    end

    ReverseProxy -->|"HTTPS -> HTTP Interno (Keep-Alive SSE)"| ExpressApp
    ExpressApp --> StaticAssets
    ExpressApp --> PWRuntime
    ExpressApp --> SQLiteFiles
    ExpressApp --> StagingUploads
    PWRuntime --> UserDataDirs

    ExpressApp -->|"HTTPS Outbound"| NixPayAPI["NixPay Pix API"]
    ExpressApp -->|"HTTPS Outbound"| MetaWhatsApp["WhatsApp Cloud / Evolution API"]
    ExpressApp -->|"HTTPS Outbound"| TelegramAPI["Telegram Bot API"]
    ExpressApp -->|"HTTPS Outbound"| ExtWebhooks["Webhooks HTTP Autenticados"]
```

### Variáveis de Ambiente Conceituais (Sanitizadas)

Nenhuma variável real ou segredo é versionado. O container espera injeção via `.env` de produção ou gerenciador de segredos:

| Categoria | Variável Conceitual | Finalidade |
| :--- | :--- | :--- |
| **Runtime** | `NODE_ENV`, `PORT`, `APP_BASE_URL` | Modo de produção, porta interna do Express 5 e URL pública para links/webhooks. |
| **Persistência** | `DATA_DIR` *(padrão `./server/data`)* | Diretório montado no volume Docker para SQLite WAL, `user-data` do Playwright e staging. |
| **Criptografia** | `ENCRYPTION_MASTER_KEY` | Chave mestra de 256 bits para `server/security/crypto.ts` (**AES-256-GCM**). |
| **Autenticação** | `ADMIN_HMAC_SECRET`, `ADMIN_TOKEN_TTL` | Segredo de assinatura **HMAC-SHA-256** (`authMiddleware.ts`) e janela de expiração de sessão. |
| **CORS & Segurança** | `ALLOWED_ORIGINS`, `TRUST_PROXY` | Restrição de origens CORS e reconhecimento correto de cabeçalhos `X-Forwarded-*` atrás de proxy reverso. |
| **Workers & Limites** | `DEFAULT_IMPORT_BATCH_SIZE`, `CIRCUIT_BREAKER_THRESHOLD` | Tamanho padrão dos lotes de importação (12k+ leads) e limiar de falhas consecutivas do circuit breaker. |

### Boas Práticas Operacionais & Backup do SQLite WAL

Em produção, copiar diretamente um arquivo `.sqlite` sem considerar os arquivos `-wal` e `-shm` pode gerar backups inconsistentes. O runbook operacional do **DragonPlayer** estabelece:
1. **Persistência Isolada**: todo estado mutável vive sob `./server/data`, permitindo recriar ou atualizar a imagem Docker (`docker compose up -d --build`) com **zero perda de leads, pagamentos, filas ou sessões Playwright**.
2. **Backup Online Seguro (VACUUM INTO / Checkpoint)**: snapshots periódicos executados via API/comando de backup online do SQLite garantem cópia íntegra mesmo durante picos de escrita de webhooks e campanhas.
3. **Configuração de Proxy para SSE**: no proxy reverso (Nginx/Caddy), o endpoint `/api/admin/events/stream` opera com `proxy_buffering off` e timeout estendido, assegurando entrega instantânea de eventos SSE sem buffering intermediário.
4. **Monitoramento Ativo no Telegram**: qualquer erro não tratado, abertura de circuit breaker ou queda de instância dispara alerta imediato no canal de operações da empresa.

---

## 🧠 Estudos de Caso de Engenharia e Trade-Offs Arquiteturais

Esta seção documenta as **decisões arquiteturais mais complexas** tomadas durante o desenvolvimento do **DragonPlayer**, explicando o problema real enfrentado, as alternativas avaliadas e o porquê da solução escolhida.

---

### Estudo de Caso 1: `node:sqlite` (WAL) Nativo vs. PostgreSQL + Redis Externos

- **Contexto do Problema**: A plataforma precisava suportar simultaneamente leitura paginada de 12.000+ leads, ingestão de webhooks Pix/Captação, fila de campanhas com garantia de não duplicidade e persistência de estado — mantendo custo de infraestrutura enxuto e operação simples para a empresa contratante.
- **Alternativas Avaliadas**:
  1. *PostgreSQL + Redis + BullMQ*: excelente para escala distribuída multi-nó, porém introduz 2 serviços adicionais para monitorar, fazer backup, tunar memória e gerenciar falhas de rede entre containers.
  2. *`better-sqlite3`*: ótimo desempenho, mas depende de compilação nativa C++ (`node-gyp`), frequentemente causando fricção em upgrades do Node.js e imagens Docker multi-arch.
  3. *`node:sqlite` nativo do Node.js 24 em modo WAL*: zero compilação externa, zero latência de rede (chamadas in-process em microssegundos), transações ACID completas e leitura concorrente não bloqueante.
- **Decisão & Resultado**: A escolha do **`node:sqlite` em modo WAL** eliminou uma classe inteira de falhas operacionais e reduziu o footprint de memória e latência de deploy. Com índices compostos adequados e transações `BEGIN IMMEDIATE`, o banco absorveu com folga os benchmarks de **12.000+ leads** e concorrência de workers, entregando simplicidade operacional extrema em um único volume `./server/data`.

---

### Estudo de Caso 2: Claim Atômico (`BEGIN IMMEDIATE`) + Idempotência vs. Fila em Memória

- **Contexto do Problema**: Filas de disparo mantidas apenas em memória (arrays/Promises em RAM) perdem todo o estado em um restart do container e não protegem contra disparos duplicados quando uma campanha é retomada ou disparada concorrentemente.
- **Solução Arquitetada**:
  - Persistência integral da fila na tabela `CAMPAIGN_DELIVERIES` com coluna `UNIQUE(idempotency_key)` formada por `campaign_id:lead_id`.
  - Ciclo de consumo baseado em **`BEGIN IMMEDIATE`**, que adquire o lock de escrita antes de ler os próximos registros elegíveis e marca-os imediatamente como `processing` com `claimed_by`.
  - Acoplamento de **backoff exponencial** (para erros transitórios como HTTP 429/503) e **Circuit Breaker automático** (para falhas consecutivas do provedor).
- **Resultado**: Mesmo sob reinicialização abrupta do container no meio de uma campanha, os itens já enviados permanecem protegidos pela chave de idempotência, itens interrompidos são recuperados com segurança e falhas sistêmicas do provedor pausam o disparo automaticamente antes de desperdiçar a base.

---

### Estudo de Caso 3: Importação Gradual com Cursor Persistido (12.000+ Leads)

- **Contexto do Problema**: Equipes de Growth frequentemente sobem planilhas CSV/JSON exportadas de campanhas antigas ou eventos com mais de 12.000 contatos. Um insert gigante único bloqueava requisições de checkout Pix concorrentes e obrigava o operador a recomeçar do zero se precisasse pausar.
- **Solução Arquitetada**:
  - Processamento orientado a **jobs persistidos (`IMPORT_JOBS`)** com `batch_size` configurável e coluna `cursor_offset`.
  - Entre cada lote commitado, o worker libera o Event Loop do Node.js, permite que requisições de alta prioridade (como webhooks Pix da NixPay) sejam atendidas com latência mínima, verifica se o operador acionou `pause` e publica o progresso real via SSE para a `CaptureTab`.
- **Resultado**: Importação fluida de **12.000+ leads** com feedback visual em tempo real, uso de memória constante (O(batch_size)) e capacidade real de pausar/retomar exatamente do ponto de parada.

---

### Estudo de Caso 4: Isolamento de Instâncias `playwright-core` e Snapshots Cifrados

- **Contexto do Problema**: Automatizar sessões web em servidores Linux containerizados falha rapidamente quando perfis de navegador colidem ou quando o container é atualizado e todas as sessões exigem reautenticação manual simultânea.
- **Solução Arquitetada**:
  - Cada instância recebe um diretório `user-data` fisicamente isolado no volume persistente.
  - O snapshot sensível de sessão é serializado e cifrado com **AES-256-GCM** (`server/security/crypto.ts`).
  - Um reconciliador de inicialização reidrata as sessões após restarts e reporta transições granulares (`Ativa/Conectada`, `Desconectada`, `Autenticação necessária`, `Bloqueada`, `Erro`) via SSE para a `InstancesTab`.
- **Resultado**: Isolamento completo entre contas, proteção criptográfica dos artefatos de sessão em disco e continuidade operacional transparente após atualizações do sistema.

---

### Estudo de Caso 5: Server-Sent Events (SSE) vs. WebSockets para o `AdminPanel`

- **Contexto do Problema**: O painel administrativo precisava atualizar em tempo real o progresso de importações de 12k+ leads, status de instâncias Playwright, confirmações Pix NixPay e entregas de campanhas.
- **Trade-Off Avaliado**: WebSockets oferecem comunicação bidirecional full-duplex, mas exigem protocolo de upgrade separado, gestão manual de reconexão/heartbeat e maior complexidade em proxies corporativos. Como as ações do operador já trafegam de forma limpa e validada via REST (`POST`/`PUT`/`DELETE` com Zod v4 e HMAC), o fluxo em tempo real necessário era essencialmente **unidirecional (Servidor → Painel)**.
- **Decisão & Resultado**: A implementação de **SSE (`server/events/sse.ts`)** sobre HTTP padrão entregou reconexão nativa do navegador (`EventSource`), menor overhead de código e compatibilidade imediata com proxies reversos HTTPS, mantendo toda a camada de mutação sob contratos REST auditáveis e idempotentes.

---
## 📁 Arquitetura de Diretórios e Organização Conceitual

Para manter a base de código sustentável durante a manutenção evolutiva contínua — onde o time precisa iterar rapidamente tanto em experimentos de conversão na vitrine pública quanto em regras críticas de fila, segurança e integrações no backend —, o repositório segue uma separação clara por **domínio funcional** e **fronteira de execução** (`src/` vs. `server/`).

> [!NOTE]
> A árvore abaixo representa a **organização arquitetural conceitual** do projeto (sob NDA), destacando a separação de responsabilidades sem expor implementações internas proprietárias.

```text
dragon-player/
├── src/                                  # Frontend SPA (React 19.3 + TypeScript 7.1 + Vite 8.4 + Tailwind v4)
│   ├── components/
│   │   ├── public/                       # Vitrine Publica & Funil de Conversao
│   │   │   ├── HeroSection.tsx           # Primeira dobra, CTAs e proposta de valor
│   │   │   ├── FloatingEmbers.tsx        # Particulas atmosfericas otimizadas (Framer Motion 15)
│   │   │   ├── DragonArt.tsx             # Identidade visual responsiva Dragon Play
│   │   │   ├── ReleasesSection.tsx       # Catalogo de lancamentos em destaque
│   │   │   ├── StreamingPlatformsSection.tsx # Compatibilidade multiplataforma
│   │   │   ├── BenefitsAndProofSection.tsx   # Beneficios e prova social estruturada
│   │   │   ├── SocialProofPopups.tsx     # Popups periodicos nao intrusivos de atividade
│   │   │   ├── PlansAndHowItWorksSection.tsx # Matriz de planos e passo a passo de ativacao
│   │   │   ├── FreeTrialFunnel.tsx       # Funil de teste gratis com opt-in e validacao
│   │   │   ├── FaqAndFooter.tsx          # Acordeao de objecoes e rodape institucional
│   │   │   └── SupportWidget.tsx         # Widget flutuante de suporte ao cliente
│   │   ├── checkout/                     # Fluxo de Pagamento Pix (NixPay)
│   │   │   ├── Checkout.tsx              # Selecao de plano, dados minimos e criacao de pedido
│   │   │   ├── QrCode.tsx                # Renderizacao QR Code Pix + Copia e Cola + status live
│   │   │   └── NixPaySection.tsx         # Configuracao administrativa e diagnostico NixPay
│   │   ├── portal/                       # Area Autenticada do Assinante
│   │   │   ├── LoginModal.tsx            # Autenticacao enxuta com protecao client-side
│   │   │   └── UserDashboard.tsx         # Painel de planos, testes, pagamentos e suporte
│   │   └── admin/                        # Painel Administrativo de Growth & Automacao (10+ Abas)
│   │       ├── AdminPanel.tsx            # Shell autenticado + cliente SSE multiplexado
│   │       ├── DashboardTab.tsx          # KPIs executivos e telemetria em tempo real
│   │       ├── CaptureTab.tsx            # Fontes de captura e importacao gradual 12k+ leads
│   │       ├── ExtratorTab.tsx           # Coleta controlada e mapeamento de fontes
│   │       ├── ExtractedTableTab.tsx     # Pre-visualizacao e higienizacao pre-importacao
│   │       ├── LeadsTab.tsx              # Gestao server-side, busca full-text, duplicidades, CSV
│   │       ├── MessagesTab.tsx           # Editor de templates, variaveis {{...}} e teste real
│   │       ├── EnvioTab.tsx              # Campanhas, agendamento, fila e circuit breaker
│   │       ├── WhatsAppTab.tsx           # Operacao dedicada WhatsApp Cloud / Evolution API
│   │       ├── InstancesTab.tsx          # Controle de instancias playwright-core via SSE
│   │       ├── IntegrationsTab.tsx       # Telegram getMe, WhatsApp, Webhooks e rate limits
│   │       ├── PaymentsTab.tsx           # Gestao financeira Pix NixPay e reconciliacao
│   │       └── HistoryTab.tsx            # Auditoria estruturada, entregas e erros Telegram
│   ├── security/                         # Camada de Seguranca Client-Side
│   │   ├── e2ee.ts                       # Criptografia ponta a ponta de payloads sensiveis
│   │   ├── secureStorage.ts              # Persistencia protegida de estado de sessao no browser
│   │   └── securityGuard.ts              # Guardas de rota, integridade e sanitizacao runtime
│   └── services/                         # Cliente HTTP tipado e gerenciador EventSource (SSE)
│
├── server/                               # Backend Node.js 24 + Express 5.3 + TypeScript 7.1
│   ├── config/                           # Carregamento seguro de .env e validacao de boot
│   ├── db/                               # Inicializacao node:sqlite (WAL), migrations e indices
│   ├── security/
│   │   ├── crypto.ts                     # Criptografia autenticada AES-256-GCM (IV + Auth Tag)
│   │   └── authMiddleware.ts             # Validacao de tokens HMAC-SHA-256 + timingSafeEqual
│   ├── events/
│   │   └── sse.ts                        # Barramento Server-Sent Events com heartbeat e cleanup
│   ├── routes/                           # Rotas REST validadas com Zod v4 e Multer
│   ├── webhooks/                         # Handlers idempotentes (/capture/:sourceId e NixPay)
│   ├── workers/
│   │   ├── batchImporter.ts              # Importador gradual 12k+ leads com cursor persistido
│   │   ├── campaignDispatcher.ts         # Claim atomico BEGIN IMMEDIATE, backoff, circuit breaker
│   │   └── instanceOrchestrator.ts       # Ciclo de vida playwright-core + snapshots cifrados
│   ├── integrations/
│   │   ├── nixpay.ts                     # Adaptador Pix NixPay (criacao e reconciliacao)
│   │   ├── telegramNotes.ts              # Validacao getMe e sincronizacao de notas/erros
│   │   ├── whatsappEvolution.ts          # Adaptador WhatsApp Cloud API (Meta) & Evolution API
│   │   └── webhookOutbound.ts            # Disparador HTTP autenticado com rate limits
│   ├── tests/
│   │   └── integration.test.ts           # Suite real node:test (12k+ leads, concorrencia, PW, TG)
│   └── data/                             # Volume persistente Docker (SQLite WAL + user-data)
│
├── Dockerfile                            # Build multi-stage Node 24 + dependencias Playwright
├── docker-compose.yml                    # Orquestracao de producao com volume ./server/data
└── oxlint / tsconfig / vite.config.ts    # Qualidade estatica, tipagem estrita e build otimizado
```

---

## ⚡ Engenharia de Frontend, UX Orientada à Conversão (CRO) e Performance

Um desafio singular do **DragonPlayer** é abrigar, sob a mesma base React 19.3 + Vite 8.4, **duas experiências radicalmente distintas**:
1. **Experiência Pública (B2C / Aquisição)**: exige carregamento instantâneo em redes móveis 4G, animações fluidas a 60 FPS, zero layout shift e foco absoluto em conversão no funil (`FreeTrialFunnel`) e checkout Pix (`Checkout` + `QrCode`).
2. **Experiência Administrativa (B2B / Operações de Growth)**: um cockpit operacional denso (`AdminPanel`) com mais de 10 abas interconectadas, tabelas server-side sobre bases de 12.000+ leads, editores de templates com prévia dinâmica e telemetria contínua via SSE.

### Estratégias Técnicas Aplicadas no Frontend

| Dimensão | Técnica Implementada | Impacto Mensurável |
| :--- | :--- | :--- |
| **Code-Splitting Agressivo (Vite 8.4)** | Separação completa entre o bundle da vitrine pública e o chunk lazy-loaded do `AdminPanel`. | Visitantes orgânicos/pagos **nunca** baixam o código das 10+ abas administrativas, acelerando o Time to Interactive (TTI). |
| **Estilização Zero-Runtime (Tailwind CSS v4)** | Compilação nativa via `@tailwindcss/vite` com árvore de utilitários purgada automaticamente. | CSS final ultracompacto, eliminando overhead de CSS-in-JS em runtime durante animações e rolagem. |
| **Animações GPU-Accelerated (Framer Motion 15)** | Restrição de animações críticas (`FloatingEmbers`, `DragonArt`, `SocialProofPopups`, modais) a propriedades compostas (`transform` e `opacity`). | Evita *layout thrashing* e mantém fluidez visual em smartphones Android/iOS de entrada e intermediários. |
| **Resiliência do Cliente SSE no `AdminPanel`** | Singleton de `EventSource` com reconexão automática exponencial, detecção de perda de heartbeat e re-hidratação de estado da aba ativa ao reconectar. | O operador nunca vê dados congelados após oscilações breves de internet ou restart do container. |
| **Feedback Otimista & Prevenção de Duplo Clique** | Bloqueio de submissão concorrente em formulários de conversão (`FreeTrialFunnel`, `Checkout`) e ações críticas administrativas (`EnvioTab`, `LeadsTab`). | Reduz drasticamente leads duplicados e cobranças Pix redundantes geradas por cliques repetidos no mobile. |
| **Camada Client-Side Security** | Uso coordenado de `e2ee.ts`, `secureStorage.ts` e `securityGuard.ts` para isolamento de sessão e proteção de dados sensíveis no navegador. | Eleva a postura de segurança no endpoint do usuário e do operador administrativo. |

---

## 🔗 Integração Estratégica com o Ecossistema Dragon Play

Como **ramificação oficial de Growth & Aquisição** da mesma empresa contratante do **Dragon Play**, o **DragonPlayer** foi desenhado com **fronteiras de domínio limpas** para cooperar com a operação interna sem criar acoplamento rígido de banco de dados ou risco de indisponibilidade em cascata.

```mermaid
flowchart TB
    subgraph ExternalChannels["Canais de Aquisicao e Trafego"]
        Ads["Campanhas Pagas / Social / Afiliados"]
        Organic["Busca Organica / Indicacoes"]
        CSVLists["Bases Legadas CSV / JSON (12.000+ Leads)"]
    end

    subgraph DragonPlayerEco["DragonPlayer - Frente de Growth, Checkout e Automacao (Este Projeto)"]
        Vitrine["Vitrine Publica + FreeTrialFunnel"]
        CheckoutPix["Checkout + QrCode + NixPay Pix"]
        GrowthCore["Base de Leads + Motor de Campanhas Idempotente + Playwright"]
        OutboundWH["Adaptador Webhook HTTP Autenticado + Telegram Notes"]
    end

    subgraph DragonPlayInternal["Dragon Play Dashboard - Operacao Interna da Empresa"]
        CRM["CRM de Assinantes Ativos"]
        InfraOps["Gestao de DNS e Servidores"]
        Financeiro["Controle Financeiro Recorrente"]
    end

    Ads --> Vitrine
    Organic --> Vitrine
    CSVLists --> GrowthCore

    Vitrine --> CheckoutPix
    Vitrine --> GrowthCore
    CheckoutPix --> GrowthCore
    GrowthCore --> OutboundWH

    OutboundWH -->|"Eventos de Conversao / Lead Qualificado (Webhook Autenticado)"| CRM
    CheckoutPix -->|"Conciliacao de Receita de Aquisicao"| Financeiro
    CRM -.->|"Separacao de Blast Radius: Operacao Interna Isolada"| InfraOps
```

### Benefícios Corporativos da Separação de Domínios

1. **Isolamento de Blast Radius**: picos de tráfego em campanhas promocionais, importações de 12.000+ leads ou instabilidade de APIs de mensageria (WhatsApp/Evolution) **jamais impactam** o gerenciamento de DNS, servidores ou o CRM de assinantes ativos do *Dragon Play Dashboard*.
2. **Velocidade de Experimentação Comercial**: a equipe de marketing pode testar novos layouts de planos, novas provas sociais (`SocialProofPopups`), novos templates de mensagens e novos fluxos de teste grátis sem exigir janelas de manutenção na operação core.
3. **Interoperabilidade por Contratos**: a troca de informações entre a frente de aquisição (**DragonPlayer**) e o back-office (**Dragon Play**) ocorre por **webhooks HTTP autenticados com rate limits e retries**, mantendo os sistemas desacoplados e auditáveis.

---
## 🚨 Protocolo de Resiliência, Observabilidade e Recuperação de Desastres

Em automação de growth e checkout Pix em produção, **falhas externas são inevitáveis**: APIs de mensageria sofrem rate limiting (`HTTP 429`), provedores passam por janelas de instabilidade (`HTTP 502/503`), containers são atualizados no meio de uma campanha e sessões de navegador expiram. O diferencial do **DragonPlayer** está em tratar a falha como **cidadã de primeira classe** na arquitetura.

### 1. Anatomia do Backoff Exponencial com Jitter

Quando um adaptador de canal (WhatsApp Cloud API, Evolution API ou Webhook HTTP) retorna um erro classificado como **transitório** (timeout de rede, `ECONNRESET`, `429 Too Many Requests`, `5xx`), o item da fila não é descartado nem reenviado imediatamente em loop agressivo. O worker agenda a próxima tentativa segundo a política:

$$\text{delay}_n = \min\Big(\text{baseDelay} \times 2^{(n - 1)},\; \text{maxDelay}\Big) + \text{jitter}(0,\; \text{jitterWindow})$$

| Tentativa (`n`) | Comportamento Esperado | Efeito na Fila & Provedor |
| :--- | :--- | :--- |
| **Tentativa 1 (Falha Inicial)** | Item retorna para `retry_scheduled` com atraso curto + jitter aleatório. | Absorve micro-oscilações de rede sem impactar o ritmo da campanha. |
| **Tentativas Intermediárias** | Atraso dobra progressivamente, espalhando reenvios (*anti-thundering herd*). | Evita amplificar sobrecarga em provedores que retornaram `429` ou `503`. |
| **Exaustão (`n = max_retries`)** | Item transita para `failed`, registra código HTTP/erro técnico e libera o slot. | Visibilidade completa na `HistoryTab` sem travar os demais leads da campanha. |
| **Erros Permanentes (`400`/`401`/`404` de contato inválido)** | Falha rápida (*fail-fast*), sem desperdiçar retentativas inúteis. | Economiza cota de rate limit por minuto e diário do canal. |

### 2. Mecânica do Circuit Breaker Automático por Canal

Para impedir que uma credencial revogada, uma instância WhatsApp desconectada ou um endpoint de webhook fora do ar marque milhares de leads como `failed` em poucos segundos, o motor monitora **falhas consecutivas por campanha/canal**:

1. **Estado Fechado (`CLOSED`)**: operação normal; cada entrega bem-sucedida zera o contador `consecutive_failures`.
2. **Abertura Automática (`OPEN`)**: ao atingir o limiar configurado (`CIRCUIT_BREAKER_THRESHOLD`), o worker interrompe imediatamente novos claims da campanha, marca `circuit_open = true`, atualiza a `EnvioTab` via SSE e dispara um alerta crítico estruturado no **Telegram Bot**.
3. **Recuperação Controlada**: após o operador diagnosticar e corrigir a causa raiz (ex.: renovar token na `IntegrationsTab` ou reconectar instância na `InstancesTab`), a campanha é retomada de forma segura exatamente a partir dos itens ainda em `queued`, respeitando a chave `campaign_id:lead_id`.

### 3. Reconciliação Pós-Reinício (Crash Recovery)

Ao subir após um restart planejado (deploy Docker) ou queda inesperada de energia:
- **Itens órfãos em `processing`**: o boot do `campaignDispatcher` identifica registros cujo `claimed_at` excedeu o lease de segurança e os devolve com segurança para reavaliação, sem violar a idempotência.
- **Jobs de Importação (`12.000+` leads)**: qualquer importação que estava em `running` no instante do shutdown é preservada em estado pausável no último `cursor_offset` commitado em transação WAL, permitindo retomada limpa pela `CaptureTab`.
- **Instâncias `playwright-core`**: o `instanceOrchestrator` relê o catálogo persistido, valida os diretórios `user-data` e snapshots cifrados (AES-256-GCM) e publica o status real atualizado via SSE (`Ativa/Conectada` ou `Autenticação necessária`).

### 4. Matriz de Observabilidade e Alertas Sincronizados com Telegram

| Nível | Categoria de Evento | Persistido em `AUDIT_LOGS` | Notificado via SSE | Sincronizado no Telegram Bot |
| :--- | :--- | :---: | :---: | :---: |
| **`INFO`** | Lead captado via Funil/Webhook, importação concluída, template atualizado | Sim | Sim | Configurável (resumos) |
| **`SUCCESS`** | Pagamento Pix NixPay confirmado, campanha finalizada, instância conectada | Sim | Sim | Sim (nota operacional) |
| **`WARN`** | Rate limit por minuto/dia atingido, instância em `Autenticação necessária`, retry agendado | Sim | Sim | Sim (alerta preventivo) |
| **`ERROR`** | Falha de entrega definitiva, webhook com assinatura inválida, erro de parser | Sim | Sim | Sim (erro estruturado) |
| **`CRITICAL`** | **Circuit Breaker aberto**, instância `Bloqueada`/`Erro`, falha no gateway NixPay | Sim | Sim | **Sim (prioridade imediata)** |

### 5. Runbook Operacional de Produção (Contingência Rápida)

| Incidente Observado | Diagnóstico Imediato | Ação de Mitigação Padronizada |
| :--- | :--- | :--- |
| **Campanha pausou automaticamente** | Verificar badge de *Circuit Breaker* na `EnvioTab` e último erro na `HistoryTab` / Telegram. | Validar conectividade do canal na `IntegrationsTab` (ex.: testar token/Evolution API), corrigir credencial ou limite e acionar **Retomar Campanha**. |
| **Instância Playwright marcada como `Autenticação necessária` ou `Bloqueada`** | Conferir alerta em tempo real na `InstancesTab`. | Se `Autenticação necessária`, realizar nova autenticação para regenerar o snapshot cifrado AES-256-GCM; se `Bloqueada`, manter parada pelo período de cooldown para preservar a conta. |
| **Importação de 12.000+ leads pausada manualmente** | Inspecionar `cursorOffset` e métricas de duplicidade na `CaptureTab`. | Retomar o job diretamente do cursor persistido; nenhum registro já inserido será duplicado. |
| **Webhook Pix NixPay não refletiu na hora** | Consultar logs estruturados na `PaymentsTab` e `HistoryTab` pelo `txid`. | Verificar assinatura/conectividade na `NixPaySection` e acionar reconciliação segura (idempotente). |

---

## 📋 Governança de Dados, Ciclo de Vida de Leads e Conformidade (LGPD)

Tratar dezenas de milhares de contatos em campanhas de growth exige disciplina técnica rigorosa para equilibrar **taxa de conversão** com **respeito à privacidade do titular** e **higiene da base**.

### Diagrama de Ciclo de Vida de um Lead

```mermaid
stateDiagram-v2
    [*] --> Captado: FreeTrialFunnel / Webhook / Extrator / Importacao CSV-JSON
    Captado --> Normalizado: Sanitizacao de telefone (E.164), email (lowercase) e Zod v4
    Normalizado --> DuplicadoMesclado: Identificador ja existente na base
    Normalizado --> QualificadoOptIn: Opt-in confirmado e fora da lista de supressao

    DuplicadoMesclado --> QualificadoOptIn: Metadados atualizados sem duplicar registro
    QualificadoOptIn --> EmNutricao: Enfileirado em campanha (idempotency_key unica)
    EmNutricao --> ConvertidoPix: Pagamento confirmado via NixPay (PaymentsTab)
    EmNutricao --> SuprimidoOptOut: Solicitacao de Opt-Out (Modal LeadsTab / Descadastro)
    QualificadoOptIn --> SuprimidoOptOut: Inclusao manual ou automatica na Lista de Supressao
    ConvertidoPix --> SuprimidoOptOut: Titular solicita nao receber novas campanhas

    SuprimidoOptOut --> [*]: Bloqueio permanente em todos os disparos futuros
```

### Regras de Normalização e Deduplicação Determinística

Para impedir que o mesmo contato entre como `"(11) 99999-0000"`, `"+55 11 99999-0000"` e `"5511999990000"` e acabe recebendo três disparos diferentes:
- **Telefones**: remoção de caracteres não numéricos, padronização de DDI/DDD e armazenamento em coluna indexada `phone_normalized`.
- **E-mails**: conversão para minúsculas (`toLowerCase()`), remoção de espaços laterais (`trim()`) e validação sintática estrita via **Zod v4** antes de persistir em `email_normalized`.
- **Detecção de Duplicidades**: consultas rápidas sobre índices únicos/compostos identificam colisões tanto na captura unitária (funil/webhook) quanto na importação gradual de **12.000+ registros**, contabilizando duplicados ignorados/mesclados com transparência total para o operador.

### Defesa Técnica contra CSV Formula Injection na Exportação

Quando um operador exporta leads da `LeadsTab` para análise gerencial em planilhas, células controladas pelo usuário (como `nome` ou `metadata`) podem conter fórmulas maliciosas. A tabela abaixo ilustra a higienização aplicada automaticamente pelo exportador do **DragonPlayer**:

| Entrada Maliciosa / Arriscada no Lead | Risco em Excel / LibreOffice / Sheets | Saída Sanitizada pelo DragonPlayer |
| :--- | :--- | :--- |
| `=cmd\|' /C calc'!A0` | Execução de comando local (DDE Injection) | `"'=cmd\|' /C calc'!A0"` (tratado estritamente como texto literal) |
| `+HYPERLINK("http://evil.example","Clique")` | Phishing e exfiltração de dados da planilha | `"'+HYPERLINK(""http://evil.example"",""Clique"")"` |
| `-2+3+cmd\|' /C notepad'!A0` | Execução de payload via operador unário `-` | `"'-2+3+cmd\|' /C notepad'!A0"` |
| `@SUM(1+1)*cmd\|' /C calc'!A0` | Invocação de função de planilha via `@` | `"'@SUM(1+1)*cmd\|' /C calc'!A0"` |
| `\t=IMPORTXML(...)` ou `\r=1+1` | Evasão de filtros ingênuos via whitespace de controle | Neutralização do caractere de controle + escape RFC 4180 |

---
## 📈 Changelog e Roadmap de Melhorias Contínuas

O **DragonPlayer** está **100% concluído, entregue e operando em produção**, mantendo uma cadência ativa de **manutenção evolutiva** com foco em conversão (CRO), performance, segurança e confiabilidade operacional.

### Histórico de Versões (`v1.0.0` → `v2.5.0`)

#### `v1.0.0` — Fundação da Vitrine Pública & Funil de Conversão
- Lançamento da arquitetura inicial em **React + TypeScript + Vite + Tailwind CSS + Framer Motion** para a frente de aquisição da empresa **Dragon Play**.
- Entrega da vitrine completa: `HeroSection`, `FloatingEmbers`, `DragonArt`, `ReleasesSection`, `StreamingPlatformsSection`, `BenefitsAndProofSection`, `SocialProofPopups`, `PlansAndHowItWorksSection`, `FreeTrialFunnel`, `FaqAndFooter` e `SupportWidget`.
- Estruturação do backend inicial em **Node.js + Express** com validação de entrada e captura de leads do funil.

#### `v1.3.0` — Checkout Pix NixPay & Portal do Assinante
- Integração completa com o gateway **NixPay** (`Checkout`, `QrCode`, `NixPaySection`, `PaymentsTab`) com geração de QR Code Pix, Copia e Cola, expiração controlada e reconciliação via webhook.
- Lançamento do **Portal do Usuário** (`UserDashboard`, `LoginModal`) permitindo acompanhamento de planos, testes grátis e pagamentos.
- Introdução da camada de segurança client-side (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`).

#### `v1.6.0` — Painel Administrativo de Leads, Importação em Larga Escala & Proteção CSV
- Expansão do `AdminPanel` com `DashboardTab`, `CaptureTab`, `ExtratorTab`, `ExtractedTableTab` e `LeadsTab`.
- Migração da persistência para **`node:sqlite` (Node.js 24) em modo WAL** com paginação server-side, busca full-text, filtros combinados, detecção de duplicidades e exclusão em lote.
- Implementação do **Importador Gradual CSV/JSON (12.000+ registros)** com lotes configuráveis (`batch_size`), cursor persistido (`cursor_offset`), pausa/retomada sem perda de estado e progresso em tempo real via SSE (`server/events/sse.ts`).
- Adição de proteção obrigatória contra **CSV Formula Injection** na exportação de leads e modal de histórico + **Opt-Out / Lista de Supressão**.

#### `v2.0.0` — Motor de Campanhas Idempotente & Integrações Multicanal
- Entrega completa de `MessagesTab`, `EnvioTab`, `WhatsAppTab`, `IntegrationsTab` e `HistoryTab`.
- Implementação do motor de filas transacional com **claim atômico (`BEGIN IMMEDIATE`)**, chave de idempotência composta (`campaign_id:lead_id`), verificação obrigatória de opt-in/supressão, **retries com backoff exponencial** e **circuit breaker automático**.
- Integrações reais com **Telegram / Bot Notes** (validação oficial `getMe` e sincronização de logs/erros), **WhatsApp Business Cloud API (Meta) / Evolution API** (`whatsappEvolution.ts`) e **Webhook HTTP autenticado** com rate limits por minuto e diários.

#### `v2.3.0` — Orquestração Isolada de Navegador (`playwright-core`) & Hardening Criptográfico
- Lançamento da **`InstancesTab`** com orquestração de instâncias `playwright-core` isoladas por diretórios `user-data` dedicados, snapshots cifrados de sessão e recuperação automática pós-reinício.
- Telemetria granular em tempo real via SSE (`Ativa/Conectada`, `Desconectada`, `Autenticação necessária`, `Bloqueada`, `Erro`).
- Hardening completo: criptografia autenticada **AES-256-GCM** (`server/security/crypto.ts`), tokens administrativos assinados com **HMAC-SHA-256** (`authMiddleware.ts`), `helmet` v9 e validação estrita **Zod v4**.

#### `v2.5.0` — Stack Moderna (React 19.3 / Vite 8.4 / Express 5.3 / Node 24), Suíte Real 12k+ & Docker Produção
- Atualização e consolidação sobre **TypeScript 7.1**, **React 19.3**, **Vite 8.4**, **Tailwind CSS v4**, **Framer Motion 15**, **Node.js 24** e **Express 5.3**.
- Consolidação da suíte de testes de integração reais (`node --experimental-strip-types --test server/tests/integration.test.ts`) validando carga de **12.000+ leads**, concorrência transacional, Playwright e Telegram, além de análise estática com **`oxlint`**.
- Empacotamento **Docker + `docker-compose.yml`** com volume persistente `./server/data` pronto para operação contínua.

---

### Roadmap de Melhorias Contínuas (Manutenção Evolutiva Ativa)

| Horizonte | Iniciativa Evolutiva | Objetivo de Negócio & Engenharia |
| :--- | :--- | :--- |
| **Contínuo (CRO)** | Otimizações iterativas no `FreeTrialFunnel`, copy de planos e microinterações do `Checkout` Pix | Elevar continuamente a taxa de conversão de visitante → teste grátis → pagamento Pix liquidado. |
| **Contínuo (Performance)** | Refinamento de índices SQLite WAL, redução adicional de bundle Vite 8.4 e telemetria de latência de endpoints | Manter respostas sub-50ms conforme a base histórica ultrapassa dezenas de milhares de leads e entregas. |
| **Contínuo (Segurança)** | Rotação automatizada de chaves mestras AES-256-GCM, auditoria periódica de dependências e hardening de CSP | Sustentar postura de segurança enterprise em superfície pública e painel administrativo. |
| **Evolutivo (Growth)** | Segmentação dinâmica avançada por comportamento no funil (ex.: Pix gerado não pago → recuperação automática) | Aumentar recuperação de checkouts abandonados respeitando rigorosamente opt-in e supressão. |
| **Evolutivo (Observabilidade)** | Exportação de métricas estruturadas de entregas/conversão por janela horária e relatórios periódicos automáticos no Telegram | Dar visibilidade executiva proativa para a liderança comercial da **Dragon Play**. |

---

## ❓ FAQ Técnico e Arquitetural

### 1. Qual é a relação exata entre o DragonPlayer e o Dragon Play Dashboard?
Ambos pertencem à **mesma empresa contratante** e compõem o mesmo ecossistema corporativo. O **Dragon Play Dashboard** gerencia a operação interna (CRM de assinantes ativos, DNS, servidores e controle financeiro interno), enquanto o **DragonPlayer** é a **ramificação estratégica de Growth & Aquisição**: vitrine pública, funil de teste grátis, checkout Pix (NixPay), portal do cliente e plataforma de captação de leads e automação de campanhas multicanal.

### 2. Por que o código-fonte não está público neste repositório?
O projeto foi desenvolvido sob **contrato freelance com cláusula de sigilo (NDA)** e encontra-se em operação comercial ativa. Esta documentação apresenta com total transparência técnica a arquitetura, decisões de engenharia, modelagem de dados, segurança e resultados — preservando a propriedade intelectual da empresa contratante.

### 3. Por que usar `node:sqlite` (WAL) em vez de PostgreSQL + Redis?
O `node:sqlite` nativo do Node.js 24 elimina compilação C++ (`node-gyp`), elimina latência de rede entre aplicação e banco e reduz drasticamente a complexidade operacional do deploy Docker. Em modo **WAL** com transações **`BEGIN IMMEDIATE`** e índices compostos adequados, atende com folga leitura concorrente paginada, webhooks Pix e filas transacionais sobre bases de **12.000+ leads** em um único volume persistente (`./server/data`).

### 4. Como o sistema garante que um lead não receba a mesma mensagem de campanha duas vezes?
A garantia é **estrutural no banco de dados**, não apenas lógica em memória: cada entrega possui uma chave `UNIQUE` composta (`idempotency_key = campaign_id:lead_id`) combinada com **claim atômico (`BEGIN IMMEDIATE`)** no worker. Mesmo sob restarts abruptos ou múltiplas execuções concorrentes, o SQLite impede duplicidade.

### 5. O que acontece se uma importação de 12.000+ leads for pausada no meio ou o servidor reiniciar?
O importador grava cada lote (`batch_size` configurável) de forma transacional e persiste o `cursor_offset` no SQLite. Ao pausar ou reiniciar o container, a retomada continua exatamente do registro seguinte ao último lote confirmado, sem perda de dados e sem duplicar registros já importados.

### 6. Como funciona o isolamento das instâncias `playwright-core`?
Cada instância opera com um diretório `user-data` dedicado dentro do volume `./server/data`, evitando qualquer vazamento de cookies ou storage entre sessões. Além disso, o snapshot de sessão é cifrado em **AES-256-GCM** (`server/security/crypto.ts`), permitindo recuperação automática pós-reinício e monitoramento em tempo real na `InstancesTab` via SSE.

### 7. Como as credenciais de NixPay, Telegram e WhatsApp são protegidas?
Nenhuma credencial sensível é armazenada em texto plano nem enviada ao navegador. Todas são cifradas em repouso no servidor com **AES-256-GCM** (IV aleatório único + Authentication Tag), utilizando chave mestra injetada via variável de ambiente em runtime.

### 8. Por que SSE (`server/events/sse.ts`) foi escolhido em vez de WebSockets?
No `AdminPanel`, o fluxo em tempo real (progresso de importações, status de instâncias, confirmações Pix, progresso de campanhas) é unidirecional do servidor para o navegador, enquanto comandos do operador são mutações REST validadas por **Zod v4** e **HMAC-SHA-256**. O **SSE** oferece reconexão nativa via `EventSource`, menor complexidade e compatibilidade nativa com proxies reversos HTTPS.

### 9. Como o DragonPlayer protege os operadores contra CSV Formula Injection?
Antes de serializar qualquer célula na exportação CSV da `LeadsTab`, o backend inspeciona se o conteúdo começa com caracteres interpretáveis como fórmula por planilhas (`=`, `+`, `-`, `@`, `\t`, `\r`) e aplica neutralização defensiva + escape RFC 4180, bloqueando vetores de execução DDE/fórmulas no Excel e Google Sheets.

### 10. O que acontece se o WhatsApp ou um Webhook externo ficar fora do ar no meio de uma campanha?
Falhas transitórias acionam **retries com backoff exponencial**. Se as falhas persistirem consecutivamente até o limiar configurado, o **Circuit Breaker automático** abre, pausa a campanha com segurança para preservar o restante da fila e dispara um alerta crítico imediato na `EnvioTab`, na `HistoryTab` e no **Telegram Bot**.

### 11. Como o sistema trata pedidos de descadastro (Opt-Out) de leads?
O operador pode adicionar qualquer lead à **Lista de Supressão** diretamente pelo modal de histórico na `LeadsTab` (ou via fluxo automatizado). O motor de envio executa uma verificação obrigatória de `opt_in` e `suppression_list` no instante exato do despacho, bloqueando inclusive mensagens que já estavam enfileiradas previamente.

### 12. Como a confiabilidade de 12.000+ leads e das integrações é verificada antes de evoluções em produção?
Através da suíte automatizada de testes de integração reais executada via `node --experimental-strip-types --test server/tests/integration.test.ts` — que exercita ingestão real de 12.000+ leads, concorrência transacional, Playwright e validação Telegram `getMe` — combinada à análise estática com **`oxlint`**.

---

## 📐 Especificação Detalhada de Contratos de Validação (Zod v4) e Códigos HTTP

Toda superfície HTTP do **DragonPlayer** — seja um formulário público do `FreeTrialFunnel`, um webhook externo de captação, uma notificação de liquidação do gateway **NixPay** ou um comando administrativo do `AdminPanel` — atravessa uma camada obrigatória de validação em runtime construída com **Zod v4**. Nenhum dado não validado alcança a camada de serviços ou o banco `node:sqlite`.

### Princípios de Validação de Fronteira

1. **Strict Parsing (Rejeição de Campos Desconhecidos)**: schemas configurados em modo estrito impedem *Mass Assignment* e poluição de objetos com propriedades não previstas.
2. **Coerção e Normalização Determinística**: telefones, e-mails, limites de paginação (`page`, `limit`), tamanhos de lote (`batchSize`) e códigos de planos são normalizados já na fronteira da API.
3. **Mensagens de Erro Estruturadas e Seguras**: falhas de validação retornam `HTTP 400` ou `HTTP 422` com o caminho do campo e motivo legível para o frontend, sem jamais expor stack traces, nomes internos de tabelas SQL ou detalhes de infraestrutura em produção.

### Matriz de Schemas Conceituais de Entrada

#### 1. Contrato de Captação Pública (`FreeTrialFunnel` & `/api/webhooks/capture/:sourceId`)

| Campo | Tipo & Regra Zod v4 | Normalização Aplicada | Obrigatório |
| :--- | :--- | :--- | :---: |
| `name` | `string` (min 2, max 120 caracteres) | `trim()`, colapso de espaços múltiplos, proteção XSS/CSV | Sim |
| `phone` | `string` (formato telefone válido, 10–15 dígitos) | Extração de dígitos + normalização E.164 (`phone_normalized`) | Sim* |
| `email` | `string` (RFC email válido, max 180 caracteres) | `trim().toLowerCase()` (`email_normalized`) | Condicional* |
| `optIn` | `boolean` (deve ser explicitamente `true` para disparo) | Registro de timestamp e origem do consentimento | Sim |
| `tags` | `array<string>` (max 10 itens, max 32 chars/item) | Deduplicação e lowercase | Não |
| `metadata` | `record<string, string \| number \| boolean>` (limite de tamanho) | Sanitização de chaves UTM e rejeição de profundidade aninhada | Não |

*\*Ao menos um identificador primário válido (`phone` ou `email`) conforme a configuração do canal de origem.*

#### 2. Contrato de Criação de Cobrança Pix (`Checkout` → NixPay)

| Campo | Tipo & Regra Zod v4 | Validação de Negócio | Obrigatório |
| :--- | :--- | :--- | :---: |
| `planCode` | `enum` dos planos ativos publicados | Valor em centavos (`amount_cents`) sempre resolvido no servidor (nunca confiado ao cliente) | Sim |
| `customerName` | `string` (min 2, max 120) | Sanitizado e vinculado ao registro do lead | Sim |
| `customerPhone` | `string` (telefone normalizável) | Deduplicação e associação ao `UserDashboard` | Sim |
| `customerEmail` | `string` (e-mail válido) | Envio de confirmação e vínculo ao portal | Condicional |
| `idempotencyToken` | `string` (UUID/ULID gerado na sessão de checkout) | Evita cobranças Pix duplicadas em cliques repetidos | Sim |

#### 3. Contrato de Criação e Agendamento de Campanha (`EnvioTab`)

| Campo | Tipo & Regra Zod v4 | Proteção Aplicada | Obrigatório |
| :--- | :--- | :--- | :---: |
| `name` | `string` (min 3, max 140) | Identificação na `EnvioTab` e `HistoryTab` | Sim |
| `templateId` | `string` (ID existente em `MESSAGE_TEMPLATES`) | Gera snapshot imutável do corpo da mensagem ao iniciar | Sim |
| `channelId` | `string` (ID de canal ativo em `INTEGRATION_CHANNELS`) | Valida se canal está habilitado e sem circuit breaker bloqueado | Sim |
| `filters` | Objeto de segmentação (`sourceId`, `status`, `tags`, `dateRange`) | Exclui automaticamente leads sem `opt_in` ou em `SUPPRESSION_LIST` | Não |
| `scheduledAt` | `datetime` ISO-8601 (futuro ou `null` para imediato) | Agendamento persistido em UTC no SQLite | Não |
| `maxRetries` | `int` (min 0, max 5) | Limita retentativas com backoff exponencial | Não |

#### 4. Contrato de Configuração de Integrações (`IntegrationsTab`)

| Campo | Tipo & Regra Zod v4 | Proteção Aplicada | Obrigatório |
| :--- | :--- | :--- | :---: |
| `provider` | `enum("telegram", "whatsapp_cloud", "whatsapp_evolution", "webhook_http", "nixpay")` | Seleciona adaptador correspondente | Sim |
| `credentials` | Objeto específico por provedor (tokens, URLs HTTPS, `chat_id`) | Cifrado imediatamente com **AES-256-GCM** antes de gravar no SQLite | Sim |
| `rateLimitPerMinute` | `int` (min 1, max configurável por provedor) | Controla burst de envios por minuto | Sim |
| `rateLimitPerDay` | `int` (min 1, `>= rateLimitPerMinute`) | Protege tier diário da conta WhatsApp/API | Sim |
| `verifyConnection` | `boolean` | Quando `true`, executa validação real (ex.: `getMe` no Telegram) | Não |

### Tabela Padronizada de Códigos HTTP e Semântica de Erros

| Código HTTP | Código Interno Conceitual | Cenário de Ocorrência | Ação Esperada no Cliente / Integrador |
| :---: | :--- | :--- | :--- |
| **`200 OK`** | `SUCCESS` | Consulta paginada, atualização de configuração, webhook idempotente já processado. | Renderizar dados ou encerrar retry de webhook. |
| **`201 Created`** | `RESOURCE_CREATED` | Novo lead captado, nova cobrança Pix NixPay, novo template ou campanha criada. | Atualizar estado local e aguardar confirmação SSE. |
| **`202 Accepted`** | `JOB_QUEUED` | Upload CSV/JSON de 12.000+ leads aceito para processamento gradual em lotes. | Acompanhar progresso em tempo real via `import.progress` (SSE). |
| **`400 Bad Request`** | `MALFORMED_REQUEST` | JSON inválido, arquivo ausente no upload Multer ou cabeçalho malformado. | Corrigir sintaxe da requisição antes de reenviar. |
| **`401 Unauthorized`** | `AUTH_INVALID_OR_EXPIRED` | Token administrativo **HMAC-SHA-256** ausente, adulterado ou expirado. | Limpar `secureStorage.ts` e redirecionar para login. |
| **`403 Forbidden`** | `ORIGIN_OR_SIGNATURE_DENIED` | Origem CORS não permitida ou assinatura de webhook inválida. | Bloqueio imediato + registro em `AUDIT_LOGS`. |
| **`404 Not Found`** | `RESOURCE_NOT_FOUND` | `leadId`, `txid`, `campaignId`, `instanceId` ou `sourceId` inexistente. | Exibir feedback contextual sem retry automático. |
| **`409 Conflict`** | `STATE_CONFLICT` | Tentativa de retomar importação já concluída ou conflito de chave única. | Re-sincronizar estado atual com o servidor. |
| **`413 Payload Too Large`** | `UPLOAD_LIMIT_EXCEEDED` | Arquivo CSV/JSON ultrapassa o teto configurado no middleware `multer`. | Dividir arquivo ou ajustar limite operacional. |
| **`422 Unprocessable Entity`** | `VALIDATION_ERROR` | Falha de schema **Zod v4** (ex.: telefone inválido, `rateLimitPerDay < rateLimitPerMinute`). | Destacar campos específicos no formulário. |
| **`429 Too Many Requests`** | `RATE_LIMIT_EXCEEDED` | Excesso de requisições em rota pública ou cota de canal atingida. | Aplicar backoff antes de nova tentativa. |
| **`502 / 503`** | `UPSTREAM_UNAVAILABLE` | Falha transitória na NixPay, Telegram, WhatsApp Cloud ou Evolution API. | Motor interno agenda retry exponencial / aciona Circuit Breaker. |

---

## 🎛️ Arquitetura Operacional das 10+ Abas do `AdminPanel`

O `AdminPanel` foi desenhado como um **cockpit unificado de Growth Engineering**, onde cada aba possui responsabilidade clara, estado isolado, integração com o cliente SSE compartilhado e validação rigorosa antes de qualquer mutação destrutiva.

### Matriz Completa de Abas, Fontes de Dados e Eventos SSE

| Aba do `AdminPanel` | Domínio Principal | Consultas & Mutações REST | Eventos SSE Consumidos | Salvaguardas Operacionais |
| :--- | :--- | :--- | :--- | :--- |
| **`DashboardTab`** | Visão Executiva & KPIs | `GET /api/admin/metrics` | `lead.captured`, `payment.updated`, `campaign.progress`, `instance.status` | Atualização reativa sem polling contínuo; agregações indexadas no SQLite WAL. |
| **`CaptureTab`** | Fontes de Captura & Importação 12k+ | `GET/POST /api/admin/sources`, `POST /api/admin/imports`, `POST .../pause`, `POST .../resume` | `import.progress`, `lead.captured` | Upload Multer validado, `batch_size` configurável, pausa/retomada sem perda de cursor. |
| **`ExtratorTab`** | Coleta Estruturada & Mapeamento | `POST /api/admin/extractor/run`, `GET /api/admin/extractor/status` | `import.progress` | Isolamento entre coleta bruta e base principal de leads. |
| **`ExtractedTableTab`** | Staging & Revisão Tabular | `GET /api/admin/extractor/rows`, `POST /api/admin/extractor/commit` | `import.progress` | Higienização, remoção de inválidos e pré-deduplicação antes de consolidar na `LeadsTab`. |
| **`LeadsTab`** | CRM de Aquisição & Compliance | `GET /api/admin/leads`, `DELETE .../bulk`, `GET .../export.csv`, `POST .../:id/suppress` | `lead.captured` | Paginação server-side, full-text search, detecção de duplicidades, proteção CSV Formula Injection, modal histórico + opt-out. |
| **`MessagesTab`** | Templates & Variáveis Dinâmicas | `GET/POST/PUT/DELETE /api/admin/templates`, `POST .../test-send` | `audit.alert` | Interpolação segura (`{{nome}}`, `{{email}}`, `{{telefone}}`), prévia renderizada e envio de teste real. |
| **`EnvioTab`** | Campanhas & Motor de Fila | `GET/POST /api/admin/campaigns`, `POST .../pause`, `POST .../resume`, `POST .../cancel` | `campaign.progress`, `audit.alert` | Claim atômico `BEGIN IMMEDIATE`, `campaign_id:lead_id`, backoff exponencial, badge de Circuit Breaker. |
| **`WhatsAppTab`** | Operação Dedicada WhatsApp | `GET/POST /api/admin/whatsapp/*` | `campaign.progress`, `instance.status` | Integração direta com WhatsApp Cloud API (Meta) / Evolution API (`whatsappEvolution.ts`) e monitoramento de limites. |
| **`InstancesTab`** | Instâncias `playwright-core` | `GET/POST /api/admin/instances`, `POST .../start`, `POST .../stop`, `DELETE .../:id` | `instance.status`, `audit.alert` | Diretórios `user-data` isolados, snapshot cifrado AES-256-GCM, 5 estados em tempo real e recovery pós-reinício. |
| **`IntegrationsTab`** | Canais Externos & Rate Limits | `GET/PUT /api/admin/integrations/:provider`, `POST .../verify` | `audit.alert` | Validação real Telegram `getMe`, cifragem AES-256-GCM de tokens, rate limits por minuto e diários. |
| **`PaymentsTab`** | Gestão Pix NixPay | `GET /api/admin/payments`, `POST /api/admin/payments/:txid/reconcile` | `payment.updated` | Reconciliação idempotente, filtros por status Pix e configuração via `NixPaySection`. |
| **`HistoryTab`** | Auditoria & Logs de Entregas | `GET /api/admin/history/audit`, `GET /api/admin/history/deliveries` | `audit.alert`, `campaign.progress` | Rastreabilidade completa de atividades, entregas e erros sincronizados com Telegram Bot. |

---

## ✍️ Engenharia do Motor de Templates e Interpolação Segura (`MessagesTab`)

Mensagens personalizadas elevam significativamente a taxa de resposta em campanhas de growth, mas motores de template mal projetados introduzem bugs graves (ex.: mensagens enviadas com `"Olá {{nome}}"` literal, quebra de formatação ou vulnerabilidades de XSS na prévia administrativa).

### Pipeline de Renderização de Mensagens

```mermaid
flowchart LR
    Editor["Editor na MessagesTab (Texto + Variaveis {{nome}}, {{email}}, {{telefone}})"] --> Parser["Extrator de Placeholders (Allowlist Estrita)"]
    Parser --> Preview["Previa Instantanea no Frontend (Dados de Exemplo / Lead Selecionado)"]
    Parser --> TestSend["Envio de Teste Real (Disparo Controlado para Numero/Destino do Operador)"]
    Parser --> Snapshot["Snapshot Imutavel do Template ao Iniciar Campanha na EnvioTab"]
    Snapshot --> RenderWorker["Renderizacao por Lead no CampaignWorker (Fallback Seguro para Campos Vazios)"]
    RenderWorker --> Channel["Despacho via WhatsApp Cloud / Evolution / Webhook HTTP"]
```

### Garantias de Engenharia do Subsistema de Templates

1. **Allowlist Estrita de Variáveis**: apenas placeholders explicitamente reconhecidos (`{{nome}}`, `{{email}}`, `{{telefone}}` e campos permitidos) são interpolados — sem `eval`, sem execução de expressões arbitrárias e sem risco de *Server-Side Template Injection (SSTI)*.
2. **Fallback Elegante para Campos Opcionais**: caso um lead importado de um CSV legado possua `nome` vazio, a interpolação aplica fallback limpo (ex.: remoção de espaço duplo ou termo neutro configurável), evitando saudações quebradas.
3. **Imutabilidade de Campanha em Andamento**: quando uma campanha é disparada na `EnvioTab`, o corpo do template é congelado como snapshot daquela campanha. Se o operador editar o template na `MessagesTab` minutos depois, a campanha em execução continua enviando uma mensagem consistente até o fim.
4. **Envio de Teste Real Antes da Escala**: o operador pode validar formatação, quebras de linha, links e interpolação de variáveis enviando uma mensagem real para seu próprio número/destino antes de liberar uma fila para milhares de leads.

---

## 🔐 Arquitetura de Segurança Client-Side em Profundidade

Além do hardening no servidor (**AES-256-GCM**, **HMAC-SHA-256**, **Helmet v9**, **Zod v4**), o **DragonPlayer** implementa uma camada defensiva dedicada no frontend composta por três módulos cooperativos (`e2ee.ts`, `secureStorage.ts` e `securityGuard.ts`).

### Fluxo de Proteção de Sessão e Tráfego Sensível

```mermaid
sequenceDiagram
    autonumber
    actor Operador
    participant Guard as securityGuard.ts (Route & Integrity)
    participant Storage as secureStorage.ts (Protected Storage)
    participant E2EE as e2ee.ts (Client Crypto Layer)
    participant API as Express 5 + Helmet v9
    participant AuthMW as authMiddleware.ts (HMAC-SHA-256)
    participant Crypto as server/security/crypto.ts (AES-256-GCM)

    Operador->>Guard: Acessa /admin ou Portal do Assinante
    Guard->>Storage: Verifica token/sessao protegida e integridade local
    alt Sessao ausente ou expirada
        Guard-->>Operador: Bloqueia renderizacao da rota e exibe LoginModal / AdminAuth
        Operador->>E2EE: Submete credenciais ou payload sensivel
        E2EE->>API: Envia payload protegido sobre HTTPS
        API->>AuthMW: Valida credenciais e assina token HMAC-SHA-256
        AuthMW-->>Storage: Armazena estado de sessao de forma protegida
    else Sessao valida
        Storage-->>Guard: Retorna contexto de sessao valido
        Guard->>API: Requisicao autenticada (Bearer HMAC-SHA-256) + SSE Stream
        API->>AuthMW: Valida assinatura com timingSafeEqual + expiracao
        AuthMW->>Crypto: Decifra segredos em memoria apenas quando necessario
        Crypto-->>API: Operacao autorizada executada
    end
```

### Responsabilidades Isoladas de Cada Módulo Client-Side

| Módulo (`src/security/`) | Responsabilidade Principal | Benefício de Segurança |
| :--- | :--- | :--- |
| **`e2ee.ts`** | Camada de criptografia client-side utilizando Web Crypto API para proteção adicional de payloads e dados sensíveis no transporte/armazenamento. | Defesa em profundidade além do TLS, minimizando exposição de dados sensíveis em memória/storage intermediário. |
| **`secureStorage.ts`** | Wrapper seguro sobre a persistência local do navegador com serialização protegida, validação de expiração e limpeza total (*wipe*) no logout ou erro `401`. | Impede persistência descuidada de segredos em texto plano e reduz janela de exposição em dispositivos compartilhados. |
| **`securityGuard.ts`** | Interceptação preventiva de navegação para áreas autenticadas (`AdminPanel` e `UserDashboard`), verificação de integridade de sessão e sanitização defensiva de entradas renderizadas. | Impede renderização parcial não autorizada de componentes administrativos e fortalece proteção contra XSS. |

---

## 📊 Perfil de Performance, Escalabilidade e Metas de SLO

Projetado para operar com **alta densidade de dados em infraestrutura enxuta (single-node Docker + SQLite WAL)**, o **DragonPlayer** foi continuamente otimizado para manter tempos de resposta previsíveis mesmo sob cargas mistas (tráfego público + checkout Pix + importação de 12.000+ leads + disparo de campanhas simultâneos).

### Metas Operacionais e Comportamento Validado

| Operação Crítica | Cenário de Carga | Comportamento Arquitetural & Otimização |
| :--- | :--- | :--- |
| **Carregamento da Vitrine Pública** | Visitantes simultâneos (Mobile 4G / Desktop) | Bundle público isolado via Vite 8.4 code-splitting, CSS purgado Tailwind v4, zero dependência do bundle do `AdminPanel`. |
| **Listagem Paginada (`LeadsTab`)** | Base com **12.000+ leads** + busca full-text + filtros | Consultas parametrizadas server-side com índices compostos em SQLite WAL (leituras não bloqueadas por escritas). |
| **Importação CSV/JSON em Massa** | Arquivo com **12.000+ linhas** via `multer` | Processamento incremental por `batch_size` configurável com uso constante de RAM e liberação do Event Loop entre lotes. |
| **Claim Atômico de Campanha** | Workers concorrentes disputando fila ativa | Transação `BEGIN IMMEDIATE` curta (apenas claim do lote, sem I/O de rede dentro da transação SQLite), evitando retenção do lock de escrita. |
| **Broadcast SSE (`sse.ts`)** | Múltiplas sessões do `AdminPanel` conectadas | Escrita assíncrona não bloqueante com heartbeat periódico e descarte imediato de sockets fechados (zero memory leak). |
| **Webhook Pix NixPay** | Picos de liquidação durante campanhas promocionais | Handler enxuto validado com Zod v4 + atualização idempotente por `txid` indexado + disparo assíncrono da nota no Telegram. |

> [!TIP]
> **Regra de Ouro de Concorrência no SQLite WAL**: no **DragonPlayer**, **nenhuma chamada de rede externa** (NixPay, WhatsApp Cloud/Evolution, Telegram ou Webhook HTTP) jamais é executada *dentro* de uma transação `BEGIN IMMEDIATE`. A transação dura apenas o tempo de claim/atualização em disco (microssegundos/milissegundos), mantendo o banco altamente responsivo para toda a plataforma.

---

## 📡 Fluxos Detalhados de Integração Multicanal e Adaptadores

Para evitar que regras específicas de provedores externos (como o formato JSON da Meta Cloud API, endpoints da Evolution API, métodos da Telegram Bot API ou esquemas de autenticação de Webhooks customizados) poluam o motor de campanhas, o backend do **DragonPlayer** implementa o padrão **Ports & Adapters (Channel Adapters)**.

### Topologia de Roteamento, Rate Limiting Dual-Window e Circuit Breaker

```mermaid
flowchart TD
    Worker["CampaignDispatcher (Claim Atomico BEGIN IMMEDIATE)"] --> OptGate{"Gate Obrigatorio: opt_in == true AND NOT suppressed?"}
    OptGate -->|"Bloqueado"| MarkSup["Marca status = suppressed (Auditado)"]
    OptGate -->|"Permitido"| RateGate{"Rate Limiter Dual-Window (Por Minuto + Diario)"}
    RateGate -->|"Cota Excedida"| Requeue["Reagenda next_attempt_at para proxima janela"]
    RateGate -->|"Dentro do Limite"| CBGate{"Circuit Breaker do Canal == CLOSED?"}
    CBGate -->|"OPEN"| PauseCamp["Pausa Campanha + Evento SSE + Alerta Telegram"]
    CBGate -->|"CLOSED"| Router["Roteador de Adaptadores (Credenciais Decifradas via AES-256-GCM)"]

    Router -->|"whatsapp_cloud"| MetaAdapter["Adaptador WhatsApp Business Cloud API (Meta)"]
    Router -->|"whatsapp_evolution"| EvoAdapter["Adaptador Evolution API (whatsappEvolution.ts)"]
    Router -->|"webhook_http"| WHAdapter["Adaptador Webhook HTTP Autenticado"]
    Router -->|"telegram"| TGAdapter["Adaptador Telegram Bot Notes (getMe + sendMessage)"]

    MetaAdapter --> ResultEval{"Avaliacao do Resultado HTTP"}
    EvoAdapter --> ResultEval
    WHAdapter --> ResultEval
    TGAdapter --> ResultEval

    ResultEval -->|"2xx Sucesso"| MarkSent["status = sent + provider_msg_id + zera consecutive_failures"]
    ResultEval -->|"429 / 5xx / Timeout"| MarkRetry["Incrementa consecutive_failures + Backoff Exponencial"]
    ResultEval -->|"4xx Permanente"| MarkFail["status = failed (Fail-Fast) + Log Estruturado"]
```

### Detalhamento Técnico por Adaptador

#### 1. Telegram / Bot Notes (`telegramNotes.ts`)
- **Validação Real via `getMe`**: ao salvar ou testar credenciais na `IntegrationsTab`, o backend decifra o token em memória e consulta o endpoint oficial `getMe` da Telegram Bot API. Apenas tokens confirmados como válidos são marcados com `last_verified_at` e habilitados para sincronização.
- **Sincronização de Notas & Erros Estruturados**: eventos críticos da plataforma (confirmação de Pix NixPay, conclusão de importação de 12.000+ leads, abertura de Circuit Breaker, instância Playwright em estado `Bloqueada` ou `Erro`) são formatados de maneira limpa e enviados ao `chat_id` configurado.
- **Isolamento de Falhas (Non-Blocking Telemetry)**: se a API do Telegram sofrer instabilidade momentânea, o erro é registrado localmente em `AUDIT_LOGS`, mas **jamais interrompe** o processamento de um pagamento Pix ou a captura de um lead.

#### 2. WhatsApp Business Cloud API (Meta) & Evolution API (`whatsappEvolution.ts`)
O **DragonPlayer** oferece flexibilidade operacional permitindo que a empresa utilize tanto a API oficial da Meta quanto instâncias dedicadas via Evolution API, sob a mesma experiência na `WhatsAppTab` e na `EnvioTab`:

| Aspecto Técnico | WhatsApp Business Cloud API (Meta) | Evolution API (`whatsappEvolution.ts`) |
| :--- | :--- | :--- |
| **Autenticação** | Bearer Token oficial cifrado em **AES-256-GCM** + Phone Number ID | API Key + Base URL HTTPS + identificador de instância cifrados em **AES-256-GCM** |
| **Normalização de Destino** | Telefone E.164 estrito sem símbolos (`phone_normalized`) | Telefone normalizado + validação de formato esperado pela instância |
| **Controle de Taxa** | Respeito rigoroso a `rate_limit_per_min` e `rate_limit_per_day` alinhados aos tiers Meta | Throttling configurável por minuto/dia para proteção da saúde do número |
| **Rastreabilidade** | Persistência do `provider_msg_id` retornado pela Meta em `CAMPAIGN_DELIVERIES` | Persistência do ID de mensagem retornado e correlação na `HistoryTab` |
| **Tratamento de Erros** | Distinção entre `429`/rate limit (retry com backoff) e erro de número/template (fail-fast) | Detecção de instância desconectada acionando alerta e Circuit Breaker |

#### 3. Webhook HTTP Autenticado (Outbound)
Permite integrar o **DragonPlayer** a qualquer sistema externo — incluindo o **Dragon Play Dashboard** (back-office da empresa), pipelines n8n/Make ou CRMs parceiros — com governança completa:
- **Cabeçalhos de Autenticação Cifrados**: suporte a tokens Bearer ou headers customizados armazenados em **AES-256-GCM**.
- **Timeout Estrito**: requisições outbound utilizam `AbortController` com timeout controlado para impedir que endpoints externos lentos prendam workers da fila.
- **Payload Outbound Conceitual (Sanitizado)**:

```json
{
  "event": "campaign.delivery.dispatch",
  "idempotencyKey": "cmp_01J9EXAMPLE:lead_01J9LEAD0042",
  "timestamp": "2026-10-15T18:42:10.000Z",
  "campaign": {
    "id": "cmp_01J9EXAMPLE",
    "name": "Campanha Reativacao Q4"
  },
  "lead": {
    "id": "lead_01J9LEAD0042",
    "name": "Lead Exemplo",
    "phone": "+5511999990000",
    "email": "lead.exemplo@dominio-ficticio.com",
    "sourceId": "src_landing_principal"
  },
  "message": {
    "renderedText": "Ola Lead Exemplo, seu acesso de teste esta pronto!"
  }
}
```

---

## 🧭 Arquitetura de Testes, ADRs e Evolução Futura

### Pirâmide de Qualidade Aplicada ao DragonPlayer

Ao invés de perseguir métricas artificiais de cobertura com mocks que escondem bugs reais de SQLite, concorrência ou Playwright, o projeto adota uma **pirâmide pragmática orientada a risco**:

1. **Camada 1 — Tipagem Estrita em Tempo de Compilação (`TypeScript 7.1`)**: elimina classes inteiras de erros de contrato entre rotas, schemas Zod v4, adaptadores e componentes React 19.3.
2. **Camada 2 — Análise Estática Instantânea (`oxlint`)**: executada em milissegundos sobre todo o código (`src/` e `server/`), garantindo higiene de hooks, Promises, imports e padrões seguros.
3. **Camada 3 — Suíte de Testes de Integração Reais (`node --experimental-strip-types --test server/tests/integration.test.ts`)**:
   - **Isolamento Total de Ambiente**: cada execução provisiona bancos SQLite WAL e diretórios `user-data` temporários e descartáveis, jamais tocando nos dados de produção em `./server/data`.
   - **Gerador Determinístico de 12.000+ Leads**: sintetiza massa realista contendo registros válidos, duplicados intencionais, formatos variados de telefone e entradas maliciosas de fórmula CSV (`=cmd...`, `+HYPERLINK...`) para validar end-to-end o importador gradual, o cursor de pausa/retomada e o exportador seguro.
   - **Teste de Corrida de Concorrência (`BEGIN IMMEDIATE`)**: dispara múltiplos consumidores concorrentes contra a mesma campanha para provar matematicamente **zero duplicidade** sob a chave `campaign_id:lead_id`.
   - **Validação Real de Integrações**: exercita instâncias isoladas `playwright-core` (ciclo de vida, persistência cifrada e recovery) e validação de credenciais Telegram (`getMe`).
4. **Camada 4 — Validação de Build & Container (`Vite 8.4` + `Docker Compose`)**: garante que o bundle de produção, o servidor Express 5.3 e as dependências nativas do Playwright subam limpos e saudáveis em container Linux.

---

### Registro Resumido de Decisões Arquiteturais (ADRs)

| ADR | Decisão Arquitetural | Motivação Principal | Trade-Off Aceito |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Separar **DragonPlayer** (Growth) do **Dragon Play Dashboard** (Back-Office) | Isolar *blast radius* entre aquisição/campanhas massivas e operação interna (CRM/DNS/Servidores). | Integração via webhooks autenticados em vez de acesso direto ao mesmo banco. |
| **ADR-002** | Adotar `node:sqlite` (Node.js 24) em modo **WAL** | Zero compilação nativa (`node-gyp`), latência in-process e deploy single-volume (`./server/data`). | Escala vertical em nó único (suficiente com folga para dezenas de milhares de leads). |
| **ADR-003** | Claim atômico via **`BEGIN IMMEDIATE`** + `UNIQUE(campaign_id:lead_id)` | Garantir *exactly-once* efetivo sem depender de broker externo (Redis/RabbitMQ). | Transações de claim devem ser mantidas ultracurtas (sem I/O de rede interno). |
| **ADR-004** | Importação gradual em lotes com **cursor persistido** | Suportar **12.000+ leads** sem estourar RAM, sem travar checkout Pix e com pausa/retomada real. | Pequeno overhead de persistência de cursor entre lotes (compensado pela resiliência). |
| **ADR-005** | **Server-Sent Events (`sse.ts`)** para telemetria do `AdminPanel` | Reconexão nativa (`EventSource`), HTTP padrão e menor complexidade frente a WebSockets. | Fluxo unidirecional Servidor → Cliente (mutações seguem via REST autenticado). |
| **ADR-006** | **AES-256-GCM** para segredos e snapshots + **HMAC-SHA-256** para auth | Confidencialidade + integridade autenticada em repouso e validação sem estado em tempo constante. | Exige gestão cuidadosa de `ENCRYPTION_MASTER_KEY` e `ADMIN_HMAC_SECRET` no ambiente. |
| **ADR-007** | Isolamento `playwright-core` com `user-data` dedicado por instância | Evitar contaminação de sessão e permitir recuperação automática pós-reinício Docker. | Maior consumo de disco por instância no volume `./server/data`. |
| **ADR-008** | Validação obrigatória de fronteira com **Zod v4** + **Helmet v9** + **Oxlint** | Prevenir regressões de segurança, mass assignment e bugs de runtime desde o desenvolvimento. | Manutenção explícita de schemas na fronteira de cada nova rota criada. |

---

### Caminho de Evolução Horizontal (Zero Over-Engineering Prematuro)

Embora a topologia atual em container único com **`node:sqlite` WAL** atenda com folga e excelente custo-benefício a operação de produção da empresa, a separação em camadas (**Rotas → Serviços → Repositórios → Adaptadores de Canal → Workers**) garante **evolvabilidade limpa** caso o volume cresça em ordens de grandeza no futuro:

1. **Desacoplamento de Workers**: `batchImporter.ts`, `campaignDispatcher.ts` e `instanceOrchestrator.ts` já operam de forma assíncrona e idempotente, podendo ser extraídos para processos/containers dedicados sem alterar o frontend ou os contratos REST/SSE.
2. **Substituição Transparente de Persistência**: toda regra de negócio consome interfaces bem definidas de repositório, permitindo migrar para PostgreSQL em cenários multi-região sem reescrever regras de campanha, checkout NixPay ou segurança.
3. **Expansão de Canais**: adicionar novos provedores (ex.: SMS, E-mail Transacional ou novos gateways Pix) exige apenas implementar um novo adaptador acoplado ao mesmo **Rate Limiter Dual-Window**, **Circuit Breaker** e **AES-256-GCM**.

---

## 🧑‍💻 Jornada Pós-Conversão e Arquitetura do Portal do Assinante

A conversão não termina quando o visitante preenche o `FreeTrialFunnel` ou liquida o QR Code Pix da **NixPay**. O **Portal do Usuário** (`LoginModal` + `UserDashboard` + `SupportWidget`) fecha o ciclo de autoatendimento na frente de aquisição, reduzindo drasticamente o volume de tickets operacionais para a equipe da **Dragon Play**.

### Fluxo de Autenticação e Consulta no Portal do Assinante

```mermaid
sequenceDiagram
    autonumber
    actor Assinante
    participant Modal as LoginModal + securityGuard.ts
    participant Storage as secureStorage.ts
    participant API as Express 5 + Zod v4
    participant DB as node:sqlite (WAL)
    participant Dash as UserDashboard + SupportWidget

    Assinante->>Modal: Informa credenciais / identificador de acesso
    Modal->>API: POST /api/portal/auth (validado com Zod v4)
    API->>DB: Verifica vinculo de lead/assinante e historico de pedidos
    DB-->>API: Retorna perfil autenticado e token de sessao assinado
    API-->>Storage: Persiste sessao protegida com TTL controlado
    Storage-->>Dash: Libera renderizacao do UserDashboard

    Dash->>API: GET /api/portal/summary (planos, testes e pagamentos Pix)
    API->>DB: Consulta indexada por lead_id (leitura WAL nao bloqueante)
    DB-->>API: Status do teste gratis, plano ativo e historico NixPay
    API-->>Dash: Renderiza cartoes de status e acoes rapidas

    opt Renovacao ou Upgrade de Plano
        Assinante->>Dash: Clica em Renovar / Upgrade
        Dash->>API: Inicia novo fluxo Checkout + QrCode NixPay pre-preenchido
    end

    opt Acionamento de Suporte
        Assinante->>Dash: Abre SupportWidget contextual
        Dash-->>Assinante: Direciona para atendimento oficial com contexto do plano
    end
```

### Capacidades de Autoatendimento Entregues

| Recurso do Portal | Descrição Funcional | Valor para a Operação Dragon Play |
| :--- | :--- | :--- |
| **Acompanhamento de Teste Grátis** | Exibe claramente o status da solicitação feita via `FreeTrialFunnel` e próximos passos de ativação. | Reduz ansiedade pós-cadastro e diminui abandono antes da conversão para plano pago. |
| **Histórico de Pagamentos Pix** | Lista cobranças geradas via **NixPay** com status em tempo real (`PENDENTE`, `PAGO`, `EXPIRADO`) e atalho para reemissão de QR Code. | Elimina solicitações manuais de "meu Pix caiu?" no atendimento. |
| **Renovação & Upgrade Sem Fricção** | Permite iniciar um novo `Checkout` com dados já preenchidos e plano selecionado em poucos cliques. | Aumenta a taxa de conversão de teste grátis para assinatura recorrente. |
| **Logout & Higienização Segura** | Limpa imediatamente o estado em `secureStorage.ts` e revoga o contexto local via `securityGuard.ts`. | Protege a conta do assinante em dispositivos compartilhados ou públicos. |

---

## 🔍 Engenharia da `LeadsTab`: Paginação Server-Side, Busca e Deduplicação

Manter uma interface administrativa fluida com **12.000+ leads** exige disciplina tanto no SQL quanto no ciclo de renderização React 19.3. Carregar toda a tabela em memória no navegador degrada o tempo de resposta, consome centenas de megabytes de RAM e quebra a produtividade da equipe de Growth.

### Arquitetura de Consulta Paginada em SQLite WAL

1. **Paginação Estrita no Servidor**: toda navegação de página, ordenação e mudança de filtros dispara uma consulta parametrizada (`LIMIT` / `OFFSET` validados por Zod v4) retornando apenas a fatia visível (ex.: 25, 50 ou 100 linhas) junto aos metadados de paginação (`total`, `totalPages`, `hasNext`).
2. **Filtros Combinados Indexados**:
   - **Origem (`source_id`)**: filtra rapidamente leads vindos do `FreeTrialFunnel`, de um webhook específico (`/api/webhooks/capture/:sourceId`) ou de um lote CSV/JSON importado.
   - **Status & Consentimento**: segmenta leads qualificados, convertidos via NixPay, sem opt-in ou presentes na `SUPPRESSION_LIST`.
   - **Detecção de Duplicidades**: consulta dedicada agrupa colisões por `phone_normalized` e `email_normalized`, permitindo auditoria e saneamento controlado pelo operador.
3. **Busca Full-Text Responsiva**: busca debounced no frontend combinada com consultas otimizadas no SQLite WAL, garantindo que o operador encontre qualquer lead entre 12.000+ registros em milissegundos sem travar a digitação.
4. **Exclusão em Lote Transacional (`Bulk Delete`)**: recebe o conjunto de IDs selecionados, executa a remoção dentro de uma transação atômica com integridade referencial e grava um evento estruturado em `AUDIT_LOGS` contendo a quantidade removida e o operador responsável.
5. **Modal de Histórico Individual & Opt-Out**: ao clicar em um lead, a aplicação busca sob demanda sua linha do tempo completa (origem, tags, pagamentos Pix, histórico de tentativas de entrega em campanhas) e oferece o controle de **Opt-Out / Lista de Supressão** com efeito imediato.

---

## ⚡ Especificação Operacional do Barramento SSE (`server/events/sse.ts`)

O barramento **Server-Sent Events (SSE)** é o sistema nervoso em tempo real do `AdminPanel`. Ele mantém todas as abas (`DashboardTab`, `CaptureTab`, `EnvioTab`, `InstancesTab`, `PaymentsTab`, `HistoryTab`) sincronizadas com o backend sem sobrecarregar o servidor com polling HTTP constante.

### Arquitetura Interna do Hub SSE

| Mecanismo | Implementação no `server/events/sse.ts` | Problema Prevenido |
| :--- | :--- | :--- |
| **Autenticação na Abertura** | Validação obrigatória do token **HMAC-SHA-256** (`authMiddleware.ts`) antes de promover a conexão para stream. | Impede inscrição não autorizada em eventos internos de leads, pagamentos e erros. |
| **Cabeçalhos Anti-Buffering** | Emissão explícita de `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform`, `Connection: keep-alive` e `X-Accel-Buffering: no`. | Evita que proxies reversos (Nginx/Cloudflare) represam eventos em buffer, garantindo entrega instantânea. |
| **Heartbeat Periódico** | Envio regular de eventos `system.heartbeat` (ou comentários SSE `: ping`) para todas as conexões ativas. | Mantém conexões vivas através de NATs/firewalls e permite ao frontend detectar desconexões silenciosas. |
| **Limpeza Automática (`close`)** | Registro de listener no evento `close` do socket HTTP para remover imediatamente o cliente do conjunto de inscritos e cancelar timers associados. | Elimina vazamentos de memória (*memory leaks*) mesmo após centenas de recarregamentos do `AdminPanel`. |
| **Isolamento de Erros por Cliente** | Falha de escrita em um socket lento ou interrompido desconecta apenas aquele cliente específico. | Garante que um operador com conexão instável nunca atrase eventos para os demais operadores. |

### Ciclo de Reconexão no Cliente React 19.3

No frontend, o cliente SSE mantém uma única conexão compartilhada por sessão do `AdminPanel`:
1. Ao receber um evento tipado (ex.: `import.progress` ou `instance.status`), despacha a atualização apenas para os inscritos daquela aba, evitando re-renders globais desnecessários.
2. Em caso de queda de rede ou restart planejado do container Docker, o cliente executa reconexão com backoff progressivo e dispara uma reconciliação leve dos dados da aba ativa assim que o stream é restabelecido.

---

## 🐋 Guia Conceitual de Empacotamento Docker & Hardening de Container

Para garantir paridade absoluta entre desenvolvimento, homologação e produção — especialmente por conta das bibliotecas de sistema exigidas pelo Chromium do **`playwright-core`** — o **DragonPlayer** é entregue com **`Dockerfile` multi-stage** e **`docker-compose.yml`**.

### Estratégia de Build Multi-Stage

```mermaid
flowchart LR
    Stage1["Stage 1: Build Frontend (Node 24 + Vite 8.4 + Tailwind v4)"] --> Dist["Artefatos Estaticos Minificados (dist/)"]
    Stage2["Stage 2: Deps & Runtime (Node 24 + Express 5.3 + Playwright Deps)"] --> FinalImg["Imagem Final de Producao"]
    Dist --> FinalImg
    FinalImg --> Volume["Mount Volume Persistente ./server/data"]
    FinalImg --> Health["Healthcheck HTTP /api/health"]
```

### Pilares de Hardening do Container de Produção

| Prática de Infraestrutura | Aplicação no DragonPlayer | Benefício Operacional |
| :--- | :--- | :--- |
| **Volume Persistente Dedicado (`./server/data`)** | Armazena banco SQLite (`-wal`, `-shm`), diretórios `user-data` das instâncias Playwright, snapshots AES-256-GCM e staging de uploads. | Atualizações de imagem (`docker compose up -d --build`) preservam 100% do estado sem downtime prolongado. |
| **Separação de Dependências de Build** | Ferramentas de build e devDependencies não incham o runtime final de produção. | Imagem menor, deploy mais rápido e superfície de ataque reduzida. |
| **Healthcheck Nativo (`/api/health`)** | Valida periodicamente a saúde do processo Express 5 e a acessibilidade do `node:sqlite` WAL. | Permite detecção automática de travamentos e restart controlado pelo orquestrador Docker (`restart: unless-stopped`). |
| **Gestão de Sinais (`SIGTERM` / `SIGINT`)** | *Graceful shutdown*: interrompe novos claims da fila de campanhas, pausa ordenadamente jobs de importação salvando o `cursor_offset`, encerra instâncias Playwright limpamente e fecha o banco SQLite com checkpoint WAL. | Garante **zero corrupção de dados** e **zero perda de cursor** durante deploys e manutenções. |
| **Rotação de Logs do Container** | Configuração de driver de log com limite de tamanho e quantidade de arquivos no `docker-compose.yml`. | Evita esgotamento silencioso de disco em servidores VPS de longa duração. |
| **Injeção Segura de Segredos** | Chaves `ENCRYPTION_MASTER_KEY` e `ADMIN_HMAC_SECRET` injetadas exclusivamente via ambiente de runtime (nunca em `ARG`, `ENV` fixo no Dockerfile ou imagem). | Conformidade com boas práticas de segurança em containers (12-Factor App). |

---

## 📚 Apêndices Técnicos

### Apêndice A — Glossário de Engenharia e Domínio

| Termo | Definição no Contexto do DragonPlayer |
| :--- | :--- |
| **AES-256-GCM** | *Advanced Encryption Standard* (256 bits) em modo *Galois/Counter Mode*, provendo criptografia autenticada (confidencialidade + integridade via Authentication Tag) em `server/security/crypto.ts`. |
| **Backoff Exponencial** | Estratégia de retentativa onde o intervalo entre falhas cresce exponencialmente (com jitter) para evitar sobrecarga em APIs externas instáveis. |
| **`BEGIN IMMEDIATE`** | Modo de início de transação no SQLite que adquire o lock de escrita imediatamente, essencial para implementar *claim atômico* de filas sem deadlocks. |
| **Circuit Breaker** | Padrão de resiliência que interrompe automaticamente chamadas a um provedor externo após falhas consecutivas, protegendo a fila e emitindo alerta operacional. |
| **CRO** | *Conversion Rate Optimization* — conjunto de decisões de UX, performance e copy aplicadas à vitrine pública, `FreeTrialFunnel` e `Checkout` Pix para maximizar conversões. |
| **CSV Formula Injection** | Vulnerabilidade onde campos iniciados por `=`, `+`, `-`, `@` são executados como fórmulas ao abrir arquivos CSV em Excel/Calc; mitigada na exportação da `LeadsTab`. |
| **HMAC-SHA-256** | Código de autenticação de mensagem baseado em hash criptográfico usado em `authMiddleware.ts` para assinar e validar tokens administrativos com comparação em tempo constante. |
| **Idempotency Key** | Identificador único (`campaign_id:lead_id` ou `txid`) que garante que operações repetidas produzam exatamente o mesmo efeito de uma única execução. |
| **Lista de Supressão** | Registro permanente de contatos que solicitaram Opt-Out e são bloqueados automaticamente antes de qualquer disparo de campanha. |
| **SSE (Server-Sent Events)** | Protocolo HTTP unidirecional implementado em `server/events/sse.ts` para transmitir atualizações em tempo real do backend para o `AdminPanel`. |
| **WAL (Write-Ahead Logging)** | Modo de journaling do `node:sqlite` que permite leituras concorrentes não bloqueantes durante escritas simultâneas, elevando throughput e durabilidade. |

---

### Apêndice B — Checklist de Prontidão para Produção

- [x] **Frontend otimizado**: code-splitting entre Vitrine Pública e `AdminPanel` via Vite 8.4 + Tailwind CSS v4.
- [x] **Pagamentos Pix reconciliados**: geração QR Code NixPay + webhook idempotente + gestão na `PaymentsTab`.
- [x] **Persistência ACID em WAL**: `node:sqlite` com `WAL`, `foreign_keys = ON`, `busy_timeout` e transações `BEGIN IMMEDIATE`.
- [x] **Ingestão de larga escala comprovada**: importação gradual de **12.000+ leads** em lotes com cursor persistido e pausa/retomada.
- [x] **Motor de envio seguro**: chave `campaign_id:lead_id`, verificação obrigatória de opt-in/supressão, backoff exponencial e circuit breaker.
- [x] **Instâncias isoladas**: `playwright-core` com `user-data` separados, snapshots cifrados e recovery pós-reinício via SSE.
- [x] **Hardening de segurança**: AES-256-GCM, HMAC-SHA-256, Helmet v9, Zod v4, proteção contra CSV Formula Injection e camada client-side (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`).
- [x] **Observabilidade operacional**: `HistoryTab` estruturada + alertas críticos sincronizados em tempo real com Telegram Bot (`getMe` validado).
- [x] **Qualidade & Empacotamento**: suíte real `node:test`, análise estática `oxlint` e deploy containerizado via Docker Compose com volume `./server/data`.

---

### Apêndice C — Matriz de Segurança OWASP & Controles Implementados

A tabela abaixo mapeia as principais categorias de risco da **OWASP Top 10** e **OWASP API Security Top 10** diretamente aos controles arquiteturais ativos em produção no **DragonPlayer**:

| Categoria OWASP | Risco Aplicável ao Domínio | Controle Concreto Implementado no DragonPlayer |
| :--- | :--- | :--- |
| **A01 — Broken Access Control** | Acesso indevido às 10+ abas do `AdminPanel`, rotas `/api/admin/*` ou stream SSE. | Middleware dedicado `authMiddleware.ts` com validação **HMAC-SHA-256** (`timingSafeEqual`) em todas as rotas administrativas e no handshake SSE + `securityGuard.ts` no cliente. |
| **A02 — Cryptographic Failures** | Exposição de tokens NixPay, Telegram, WhatsApp/Evolution ou sessões Playwright em disco/backup. | Criptografia autenticada **AES-256-GCM** (`server/security/crypto.ts`) com IV aleatório único e Authentication Tag + proteção client-side (`e2ee.ts`, `secureStorage.ts`). |
| **A03 — Injection (SQL / XSS / CSV)** | SQL Injection em busca/filtros da `LeadsTab`, XSS em templates ou **CSV Formula Injection** na exportação. | Queries 100% parametrizadas no `node:sqlite`, validação estrita **Zod v4**, allowlist de variáveis `{{...}}` sem `eval` e sanitização obrigatória de prefixos perigosos (`=`, `+`, `-`, `@`, `\t`, `\r`) no CSV. |
| **A04 — Insecure Design** | Duplicidade de cobrança Pix, disparos repetidos em concorrência ou violação de Opt-Out. | Claim atômico **`BEGIN IMMEDIATE`**, chaves `UNIQUE` (`campaign_id:lead_id` e `txid`), gate obrigatório de `opt_in` / `SUPPRESSION_LIST` no momento do despacho e **Circuit Breaker**. |
| **A05 — Security Misconfiguration** | Cabeçalhos HTTP permissivos, CORS aberto ou vazamento de stack traces. | **`helmet` v9** ativo, política **CORS** restritiva por ambiente, rejeição de campos desconhecidos no Zod v4 e respostas de erro sanitizadas em produção. |
| **A06 — Vulnerable & Outdated Components** | Dependências nativas quebradas ou bibliotecas legadas com CVEs conhecidos. | Stack moderna consolidada em **Node.js 24**, **Express 5.3**, **React 19.3**, **Vite 8.4**, **Zod v4**, **Helmet v9** e **`node:sqlite`** nativo (zero dependência de `node-gyp`). |
| **A07 — Identification & Auth Failures** | Reuso de tokens expirados, força bruta ou persistência insegura de sessão no navegador. | Expiração estrita de tokens HMAC-SHA-256, limpeza total de sessão no erro `401`/logout via `secureStorage.ts` e validação de origem em webhooks. |
| **A08 — Software & Data Integrity Failures** | Webhooks falsificados de pagamento Pix ou corrupção de dados em reinícios. | Verificação de autenticidade de webhooks NixPay/Captação, modo **SQLite WAL** com *graceful shutdown* (`SIGTERM`) e snapshots cifrados com Auth Tag GCM. |
| **A09 — Security Logging & Monitoring** | Ataques, falhas de integração ou bloqueios de instância passando despercebidos. | Trilha estruturada em `AUDIT_LOGS` (`HistoryTab`) com alertas críticos sincronizados em tempo real no **Telegram Bot** (`getMe` validado) e via SSE. |
| **A10 — SSRF & Abuse of Outbound Calls** | Uso indevido de Webhooks HTTP outbound ou esgotamento de cotas externas. | Validação estrita de URLs HTTPS na `IntegrationsTab`, timeouts com `AbortController`, **Rate Limits por minuto e diários** e **Circuit Breaker automático**. |

---

### Apêndice D — Walkthroughs Operacionais End-to-End

Para ilustrar como os 9 módulos cooperam no dia a dia da operação de Growth da empresa **Dragon Play**, seguem os quatro fluxos operacionais mais frequentes em produção:

#### Fluxo A — Visitante Orgânico → Teste Grátis → Conversão Pix NixPay
1. O visitante chega à vitrine pública (`HeroSection`, `FloatingEmbers`, `DragonArt`), explora o catálogo (`ReleasesSection`), compatibilidade (`StreamingPlatformsSection`) e prova social (`BenefitsAndProofSection`, `SocialProofPopups`).
2. Decide experimentar pelo `FreeTrialFunnel`: preenche seus dados com opt-in explícito; o backend valida via **Zod v4**, normaliza telefone/e-mail, grava em `node:sqlite` (WAL) e emite `lead.captured` via SSE para o `AdminPanel`.
3. Ao decidir assinar em `PlansAndHowItWorksSection`, avança para o `Checkout`; o backend decifra as credenciais **NixPay** (AES-256-GCM), gera o Pix e retorna o payload para o componente `QrCode`.
4. Assim que o comprador paga no aplicativo bancário, o webhook da NixPay liquida a transação de forma idempotente (`BEGIN IMMEDIATE`), atualiza a `PaymentsTab` e o `DashboardTab` via SSE, libera o status no `UserDashboard` e envia nota estruturada de conversão no **Telegram Bot**.

#### Fluxo B — Importação de 12.000+ Leads CSV → Pausa/Retomada → Exportação Segura
1. O operador acessa a `CaptureTab` e envia um arquivo CSV/JSON contendo **12.000+ registros** via `multer`.
2. O `batchImporter` cria o registro em `IMPORT_JOBS` e inicia o processamento gradual por `batch_size` configurável, normalizando contatos, ignorando duplicidades e emitindo progresso live via `import.progress` (SSE).
3. Caso o operador clique em **Pausar** no registro `5.000`, o worker conclui o lote corrente e estaciona com `cursor_offset = 5000` persistido no SQLite WAL.
4. Ao clicar em **Retomar**, a importação continua exatamente do registro `5.001` até finalizar os 12.000+ registros sem duplicação e sem travar o checkout Pix em paralelo.
5. Na `LeadsTab`, o operador filtra os novos leads com paginação server-side e busca full-text; ao exportar CSV, todas as células passam pela proteção contra **CSV Formula Injection**.

#### Fluxo C — Template com Variáveis → Envio de Teste Real → Campanha com Circuit Breaker
1. Na `MessagesTab`, o operador redige um template usando `{{nome}}`, `{{email}}` e `{{telefone}}`, confere a prévia renderizada e aciona o **Envio de Teste Real** para validar a aparência exata no WhatsApp.
2. Na `EnvioTab`, cria e agenda a campanha selecionando o canal configurado na `IntegrationsTab` (WhatsApp Cloud API, Evolution API ou Webhook HTTP autenticado).
3. O `campaignDispatcher` enfileira os alvos com `idempotency_key = campaign_id:lead_id` e consome itens via **claim atômico `BEGIN IMMEDIATE`**, validando `opt_in` e `SUPPRESSION_LIST` antes de cada envio e respeitando os rate limits por minuto e diários.
4. Caso o provedor externo sofra instabilidade, falhas transitórias entram em **backoff exponencial**; se atingirem o limiar de falhas consecutivas, o **Circuit Breaker** pausa a campanha automaticamente e alerta a equipe via SSE e **Telegram**.

#### Fluxo D — Instância `playwright-core` Isolada → Deploy Docker → Recovery Pós-Reinício
1. Na `InstancesTab`, o operador provisiona uma nova instância; o backend cria um diretório `user-data` fisicamente isolado em `./server/data/instances/<id>/user-data`.
2. Após a autenticação inicial, o snapshot sensível da sessão é cifrado com **AES-256-GCM** e o status transita via SSE para **`Ativa / Conectada`**.
3. Durante uma atualização rotineira de container (`docker compose up -d --build`), o *graceful shutdown* encerra o Chromium limpamente e preserva o volume `./server/data`.
4. No boot do novo container, o `instanceOrchestrator` reidrata automaticamente a instância a partir do `user-data` e do snapshot cifrado, reportando em tempo real na `InstancesTab` se a sessão voltou **`Ativa / Conectada`** ou se requer **`Autenticação necessária`**.

---

### Apêndice E — Esquemas Conceituais de Infraestrutura, Persistência e Segurança (Sanitizados)

> [!NOTE]
> Os blocos abaixo são **modelos conceituais ilustrativos** (sob NDA) que demonstram os padrões arquiteturais adotados em produção, sem reproduzir arquivos proprietários ou segredos reais do cliente.

#### 1. Topologia Conceitual de Orquestração (`docker-compose.yml`)

```yaml
services:
  dragon-player:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: dragon-player-prod
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env.production
    environment:
      NODE_ENV: production
      DATA_DIR: /app/server/data
    volumes:
      - ./server/data:/app/server/data
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "5"
```

#### 2. Pragmas e Índices Estratégicos no `node:sqlite` (Modo WAL)

```sql
-- Configuracao de inicializacao para alta concorrencia e integridade referencial
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;

-- Indices de deduplicacao e filtragem rapida sobre bases de 12.000+ leads
CREATE INDEX IF NOT EXISTS idx_leads_phone_norm
  ON leads (phone_normalized);

CREATE INDEX IF NOT EXISTS idx_leads_email_norm
  ON leads (email_normalized);

CREATE INDEX IF NOT EXISTS idx_leads_source_created
  ON leads (source_id, created_at DESC);

-- Indice critico para Claim Atomico (BEGIN IMMEDIATE) na fila de campanhas
CREATE INDEX IF NOT EXISTS idx_deliveries_claim
  ON campaign_deliveries (status, next_attempt_at, campaign_id);

-- Garantia estrutural de idempotencia (zero disparo duplicado)
CREATE UNIQUE INDEX IF NOT EXISTS uq_deliveries_idempotency
  ON campaign_deliveries (idempotency_key);

-- Garantia estrutural de reconciliacao idempotente Pix (NixPay)
CREATE UNIQUE INDEX IF NOT EXISTS uq_payments_txid
  ON payments (txid);

-- Consulta instantanea no gate obrigatorio de Opt-Out / Lista de Supressao
CREATE UNIQUE INDEX IF NOT EXISTS uq_suppression_identifier
  ON suppression_list (identifier_normalized, channel_scope);
```

#### 3. Formato Conceitual de Envelope Criptográfico (`AES-256-GCM`)

Todos os segredos armazenados no SQLite (tokens NixPay, Telegram, WhatsApp Cloud/Evolution, segredos de webhook e snapshots de sessão do `playwright-core`) seguem um envelope versionado que facilita futuras rotações de chave mestra sem downtime:

```text
Formato do Envelope Cifrado:
  <keyVersion>:<iv_base64url_12bytes>:<authTag_base64url_16bytes>:<ciphertext_base64url>

Propriedades de Seguranca:
  - Algoritmo         : AES-256-GCM (Criptografia Autenticada - AEAD)
  - Tamanho da Chave  : 256 bits (injetada via ENCRYPTION_MASTER_KEY em runtime)
  - Vetor Inicial (IV): 96 bits (12 bytes) gerados por CSPRNG a cada operacao
  - Authentication Tag: 128 bits (16 bytes) validada antes de retornar plaintext
  - Versionamento     : Prefixo <keyVersion> permite re-cifragem gradual em rotacoes
```

#### 4. Formato Conceitual de Token Administrativo (`HMAC-SHA-256`)

```text
Estrutura do Token Administrativo:
  <payload_base64url>.<signature_hmac_sha256_base64url>

Payload Conceitual Decodificado:
{
  "sub": "admin_operator_id",
  "scope": ["admin:read", "admin:write", "admin:sse"],
  "iat": 1760550000,
  "exp": 1760578800,
  "jti": "tok_01J9EXAMPLE9999"
}

Verificacao em authMiddleware.ts:
  1. Separa payload e assinatura; rejeita formato invalido (HTTP 401)
  2. Recalcula HMAC-SHA-256 com ADMIN_HMAC_SECRET
  3. Compara assinaturas com crypto.timingSafeEqual (protecao contra timing attacks)
  4. Valida expiracao (exp > now) e escopo exigido pela rota ou stream SSE
```

#### 5. Resposta Conceitual do Endpoint de Observabilidade (`GET /api/health`)

```json
{
  "status": "healthy",
  "service": "dragon-player",
  "runtime": {
    "node": "24.x",
    "uptimeSeconds": 86420
  },
  "database": {
    "engine": "node:sqlite",
    "journalMode": "wal",
    "connected": true
  },
  "subsystems": {
    "sseActiveClients": 2,
    "activeImportJobs": 0,
    "activeCampaignWorkers": 1,
    "playwrightInstances": {
      "connected": 2,
      "authRequired": 0,
      "blocked": 0,
      "error": 0
    }
  },
  "timestamp": "2026-10-15T19:00:00.000Z"
}
```

---

### Apêndice F — Resumo Executivo para Recrutadores e Lideranças Técnicas

O **DragonPlayer** demonstra capacidade comprovada de **engenharia Full-Stack Sênior End-to-End** sob requisitos comerciais reais:

- **Produto & Negócio**: tradução direta de metas de aquisição e receita em um funil público de alta conversão integrado a checkout Pix real (**NixPay**) e portal do assinante.
- **Sistemas Distribuídos & Concorrência**: desenho de fila transacional resiliente (claim atômico `BEGIN IMMEDIATE`, idempotência estrutural, backoff exponencial, circuit breaker e rate limits por minuto/dia) sem depender de infraestrutura excessivamente complexa.
- **Engenharia de Dados em Escala**: processamento em lotes com cursor persistido para **12.000+ registros**, paginação server-side, busca full-text e deduplicação determinística.
- **Automação & Tempo Real**: orquestração de sessões isoladas `playwright-core` com recovery pós-reinício e telemetria live via **Server-Sent Events (SSE)**.
- **Segurança Prática (AppSec)**: implementação rigorosa de **AES-256-GCM**, **HMAC-SHA-256**, **E2EE client-side**, **Zod v4**, **Helmet v9**, defesa contra **CSV Formula Injection** e governança de **Opt-Out / Supressão**.

---

## 👨‍💻 Autor e Contato

Desenvolvido end-to-end como **Engenheiro de Software Full-Stack Freelance** (sob NDA) para o ecossistema **Dragon Play**.

<div align="center">

### **Daniel Sobral**
**Full-Stack Software Engineer — TypeScript • React • Node.js • Arquitetura de Sistemas & Segurança**

[![GitHub](https://img.shields.io/badge/GitHub-danieltsobral-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/danieltsobral)
[![Email](https://img.shields.io/badge/Email-torressobraldaniel%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:torressobraldaniel@gmail.com)

---

<sub>🐉 <strong>DragonPlayer</strong> — Documentação Arquitetural de Portfólio (Freelance NDA) • Ecossistema <strong>Dragon Play</strong> • 100% Entregue em Produção com Manutenção Evolutiva Ativa.</sub>

</div>
