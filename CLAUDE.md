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

## Next step
Winston (`bmad-agent-architect`): tech evaluation of the runtime framework (LiveKit Agents vs Pipecat, OQ-2),
backed by an E01 spike (Amelia) that measures latency, interruption stop and false stops against the PRD
targets, and picks local French models (OQ-3). Then the architecture spine (including OQ-1: can LiveKit SIP
register to the OVH line, or does the PoC's Asterisk bridge it), a `bmad-review`, then Sofia slices E01.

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
