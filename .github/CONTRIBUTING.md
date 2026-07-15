# Contributing to Torch

We build with **agentic AI** (Claude Code, Codex) on top of human review. These conventions keep every Torch repository consistent.

## Source of truth

The **`torch-ecosystem`** repo holds the architecture, per-product specs, and engineering standards. When in doubt, that repo wins. Every product repo also ships a `CLAUDE.md` and `AGENTS.md` pointing to it.

## Workflow

1. Pick or open an issue (use the **Agent task** template when handing work to an AI agent).
2. Branch from `main`: `feat/<issue>-short-slug` (or `fix/`, `docs/`, `chore/`).
3. TDD: write the failing test first, then the implementation.
4. Open a PR using the template; link the issue. Use **Conventional Commits** in the title.
5. CODEOWNERS review (Matias for platform/technical, Finn for commerce) — required before squash-merge.

## Non-negotiables

- TypeScript everywhere; many small focused files; immutability by default; explicit error handling.
- Never hardcode secrets. Read shared services (identity, knowledge base, assets, billing, review) via the `@torch` SDK.
- Every product exposes a versioned `/api/v1` + MCP server. Cross-product comms: events (async) or REST/MCP/SDK (sync).
- English only, in code and docs.
