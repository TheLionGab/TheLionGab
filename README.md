# Gabriel

Software engineer from Mato Grosso, Brazil. I build TypeScript/Node
backends, React Native (Expo) apps, and AI features with Supabase/Postgres,
and I use coding agents (Claude Code, Codex) daily, with tests, CI, and
review gates around them.

## Public work

- [agent-merge-guard](https://github.com/TheLionGab/agent-merge-guard):
  pure decision gates for multi-agent workflows. The agent only reads; a
  deterministic function decides the merge (path allowlist, single SHA,
  CI), and untrusted text is marked as data. 21 tests, checked by mutation.
- [deterministic-answer-grader](https://github.com/TheLionGab/deterministic-answer-grader):
  offline, deterministic grader for LLM chat answers (Deno/TypeScript).
  Fixed questions, hard safety failures, reproducible score: 18 of 19
  (0.947) from a production run, with the failing case explained.
- [whatsapp-gateway-express](https://github.com/TheLionGab/whatsapp-gateway-express):
  Node 22 + TypeScript strict service for the WhatsApp Business Cloud API.
  Zod contracts, signature-checked webhook, authenticated send, dry-run
  mode, Vitest + Supertest, CI.
- [whatsapp-gateway-nestjs](https://github.com/TheLionGab/whatsapp-gateway-nestjs):
  the same service ported to NestJS: module, controllers, provider with an
  injectable `fetch`, guards, Zod pipe, exception filter. 23 tests, and
  `npm audit` runs as a CI gate. A port of the Express project above, not a new product.

## What I work on (private repositories)

Most of my code lives in private repositories for clients and my own
products, so it is not listed here. I am happy to walk through it.

- Pulso do Campo, a farming app with production RAG over an agronomic
  corpus. Retrieval uses curated metadata plus reranking, and the final
  answers are scored by a fixed 19-question evaluation: 18 of 19 passed
  (0.947), with zero dose, product or brand violations, on the first
  production run (15 Oct 2026).
- A multi-agent workflow that finds problems, has a skeptic try to refute
  each finding, ranks them, and opens PRs. Security review rounds on it
  found and closed real issues (for example a race between reading CI
  status and the commit SHA).
- An issue-to-PR pipeline: an issue I open is implemented by a coding
  agent in an isolated worktree; the PR stays a draft until the repo's
  own checks pass. A separate read-only reviewer then judges the diff at
  a fixed commit, and only with green CI and its approval can the PR be
  merged, pinned to that commit. PRs that touch files in sensitive paths
  (database, auth, payments, CI, agent rules) are held back from the
  automatic merge and wait for a session with me.

## How the public repos are kept

Every repo runs CI on each PR with a read-only token, actions pinned by
commit SHA, a 10-minute timeout, and Dependabot. The main branch only
changes through a pull request with green CI.

## Stack

TypeScript, Node.js, Express, Zod, Vitest, React Native/Expo,
Supabase/Postgres (RLS, pgvector), GitHub Actions.
