---
title: "Runtime framework: LiveKit Agents vs Pipecat (OQ-2)"
template: tech-evaluation
version: 1.0.0
status: final
created: "2026-12-31"
updated: "2026-12-31"
sources:
  - _bmad-output/prd-voice-platform-mvp/prd-voice-platform-mvp.md
  - ../voice-SIP/CLAUDE.md
  - ../voice-SIP/ovh-local-german-voicebot/STATUS.md
  - ../voice-SIP/ovh-local-german-voicebot/ARCHITECTURE.md
  - ../voice-SIP/ovh-local-german-voicebot/docs/decisions/
  - https://docs.livekit.io/sip/
  - https://docs.pipecat.ai/server/services/transport/small-webrtc
---

# Runtime framework: LiveKit Agents vs Pipecat (OQ-2)

## Table of Contents
- [Executive summary](#executive-summary): the pick, the cost, the next step
- [Decision scope and disqualifiers](#decision-scope-and-disqualifiers): pass/fail rules DQ-1..5, criteria C-1..7 and weights
- [Candidates](#candidates): web-checked facts, disqualifier check
- [Evaluation matrix](#evaluation-matrix): paper scores and weighted totals
- [TCO and lock-in](#tco-and-lock-in): costs, cost cliffs, RULE-1
- [Spike and verification](#spike-and-verification): tests SP-1..6, models, plan, decision rule
- [Recommendation](#recommendation): outcomes, accepted downsides, revisit triggers

## Executive summary
**No pick on paper; a 3-day head-to-head spike decides.** LiveKit Agents (3.10) and Pipecat (3.20) tie within scoring noise; build our own (2.50) is the fallback.
- **Decisive trade-off:** LiveKit recovers better from false stops and records only the played text; Pipecat has first-party local French plugins, a cleaner hook for the booking rules, and needs no media server. Response time, interruption stop and false stops (45% of the weight) are measured, not claimed.
- **Cost:** no licence cost for any candidate. The cost is build days, the infrastructure we run and one future major-version migration. RULE-1 (framework-free business logic) keeps a later switch to a few days.
- **Found on the way:** LiveKit SIP cannot register to OVH, so with LiveKit the PoC's Asterisk stays as the bridge (OQ-1). LiveKit's back-channel filter needs its cloud and earns no points offline. The PoC's 0.41 s median starts after 0.8 s of silence; measured from the caller's last word it is about 1.5 s.
- **Decision rule:** a framework failing a gate is out; otherwise the higher measured total wins; within 0.15, the lower false-stop rate wins.
- **Next step:** Amelia runs the spike in `spikes/e01-runtime/` (browser only, synthetic French audio), which also picks the local French STT and voice (OQ-3).

## Decision scope and disqualifiers
**Decision.** Which agent framework runs the voice pipeline inside the worker: turn detection, barge-in, streaming STT → LLM → TTS, per-turn metrics. Settles the runtime framework question (OQ-2) in the [PRD](../prd-voice-platform-mvp/prd-voice-platform-mvp.md#deferred-decisions-and-risks); feeds the local French models question (OQ-3) and the OVH bridge question (OQ-1).
**Operated by** the founder on one RTX 4090 machine (24 GB VRAM, tight RAM), one call at a time. **Stakes:** pitch to investors and pilot customers.
**Not decided here:** the architecture spine, the control plane, the Cal.com tool. A LiveKit server is optional (founder, 2026-12-31): the media infrastructure a candidate needs counts under project health, not as a requirement.

**Disqualifiers (pass/fail, locked before scoring)**
- **DQ-1 — Offline only:** the candidate runs with no cloud account or vendor key. A feature counts only if it runs offline on our machine.
- **DQ-2 — Permissive licence:** Apache-2.0, BSD or MIT for the framework itself.
- **DQ-3 — Local models:** accepts our local STT, LLM and TTS through a plugin or a class we write.
- **DQ-4 — True barge-in:** stops playback mid-utterance and records no unplayed sentence as spoken in the Turn record (word-exact is the target).
- **DQ-5 — Python.**

**Weighted criteria (locked 2026-12-31, before scoring)**

| ID | Criterion | Weight % | What 1 vs 5 means |
|---|---|---|---|
| **C-1 — Heard latency and stop** | End of caller speech → first audio (OKR-3) and playback stop ≤ 300 ms (OKR-4), measured in the spike; includes local end-of-turn detection | 30 | 1 = misses Passable · 5 = Good band or better |
| **C-2 — False stops** | Stops with no real interruption, in noise and French back-channel scenarios (counter-metric to OKR-4) | 15 | 1 = above 10% · 5 = 5% or less with no tuning hacks |
| **C-3 — Local French models** | Effort to plug in local French STT/LLM/TTS and swap to cloud per agent version (CAP-2) | 15 | 1 = we write and maintain all of it · 5 = first-party plugins |
| **C-4 — Rule-owned booking** | Room for the deterministic workflow engine between STT and LLM: rule-detected yes, parsers, read-back (INV-2, INV-4, INV-5, INV-15) | 10 | 1 = we fight the framework's LLM loop · 5 = clean hook |
| **C-5 — Call record data** | Per-turn latency metrics and spoken-text truncation for the call record | 10 | 1 = build it ourselves · 5 = built in |
| **C-6 — OVH path** | Route from the OVH line to the agent (OQ-1) | 10 | 1 = no path · 5 = documented, tested path |
| **C-7 — Health, infrastructure, lock-in** | Backing, API stability, media infrastructure to run, exit cost | 10 | 1 = single maintainer, churn, heavy infra · 5 = backed, stable, light, easy exit |

**Measurement note.** The PoC's "0.41 s median" starts when its endpointer fires, after 0.8 s of trailing silence; measured from the caller's last voiced frame it was about 1.5 s on synthetic calls (`../voice-SIP/ovh-local-german-voicebot/STATUS.md`, lines 51-63). C-1 is measured from the caller's last voiced frame. The PRD's OKR-3 "Today" value should read about 1.5 s on that basis (John to update the PRD).

## Candidates
Shortlist: **LiveKit Agents**, **Pipecat**, and **Build our own** on the PoC's lessons (baseline). Facts web-checked on 2026-12-31.

| Fact | LiveKit Agents | Pipecat | Build our own (PoC lessons) |
|---|---|---|---|
| Version, licence, backer | 1.9.7 (2026-12-22), 2.0.0b3 beta out; Apache-2.0; LiveKit Inc. ([PyPI](https://pypi.org/project/livekit-agents/)) | 1.19.0 (2026-12-18), 1.0 since 2026-04-14; BSD-2-Clause; Daily ([PyPI](https://pypi.org/project/pipecat-ai/)) | Our code; PoC deps: faster-whisper, piper-tts, webrtcvad, soxr |
| Browser transport | Self-hosted LiveKit server (rooms) | SmallWebRTC P2P, no server ([docs](https://docs.pipecat.ai/server/services/transport/small-webrtc)); LiveKit or Daily transport optional | Must build WebRTC ourselves |
| SIP to OVH | LiveKit SIP has **no REGISTER** ([docs](https://docs.livekit.io/sip/), [issue 524](https://github.com/livekit/sip/issues/524)); Asterisk must register and forward | Native `SIPTransport` (baresip) that registers an account; young, not tested with OVH; no AudioSocket serializer | PoC Asterisk + AudioSocket works today |
| End of turn, local | Multilingual text turn detector (French, about 400 MB, CPU); multimodal v1 is cloud | Smart Turn v3.2 (French, 8 MB, CPU, BSD-2) ([repo](https://github.com/pipecat-ai/smart-turn)) | Silence only (0.8 s / 1.6 s) |
| Barge-in, false stops | `resume_false_interruption` local; back-channel filter ("adaptive interruption") **needs LiveKit Cloud** ([docs](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling.md)); default min interruption 0.5 s | VAD or min-words start strategies; back-channel strategy needs commercial Krisp; no resume after false stop | Half-duplex; `stop_playback()` exists |
| Local plugins | LLM via Ollama/OpenAI-compatible; no first-party faster-whisper, Kokoro or Piper | First-party faster-whisper (segmented), Ollama, Kokoro, Piper, XTTS | Whisper, Ollama, Piper done |
| Metrics, spoken-text truncation | Per-turn EOU delay, TTFT, TTFB, e2e; interrupted message keeps only the played text | TTFB, turn metrics, latency observer; word-exact truncation only with timestamped TTS [ASSUMPTION: sentence-level with Kokoro/Piper] | Per-stage timings exist |
| Deployment | One process per job, pre-warmed idle processes (set to 1 for RAM); LiveKit server, plus Redis and SIP for phone | One asyncio process; no media server needed | One process |

**Disqualifier check:** no candidate is eliminated.

| Rule | LiveKit Agents | Pipecat | Build our own |
|---|---|---|---|
| DQ-1 — Offline only | Pass; cloud-only back-channel filter and multimodal turn model earn no points | Pass; commercial Krisp back-channel strategy earns no points | Pass |
| DQ-2 — Permissive licence | Apache-2.0 | BSD-2-Clause | Ours |
| DQ-3 — Local models | Pass; STT and TTS need our own classes | Pass; first-party plugins | Pass |
| DQ-4 — True barge-in | Pass; interrupted message keeps the played text only | **Provisional**; word-exact truncation needs a TTS with word timestamps. Spike exit test SP-4 | Pass, if built |
| DQ-5 — Python | Pass | Pass | Pass |

**Not evaluated:** Vocode, TEN Framework (Agora), Bolna. Named from memory, not web-checked: less active or built around another stack. Founder agreed to keep the bake-off to three (2026-12-31).

## Evaluation matrix
Paper scores from docs and code (2026-12-31). C-1 and C-2 (45% of the weight) are **provisional** until the spike measures them. Score 1–5; weighted total = Σ(score × weight) / 100.

| Criterion (weight) | LiveKit Agents | Pipecat | Build our own |
|---|---|---|---|
| C-1 — Heard latency and stop (30) | **3** provisional. Local French turn detector (about 50–160 ms CPU), preemptive generation; default 0.5 s min interruption must drop below 0.3 s | **3** provisional. Smart Turn v3 (8 MB, 10–100 ms CPU), VAD-start interruption; open issue on late stop when TTS reconnects | **2**. Silence-only endpointing today (about 1.5 s heard); Smart Turn could be added (BSD) |
| C-2 — False stops (15) | **3** provisional. Local `resume_false_interruption` resumes the sentence after a false stop | **2** provisional. Min-words guard needs interim transcripts, which segmented faster-whisper does not give; no resume | **2**. Everything to build |
| C-3 — Local French models (15) | **3**. Ollama built in; wrappers to write for faster-whisper and Kokoro/Piper | **4**. First-party faster-whisper, Ollama, Kokoro, Piper; cloud plugins too | **2**. Local code exists; cloud swap all ours |
| C-4 — Rule-owned booking (10) | **3**. The session owns the LLM loop; hooks (turn-completed callback, node overrides) are workable | **4**. A custom processor sits between STT aggregation and the LLM | **5**. PoC state machine already does this |
| C-5 — Call record data (10) | **4**. Per-turn EOU delay, TTFT, TTFB, e2e; played-text truncation | **3**. Good metrics; truncation sentence-level with Kokoro/Piper [ASSUMPTION] | **2**. Per-stage timings only |
| C-6 — OVH path (10) | **3**. Documented: Asterisk registers, forwards to LiveKit SIP by IP; adds SIP service and Redis | **3**. Native SIP registration (young, untested with OVH) or an extension on Asterisk | **4**. Works today on real calls |
| C-7 — Health, infrastructure, lock-in (10) | **3**. Backed, but 2.0 beta means a migration; LiveKit server and per-process RAM | **4**. Backed, 1.0 stable (2.0 deprecations pending, as with LiveKit); one process, no media server | **2**. All maintenance on us |
| **Weighted total** | **3.10** | **3.20** | **2.50** |

**Differentiators.** On paper LiveKit and Pipecat tie (0.10 apart, inside scoring noise). LiveKit leads on false-stop recovery and call-record data; Pipecat leads on local plugins, rule-engine fit and light infrastructure. Build our own trails on everything except rule fit and the OVH path. The spike decides between the top two on C-1 and C-2. Scores accepted by the founder (2026-12-31).

## TCO and lock-in
No licence cost for any candidate. The cost is engineering days, the infrastructure we run, and the price of switching. Day figures are estimates for one builder, accepted by the founder (2026-12-31).

| Cost | LiveKit Agents | Pipecat | Build our own |
|---|---|---|---|
| Licence and usage | 0 (Apache-2.0) | 0 (BSD-2-Clause) | 0 |
| E01 integration beyond the shared spike | Write faster-whisper and Kokoro/Piper wrappers, about 1–2 days | Plugins exist; possibly estimate spoken text from playback position, about 0.5–1 day | WebRTC, barge-in, turn detection, metrics: about 2–3× the framework effort |
| Infrastructure to run | LiveKit server; for E02 also LiveKit SIP and Redis, with Asterisk kept as the OVH bridge | One process; Asterisk kept, unless native SIP registration to OVH works (unverified) | One process plus Asterisk (today's PoC) |
| RAM | One process per job; turn model about 0.3–0.5 GB each; set idle processes to 1 | One process [ASSUMPTION: lighter, not measured] | Lightest |
| Upkeep | 2.0 beta out: plan one major migration | Deprecations pointing to a 2.0: plan one migration too | All on us |

**Cost cliffs**
- LiveKit's back-channel filter and multimodal turn model need LiveKit Cloud. Using them breaks the offline rule (DQ-1) and adds a usage bill.
- Pipecat's back-channel strategy needs the commercial Krisp SDK.
- Voxtral Realtime (a streaming STT option) needs about 16 GB VRAM, which leaves too little of the 24 GB card for the LLM.
- Multiple simultaneous calls (later scope) need a SIP trunk and, with LiveKit, its job scheduling; with Pipecat, one process per call that we orchestrate ourselves.

**Exit cost and how to keep it low.** Lock-in sits in the pipeline glue, not in the business logic.

- **RULE-1 — Framework-free business logic (binding, founder 2026-12-31):** the workflow engine (rule-detected yes, parsers, read-back), the booking tool and the call-record writer stay framework-free behind a small interface, like the PoC's channel contract.

Switching frameworks then means rewriting the pipeline glue, a few days of work, instead of the agent.

**Spike budget:** 3 days, head-to-head on both frameworks (founder, 2026-12-31).

## Spike and verification
**Goal.** Measure both frameworks under identical conditions and pick on numbers. Also choose the local French models (OQ-3). Built by Amelia; throwaway code in `spikes/e01-runtime/`; 3 days.

**Fixed conditions (both frameworks)**
- Same machine (RTX 4090), same warm models: faster-whisper large-v3-turbo, qwen3:8b on Ollama with thinking off, one French Piper or Kokoro voice.
- Browser transport only: LiveKit room for LiveKit Agents, SmallWebRTC for Pipecat. The OVH line, Asterisk and the firewall are not touched (INV-14).
- Synthetic French test audio only (generated speech, recorded noise); no real caller data.
- One headless test client per framework injects the same audio files and timestamps them on the same clock; the founder also makes a few browser calls by ear.
- Default framework settings first, then one tuning pass per framework, both reported. The decision rule uses the tuned results; defaults are context only.
- **Known bias:** segmented faster-whisper gives no interim transcripts, which disables Pipecat's min-words interruption guard. If Pipecat loses only on SP-3 and Kyutai streaming STT runs by day 3, rerun SP-3 for Pipecat with it before deciding.

**Hypotheses and exit tests**

| ID | Test | Sample | Gate (fail = out) | Target |
|---|---|---|---|---|
| **SP-1 — Heard latency** | Caller's last voiced frame (annotated offline in each test file) → first bot audio frame received by the test client, simple turns, no tool; also log endpointing, STT, LLM first token, TTS first byte | ≥ 40 turns | median ≤ 1.0 s, P95 ≤ 2.0 s (OKR-3 Passable) | median ≤ 0.8 s, P95 ≤ 1.5 s |
| **SP-2 — Interruption stop** | Detected caller speech during bot speech → last bot audio frame received by the test client (as in OKR-4); also log annotated onset → detection | ≥ 40 interruptions | ≥ 90% within 300 ms (OKR-4 Passable) | ≥ 95% |
| **SP-3 — False stops** | Bot utterances stopped with no real interruption: TV and street noise, back-channels ("mm-hm", "oui oui", "d'accord") | ≥ 40 bot utterances per scenario | ≤ 10% overall | ≤ 5%; back-channels stop ≤ 1 in 5 |
| **SP-4 — Spoken-text record** | Turn record vs audio actually sent, on interrupted turns | ≥ 20 interrupted turns | no unplayed sentence recorded as spoken (DQ-4) | within one word |
| **SP-5 — Rule hook** | Framework-free rule detects "oui" after a read-back before the LLM turn; an LLM-only "yes" never confirms (INV-4, INV-15); stub tool, no Cal.com | 10 scripted turns | 10/10 | 10/10 |
| **SP-6 — Footprint** | Peak VRAM and system RAM with all models loaded, during a call | 1 run | fits 24 GB VRAM with ≥ 2 GB free; no swap | recorded for E06 |

**Local French models (OQ-3), tested on day 3 on the pipeline leading after SP-1 to SP-3**
- STT: faster-whisper large-v3-turbo (segmented) vs Kyutai `stt-1b-en_fr` (streaming); French word error rate on the synthetic set, plus SP-1 impact.
- TTS: Piper fr_FR voices (siwis, tom, upmc, gilles) vs Kokoro `ff_siwis`; blind listening test by the founder on the same 10 sentences.
- LLM: qwen3:8b only (no second LLM in this spike); its French is judged by ear during the founder's browser calls.

**Plan**
- Day 1: shared test client, audio set and timing harness; Pipecat pipeline running.
- Day 2: LiveKit Agents pipeline (STT and TTS wrappers); SP-1 to SP-3 on both.
- Day 3: SP-4 to SP-6; model comparison and listening test; results table into this document.

**Decision rule (set before the spike)**
- A framework that fails any gate is out.
- If both pass: replace the provisional C-1, C-2 and C-5 scores with measured ones and pick the higher weighted total.
- **Measured scoring:** C-1 = 3 if SP-1 and SP-2 are both at Passable, 4 if one reaches the target, 5 if both do. C-2 from the SP-3 overall rate: above 10% = 1, 8–10% = 2, 6.5–8% = 3, 5–6.5% = 4, 5% or less with back-channels stopping at most 1 in 5 = 5. C-5 from SP-4: within one word = 5, sentence-level = 3.
- **Tie-breaker:** if the totals differ by 0.15 or less, the lower SP-3 false-stop rate wins (founder, 2026-12-31).
- If both fail SP-1 or SP-2 with local models: rerun with a cloud STT or TTS (the PRD fallback) before any other move; if still failing, revisit build-our-own with Smart Turn.
- If both fail any other gate: stop and return the numbers to the founder before E01 starts.
- Results tables report sample counts; P95 over 40 samples is close to the second-worst value and is read as indicative.

## Recommendation
**No framework is picked on paper.** LiveKit Agents (3.10) and Pipecat (3.20) are within scoring noise, and 45% of the weight rests on measurements no document can give. Build our own (2.50) stays a fallback, not a contender.

**Decision:** run the 3-day head-to-head spike under the fixed decision rule above, then record the winner in a short decision record and close the runtime framework question (OQ-2) with it.

**What each outcome means**
- **LiveKit Agents wins:** keep the PRD's LiveKit server; E02 bridges OVH through the PoC's Asterisk to LiveKit SIP, with the INV-14 approval steps (LiveKit SIP cannot register, so the OVH bridge question, OQ-1, resolves to "Asterisk bridges"). Write the local STT and TTS wrappers. Plan the 2.0 migration.
- **Pipecat wins:** the LiveKit server becomes optional; the PRD's seam diagram changes (founder or John to update). E02 tries Pipecat's native SIP registration to OVH first, with Asterisk as the fallback bridge; that trial needs the INV-14 approval steps.

**Accepted downsides, whichever wins**
- Three days spent before E01 delivery starts.
- No offline back-channel filter in either framework: false stops depend on VAD tuning and, for Pipecat, on a streaming STT.
- One major-version migration ahead in either framework; RULE-1 caps its cost.

**Revisit this choice when**
- A real-call batch (E02) misses OKR-3 or OKR-4 Passable while the browser spike passed.
- Multiple simultaneous calls come into scope.
- The chosen framework's 2.0 removes a feature we depend on, or its maintenance stalls (no release for 3 months).

**Confirmed by the founder on 2026-12-31.** Next action: Amelia runs the spike (3 days).
