# Team Roles, Technical Stack & Resource Responsibility Matrix

# Project Title

**Unified Cross-Platform Client Framework for Secure MCP Access with
Extensible Agent-to-Agent (A2A) Interoperability**

------------------------------------------------------------------------

# 1. Executive Team Composition

**Institution:** KJEI's K J College of Engineering & Management
Research, Pune\
**Department:** Computer Engineering (SPPU)\
**Academic Year:** 2026--2027 (Project Review-1)\
**Guide:** Dr. N.J. Kulkarni

**Project Members** - Om Ravindra Apar (03) - Divya Changedia (17) -
Falguni Sharma (30) - Somnath Jamadar (50)

------------------------------------------------------------------------

# 2. Person 1 -- AI / ML / MLOps Lead

## Core Stack

-   LangGraph, LangChain Core, Pydantic
-   Python MCP SDK, A2A SDK
-   Python 3.11+, AsyncIO, WebSockets
-   Docker, AWS ECS, ALB, ECR, CloudWatch
-   PyTest, LangBench

## Responsibilities

-   AgentExecutionEngine
-   MCP transport (STDIO & SSE)
-   FastAPI containerization & AWS deployment
-   Phase 2 A2A delegation architecture

------------------------------------------------------------------------

# 3. Person 2 -- Full-Stack Client Engineer (UI & Systems)

## Core Stack

-   Electron / Tauri / Flutter
-   React, TypeScript
-   Tailwind CSS
-   SQLCipher
-   Argon2id
-   AES-256-GCM
-   OS Keychain APIs
-   D3.js / Canvas API

## Responsibilities

-   Cross-platform UI
-   SecureKeyringVault
-   SQLCipher fallback
-   Human approval dialogs
-   Telemetry dashboard

------------------------------------------------------------------------

# 4. Person 3 -- Backend & Security Engineer

## Core Stack

-   FastAPI
-   Pydantic
-   HTTPX
-   Redis
-   OAuth 2.1
-   PKCE
-   Keycloak
-   PostgreSQL
-   Cryptography.py
-   OWASP ZAP
-   Bandit

## Responsibilities

-   AuthManager
-   OAuth 2.1 & PKCE
-   RFC9728 PRM parser
-   Tool schema validation
-   FastAPI backend
-   Token audience enforcement

------------------------------------------------------------------------

# 5. RACI Matrix

  Activity                 P1    P2    P3
  ------------------------ ----- ----- -----
  UI Shell                 C     A/R   I
  SecureKeyringVault       I     A/R   S
  SQLCipher Vault          I     A/R   S
  OAuth & PKCE             S     C     A/R
  PRM Discovery            S     C     A/R
  MCP SDK Integration      A/R   S     S
  LangGraph Engine         A/R   C     I
  FastAPI & AWS ECS        A/R   S     S
  Tool Schema Validation   C     S     A/R
  A2A Integration          A/R   S     S

**Legend**

-   **A/R** -- Accountable & Responsible
-   **S** -- Support
-   **C** -- Consulted
-   **I** -- Informed

------------------------------------------------------------------------

# 6. Milestone Ownership

``` text
Weeks 01–04
P1 : Architecture & Docker
P2 : UI Shell & Keyrings
P3 : FastAPI & Database

Weeks 05–08
P1 : LangGraph
P2 : SQLCipher
P3 : OAuth & PRM

Weeks 09–12
P1 : MCP SDK
P2 : Telemetry UI
P3 : Schema Validation

Weeks 13–16
P1 : AWS ECS
P2 : Desktop Packaging
P3 : Device Sync API

Weeks 17–24
P1 : A2A Delegation
P2 : A2A Visualization
P3 : Workload Attestation

Weeks 25–32
P1 : Performance
P2 : Binary Stabilization
P3 : Penetration Testing
```

------------------------------------------------------------------------

# 7. Cross-Team Interfaces

## Interface 1

**SecureKeyringVault ↔ AuthManager**

-   AuthManager exchanges OAuth tokens.
-   SecureKeyringVault stores credentials in OS keychains.

## Interface 2

**MCPSessionEngine ↔ AgentExecutionEngine**

-   MCPSessionEngine validates tool schemas.
-   AgentExecutionEngine consumes sanitized tool definitions.

## Interface 3

**Client UI ↔ FastAPI Backend**

-   HTTPS API for configuration sync.
-   Encrypted audit log upload.
-   Pydantic schema validation.

------------------------------------------------------------------------
