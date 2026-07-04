# AGENTS.md

StateWeave SDK is the low-level SDK primitive for StateWeave.dev, not a wrapper around AI-engineering frameworks.

- Keep the runtime centered on `GraphFrame -> GraphOps -> StateGraph`.
- Do not expose `messages[]` as a StateWeave primitive.
- CLI/manual inspection should accept one user task input, then show GraphFrame/GraphOps/state transitions clearly; optional graph visualization should stay dependency-free and low-level.
- Provider adapters should be thin HTTP/model primitives.
- Docs use Mintlify in `docs/`; run with `pnpm docs:dev` (uses npx because `pnpm dlx mintlify` currently fails on this VPS with a missing React peer).
- Never read `.env`; it may contain real third-party LLM API keys. Let commands load it without printing it.
- Keep code clean, deliberate, and organized; avoid duplicate helpers, orphan files, and abstraction for its own sake.
- Use minimal comments; prefer clear types and names.
