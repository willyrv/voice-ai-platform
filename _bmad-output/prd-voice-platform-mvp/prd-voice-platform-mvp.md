---
title: "Voice AI Platform: first MVP"
template: prd
label: "Initiative PRD"
version: 1.5.0
status: final
created: "2026-12-31"
updated: "2026-12-31"
sources:
  - docs/voice_ai_platform_project.md
  - ../voice-SIP/ovh-local-german-voicebot/STATUS.md
  - ../voice-SIP/ovh-local-german-voicebot/ARCHITECTURE.md
  - ../voice-SIP/CLAUDE.md
  - ../voice-ai-pizza/README.md
  - ../voice-ai-pizza/voice_ai_pizza_tech_specs.md
---
# Voice AI Platform: first MVP

## Table of Contents
- [Problem and users](#problem-and-users): who it is for, why now
- [OKRs](#okrs): what the MVP must prove, graded Passable / Good / Excellent
- [Scope and non-goals](#scope-and-non-goals): in now, later, never
- [Invariants](#invariants): rules no epic may break
- [Shared nouns and seams](#shared-nouns-and-seams): agent, call, booking; OVH, LiveKit, Cal.com
- [Journeys](#journeys): caller books, owner configures, prospect sees the demo
- [Capabilities Matrix](#capabilities-matrix): capabilities to epics to OKRs
- [Epic map](#epic-map): six epics, first epic
- [Deferred decisions and risks](#deferred-decisions-and-risks): open questions, risks

## Problem and users
**Readers:** the founder (owner of every product call), the architect (Winston) and the coding agents who build the epics.
**Inputs:** the [project description](../../docs/voice_ai_platform_project.md) (Part I vision, Part II MVP), and the lessons of the working PoC in `../voice-SIP/ovh-local-german-voicebot/` (real calls over OVH, local STT/LLM/TTS, 0.32–0.55 s from end of speech to first bot audio).

**Problem.** Small French businesses that live on appointments miss calls while they work: the phone rings during a haircut, a repair or a meeting, and the caller books elsewhere. Existing voice-AI platforms (Retell AI and similar) run as cloud services, often outside the EU, and charge per minute across several providers, which is a hard sell to European businesses that care where their customers' voices and data go. (To validate: OQ-7.)

**What this is.** A configurable AI telephone receptionist that answers in French on the business's number, holds a natural conversation (the caller can interrupt), books an appointment in the business's calendar, and leaves an auditable call record. It runs on local models by default, with cloud providers as an option.

**Why now.** The PoC proved the local pipeline answers real calls in under 0.6 s. The MVP must turn that engine into something a pilot customer can see, configure and say yes to.

**Users.**
| User | Job |
|---|---|
| Caller (the business's customer) | Get an appointment, or a clear answer, without waiting or calling back. |
| Business owner / staff (pilot customer) | Set up the receptionist (greeting, instructions, voice, calendar), check what happened on each call. |
| Founder / operator | Demo the product to prospects, deploy it for a pilot, measure quality and latency. |

**Non-users in the MVP:** developers integrating through a public API, enterprises with a PBX, and outbound-calling teams. First pilot: most likely a small low-regulation business; law firms are possible.

## OKRs
Objective, in the founder's words: **"a pilot customer saying yes"**. The quality key results are what a prospect will hear in the demo; they come from the acceptance criteria in Part II. Bands agreed with the founder on 2026-12-31.

**O1: A pilot customer commits after seeing the product.**
| ID | Measure | Today | Passable | Good | Excellent | How measured, when | Epics |
|---|---|---|---|---|---|---|---|
| **OKR-1 — Pilot yes** | Prospects who agree to a pilot (written yes: email, letter of intent or signed pilot terms) after a live demo | 0 | 1 | 2 | 3 or more, one of them paying | Count of written commitments, read 4 weeks after the demo-ready release | E05, E06 |
| **OKR-2 — Booking completion** | Scripted receptionist scenarios completed correctly (right slot booked, or honest refusal) | not measured | 18/20 | 19/20 | 20/20 plus 8/10 human test calls | Evaluation suite on every release; human calls before each demo | E01, E04, E06 |

**O2: The conversation sounds natural enough to sell.**
| ID | Measure | Today | Passable | Good | Excellent | How measured, when | Epics |
|---|---|---|---|---|---|---|---|
| **OKR-3 — Response latency** | End of caller turn → first audible response, simple turns without a tool, local models on the RTX 4090 | 0.41 s median on the PoC (English, no streaming, no barge-in) | median ≤ 1.0 s, P95 ≤ 2.0 s | median ≤ 0.8 s, P95 ≤ 1.5 s | median ≤ 0.65 s, P95 ≤ 1.0 s | Per-turn metrics in the call record; P50/P95 over the evaluation suite and real calls | E01, E02 |
| **OKR-4 — Interruption stop** | Share of interruption tests where bot playback stops within 300 ms of detected caller speech | not possible (PoC is half-duplex) | 90% | 95% | 99% within 200 ms | Interruption scenarios in the evaluation suite | E01 |
| **OKR-5 — Call connect** | Controlled test calls on the real number that connect and play an audible greeting | 100% on the PoC (small sample) | 19/20 | 20/20 | 50/50 | Batch of real calls before each demo | E02 |

**Counter-metrics.**
- **False confirmations** keep OKR-2 honest: any booking confirmed to a caller but missing in the calendar, or booked twice, is a release blocker (see INV-2, INV-3), whatever the completion rate.
- **Barge-in false stops** keep OKR-4 honest: bot utterances stopped with no real caller interruption, as a share of all bot utterances in the noise and back-channel scenarios (background TV or street noise; "mm-hm", "oui oui"). Target ≤ 5%; above 10% blocks a demo and a release. Back-channel words stop the bot in at most 1 of 5 cases. Agreed with the founder on 2026-12-31.
- **Cost per connected minute** keeps "local first" honest: measured, not banded, in the MVP.

## Scope and non-goals
**In now (MVP)**
- French inbound calls on the existing OVH number (one call at a time on that line), and browser calls.
- Streaming STT, LLM and TTS on local models, with interruption handling (barge-in).
- Provider interfaces so a cloud STT, LLM or TTS can replace a local one by configuration.
- One agent per deployment, configured in a minimal dashboard: name, greeting, instructions, language, voice, model, the booking tool; versioned and published.
- One business tool: availability and booking in a self-hosted Cal.com.
- Call history: transcript, duration, latency, tool results. Recording off.
- Authenticated dashboard for one organization; Docker Compose install; evaluation suite.
- One call at a time. Each call's state stays separate (INV-12), so concurrency can be added later without a redesign.

**Later, with what brings it in**
| Item | Brought in by |
|---|---|
| Multiple simultaneous calls (browser and phone), and a SIP trunk that carries them; Part II's two-call acceptance criterion moves here | A pilot that needs more than one caller at a time |
| Outbound reminders, SMS confirmations, a second language, a second calendar connector | A pilot customer who asks for them; on the founder's list |
| Google Calendar / other calendar connectors | A pilot customer who does not use Cal.com |
| Cloud providers as defaults | Local quality or latency below Passable in OKR-3/OKR-4 |
| Human transfer, multi-tenant, usage metering, billing | Phase 2 (pilot) in the roadmap |
| Visual workflow editor, knowledge base, MCP/n8n integrations | Phase 3 (product) |

**Never (for this product line)**
- Automated outbound prospecting campaigns.
- Emergency calling.
- Generating custom application code per customer (agents are configuration, not code).

**Scope against effort.** Part II estimates 15–23 person-days for six epics. Two of them carry most of the risk: barge-in under 300 ms on a local streaming pipeline (E01), and connecting LiveKit SIP to the OVH line (E02; see OQ-1). John's view: the estimate is optimistic. For a pitch, E01 + E02 + E04 + a thin E05 is the smallest release a prospect can say yes to. E06's evaluation suite should grow with each epic rather than wait for the end. The founder keeps all six; this note stays as a risk.

## Invariants
From the PoC's proven rules and Part I; agreed with the founder on 2026-12-31.
- **INV-1 — AI disclosure:** The agent shall state that the caller is speaking to an AI assistant in its first sentence.
- **INV-2 — Confirmed by the calendar:** IF the scheduling system has not returned a successful booking result, THEN the agent shall not tell the caller that the appointment is booked.
- **INV-3 — No duplicate bookings:** The booking tool shall send every booking request with an idempotency key derived from the call and the slot.
- **INV-4 — Caller confirmation by rule:** The workflow engine shall require a rule-detected caller "yes" after a read-back before the agent executes a booking.
- **INV-15 — LLM cannot confirm:** IF the LLM output signals a caller "yes" without a rule-detected "yes", THEN the workflow engine shall treat the turn as unconfirmed.
- **INV-5 — Contact details by rule:** The workflow engine shall take phone numbers and dates from deterministic parsers of the transcript, never from LLM output alone.
- **INV-6 — Pinned agent version:** The voice runtime shall run each call on the agent version that was published when the call started.
- **INV-7 — Calls independent of the dashboard:** IF the control plane or dashboard is unavailable, THEN the voice runtime shall continue active calls and answer new calls with the last published agent version.
- **INV-8 — Recording off by default:** The platform shall not store call audio unless an administrator enables recording for that agent.
- **INV-9 — Secrets out of configs and logs:** The platform shall reference secrets by identifier and shall not write secret values to agent exports or logs.
- **INV-10 — Authenticated records:** The control plane shall return transcripts and call records only to authenticated users of the owning organization.
- **INV-11 — Honest failure:** IF a provider or tool fails during a call, THEN the agent shall tell the caller which action did not happen and which fallback is available (try again, take a message, or end the call).
- **INV-12 — No session leakage:** The voice runtime shall keep each call's audio, state and transcript separate from every other call.
- **INV-13 — Real-call verification:** IF a telephony change has not passed a real inbound call on the number, THEN the team shall not report that change as working.
- **INV-14 — Live line approval:** IF a change touches the live SIP line, Asterisk or firewall configuration, THEN the operator shall inspect the current state, make a dated backup, show a diff and get explicit approval before applying the change.

## Shared nouns and seams
| Noun | What it is | Major states | Record held by |
|---|---|---|---|
| **Organization** | The business using the platform (one per deployment in the MVP) | active | Control plane (PostgreSQL) |
| **User** | A person who logs in to the dashboard | invited, active, disabled | Control plane |
| **Agent** | A named receptionist configuration | draft, published, archived | Control plane |
| **Agent version** | An immutable snapshot of an agent's configuration (prompt, voice, language, model, tool, timeouts, retention) | created, published, superseded | Control plane |
| **Phone number** | A number routed to an agent | unassigned, assigned | Control plane (routing), SIP side (registration) |
| **Call** | One conversation, by phone or browser | ringing, active, ended (with end reason) | Voice runtime writes, control plane stores |
| **Turn** | One caller utterance and the agent's reply, with what was actually spoken and its latency | spoken, interrupted | Voice runtime → call record |
| **Tool execution** | One call to the booking tool, with request, result and idempotency key | requested, succeeded, failed, timed out | Voice runtime → call record |
| **Booking** | An appointment created in the calendar | proposed, confirmed by caller, created, failed | Cal.com (system of record); referenced by tool execution |
| **Provider profile** | Which STT, LLM, TTS and VAD an agent version uses, local or cloud | — | Control plane |
| **Evaluation scenario** | A scripted call with expected outcome | passed, failed | Evaluation suite (repository) |

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : has
    ORGANIZATION ||--o{ AGENT : owns
    AGENT ||--o{ AGENT_VERSION : versions
    AGENT_VERSION }o--|| PROVIDER_PROFILE : uses
    PHONE_NUMBER }o--|| AGENT : routes_to
    CALL }o--|| AGENT_VERSION : runs_on
    CALL ||--o{ TURN : contains
    CALL ||--o{ TOOL_EXECUTION : performs
    TOOL_EXECUTION |o--o| BOOKING : creates
```

```mermaid
stateDiagram-v2
    [*] --> proposed: agent offers a slot
    proposed --> confirmed_by_caller: rule-detected yes after read-back
    proposed --> [*]: caller declines
    confirmed_by_caller --> created: Cal.com returns success
    confirmed_by_caller --> failed: Cal.com error or timeout
    failed --> [*]: agent tells caller honestly
    created --> [*]: agent confirms to caller
```

**Seams**
| External system | What crosses | Owner of the other side |
|---|---|---|
| OVH SIP line (existing number) | SIP signalling and RTP audio (G.711), one call at a time | OVH; line credentials held by the founder |
| LiveKit server + LiveKit SIP (self-hosted) | Rooms, audio tracks, SIP participants | Open source, run by us in Docker Compose |
| Local inference (Ollama or vLLM/llama.cpp, faster-whisper, Kokoro/Piper) | Audio in, text out; prompts, completions; text in, audio out | Us, on the RTX 4090 |
| Cloud providers (optional) | Same as local, over HTTPS | Provider; enabled per provider profile |
| Cal.com (self-hosted) | Availability queries, booking create, booking id | Cal.com instance run by us or the pilot |
| Browser | WebRTC audio for test calls; dashboard over HTTPS | The user's browser |

```mermaid
flowchart LR
    PSTN[Caller phone] -->|PSTN| OVH[OVH SIP line]
    OVH -->|SIP/RTP| SIP[LiveKit SIP<br/>or Asterisk bridge, OQ-1]
    BROWSER[Browser test call] -->|WebRTC| LK[LiveKit server]
    SIP --> LK
    LK <--> WORKER[Voice agent worker]
    WORKER <--> LOCAL[Local STT / LLM / TTS]
    WORKER -.optional.-> CLOUD[Cloud providers]
    WORKER <-->|availability, booking| CAL[Cal.com]
    WORKER -->|call events| API[Control plane API]
    DASH[Dashboard] <--> API
    API -->|published agent version| WORKER
```

## Journeys
**UJ-1 — Caller books an appointment.** Léa calls the salon's number at 10:40 while the owner is with a client. (Names and vertical are illustrative.)
1. The call reaches the agent; it greets her in French and says it is an AI assistant (E02, E01).
2. She asks for a cut on Thursday afternoon; she interrupts the agent's first offer ("no, later") and the agent stops at once and adapts (E01).
3. The agent checks Cal.com and offers free slots (E04).
4. It reads back the slot, her name and her number; she says "oui" (E04).
5. Cal.com confirms the booking; only then does the agent confirm to her and end the call (E04).
6. The call record shows the transcript, latency and the booking result (E03, E05).

**UJ-2 — Owner sets up and checks the receptionist.** The salon owner logs in to the dashboard (E05).
1. Edits the greeting, instructions and voice; publishes a new version (E03, E05).
2. Makes a browser test call to hear it (E01, E05).
3. The next real call uses the new version without any code change (E03, E02).
4. In the evening, reads the call history and transcripts (E05).

**UJ-3 — Founder runs a pilot demo.** The founder installs the stack with Docker Compose on a demo machine (E06), configures an agent for the prospect's business (E05), lets the prospect call the number from their own phone (E02), and shows the booking appearing in Cal.com and the call record in the dashboard (E04, E05). The prospect decides on a pilot (OKR-1).

```mermaid
flowchart TD
    A[Caller dials the number] --> B[Greeting + AI disclosure]
    B --> C[Caller states the need]
    C --> D{Caller interrupts?}
    D -- yes --> E[Stop playback, keep only what was spoken] --> C
    D -- no --> F[Check availability in Cal.com]
    F --> G[Read back slot, name, number]
    G --> H{Rule-detected yes?}
    H -- no --> C
    H -- yes --> I[Create booking with idempotency key]
    I --> J{Cal.com success?}
    J -- yes --> K[Confirm to caller]
    J -- no --> L[Honest failure + fallback]
    K --> M[Call record]
    L --> M
```

## Capabilities Matrix
| ID | Capability | Owning Epics | OKRs Moved |
|---|---|---|---|
| **CAP-1 — Real-time French conversation** | Streaming STT/LLM/TTS with turn detection and barge-in | E01 | OKR-2, OKR-3, OKR-4 |
| **CAP-2 — Provider abstraction** | Local and cloud providers behind one interface, chosen per agent version | E01, E03 | OKR-3 |
| **CAP-3 — Phone connectivity** | Inbound calls from the SIP number to the agent | E02 | OKR-5, OKR-3 |
| **CAP-4 — Agent configuration** | Versioned, published agent definitions; pinned per call | E03 | OKR-1 |
| **CAP-5 — Business tool execution** | Typed tool calls with timeouts, idempotency, explicit results; Cal.com booking | E04 | OKR-2 |
| **CAP-6 — Operator dashboard** | Login, agent editor, browser test call, call history | E05 | OKR-1 |
| **CAP-7 — Evaluation** | Scripted and simulated calls, latency and interruption measurement, regression gate | E06 (grows with every epic) | OKR-2, OKR-3, OKR-4, OKR-5 |
| **CAP-8 — Deployment and privacy baseline** | Docker Compose, env template, auth, retention, log redaction | E06 | OKR-1 |

## Epic map
### E01: Voice engine in the browser
- Owns CAP-1, CAP-2 (runtime side).
- Delivers a French conversation from a browser microphone through LiveKit to a local streaming pipeline, with barge-in, for the founder to judge quality.
- Done when: a browser caller can interrupt the agent and the latency and interruption metrics are logged per turn.
- Moves OKR-3, OKR-4, OKR-2. Needs nothing from other epics (agent config from a file until E03).

Saved for this epic: local first, with the possibility to use cloud providers.

### E02: Phone calls on the OVH number
- Owns CAP-3.
- Delivers real inbound calls on the existing OVH number reaching the E01 agent.
- Done when: 19 of 20 controlled real calls connect and hear the greeting.
- Moves OKR-5, OKR-3. Needs E01.

Saved for this epic: keep the OVH line (one call at a time); multiple calls are for later.

### E03: Agent configuration and versions
- Owns CAP-4, CAP-2 (configuration side).
- Delivers the control-plane API and storage for agents and versions; the runtime loads the published version at call start.
- Done when: changing the prompt or voice and publishing applies to the next call with no code change.
- Moves OKR-1. Needs E01.

### E04: Booking in Cal.com
- Owns CAP-5.
- Delivers availability and booking against a self-hosted Cal.com, with read-back, rule-based yes, idempotency and honest failure.
- Done when: the evaluation suite shows no false confirmation and no duplicate booking, including Cal.com outages.
- Moves OKR-2. Needs E01; E03 for tool permissions.

Saved for this epic: Cal.com (self-hosted).

### E05: Dashboard
- Owns CAP-6.
- Delivers login, the agent editor, a browser test call and call history with transcripts and metrics, polished enough to demo.
- Done when: the owner journey (UJ-2) runs end to end in front of a prospect.
- Moves OKR-1. Needs E03; E01 for the test call.

### E06: Evaluation and delivery
- Owns CAP-7, CAP-8.
- Delivers the evaluation suite (20 scripted scenarios, interruption, noise and back-channel tests), Docker Compose install, privacy baseline.
- Done when: a clean machine installs from the docs and the suite grades every acceptance criterion.
- Moves OKR-2 to OKR-5, OKR-1. Starts with E01 and grows with each epic.

**First epic: E01** (agreed). It carries the largest unknown (local streaming plus barge-in in French) and every other epic depends on it.

## Deferred decisions and risks
| ID | Decision or question | Settled by | Needed by |
|---|---|---|---|
| **OQ-1 — OVH into LiveKit** | Can LiveKit SIP register to the OVH line directly, or does the PoC's Asterisk register and forward calls to LiveKit SIP? | Winston (architecture), proven in E02 | Start of E02 |
| **OQ-2 — Runtime framework** | LiveKit Agents (default in Part I) or Pipecat | Winston, tech evaluation after an E01 spike | Start of E01 |
| **OQ-3 — Local French models** | Which local STT (streaming adaptation of faster-whisper or other), LLM and French TTS voice sound good enough to sell | E01 spike + founder listening test | During E01 |
| **OQ-4 — Pilot vertical** | Which small-business vertical first; law firms as a possible second | Founder | Before E05 demo polish |
| **OQ-5 — Demo hosting** | Founder's RTX 4090 machine or an EU-hosted GPU server for demos and the pilot | Founder + Winston | Before the first demo |
| **OQ-6 — Pilot legal baseline** | GDPR notice, AI disclosure wording, data-processing terms for a pilot with real callers | Founder (with advice) | Before any real caller data |
| **OQ-7 — Core pain and positioning** | Are missed calls during work the pain small businesses pay to fix, and do competitors' hosting and pricing match the problem statement? | Founder, in pilot conversations and a competitor check | Before the first demo |

**Risks to the whole**
| Risk | What is being done |
|---|---|
| Local streaming STT + barge-in may miss the 300 ms / 1 s targets | E01 starts with a spike that measures both; cloud providers are the fallback (CAP-2) |
| Local French TTS may not sound natural enough for a pitch (the PoC voice was judged "a bit unnatural") | Listening test in E01 with Kokoro/Piper French voices; cloud TTS as fallback for demos |
| LiveKit SIP may not register to OVH | OQ-1; the PoC's working Asterisk registration is the fallback bridge |
| Effort estimate (15–23 days) is optimistic for six epics | Smallest pitchable release: E01, E02, E04, thin E05; E06 grows along the way |
| A single OVH line limits demos to one phone call at a time | Accepted for the MVP; multiple calls are in "Later" |
