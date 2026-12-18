# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

An Express and TypeScript server that sells scholarly search (arXiv, Crossref and Semantic Scholar, queried live), paper detail with a citation graph, and BibTeX or APA references to AI agents. Each call is paid over x402 in USDC on Solana or Base. Port 4021.

- Homepage: https://nirholas.github.io/x402-research/
- Source: https://github.com/nirholas/x402-research
- Primary language: TypeScript
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/server.ts`: Express app and route wiring (`/search`, `/paper/**`, `/bibliography`, free discovery routes).
- `src/payments.ts`: x402 v2 paywall middleware. Builds the dual-rail 402 challenge, verifies the payment, runs the handler, and settles through `FACILITATOR_URL` only if the handler answered below 400. `src/x402.ts` is the shared protocol layer (headers, CAIP-2 networks, facilitator client) on the official `@x402/*` packages.
- `src/service.ts`: the upstream calls (arXiv, Crossref, Semantic Scholar), merge and de-duplication, paper detail, bibliography formatting.
- `src/schemas.ts`: route schemas sent in the 402 as the x402 v2 Bazaar extension (`extensions.bazaar`).
- `tests/service.test.ts`: unit tests with a stubbed `fetch` (no network).
- `public/`: files served by the app (`index.html`, `openapi.json`, `.well-known/x402`). `docs/` is the GitHub Pages site and is a different set of files.
- `examples/`: bundled paying client (`npm run client`), curl and MCP notes.
- `skill.md`, `openapi.json`, `llms.txt`, `llms-full.txt`: agent-facing descriptions. `llms-full.txt` is the README up to the growth footer.

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| dev server | `npm run dev` |
| build / start | `npm run build`, `npm start` |
| typecheck | `npm run typecheck` |
| tests | `npm test` (Node built-in runner with its built-in type stripping, as in every Node the `engines` field allows) |
| paying client | `PRIVATE_KEY=0x... npm run client` |

Run the commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Facts to keep true

- The paywall settles payment only after the handler answers below 400, so a bad request or an upstream failure is not charged.
- Both rails default to testnets (Base Sepolia, Solana Devnet, which follows `NETWORK`), settled by x402.org; `NETWORK=base` moves both to mainnet, where the facilitator defaults to PayAI. One facilitator settles both rails.
- The three upstreams are live and keyless. `CONTACT_EMAIL` and `S2_API_KEY` are optional.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/x402-research/issues
- Questions and ideas: https://github.com/nirholas/x402-research/discussions
- Security issues: report privately at https://github.com/nirholas/x402-research/security/advisories/new, never in a public issue.
