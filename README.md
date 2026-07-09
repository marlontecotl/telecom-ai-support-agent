<div align="center">
<img src="assets/header.svg" alt="telecom-ai-support-agent" width="100%">
</div>

## Overview

A streaming, tool-using AI support agent for a leading Mexican fiber-to-the-home telecom operator. It resolves TV, internet, billing and scheduling issues end to end by orchestrating the operator's internal APIs alongside an external multi-agent device-diagnostics platform — with card and CVV payloads protected by field-level encryption and every stored message encrypted at rest.

## The problem

Tier-1 telecom support is high-volume, repetitive, and spans very different systems: network/ONT diagnostics, billing and payments, appointment scheduling, and hardware troubleshooting. The operator needed 24/7 automation that could not just *chat*, but actually *act* — call real provisioning and payment APIs on the customer's behalf — while meeting two hard constraints:

- **PCI-sensitive data** (card number, CVV) must never sit in plaintext in logs, storage, or the agent's own transcript.
- **Physical device diagnostics** (a customer's TV box / ONT) live in a separate agentic diagnostics platform that speaks its own multi-phase streaming protocol.

A single conversational response often has to fan out to several backend calls and stay responsive while doing it.

## Approach & architecture

A FastAPI service exposes one streaming `/chat` endpoint. The agent runs a tool-calling loop against Azure OpenAI (GPT-4, fronted by an Azure API Management gateway), executes internal tools concurrently, and — before the model ever runs — enriches context with a live diagnostic pulled from the external device-diagnostics platform.

```mermaid
flowchart TD
    U[Customer] -->|Bearer auth, SSE| API[FastAPI /chat<br/>Gunicorn + Uvicorn workers]
    API --> AG[Agent orchestrator<br/>tool-calling loop]

    AG -->|render Jinja2 system prompt<br/>+ history| CTX[Context prep]
    CTX -->|4-phase streaming protocol| SAIA[External multi-agent<br/>device-diagnostics platform]
    SAIA -->|injected diagnosis| CTX

    AG -->|streaming completions| APIM[Azure OpenAI via APIM<br/>GPT-4]
    AG -->|parallel tool calls| TOOLS[26 internal tools]

    TOOLS --> NET[Network / ONT<br/>diagnostics, reset, WiFi]
    TOOLS --> BILL[Billing & PCI payments<br/>RSA field-level encryption]
    TOOLS --> SCHED[Scheduling & tickets]

    AG -->|encrypted at rest| DB[(MongoDB / Cosmos DB)]
    AG -->|async logs + interactions| SB[[Azure Service Bus]]
    AG -->|token SSE stream| U
```

**Flow:** authenticate → open a diagnostic session with the external platform (token → start → two streamed feedback rounds → stop) → fold the device diagnosis into the prompt → stream the GPT-4 completion → when the model emits tool calls, run them in parallel, stream each result, and loop until the model produces a final answer. Every turn is persisted encrypted.

## Key engineering

- **Streaming tool-call assembly.** Azure OpenAI streams `tool_calls` as fragmented deltas across SSE chunks. The loop reassembles them by index (concatenating argument fragments) while simultaneously forwarding assistant text to the client — then re-enters the completion loop until no tool calls remain.
- **Parallel tool execution.** Multiple tool calls in one turn are dispatched as concurrent `asyncio` tasks and drained with `FIRST_COMPLETED`, so each result streams to the user the moment it lands. Blocking HTTP clients are offloaded via `asyncio.to_thread` to keep the event loop free.
- **Field-level PCI encryption.** Payments never leave the agent in plaintext. A per-session cipher (RSA keys fetched from the operator's key service) recursively encrypts every value of the payment payload — card ID, CVV, account, amount — except non-sensitive result markers, posts the encrypted body, and decrypts the response. The agent code path never persists a raw PAN or CVV.
- **Encryption at rest with RSA chunking.** Conversation content, tokens and account info are RSA-encrypted before hitting the database. Because RSA can't encrypt arbitrarily long strings, content is split into ≤190-byte UTF-8 chunks, each encrypted and joined with a delimiter, then transparently reassembled and decrypted on read.
- **Resilience patterns.** Tool calls retry up to 3 attempts with backoff; a dedicated `ExpiredToken` path transparently refreshes the session token and re-runs. Content-policy rejections (HTTP 400) are caught and surfaced as a graceful, localized message instead of a stack trace. A stale Service Bus client is lazily reconstructed and the send retried. Gunicorn recycles workers (`max_requests` with jitter) to bound long-lived memory.

## Tech

| Layer | Choice |
|---|---|
| API / runtime | FastAPI, Gunicorn + Uvicorn workers, Python 3.12 |
| LLM | Azure OpenAI (GPT-4) via Azure API Management gateway |
| Agent | Custom tool-calling loop, streaming (SSE), 26 internal tools |
| External agents | Multi-agent device-diagnostics platform (4-phase streaming protocol) |
| Data | MongoDB / Azure Cosmos DB (Mongo API) |
| Messaging | Azure Service Bus (async logs + interactions), managed identity |
| Crypto | `cryptography` RSA (PKCS1v15) — field-level + at-rest |
| Config / models | Pydantic v2, pydantic-settings, Jinja2 prompt templating |
| Delivery | Docker, Azure Container Registry |

## What I owned / built

- Designed and built the **agent orchestration core**: the streaming completion loop, fragmented tool-call reassembly, and the concurrent tool-execution engine.
- Integrated the **external multi-agent diagnostics platform** — implemented its 4-phase token/session/feedback/stop streaming protocol and the logic that distills its stream into usable model context.
- Authored the **26-tool surface** spanning ONT/network diagnostics, WiFi and factory-reset operations, billing, PCI payments, scheduling, and ticketing, each with strict JSON schemas.
- Implemented the **security layer**: per-session field-level RSA encryption for PCI payment payloads and chunked RSA encryption-at-rest for all conversation state, tokens, and account data.
- Wired **reliability and observability**: retry/token-refresh logic, content-policy guardrails, Service Bus self-healing, and async interaction/log persistence.

## Impact

| Outcome | Basis |
|---|---|
| 24/7 automated tier-1 support that *acts*, not just answers | Single streaming endpoint orchestrating 26 live operator tools |
| Multi-step flows stay responsive | Parallel tool execution + token-by-token streaming |
| PCI exposure removed from the agent path | Card/CVV encrypted field-by-field; never persisted in plaintext |
| Full transcript confidentiality | Every message, token and account record encrypted at rest |
| Richer, hardware-aware answers | Live device diagnosis folded in before the model responds |

## Relevance to a Lead AI Automation Engineer (fintech)

- **Integrations across internal tools & APIs** — 26 typed tools + a live external multi-agent diagnostics platform folded into the prompt.
- **Transactional & PCI-conscious** — RSA field-level encryption of card/CVV payloads; card data never persisted or sent in plaintext.
- **LLM apps with guardrails** — a hardened streaming tool-calling loop with retries and graceful failure.
- **API / backend integration** — async FastAPI, streaming SSE, message queues.

<sub>Case study — source code is private (owned by me). Architecture and results shared; client anonymized.</sub>
