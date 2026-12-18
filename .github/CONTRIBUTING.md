# Contributing

The [README](../README.md) says what the app does for a reader. This page says how to run it, change it and ship it. The README holds the [full data flow](../README.md#how-it-works-full-architecture) and the [table of every Sarvam AI API the app calls](../README.md#all-sarvam-ai-apis-used).

## Set up

You need:

- Node.js 18+
- A [Sarvam AI](https://dashboard.sarvam.ai) API key (free credits on signup)

Clone and install:

```bash
git clone https://github.com/03shraddha/newspaper-ocr-sarvam
cd newspaper-ocr-sarvam
npm install
```

Create a `.env` file in the project root:

```env
SARVAM_API_KEY=your_key_here
DEMO_MODE=false
PORT=3001
```

The `.env` file is in `.gitignore`. Never commit it.

## Commands

```bash
npm run dev          # Starts Vite (port 5173) + Express (port 3001) concurrently
npm run dev:client   # Frontend only
npm run dev:server   # Backend only (tsx watch, auto-reload)
npm run build        # TypeScript compile + Vite production build
npm run test         # 88 unit + server tests (no network, fetch fully mocked)
```

Two more scripts exist in `package.json`:

| Script | What it does |
|---|---|
| `npm run test:e2e` | Runs `tests/e2e.test.ts` against the real Sarvam AI APIs. It needs `SARVAM_API_KEY` in `.env` and skips itself without one. |
| `npm run test:all` | Runs every test file, the end-to-end file included |

## Demo mode

Set `DEMO_MODE=true` in `.env` to use mock responses without hitting any Sarvam API. Useful for frontend iteration without spending API credits.

Check before you rely on it: `DEMO_MODE` appears only in the README and in CLAUDE.md. No file under `server/`, `api/` or `src/` reads it at this commit.

## How the pieces fit

The browser sends every Sarvam AI request through this repository's own server. The server holds the key and calls Sarvam AI. In development, Vite proxies `/api` and `/ws` to the Express server on port 3001. On Vercel, the files in `api/` run as serverless functions and the build is a static frontend.

| Part | Where | Job |
|---|---|---|
| Pipeline | `src/App.tsx` | Runs the processing stages for one upload |
| Screens | `src/components/` | Upload, language pickers, progress, headlines, topics, chat, live voice |
| API hooks | `src/hooks/` | One hook per Sarvam AI feature: language detection, transliteration, speech out, speech in, streaming speech, document translation |
| Client services | `src/services/` | API client, long audio upload, headline parser, PDF previews |
| Shared data | `src/lib/` | Types, the language list, topic labels |
| Local server | `server/index.ts`, `server/routes/`, `server/services/` | Express routes, the streaming speech proxy, topic classifier and headline ranker |
| Vercel functions | `api/` | Serverless versions of the core routes: vision, document intelligence and its status, translate, chat, headline extraction, topic classification, speech to text, health |
| Tests | `tests/` | Unit tests, server tests with fetch mocked, and end-to-end tests against the real APIs |

## Project structure

```
newspaper-ocr/
│
├── server/
│   ├── index.ts                     # Express server — existing core routes
│   ├── routes/                      # New Sarvam API route modules
│   │   ├── languageDetect.ts        # POST /api/detect-language   (text-lid)
│   │   ├── transliterate.ts         # POST /api/transliterate-text
│   │   ├── tts.ts                   # POST /api/tts               (bulbul:v3)
│   │   ├── stt.ts                   # POST /api/stt               (saaras:v3 REST)
│   │   ├── sttStream.ts             # WS   /ws/stt                (saaras:v3 stream proxy)
│   │   ├── sttBatch.ts              # POST /api/stt-batch[-status](saaras:v3 batch)
│   │   └── docTranslate.ts          # POST /api/doc-translate     (translatepdf)
│   └── services/
│       ├── topicClassifier.ts       # Keyword-based 8-topic classification
│       └── ranker.ts                # Headline importance scoring
│
├── src/
│   ├── App.tsx                      # Pipeline orchestrator — all 6 processing stages
│   ├── components/
│   │   ├── ChatInterface.tsx        # Q&A chat, mic button, live voice panel trigger, TTS
│   │   ├── LiveVoicePanel.tsx       # Floating streaming STT overlay
│   │   ├── HeadlineCard.tsx         # Headline + TTS button + Aa/अ transliteration toggle
│   │   ├── HeadlineList.tsx         # Headline list + topic filter chips + PDF download
│   │   ├── FileUpload.tsx           # Drag-and-drop: PDF / Image / Audio (MP3, WAV)
│   │   ├── LanguageSelector.tsx     # Source (auto-detect + badge) + target pickers
│   │   ├── TopicCards.tsx           # 8 topic cards with grouped headline summaries
│   │   ├── ProgressSteps.tsx        # 6-stage visual pipeline progress bar
│   │   ├── ImagePreview.tsx         # PDF page thumbnails
│   │   ├── DarkModeToggle.tsx       # Light / dark theme
│   │   └── SuccessAnimation.tsx     # Completion animation
│   ├── hooks/                       # React hooks — one per new Sarvam API
│   │   ├── useLanguageDetect.ts     # Fires LID in parallel, never blocks pipeline
│   │   ├── useTransliterate.ts      # In-memory cache, 8s timeout, graceful passthrough
│   │   ├── useTTS.ts                # Blob URL playback, toggle-to-stop, speakingId state
│   │   ├── useTTSChat.ts            # Chat TTS with auto-speak toggle
│   │   ├── useSTT.ts                # MediaRecorder → REST transcription
│   │   ├── useSTTStream.ts          # AudioContext PCM → WebSocket proxy → live transcript
│   │   └── useDocTranslate.ts       # PDF translation with progress updates
│   ├── services/
│   │   ├── api.ts                   # Frontend API client — all core endpoints
│   │   ├── audioApi.ts              # Batch STT upload + polling (same pattern as PDF OCR)
│   │   ├── headlineParser.ts        # Regex Markdown → headlines (Tier 1)
│   │   └── pdfToImages.ts           # PDF → image blobs via pdfjs-dist (preview only)
│   └── lib/
│       ├── types.ts                 # TypeScript interfaces
│       ├── languages.ts             # 23 languages with native names + scripts
│       └── topics.ts                # Topic metadata, grouping, summary builders
│
├── tests/
│   ├── unit.test.ts                 # headlineParser + topicClassifier (pure logic)
│   └── server.test.ts               # All 12 API route groups, 80 tests, fetch mocked
│
└── vite.config.ts                   # Vite + Tailwind + proxy (/api → :3001, /ws → :3001)
```

## Tech stack

The [README](../README.md#tech-stack) lists the tech stack.

## Deploy

The app deploys to Vercel. `vercel.json` sets the build command to `vite build`, the output folder to `dist`, a 60 second limit on the vision, document intelligence, translate, chat and speech to text functions, and routes every other path to `index.html`. The live page is https://samachar-scan.vercel.app. Set `SARVAM_API_KEY` in the Vercel project settings.

## Order of work

1. Change the code.
2. Run `npm run test` and `npm run build`.
3. Run `npm run dev` and try the change in the browser at `http://localhost:5173`.
4. Update the docs pages the change touches.

## License

MIT
