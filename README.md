# Sieve

> Ajanın bağlam penceresini koruyan yerel eklenti. Komut çıktısı diske gider, ajan sadece ihtiyacı olanı görür.

A local plugin for coding agents. When an agent runs a command, reads a big file or fetches a page, Sieve runs that work in a local sandbox, keeps the full output in a SQLite index on your machine, and hands the agent only the slice it asks for.

Everything is local. One `context.db` per project under `~/.context-mode`. No telemetry, no hosted service, no account. It works offline after install.

## Why

Every tool call lands in the context window, and the context window is the limit on how long and how well an agent can work. Sieve moves the bulk of that output out of the window and keeps it searchable:

- **Sandboxed execution** — commands run locally and their output is indexed instead of dumped.
- **FTS5 search** — the agent queries the index instead of re-reading whole outputs.
- **Session continuity** — after compaction, the agent gets a compact summary block to resume from, not a 400 KB transcript.
- **Code Mode** — the agent writes a short script and only what the script prints reaches the context.
- **Zero telemetry** — usage data stays on the machine. See the security section of the docs for every network call.
- **Works offline** — runs on local SQLite and your own runtimes.

## Install

The plugin ships a manifest for each supported agent (`.claude-plugin/`, `.codex-plugin/`, `gemini-extension.json`, `qwen-extension.json`). Pick the one matching your agent and install it from this repo, or follow [install.md](install.md) for the per-agent steps.

Hooks run local processes next to your agent. Some agents re-ask for hook trust after an update — approve the trust prompt.

## Dev

```bash
npm install
npm run typecheck
npm run build:release      # bundle to release-out/
npm run gate               # static checks
npm run e2e
```

## Repository layout

| Path | Contents |
| --- | --- |
| `hooks/` | Agent hooks that intercept tool output |
| `plugins/` | Per-agent plugin manifests |
| `skills/` | Bundled skills |
| `src/` | Sandbox, index, search and session continuity |
| `build/` | Bundlers and release packaging |
| `bench/` | Benchmark harness and recorded evidence |
| `e2e/` | End-to-end cases |
| `tests/` | Unit tests and fixtures |

## License

MIT © 2026 TheDarkGuardian. See [LICENSE](LICENSE).
