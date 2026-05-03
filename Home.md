# voice-agent-starter

Real-time voice agent loop. Sub-second round trip. STT, LLM, and TTS all swappable.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

A working starter for production voice agents. Browser captures audio over WebRTC. Server runs a duplex pipeline with VAD. Partial transcripts feed a streaming LLM. TTS audio chunks back to the browser as they are generated. Interruptions cancel TTS and rewind LLM context cleanly.

Pluggable adapters for major STT, TTS, and LLM providers. Defaults to SarmaLink-AI for the LLM layer. Swap any layer without touching the rest.

## Who this is for

- SaaS teams adding voice to their product who do not want to build a WebRTC stack from scratch.
- Engineers who need barge-in handling that actually works.
- Teams who need to A/B test STT or TTS providers without rewriting the pipeline.

## Latency budget

| Stage | P50 target |
|---|---|
| Mic to VAD | 30ms |
| STT first partial | 250ms |
| LLM first token | 200ms |
| TTS first audio chunk | 200ms |
| **Total user-perceived** | **~600ms** |

## Default adapter stack

| Layer | Default | Alternatives |
|---|---|---|
| STT | Deepgram Aura streaming | Whisper |
| LLM | SarmaLink-AI fast mode | OpenAI |
| TTS | Cartesia Sonic streaming | ElevenLabs |

## Stack

Node 22, TypeScript 5.6, pnpm workspace, Fastify 5, mediasoup SFU, Next.js 15 web client.

---

## Wiki pages

- [Architecture](Architecture) — pipeline sequence diagram, state machine, component table, design rationale
- [Quick-Start](Quick-Start) — install, env vars, first call in browser, troubleshooting
- [Roadmap](Roadmap) — what is shipped and what is next

## Repository

[github.com/sarmakska/voice-agent-starter](https://github.com/sarmakska/voice-agent-starter)
