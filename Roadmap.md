# Roadmap

## Shipped (1.0.0)

- [x] WebRTC capture via mediasoup SFU
- [x] RMS-threshold VAD
- [x] Streaming STT, LLM, TTS pipeline
- [x] Pluggable adapters per layer (Deepgram, Whisper, SarmaLink, OpenAI, Cartesia, ElevenLabs)
- [x] Barge-in handling via AbortController
- [x] Conversation history retained across turns
- [x] Next.js web client

## Planned

- [ ] Production VAD (silero-vad-onnx)
- [ ] Multi-language hot swap mid-call
- [ ] Tool calling: LLM emits structured calls, server executes, returns result for next turn
- [ ] Native iOS / Android client
- [ ] Latency dashboards per adapter
- [ ] WebRTC with SFU clustering for multi-region

## Won't ship

- Voice cloning marketplace (use the TTS provider directly)
- Hosted SaaS layer (this is open source infrastructure)
- LiveKit replacement (this works alongside LiveKit, not against it)

## Contribute

Pick from "Planned", open an issue, fork, branch, push, PR. Keep changes small.

I will not merge:

- Framework swaps (Fastify and Next.js stay)
- Sync handlers (everything is async/streaming)
- Adapters for paid-only providers without a free tier path

Releases: see [GitHub Releases](https://github.com/sarmakska/voice-agent-starter/releases).
