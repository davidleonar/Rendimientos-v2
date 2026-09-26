# Technical Implementation Plan: Core MCP Server & Agent API Key System

Transform **Rendimientos** into an AI-agent-friendly financial platform by implementing a **Model Context Protocol (MCP) Server** and a secure **Agent API Key System**. This enables external AI agents (Claude Desktop, Antigravity, Cursor, or autonomous bots) to query balances, track market rates, register COP deposit intents, and manage Lightning invoices on behalf of authenticated users under strict security guardrails.

---

## 1. User Review & Architectural Decisions

### A. Authentication for SSE Transport
Standard browser `EventSource` and certain MCP clients do not support custom HTTP headers (such as `Authorization: Bearer <token>`) during the initial `GET` handshake. To ensure universal client compatibility (e.g. Claude Desktop, web extensions, and Node/Python clients), the MCP SSE endpoint will support both:
1. `Authorization: Bearer <rend_sk_...>` header (Standard).
2. `?token=<rend_sk_...>` query parameter fallback (For environments without custom header support on EventSource).
*The raw token will immediately be stripped from logs to maintain security.*

### B. Withdrawal / Spend Operations Guardrail
In this phase (Phases 1 & 2), we intentionally **exclude automated withdrawal execution** (`processLightningWithdrawal` / `processOnChainWithdrawal`) from autonomous agent tools. Agents will be able to *read* balances, *create* deposit intents, and *generate* deposit invoices, but cannot autonomously withdraw funds without human confirmation. A daily spend-cap architecture is prepared in the data model for future expansion.

---

## 2. System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             System Architecture                             │
└─────────────────────────────────────────────────────────────────────────────┘

    [ AI Agent / Claude / Antigravity ]
                   │
                   ▼  (Streamable HTTP / Server-Sent Events with Bearer Key)
    [ https://rendimientos.co/api/mcp/sse ]
                   │
                   ▼  (Firebase Hosting Rewrite)
    ┌─────────────────────────────────────────────────────────────┐
    │  Cloud Function: mcpServer (Node.js 22, @modelcontextprotocol/sdk) │
    │                                                             │
    │  1. Authenticate Token against RTDB /agentApiKeys/{keyHash} │
    │  2. Enforce Scopes ('read:balance', 'write:intents', etc.) │
    │  3. Initialize SSEServerTransport & McpServer               │
    │  4. Dispatch JSON-RPC 2.0 Tools and Resources               │
    └──────────────┬───────────────────────────────┬──────────────┘
                   │                               │
                   ▼                               ▼
    ┌──────────────────────────────┐ ┌────────────────────────────┐
    │  Firebase RTDB & Admin SDK   │ │  Internal Services         │
    │  - balances/{uid}            │ │  - LND Proxy / Invoices    │
    │  - depositIntents/{uid}      │ │  - getPrices (CoinGecko)   │
    │  - notifications/{uid}       │ │  - On-Chain Address Gen    │
    └──────────────────────────────┘ └────────────────────────────┘

    [ User in my-spa Web UI ]
                   │
                   ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  Agent API Key Management Modal / UI                        │
    │  - Create key with custom label & granular scopes           │
    │  - One-time secret reveal (rend_sk_live_...)                │
    │  - Revoke key on demand                                     │
    └─────────────────────────────────────────────────────────────┘
```

---

## 3. Detailed Components & Data Models

### Component 1: Agent API Key Management System

#### A. Cryptographic Design
* **Token Format**: `rend_sk_live_<32_random_bytes_hex>` (standard secret prefix for GitHub secret scanners).
* **Storage**: We **never store raw secret keys** in the database.
  - When generated, we compute `keyHash = crypto.createHash('sha256').update(rawToken).digest('hex')`.
  - The `keyHash` serves as the primary lookup key.
  - The raw key is shown to the user **once** upon creation and never stored or returned again.
  - A masked prefix (e.g. `rend_sk_live_...9f4a`) is stored for user identification in the UI.

#### B. RTDB Schema
1. **`/agentApiKeys/{keyHash}`** (Lookup index for fast authentication in Cloud Functions):
   ```json
   {
     "uid": "USER_FIREBASE_UID",
     "keyId": "uuid-v4",
     "name": "Claude Desktop Assistant",
     "keyPrefix": "rend_sk_live_...9f4a",
     "scopes": [
       "read:balance",
       "read:market",
       "write:intents",
       "write:invoices"
     ],
     "dailySpendLimitSats": 0,
     "status": "active",
     "createdAt": 1725490000000,
     "lastUsedAt": 1725490000000
   }
   ```
2. **`/userAgentKeys/{uid}/{keyId}`** (User-facing management index for the UI):
   ```json
   {
     "keyId": "uuid-v4",
     "name": "Claude Desktop Assistant",
     "keyPrefix": "rend_sk_live_...9f4a",
     "scopes": ["read:balance", "write:intents", "write:invoices"],
     "status": "active",
     "createdAt": 1725490000000,
     "lastUsedAt": 1725490000000
   }
   ```

#### C. Database Security Rules (`database.rules.json`)
* `/agentApiKeys`: `.read: false, .write: false` (only accessible via Firebase Admin SDK in backend Cloud Functions).
* `/userAgentKeys/{uid}`: `.read: "$uid === auth.uid || auth.token.admin === true", .write: false` (read-only for owner user in web UI, writes handled via Cloud Functions).

#### D. Endpoints in `functions/index.js`
* **`createAgentApiKey`** (Authenticated via Firebase ID token):
  - Validates key name and requested scopes.
  - Generates token: `rend_sk_live_...`.
  - Atomically writes to `/agentApiKeys/{keyHash}` and `/userAgentKeys/{uid}/{keyId}`.
  - Returns `{ success: true, apiKey: rawToken, keyId }`.
* **`revokeAgentApiKey`** (Authenticated via Firebase ID token):
  - Validates key belongs to caller `req.user.uid`.
  - Sets `status: 'revoked'` in `/userAgentKeys/{uid}/{keyId}`.
  - Removes or marks revoked in `/agentApiKeys/{keyHash}`.
  - Returns `{ success: true }`.

---

### Component 2: Core MCP Server API (`functions/`)

#### A. Architecture & Dependencies
* Install `@modelcontextprotocol/sdk` and `zod` in `functions/package.json`.
* Deploy as 2nd Gen Cloud Function:
  - **Memory:** `512MiB`
  - **Timeout:** `300s` (to maintain stable Server-Sent Events streaming connections)
  - **CORS:** Configured for cross-origin agent connectivity.

#### B. Endpoints & Transport
1. **`GET /api/mcp/sse`**:
   - Authenticates agent key.
   - Instantiates `SSEServerTransport` and `McpServer`.
   - Sends initial SSE connection event with session ID and POST message URL.
2. **`POST /api/mcp/messages`**:
   - Handles incoming JSON-RPC 2.0 messages (`initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`).

#### C. MCP Tools Specification

| Tool Name | Required Scope | Inputs | Description / Output |
|---|---|---|---|
| `get_balance` | `read:balance` | None | Returns `BTCbalance`, `totalCopInvested`, `totalUsdtInvested`, `avgBuyPrice` (COP/BTC), `avgBuyPriceUsdt` (USD/BTC), estimated portfolio value in COP and USD. |
| `get_market_prices` | `read:market` | None | Returns live `btcUsdt`, `usdtCop`, and price source (CoinGecko / Coinbase failover). |
| `create_deposit_intent` | `write:intents` | `amount` (COP, $5.000 to $50.000.000), `senderName` (string) | Creates active COP deposit intent, assigns friendly reference (`REND-XXXX`), returns Bre-B key `0092325247` and expiration timestamp (4 hours). |
| `cancel_deposit_intent` | `write:intents` | `intentId` (string) | Cancels an unfulfilled pending intent. |
| `create_lightning_invoice` | `write:invoices` | `amountSats` (1 to 5.000.000), `memo` (optional string) | Generates bolt11 Lightning invoice via LND, records in RTDB, returns `bolt11` and `paymentHash`. |
| `check_invoice_settlement` | `read:invoices` | `paymentHash` (string) | Returns current invoice settlement status (`pending`, `settled`, `expired`). |
| `get_onchain_deposit_address` | `read:balance` | None | Returns Native SegWit (Bech32) Bitcoin address mapped to the user. |
| `list_recent_operations` | `read:balance` | `limit` (number, default 10, max 50) | Returns recent deposits, intents, and settled transactions. |

#### D. MCP Resources Specification
* **`rendimientos://portfolio`**: Returns real-time portfolio summary JSON.
* **`rendimientos://market`**: Returns live market rates and fee estimates JSON.
* **`rendimientos://intent/active`**: Returns the currently active deposit intent (if any) with remaining time.

---

### Component 3: Frontend UI in `my-spa`

#### A. Modal: `AgentKeysModal.tsx`
* Accessible via a new **"Claves de Agente (MCP)"** action in the user navigation / account menu.
* **Tabs / Views**:
  1. **My Keys (List)**:
     - Shows all active and revoked keys.
     - Displays Name, Masked Key (`rend_sk_live_...9f4a`), Allowed Scopes, Created date, Last used timestamp.
     - "Revocar" action button with confirmation dialog.
  2. **Generate New Key**:
     - Friendly name input.
     - Scope checkboxes with clear explanations:
       - `[x] Consultar Saldos y Portafolio` (`read:balance`)
       - `[x] Ver Precios de Mercado` (`read:market`)
       - `[x] Crear Intenciones de Depósito COP` (`write:intents`)
       - `[x] Generar Facturas Lightning` (`write:invoices`)
     - One-Time Secret Reveal:
       - Warning banner: *"Copia esta clave ahora. Por seguridad, no se volverá a mostrar."*
       - Copy button for the raw key.
       - Pre-configured JSON snippet for `claude_desktop_config.json` for 1-click agent integration.

---

## 4. Verification Plan

### Automated / Integration Tests
1. **API Key Generation & Revocation**:
   - `POST /api/agentKeys/create` with valid token -> returns `rend_sk_live_...`.
   - Verify SHA-256 hash in `/agentApiKeys` and metadata in `/userAgentKeys`.
   - `POST /api/agentKeys/revoke` -> verify key is marked revoked and subsequent MCP requests return `401 Unauthorized`.
2. **MCP SSE Handshake**:
   - `curl -N -H "Authorization: Bearer rend_sk_live_..." https://<domain>/api/mcp/sse`
   - Expect HTTP 200 with `Content-Type: text/event-stream` and `endpoint` event containing message URI.
3. **MCP Tool Invocations**:
   - Call `tools/call` for `get_balance` -> verify exact numbers match RTDB `balances/{uid}`.
   - Call `tools/call` for `create_deposit_intent` -> verify intent appears in `pendingDepositIntents`.
   - Call `tools/call` for `create_lightning_invoice` -> verify invoice generated in LND.

### Real Client Testing
* Configure Claude Desktop or an MCP CLI client with the generated key and SSE endpoint:
  ```json
  {
    "mcpServers": {
      "rendimientos": {
        "url": "https://rendimientos-5dbb9.web.app/api/mcp/sse",
        "headers": {
          "Authorization": "Bearer rend_sk_live_..."
        }
      }
    }
  }
  ```
* Test natural language prompts:
  - *"¿Cuál es mi balance en Rendimientos y a cuánto está el Bitcoin en pesos colombianos?"*
  - *"Crea una intención de depósito de $100.000 COP a nombre de Juan Pérez."*
