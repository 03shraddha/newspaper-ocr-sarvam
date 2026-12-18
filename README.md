<h1 align="center">📰 Chat with Regional News</h1>

<p align="center"><b>Turns regional news in any Indian language into text you can read, translate and question.</b></p>

<p align="center"><img src="assets/readme/hero.png" alt="The live page before any upload: three ways to bring news in, a source and target language, and a scan button" width="900"></p>

<p align="center"><b><a href="https://samachar-scan.vercel.app">Open the live page</a></b></p>

<p align="center"><a href="https://github.com/03shraddha/newspaper-ocr-sarvam"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/newspaper-ocr-sarvam?logo=github&label=stars"></a> <a href="https://samachar-scan.vercel.app"><img alt="Live page status" src="https://img.shields.io/website?url=https%3A%2F%2Fsamachar-scan.vercel.app&label=live&logo=vercel"></a> <a href="https://www.sarvam.ai"><img alt="works with Sarvam AI" src="https://img.shields.io/badge/works_with-Sarvam_AI-1e1b4b"></a></p>

## Features

An AI-powered news intelligence system for India's 22 official languages.

<p align="center">🔎<br><b>Every word read</b><br>extracts every word from a news page and identifies the headlines</p>

<p align="center">🌐<br><b>Your language</b><br>auto-detects the source language and translates to your chosen language</p>

<p align="center">🏷️<br><b>Sorted by topic</b><br>classifies stories by topic</p>

<p align="center">💬<br><b>Ask the page</b><br>have a full conversation with the content</p>

<p align="center">🔊<br><b>Headlines aloud</b><br>hear headlines read aloud</p>

<p align="center">🎤<br><b>Speak your questions</b><br>speak your questions instead of typing them</p>

<p align="center">📻<br><b>Audio too</b><br>turns a radio or podcast recording into text</p>

## How It Works: Full Architecture

The system uses **every Sarvam AI API** across three layers: ingestion, processing, and interaction. Here is the complete data flow.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                  INPUT                                        │
├───────────────────┬──────────────────┬─────────────────┬─────────────────────┤
│   PDF / Image     │   Long Audio     │  Short Mic Clip │     Live Mic        │
│                   │   (up to 60 min) │  (up to 30s)    │                     │
│ Sarvam Vision /   │  STT Batch API   │  STT REST API   │  STT WebSocket      │
│ Doc Intelligence  │  saaras:v3       │  saaras:v3      │  saaras:v3          │
│ sarvam-vision 3B  │  async: create   │  POST audio →   │  PCM 16kHz chunks   │
│ sync POST or      │  → upload →      │  transcript     │  → base64 JSON      │
│ async job → ZIP   │  start → poll    │                 │  → live text        │
│ → markdown        │  → transcript    │                 │                     │
└─────────┬─────────┴────────┬─────────┴────────┬────────┴──────────┬──────────┘
          │                  │                  │                   │
          └──────────────────┴──────────────────┘                   │
                             │                                       │
                             ▼                              fills chat input
                       ┌───────────┐                        from transcript
                       │ Raw Text  │
                       └─────┬─────┘
                             │
┌────────────────────────────▼────────────────────────────────────────────────┐
│                            PROCESSING                                         │
│                                                                               │
│  1. Detect language    text-lid API — runs in parallel, never blocks OCR     │
│                                                                               │
│  2. Extract headlines  regex on #/## markdown headings (< 1ms, zero cost)   │
│                        → if fewer than 2 found: sarvam-30b AI fallback       │
│                                                                               │
│  3. Classify topics    keyword scoring → 8 buckets                           │
│                        Politics · Economy · Farmers · Sports · Health…       │
│                                                                               │
│  4. Translate          mayura:v1 for 11 core langs                           │
│                        sarvam-translate:v1 for all 22 langs                  │
│                        4 concurrent requests · each result streams to UI     │
│                                                                               │
│  5. Build chat context full OCR text (≤10k chars) + topic index injected    │
│                        into sarvam-105b system prompt · last 10 turns kept  │
└────────────────────────────┬────────────────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────────────────┐
│                             OUTPUT                                             │
├──────────────────────┬──────────────────────┬───────────────────────────────┤
│    Headlines Tab     │     Topics Tab        │          Chat Tab             │
│                      │                       │                               │
│  Translated          │  8 category cards     │  Q&A over full OCR text      │
│  headlines with      │  with story counts    │  sarvam-105b · 128k context  │
│  topic badges        │  and summaries        │  responds in target language  │
│                      │                       │                               │
│  🔊 TTS button       │  Download Tab         │  🎤 Mic button → STT REST    │
│  bulbul:v3 · 11 langs│  Doc Translate API    │  ⚡ Live voice → STT Stream  │
│  en-IN fallback      │  → full translated    │  🔊 Speaker on each response │
│                      │  PDF streamed to      │  auto-speak toggle           │
│  Aa/अ Transliterate  │  browser              │                               │
│  native → Roman      │                       │                               │
│  in-memory cache     │                       │                               │
└──────────────────────┴──────────────────────┴───────────────────────────────┘
```

## All Sarvam AI APIs Used

| API | Endpoint | Model | Used For |
|-----|----------|-------|----------|
| Document Intelligence | `POST /doc-digitization/job/v1` | sarvam-vision 3B VLM | Async PDF OCR: async job, ZIP output |
| Vision | `POST /vision` | sarvam-vision 3B VLM | Single-image OCR, `extract_as_markdown` |
| Language Identification | `POST /text-lid` | None | Auto-detect source language from OCR text |
| Chat Completions | `POST /v1/chat/completions` | sarvam-30b | Headline extraction fallback (fast, cheap) |
| Chat Completions | `POST /v1/chat/completions` | sarvam-105b | Conversational Q&A over news content |
| Translate | `POST /translate` | mayura:v1 | Translation for 11 core Indian languages |
| Translate | `POST /translate` | sarvam-translate:v1 | Translation for all 22 Indian languages |
| Transliterate | `POST /transliterate` | None | Native script → Roman toggle on headlines |
| Text-to-Speech | `POST /text-to-speech` | bulbul:v3 | Read headlines and chat responses aloud |
| Speech-to-Text (REST) | `POST /speech-to-text` | saaras:v3 | Mic button → transcript in chat input |
| Speech-to-Text (WebSocket) | `WSS /speech-to-text/ws` | saaras:v3 | Live streaming transcription panel |
| Speech-to-Text (Batch) | `POST /speech-to-text/job/v1` | saaras:v3 | Long audio upload (podcasts, radio, up to 60 min) |
| Doc Translate | `POST /parse/translatepdf` | None | Download full translated PDF of the uploaded content |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Tailwind CSS v4 |
| Backend | Express 5, TypeScript |
| Dev tooling | Vite 7, tsx watch, concurrently |
| PDF rendering | pdfjs-dist (client-side, preview only) |
| WebSocket | ws (server-side proxy for streaming STT) |
| AI models | All Sarvam AI APIs (see table above) |
| Tests | Vitest + Supertest: 88 tests, fetch fully mocked |
| Deployment | Vercel (serverless `/api` routes + static frontend) |

## Supported Languages

All 22 languages in the Eighth Schedule of the Indian Constitution, plus English:

| Language | Script | Code | Language | Script | Code |
|----------|--------|------|----------|--------|------|
| Hindi | देवनागरी | `hi-IN` | Assamese | অসমীয়া | `as-IN` |
| Bengali | বাংলা | `bn-IN` | Urdu | اردو | `ur-IN` |
| Tamil | தமிழ் | `ta-IN` | Sanskrit | संस्कृतम् | `sa-IN` |
| Telugu | తెలుగు | `te-IN` | Nepali | नेपाली | `ne-IN` |
| Marathi | मराठी | `mr-IN` | Dogri | डोगरी | `doi-IN` |
| Gujarati | ગુજરાતી | `gu-IN` | Bodo | बड़ो | `brx-IN` |
| Kannada | ಕನ್ನಡ | `kn-IN` | Konkani | कोंकणी | `kok-IN` |
| Malayalam | മലയാളം | `ml-IN` | Maithili | मैथिली | `mai-IN` |
| Punjabi | ਪੰਜਾਬੀ | `pa-IN` | Sindhi | سنڌي | `sd-IN` |
| Odia | ଓଡ଼ିଆ | `od-IN` | Kashmiri | कॉशुर | `ks-IN` |
| English | Latin | `en-IN` | Manipuri | মণিপুরী | `mni-IN` |
| | | | Santali | ᱥᱟᱱᱛᱟᱲᱤ | `sat-IN` |

> **TTS and Transliteration** support 11 of the above languages. Unsupported languages fall back to English for TTS, and pass text through unchanged for transliteration.

## Fit

Use it when:

- You track news across Indian language regions, as a researcher, journalist, policy maker or NGO.
- You follow hometown regional press from far away, or teach media literacy across language barriers.
- You are a developer who wants to see India-native AI APIs end to end.

Look elsewhere when:

- You need spoken headlines in all 22 languages: speech covers 11, and the rest fall back to English.
- You need answers about a long document: chat reads the first 10,000 characters of the page text.
- You need your pages to stay out of third-party services: every upload goes to Sarvam AI.

The live page needs no install. A copy of your own needs a [Sarvam AI](https://dashboard.sarvam.ai) key, and without it nothing is read, translated or answered: [CONTRIBUTING](.github/CONTRIBUTING.md) has the steps.

## How it compares

| | [03shraddha/newspaper-ocr-sarvam](https://github.com/03shraddha/newspaper-ocr-sarvam) | [sathiya-22/sarvam-doc-intelligence](https://github.com/sathiya-22/sarvam-doc-intelligence) | [arhambrrr/notes-OCR-Sarvam-vision](https://github.com/arhambrrr/notes-OCR-Sarvam-vision) |
|---|---|---|---|
| Scanned pages | ✅ | ✅ | ✅ |
| Audio input | ✅ | ❌ | ❌ |
| Translation | ✅ | ✅ | ✅ |
| Chat | ✅ | ❌ | ❌ |
| Spoken output | ✅ | ❌ | ❌ |
| Ships as | Web app | Script | Web app |

## Security and limits

One credential: a Sarvam AI API key. It stays on the server and reaches Sarvam AI in a request header only. Your uploads go to Sarvam AI to be read, translated and spoken, and to no other service. The page saves your light or dark choice in your browser.

- ❌ sends telemetry
- ❌ sends the key to your browser
- ❌ saves your uploads
