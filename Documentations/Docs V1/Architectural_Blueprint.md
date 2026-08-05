# Enterprise Architectural Blueprint & Topology Specification

## Project Title

**Unified Cross-Platform Client Framework for Secure MCP Access with Extensible Agent-to-Agent (A2A) Interoperability**

---

## 1. High-Level Architectural Principles

The architecture follows a **decoupled, zero-trust** model that
separates authentication, credential storage, transport management, tool
execution, and inter-agent communication from host AI applications.

### Core Architectural Guarantees

- **Host-Independent Governance** -- Authorization and transport lifecycle are independent of host applications.
- **Hardware-Backed Credential Isolation** -- Secrets remain in native OS keychains or HSMs.
- **Strict OAuth 2.1 Compliance** -- **PKCE** (**S256**) and RFC 8707 Resource Indicators are mandatory.
- **Tool Poisoning Defense** -- Tool schemas are validated against JSON Schema before LLM exposure.
- **Dual Protocol Interoperability** -- Supports **MCP** (STDIO & HTTP+SSE) with future **A2A** integration.

---

## 2. Tiered System Blueprint

| Tier | Components | Responsibilities | Security Controls |
| --- | --- | --- | --- |
| Tier 1 | Desktop, Web, Mobile UI | User interface & authentication selection | No private keys stored in browser storage |
| Tier 2 | AuthManager, SecureKeyringVault, MCPSessionEngine, AgentExecutionEngine | Authentication, keyring access, transport, **LangGraph** orchestration | Sandbox isolation & memory zeroization |
| Tier 3 | AWS ALB, **FastAPI**, PostgreSQL, Redis | Registry, sync, audit logs | TLS 1.3, IAM isolation |
| Tier 4 | Local **MCP**, Remote **MCP**, **A2A** Peers | Tool execution & agent communication | Audience restriction & workload attestation |

---

## 3. Subsystem Architecture

```text
+-----------------------------------------------------------+
|                    TIER 1 : CLIENT UX                     |
| Desktop / Mobile UI | Guest / Enterprise Authentication   |
+-------------------------------+---------------------------+
                                |
                                v
+-----------------------------------------------------------+
|                TIER 2 : CLIENT CORE ENGINE                |
| AuthManager | SecureKeyringVault | MCPSessionEngine       |
|              LangGraph Agent Execution Engine             |
+-------------------------------+---------------------------+
                |                               |
                v                               v
+-------------------------------+   +-------------------------+
| TIER 3 : CLOUD GATEWAY        |   | TIER 4 : TOOL MESH     |
| AWS ECS + FastAPI             |   | Local STDIO            |
| Registry & Sync               |   | Remote MCP (SSE)       |
|                               |   | Phase-2 A2A Agents     |
+-------------------------------+   +-------------------------+
```

---

## 4. Protocol Security Architecture

### OAuth 2.1 Workflow

1. Client sends unauthenticated **MCP** request.
2. Server returns **HTTP 401** with **Protected Resource Metadata (RFC 9728)**.
3. Client downloads PRM document.
4. Client discovers Authorization Server (RFC 8414).
5. Verify `code_challenge_methods_supported` contains **S256**.
6. Generate **PKCE** verifier and challenge.
7. Launch OAuth Authorization Code Flow.
8. Exchange authorization code for access token.
9. Store access & refresh tokens in native OS keychain.
10. Retry authenticated MCP request using Bearer Token.

---

## 5. Cloud Deployment Topology

| Layer | Technology | Responsibility | Security |
| --- | --- | --- | --- |
| Ingress | AWS Application Load Balancer | HTTPS termination | AWS WAF |
| Compute | AWS ECS Fargate + **FastAPI** | Stateless API services | Private VPC |
| Database | Aurora PostgreSQL Serverless v2 | Metadata & audit logs | KMS AES-256 |
| Cache | ElastiCache Redis | Session & discovery cache | Security Groups |

---

## 6. Phase 2 Multi-Agent Architecture

### Components

#### Agent Card Resolver

- Fetches `/.well-known/agent.json`
- Validates capabilities and ownership

#### Workload Attestation Manager

- Generates short-lived cryptographic attestation tokens
- Verifies runtime identity

#### Context Isolation Bridge

- Preserves parent conversation context
- Securely delegates subtasks to peer agents
- Prevents sensitive context leakage

---
