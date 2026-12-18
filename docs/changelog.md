# Changelog

The project has no tagged releases. This page lists the changes by date, read from the git history. The [README](../README.md) has the overview.

## 2026-05

- 22 May: fixed voice input on Vercel.
- 21 May: added the missing serverless function for microphone transcription.
- 17 May: audited the code, removed dead code, merged the speech output hooks, fixed dependencies and added tests.
- 15 May: added the "Who this is for" section to the README.
- 14 May: fixed the three audio input paths, renamed the app from "newspaper" to "news", added microphone recording, the three-option upload screen and model names in the progress steps, and rewrote the README with the architecture diagram.
- 14 May: connected every Sarvam AI API: speech to text, text to speech, transliteration, language identification, streaming, batch and document translation.
- 13 May: replaced the deprecated sarvam-m model with sarvam-105b, added tests and speed fixes, and removed `.env.example`.

## 2026-04

- 8 April: added an interview reference to the README, later reformatted.

## 2026-02

- 15 February: renamed the app from Samachar Scan to Chat with a Regional Newspaper, and raised the timeouts for PDF processing.
- 8 February: first commit as Samachar Scan, a news intelligence app for 22 Indian languages. Split document intelligence into two endpoints for serverless hosting, fixed the PDF upload to the Azure presigned URL, stripped base64 images from the markdown output and cut the chat context to 10,000 characters.
