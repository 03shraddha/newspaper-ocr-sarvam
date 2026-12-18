# AGENTS.md

Chat with Regional News: a React and Express app that reads regional news pages and audio in Indian languages with Sarvam AI, translates them and answers questions about them. Live page: https://samachar-scan.vercel.app

Read [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) first. It holds the setup, the commands, the file map and the deploy steps. The README holds the architecture, the Sarvam AI API table, the tech stack and the language list. The docs hold the rest:

- [docs/performance.md](docs/performance.md): timeouts, retries and caching rules
- [docs/overview.md](docs/overview.md): who the app is for and why it exists
- [docs/design.md](docs/design.md): the visual identity
- [docs/changelog.md](docs/changelog.md): changes by date

## Rules

- Run `npm run test` and `npm run build` before you hand work back. Tests mock fetch and need no key.
- Keep the Sarvam AI key on the server. Never read it in `src/`, never log it, never commit `.env`.
- New API routes return HTTP 200 with an `error` field in the body on failure. The client relies on it.
- The list of extended languages exists in `api/_utils.ts` and in `server/index.ts`. Change both together.
- Routes live in two places: `server/` for local development and `api/` for Vercel. Check both when you change a core route. Not every route has both.
- Do not add analytics or any call that sends an upload anywhere but Sarvam AI.
- `CLAUDE.md` is older than the code. Where it disagrees with CONTRIBUTING, CONTRIBUTING wins.
