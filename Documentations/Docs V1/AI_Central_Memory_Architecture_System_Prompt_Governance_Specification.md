# AI Central Memory Architecture & System Prompt Governance Specification

# Project Title

**Unified Cross-Platform Client Framework for Secure MCP Access with
Extensible Agent-to-Agent (A2A) Interoperability**

------------------------------------------------------------------------

# 1. Architectural Role & Overview

The **Central Memory Module (`memory.md`)** governs the
AgentExecutionEngine by defining system prompts, operational guardrails,
context budgeting, and state persistence. It separates ephemeral runtime
state from persistent encrypted memory to maintain continuity while
preventing prompt injection, unauthorized tool execution, and credential
leakage.

------------------------------------------------------------------------

# 2. Dual-Tier Memory Taxonomy

``` text
                 CENTRAL MEMORY
                       │
        ┌──────────────┴──────────────┐
        │                             │
 Ephemeral Memory              Persistent Memory
 (LangGraph State)         (SQLCipher Encrypted DB)
        │                             │
  • Message history             • User preferences
  • Thought traces              • Server fingerprints
  • Active tool calls           • Verified Agent Cards
  • Pending parameters          • Audit logs
```

  ------------------------------------------------------------------------
  Memory Tier          Storage         Lifecycle          Contents
  -------------------- --------------- ------------------ ----------------
  Ephemeral            LangGraph       Cleared at session Messages,
                       StateGraph      end                reasoning
                                                          traces, tool
                                                          calls

  Persistent           SQLCipher       Retained until     Preferences,
                       SQLite / Local  user deletion      policies,
                       Vector Store                       fingerprints

  Dynamic Tool Cache   RAM             Refresh on schema  Validated MCP
                                       updates            tool schemas

  A2A Delegation       Ephemeral KV    Cleared after task Task parameters
  Buffer               Store           completion         & attestation
                                                          tokens
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. System Prompt Operational Rules

## RULE-MEM-01 --- Restricted Tool Invocation

-   Invoke only validated tools in the Dynamic Tool Cache.
-   Never invent functions, parameters, or execute arbitrary shell
    commands.

## RULE-MEM-02 --- Human Approval Protocol

-   Pause execution when a tool requires confirmation.
-   Emit a structured `ConfirmationRequest`.
-   Resume only after explicit approval.

## RULE-MEM-03 --- Zero Secrets in Context

-   Never expose tokens, refresh keys, authorization codes, or private
    keys in prompts.
-   Reference secure key aliases managed by the transport layer.

## RULE-MEM-04 --- A2A Context Isolation

-   Create isolated sub-contexts for delegated tasks.
-   Share only required parameters.
-   Exclude user identity, parent history, and unrelated tool
    definitions.

------------------------------------------------------------------------

# 4. Context Window Allocation

  Allocation   Purpose
  ------------ -----------------------------------
  20%          System directives & safety rules
  30%          Validated tool schemas
  35%          User dialogue & reasoning history
  15%          Tool outputs & A2A context buffer

### Allocation Strategy

-   **20%** -- Pinned system rules (non-evictable)
-   **30%** -- Filtered JSON Schema tool definitions
-   **35%** -- Sliding conversation and reasoning window
-   **15%** -- Tool results and delegated task outputs

------------------------------------------------------------------------

# 5. Memory Recovery & Error Handling

## ERR_USER_DENIED

-   Record rejection in short-term memory.
-   Stop repeated prompts.
-   Seek alternative approaches.

## ERR_SCHEMA_INVALID

-   Discard malformed or malicious payloads.
-   Log security event.
-   Mark schema as `SUSPECT_SCHEMA`.

## Session Flush

-   Clear RAM-resident short-term memory.
-   Remove A2A attestation tokens.
-   Preserve only encrypted long-term records in SQLCipher.

------------------------------------------------------------------------
