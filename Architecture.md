# Architecture

```mermaid
sequenceDiagram
  participant U as User browser
  participant SFU as mediasoup SFU
  participant V as VAD
  participant S as Streaming STT
  participant L as Streaming LLM
  participant T as Streaming TTS

  U->>SFU: WebRTC audio (16kHz mono)
  SFU->>V: PCM frames
  V->>V: detect voice activity
  V->>S: forward when speech
  S-->>L: partial transcripts
  L-->>T: tokens (after first 30 chars)
  T-->>SFU: PCM audio chunks
  SFU-->>U: audio playback
  Note over U,SFU: total latency P50 ~600ms
```

## State machine

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> LISTEN: voice detected
  LISTEN --> THINK: final transcript
  THINK --> SPEAK: 30 chars of LLM output
  SPEAK --> IDLE: TTS complete
  LISTEN --> IDLE: silence timeout
  THINK --> LISTEN: barge-in (cancel LLM)
  SPEAK --> LISTEN: barge-in (cancel TTS + LLM)
```

## Components

| File | Responsibility |
|---|---|
| `apps/server/src/index.ts` | Fastify server with WebSocket endpoint |
| `apps/server/src/pipeline/orchestrator.ts` | Duplex state machine, barge-in handling |
| `apps/server/src/pipeline/vad.ts` | RMS-threshold voice activity detection |
| `apps/server/src/adapters/stt/*.ts` | Streaming STT adapters (Deepgram, Whisper) |
| `apps/server/src/adapters/llm/*.ts` | Streaming LLM adapters (SarmaLink-AI, OpenAI) |
| `apps/server/src/adapters/tts/*.ts` | Chunked TTS adapters (Cartesia, ElevenLabs) |
| `apps/web/app/page.tsx` | Browser client with WebRTC capture |

## Why each piece

**mediasoup** rather than raw WebRTC because handling SFU concerns (NACKs, FEC, simulcast) is painful and mediasoup is battle-tested.

**Pluggable adapters** because every team disagrees on which STT/TTS provider is best. The orchestrator does not care which one you pick.

**Barge-in via AbortController** rather than queue cancellation because abort signals propagate cleanly through `fetch` streams and `for await` loops.

**SarmaLink-AI as default LLM** because its `fast` mode is consistently sub-300ms time-to-first-token, which is the bottleneck for voice perception.
