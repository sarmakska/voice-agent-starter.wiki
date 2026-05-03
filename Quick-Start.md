# Quick Start

```bash
git clone https://github.com/sarmakska/voice-agent-starter.git
cd voice-agent-starter
pnpm install
cp .env.example .env
```

Set at least:

```
SARMALINK_API_KEY=...
DEEPGRAM_API_KEY=...
CARTESIA_API_KEY=...
```

Run both apps:

```bash
pnpm dev
```

This starts the server on `:3001` and the web client on `:3000`.

Open `http://localhost:3000`, click "Start", grant microphone access, talk.

## Smoke test without provider keys

If you have not configured providers yet, the adapters fall back to stubs and the pipeline runs end-to-end with placeholder transcripts and silent audio. Useful for verifying the WebRTC + state machine layer before paying for API access.

## What you should see

1. Browser status flips IDLE → LISTEN when you start talking
2. Partial transcripts appear as you speak
3. THINK starts when you stop (final transcript)
4. SPEAK plays back the response
5. Interrupting the response cancels it and returns to LISTEN

## If something breaks

| Problem | Fix |
|---|---|
| No microphone permission | Check browser permissions for `localhost:3000` |
| WebSocket fails to connect | Server not running on `:3001`, check `pnpm dev` logs |
| Silence on response | TTS provider key missing; server logs show the failed adapter call |
| LLM never streams | Same as above for `SARMALINK_API_KEY` |
