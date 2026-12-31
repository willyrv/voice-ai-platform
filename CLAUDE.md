# voice-ai-platform: session handoff (last updated 2026-12-31)

## What this is
A configurable, self-hostable Voice AI platform (inspired by Retell AI): an AI telephone receptionist that
answers in French, handles interruptions, books appointments and leaves an auditable call record.
Local models first, cloud providers optional. Stakes: pitch material for investors and pilot customers.

- Vision and MVP description: `docs/voice_ai_platform_project.md` (Part I vision, Part II MVP).
- **Read first: the PRD** `_bmad-output/prd-voice-platform-mvp/prd-voice-platform-mvp.md` (final, 2026-12-31).
  It holds the OKRs, the invariants (INV-1..15), scope, shared nouns, epics E01..E06 and open questions OQ-1..7.
  Builders treat its invariants as binding.

## Decisions already made (in the PRD)
- Objective: "a pilot customer saying yes". First pilots: small low-regulation French businesses (lawyers possible).
- Phone: keep the existing OVH SIP line (one call at a time). Multiple simultaneous calls are for later.
- Business tool: self-hosted Cal.com. Providers: local first (RTX 4090), cloud as an option per agent.
- Later, not MVP: multiple calls, SMS/reminders, a second language, a second calendar, multi-tenant, billing.
- First epic: **E01 Voice engine in the browser** (local French streaming STT/LLM/TTS with barge-in).

## Runtime framework evaluation (final, 2026-12-31)
`_bmad-output/tech-evaluation-runtime-framework/tech-evaluation-runtime-framework.md`: no framework picked on
paper (LiveKit Agents 3.10, Pipecat 3.20, build our own 2.50). A 3-day head-to-head spike decides, with gates
SP-1..6 and a decision rule fixed in advance (tie within 0.15 → lower false-stop rate wins).
- **RULE-1 (binding):** workflow engine (rule-detected yes, parsers, read-back), booking tool and call-record
  writer stay framework-free behind a small interface.
- LiveKit SIP cannot REGISTER: with LiveKit, the PoC's Asterisk stays as the OVH bridge (OQ-1).
- The PoC's "0.41 s" starts after 0.8 s of trailing silence; from the caller's last word it is about 1.5 s.
  Measure latency from the caller's last voiced frame.

## Next step
1. Amelia (`bmad-agent-dev`): run the 3-day E01 spike in `spikes/e01-runtime/` exactly as the evaluation's
   "Spike and verification" section says (browser only, synthetic French audio, both frameworks; also OQ-3 models).
2. Winston: decision record from the spike results closing OQ-2; then the architecture spine (incl. OQ-1),
   a `bmad-review`, set an initiative via `bmad`, then Sofia slices E01.
3. In parallel, John (`bmad-agent-pm`): update the PRD's OKR-3 baseline (about 1.5 s); the seam diagram only if
   Pipecat wins (LiveKit server becomes optional).

## Reference: the working PoC
`../voice-SIP/ovh-local-german-voicebot/` answers real calls on the OVH line today (Asterisk + AudioSocket +
faster-whisper + Ollama qwen3:8b + Piper; German/English; 0.32–0.55 s end of speech → first audio; half-duplex).
Reuse its lessons, not its code by default: `STATUS.md`, `ARCHITECTURE.md`, its decision records, and
`../voice-SIP/CLAUDE.md` ("Design decisions that must not regress"). Its Asterisk install currently holds the OVH
line (stage `off`); `sudo telephony/scripts/rollback.sh` there gives the line back.

## Hard rules (carried over; they also appear as PRD invariants)
- Never ask for, display or log SIP passwords, API keys or other secrets in chat. Never read or print
  `.secrets.env` files or `/etc/asterisk/pjsip.ovh-secret.conf`. Never invent OVH hostnames.
- Never touch /etc/asterisk, the firewall, networking or the live line without all four: inspect the current
  state; make a dated backup; show a diff; get explicit approval (INV-14). Sudo that needs a password is run by
  the user in their own terminal (suggest `! sudo …`); never suggest `sudo -S`.
- Do not claim telephony works until a real inbound call has been tested (INV-13).
- Synthetic test data only until the pilot legal baseline (OQ-6) is settled. Recording off by default (INV-8).
- A booking is confirmed only by a rule-detected caller "yes" and a successful Cal.com result; the LLM never
  confirms alone (INV-2, INV-4, INV-15). Phone numbers and dates come from deterministic parsers (INV-5).

## Environment
- Ubuntu, RTX 4090 (24 GB), RAM is tight. Ollama runs in Docker, published on 0.0.0.0:11434 (pre-existing;
  rebinding to 127.0.0.1 is the user's decision). Python via uv.
- BMad is installed locally in `.claude/skills/` and `_bmad/` (git-ignored; reinstall from `skills-lock.json`
  on another machine via the `bmad` skill). BMad outputs go to `_bmad-output/`.
- Git: branch `main`, remote `git@github.com:willyrv/voice-ai-platform.git`. Commit and push only when the user asks.
