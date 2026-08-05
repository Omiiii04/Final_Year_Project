# Software Design Document (SDD)

# Project Title

**Unified Cross-Platform Client Framework for Secure MCP Access with
Extensible Agent-to-Agent (A2A) Interoperability**

------------------------------------------------------------------------

# 1. Architectural System Overview

The system separates client-side runtime controls, identity
authorization, tool execution, and cloud synchronization into modular
components. It abstracts Model Context Protocol (MCP) and Agent-to-Agent
(A2A) communication from host AI applications.

## 1.1 Architectural Stack Mapping

  -----------------------------------------------------------------------
  Layer                    Description
  ------------------------ ----------------------------------------------
  Client Frontend UI       Cross-platform desktop, web, and mobile
                           interface

  Local Client Runtime     Python & Node.js engine handling PKCE, PRM,
                           keyrings, LangGraph

  Cloud Backend            FastAPI microservice deployed with Docker on
                           AWS ECS

  Storage                  OS Keychain + SQLCipher encrypted SQLite
                           fallback
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. Subsystem Module Design

## 2.1 Module Taxonomy

  -------------------------------------------------------------------------------------
  Module        Name                   Technology           Responsibility
  ------------- ---------------------- -------------------- ---------------------------
  SUB-01        AuthManager            Python, TypeScript   OAuth2.1, PKCE, PRM
                                                            discovery

  SUB-02        SecureKeyringVault     Python, C++          Keychain integration &
                                                            encrypted vault

  SUB-03        MCPSessionEngine       Python, Node.js      STDIO & HTTP+SSE transport

  SUB-04        AgentExecutionEngine   Python (LangGraph)   Agent execution workflow

  SUB-05        A2ABridgeModule        Python               A2A interoperability

  SUB-06        BackendAPIGateway      FastAPI              Device sync & registry
                                                            services
  -------------------------------------------------------------------------------------

## 2.2 Class Specifications

### AuthManager

-   `generate_pkce_pair()`
-   `discover_prm_metadata(auth_header)`
-   `verify_pkce_support(as_metadata_uri)`
-   `exchange_code_for_token(auth_code, verifier)`

### SecureKeyringVault

-   `store_secret()`
-   `retrieve_secret()`
-   `fallback_local_encrypt()`

### MCPSessionEngine

-   `connect_stdio()`
-   `connect_sse()`
-   `validate_tool_schema()`

------------------------------------------------------------------------

# 3. Sequence Workflow

## PKCE OAuth 2.1 Authentication Flow

``` text
Client App               Remote MCP               Authorization Server

1. Tool Request ------------------------------>
2. HTTP 401 + PRM <----------------------------
3. Fetch PRM ---------------------------------------------->
4. PRM Metadata <-------------------------------------------
5. Verify PKCE Support
6. Authorization Request ------------------------------->
7. Authorization Code <---------------------------------
8. Token Request --------------------------------------->
9. Access Token <----------------------------------------
10. Store Token in OS Keychain
11. Retry MCP Request ---------------------------------->
12. Successful Tool Response <---------------------------
```

------------------------------------------------------------------------

# 4. Database Schema

## Table: mcp_servers

  Field              Type
  ------------------ ------------------------------
  server_id          UUID (PK)
  server_name        VARCHAR(255)
  transport_type     STDIO / SSE
  endpoint_uri       TEXT
  auth_type          NONE / OAUTH2_PKCE / API_KEY
  prm_metadata_uri   TEXT
  is_active          BOOLEAN
  created_at         TIMESTAMP

## Table: tool_permission_policies

  Field              Type
  ------------------ --------------------------------------------
  policy_id          UUID (PK)
  server_id          FK
  tool_name          VARCHAR(255)
  execution_policy   ALWAYS_ALLOW / REQUIRE_CONFIRMATION / DENY
  schema_hash        SHA-256
  last_validated     TIMESTAMP

## Table: active_sessions

  Field                       Type
  --------------------------- -----------
  session_id                  UUID (PK)
  server_id                   FK
  access_token_keyring_ref    VARCHAR
  refresh_token_keyring_ref   VARCHAR
  token_expires_at            TIMESTAMP
  granted_scopes              TEXT

------------------------------------------------------------------------

# 5. Deployment Architecture

``` text
LOCAL CLIENT
──────────────────────────────────────────────────────────
UI
│
├── SQLCipher + OS Keychain
│
└── Core Engine
      ├── AuthManager
      ├── MCPSessionEngine
      └── LangGraph
              │
          HTTPS / TLS 1.3
              │
              ▼
AWS ECS
──────────────────────────────────────────────────────────
Application Load Balancer
        │
        ▼
FastAPI Container
 ├── Device Sync API
 ├── Registry Service
 └── Audit Log Service
```

------------------------------------------------------------------------

# 6. Error Handling & Recovery

## HTTP 401 Re-Authentication

-   Invalidate cached token.
-   Refresh using refresh token.
-   Retry request.

## STDIO Crash Recovery

-   Restart failed process up to three times.
-   Use exponential backoff.
-   Mark node **DEGRADED** after repeated failure.

## PKCE Failure

-   Reject authorization servers without **S256** support.
-   Return error code **SEC_ERR_PKCE_UNSUPPORTED**.

------------------------------------------------------------------------
