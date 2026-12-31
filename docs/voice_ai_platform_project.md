# Voice AI Platform

## Part I — Extended project description

### 1. Vision and objectives

The project aims to develop a modular, self-hostable Voice AI platform inspired by Retell AI, enabling organizations to create, deploy, integrate and monitor intelligent conversational agents over telephone networks and web applications. Rather than developing a proprietary foundation model, the platform will combine existing real-time communication technologies, speech models, large language models and business-process orchestration into a unified product.

The platform will support natural, low-latency conversations, inbound and outbound telephony, integration with enterprise systems, and configurable workflows. Its principal differentiators will be provider independence, European data sovereignty, optional on-premises deployment and reliable execution of business processes.

### 2. Target users and use cases

- SMEs: automated reception, appointment scheduling, FAQ and call routing.
- Customer service teams: first-line support, qualification, escalation and structured call summaries.
- Enterprises: integration with existing PBX, CRM, ERP and internal APIs.
- Regulated organizations: controlled deployment and auditable workflows, subject to applicable compliance requirements.
- Developers and integrators: APIs and reusable agent configurations for embedding voice capabilities in other products.

The initial commercial focus should be inbound reception and appointment scheduling, where success can be measured and the risks of automated outbound prospecting can be avoided.

### 3. Product capabilities

| Module | Intended capabilities |
|---|---|
| Agent studio | Create, configure, test, version and publish agents; select language, voice, model and instructions. |
| Telephony | SIP trunks, inbound/outbound calls, number assignment, call transfers, routing and WebRTC browser calls. |
| Voice runtime | Streaming speech recognition, turn detection, interruption handling, LLM inference and streaming synthesis. |
| Workflow engine | Conversation states, conditional transitions, deterministic business rules, tool execution and human escalation. |
| Knowledge base | Document ingestion, retrieval-augmented generation, source metadata and access control. |
| Integrations | REST APIs, webhooks, MCP tools, n8n workflows, CRM and scheduling systems. |
| Evaluation | Test scenarios, simulated conversations, regression testing, latency metrics and task-completion scoring. |
| Operations | Call history, transcripts, optional recordings, usage metering, error analysis and monitoring. |
| SaaS management | Organizations, roles, quotas, tenant isolation, billing, API credentials and audit logs. |

### 4. Technical architecture

The architecture separates the real-time data plane from the administrative control plane. Calls must continue independently of the dashboard, and each call must execute a pinned version of its agent configuration.

```mermaid
flowchart TD
    PSTN[Telephone network / SIP trunk] <--> MEDIA[LiveKit SIP / WebRTC]
    WEB[Browser audio client] <--> MEDIA
    MEDIA <--> WORKER[Voice agent worker]
    WORKER <--> STT[Streaming STT and VAD]
    WORKER <--> LLM[LLM and conversation state]
    WORKER <--> TTS[Streaming TTS]
    WORKER <--> TOOLS[REST / MCP / n8n tools]
    WORKER <--> RAG[Knowledge retrieval]
    UI[Next.js dashboard] <--> API[FastAPI control plane]
    API <--> DB[(PostgreSQL)]
    API <--> REDIS[(Redis)]
    API --> WORKER
    WORKER --> EVENTS[Call events and telemetry]
    EVENTS --> DB
    EVENTS --> STORE[Optional recording storage]
```

#### 4.1 Real-time data plane

LiveKit and LiveKit SIP provide media transport and telephone connectivity. LiveKit Agents is the initial runtime framework; Pipecat is an alternative to evaluate if pipeline requirements warrant it. Asterisk may be introduced for advanced PBX routing, but is not a prerequisite.

Each worker manages an isolated call session, including audio streams, turn detection, conversation state, cancellation, tool execution and telemetry. Speech recognition, LLM inference and speech synthesis should overlap where possible. When a caller interrupts, queued synthesis and playback must stop, and conversation history must reflect what was actually delivered.

The runtime should handle silence, noisy audio, timeouts, disconnects, provider errors and human escalation. It must not rely on an LLM alone for decisions such as confirming a booking or authorizing a sensitive operation.

#### 4.2 Control plane

FastAPI exposes authenticated endpoints for agent management, deployments, calls, tools and usage. Next.js provides the agent studio and operational dashboard. PostgreSQL stores organizations, users, agent versions, call metadata, transcripts, tool executions and usage events. Redis supports ephemeral state and coordination; object storage is used for recordings only when enabled.

The platform should use structured, versioned agent definitions rather than generating custom application code for every customer. Configuration includes language, prompt, provider settings, tool permissions, workflow, timeout policies and retention rules. Secrets are referenced by identifier and never embedded in exported configurations.

#### 4.3 Provider abstraction and local inference

Define interfaces for speech recognition, language models, synthesis and telephony, with explicit capability flags for streaming, cancellation, language support and tool calling. Use proven cloud providers initially to establish a quality baseline, then introduce local alternatives without changing the product API.

| Layer | Initial candidates | Local alternatives |
|---|---|---|
| Speech recognition | Deepgram or equivalent | Faster Whisper with streaming adaptation |
| LLM | OpenAI-compatible or other supported API | vLLM / llama.cpp with a suitable instruction model |
| Speech synthesis | Cartesia or ElevenLabs | Kokoro or another validated multilingual model |
| VAD | Silero / framework-native detection | Silero |
| Retrieval | PostgreSQL + pgvector | Same |

Provider choices are candidates, not commitments. French speech quality, commercial licensing, latency, cost and data-processing terms must be verified before selection. Native speech-to-speech models can be added later as a separate runtime mode.

### 5. Hybrid AI and business integrations

Combine probabilistic language understanding with deterministic workflow execution. The LLM interprets intent and generates natural responses; the workflow engine validates transitions, required fields and permissions. External tools use typed schemas, timeouts, scoped credentials, idempotency keys and explicit success/failure results. A booking is confirmed only after the scheduling system returns a successful result.

MCP and n8n can expand the integration ecosystem, but tools must be allowlisted per agent and tenant. Untrusted retrieved text and tool output must not override system policies. Sensitive operations should require explicit caller confirmation and, where appropriate, human approval.

### 6. Deployment and sovereignty

Support three eventual deployment models: managed cloud, EU-hosted sovereign deployment, and customer-managed on-premises installation. Start with Docker Compose; introduce Kubernetes or equivalent orchestration when measured demand and availability requirements justify it.

Use the RTX 4090 as a development and benchmarking environment for local inference. Test 1, 2, 4, 8 and 16 concurrent calls, measuring GPU memory, throughput, audio quality and tail latency. These are test levels, not promised capacity. Sovereignty claims require verification of all processing paths, including external tools, telemetry, backups and telephony providers.

### 7. Security, privacy and compliance

Design for tenant isolation, least-privilege access, encryption in transit and at rest, secret management, audit trails, configurable retention and deletion, and redaction of sensitive logs. Recording should be disabled by default. Transcripts are also personal data and require appropriate retention and access controls.

Provide AI disclosure and recording notices as appropriate, assess GDPR obligations and EU AI Act applicability, and review national rules for automated outbound calling. Healthcare deployments may require HDS-certified hosting in France depending on the activity and data involved. These are design requirements, not a certification or legal conclusion.

Prevent telephony abuse through destination restrictions, rate limits, spend caps and authentication. Provide safe failure behavior and human fallback. Emergency calling is outside the initial scope.

### 8. Performance and evaluation

Track end-of-turn to first audible response latency, interruption cancellation latency, call setup success, task completion, tool errors, transcription quality, call drops, concurrency and cost per connected minute. Measure P50 and P95 on realistic French telephone audio, including noise and interruptions.

A long-term engineering target is approximately 650 ms median response latency for simple turns without external tools; this is an aspiration, not a guaranteed SLA. Evaluate with scripted and human calls, and maintain regression scenarios for failed bookings, repeated requests, ambiguous intent and provider outages.

### 9. Commercial model

Potential revenue streams include per-minute usage, monthly subscriptions, dedicated deployments, integration services and enterprise support. The unit economics must include telephony, STT, LLM, TTS, compute, storage, idle capacity and support. Track costs per provider and per call; avoid double-counting GPU costs in both fixed and variable expenses.

The commercial proposition is not merely cheaper voice inference, but configurable, reliable voice automation with transparent deployment and integration options.

### 10. Development roadmap

| Phase | Deliverable |
|---|---|
| 1 — First MVP | One working inbound voice agent, configurable through a minimal dashboard, with one business tool and call history. |
| 2 — Pilot | Multi-tenant management, improved monitoring, human transfer, security hardening and customer testing. |
| 3 — Product | Visual workflow editor, knowledge bases, integrations, usage metering, billing and regression testing. |
| 4 — Scale | Local model optimization, high availability, advanced telephony, enterprise deployment and compliance work. |

A commercial pilot could take approximately 45–70 person-days under the assumptions of an experienced developer, reuse of existing frameworks and limited scope. A mature enterprise platform is a separate, longer-term undertaking.

---

## Part II — Short description and scope of the first MVP

### Project summary

Develop a functional prototype of a configurable Voice AI platform that allows a user to create an AI telephone receptionist, connect it to a SIP telephone number, define its instructions and voice, and handle real inbound calls in French. The agent will use streaming speech recognition, an LLM and speech synthesis to conduct natural conversations, handle interruptions and execute one external business function, such as appointment booking. A minimal web dashboard will support configuration, browser-based testing and consultation of call transcripts and basic performance metrics.

The objective is to validate the real-time voice engine and end-to-end integration before investing in advanced SaaS features. The implementation will use modular provider interfaces and Docker Compose so that cloud AI services can subsequently be replaced by local models.

### MVP deliverables

- LiveKit SIP and LiveKit Agents runtime connected to one SIP trunk and telephone number.
- Streaming STT, LLM and TTS pipeline with French support, turn detection and interruption handling.
- FastAPI backend, PostgreSQL persistence and minimal authenticated Next.js dashboard.
- Agent configuration: name, prompt, language, voice, model and one allowlisted business tool.
- One scheduling integration with explicit success/failure handling and duplicate-booking protection.
- Browser microphone test and real inbound telephone calls.
- Call history, transcripts, duration, latency and tool execution status; recording disabled by default.
- Docker Compose deployment, environment configuration template, setup documentation and automated tests.

### Acceptance criteria

The following are proposed prototype targets, to be validated against a repeatable test suite rather than treated as production guarantees.

| Criterion | Target |
|---|---|
| Inbound telephony | At least 19 of 20 controlled test calls connect and receive an audible greeting. |
| Conversation | Agent completes at least 18 of 20 scripted receptionist scenarios correctly. |
| Response latency | Median <= 1 second and P95 <= 2 seconds on simple turns without external tools. |
| Interruption | Playback stops within 300 ms of detected caller speech in at least 90% of interruption tests. |
| Tool correctness | No false booking confirmations or duplicate bookings in the test suite. |
| Configuration | Prompt and voice changes apply to new calls without code changes. |
| Concurrency | Two simultaneous calls complete without cross-session data leakage. |
| Failure handling | Tool/provider failures produce a clear fallback; no invented success. |
| Privacy | Recording off by default; authenticated access to transcripts; secrets excluded from logs. |
| Deployment | Reproducible installation from the documented Docker Compose configuration. |

### Explicitly excluded from the first MVP

Visual workflow editor, automated outbound campaigns, self-service billing, production multi-tenancy, advanced RAG, full MCP marketplace, high availability, enterprise SSO, regulatory certification and guaranteed local-model performance. The prototype is for controlled testing, not unrestricted production use.

### Estimated implementation effort

| Work package | Person-days |
|---|---:|
| Voice pipeline and browser testing | 3–5 |
| SIP integration and real telephone tests | 2–3 |
| Backend and configuration persistence | 2–3 |
| Minimal dashboard and call history | 3–4 |
| Scheduling tool and failure handling | 2–3 |
| Deployment, security baseline and acceptance tests | 3–5 |
| **Total** | **15–23** |

Assumes one experienced developer, existing SIP credentials, available AI provider accounts and a simple scheduling API. Allow approximately 3–5 full-time weeks; provider onboarding, SIP compatibility and integration access may extend the schedule.

### Expected outcome

A demonstrable end-to-end system in which a real caller can speak with a configurable AI receptionist, complete a supported business task and leave an auditable call record. The MVP should establish measured quality, latency and cost baselines and provide a clear foundation for the commercial platform.

## Technical references

- Retell AI — https://www.retellai.com/
- LiveKit Agents — https://docs.livekit.io/agents/
- LiveKit SIP — https://github.com/livekit/sip
- Pipecat — https://github.com/pipecat-ai/pipecat
- Faster Whisper — https://github.com/SYSTRAN/faster-whisper
- Silero VAD — https://github.com/snakers4/silero-vad
- vLLM — https://github.com/vllm-project/vllm
- llama.cpp — https://github.com/ggml-org/llama.cpp
- React Flow — https://reactflow.dev/
- Model Context Protocol — https://modelcontextprotocol.io/
- GDPR — https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EU AI Act — https://eur-lex.europa.eu/eli/reg/2024/1689/oj

These are starting references for implementation; current versions, licensing, pricing and regulatory applicability have not been independently revalidated for this document.
