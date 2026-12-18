# Performance design

How the app keeps the screen responsive. The [README](../README.md) has the overview.

Every Sarvam API call in this app follows the same contract: **the UI is never blocked waiting for a network response**.

| Technique | Where used |
|-----------|-----------|
| Fire-and-forget parallel call | Language ID runs alongside OCR, not after it |
| Progressive state updates | Each translated headline pushed to UI as soon as its Promise resolves |
| Batch concurrency (4 at a time) | Headline translation: 4 parallel requests, not sequential |
| Optimistic UI state | TTS `speakingId` set before fetch starts: button reacts instantly |
| Blob URL audio playback | TTS audio decoded in memory, no disk write, URL revoked after `ended` |
| In-memory cache | Transliteration results cached per `${lang}:${text}`: no repeat API calls |
| AbortController timeouts | Every API call: LID 10s, Transliterate 8s, TTS 15s, STT 25s, Doc Translate 120s |
| Never-500 contract | All new routes return HTTP 200 with `{ error }` in body: client never crashes |
| Retry on transient errors | 2 retries with backoff on 502/503/504 for every Sarvam API call |
| Streaming WebSocket audio | STT streaming sends 256ms PCM chunks (4096 samples at 16kHz): low latency |
