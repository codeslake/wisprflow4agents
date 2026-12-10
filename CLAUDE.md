# wisprflow4agents

Claude Code plugin (skills-dir layout: the repo root is the plugin root). The code is a mod in `hooks/`; `skills/` are thin SKILL.md entry points.

- Test: `node --test hooks/*.test.ts` (Node 22.18+ strips the types; no install, no build, no dependencies).
- Mod API reference: `.claude-plugin/types/` (local, gitignored). User docs: `README.md`; measured Wispr behaviour: `RESEARCH.md`, `docs/`.
- Try a change without a Wispr account: start `claude` with `WISPRFLOW4AGENTS_FAKE=<fixture.json>`; it answers MCP calls from the fixture and keeps its state under a `fake:` store prefix.
- Never print the plugin store (`~/.claude/plugins/store/wisprflow4agents_*.json`): it holds the OAuth tokens in plain text. Read single fields with a script.
- The repo is public: no machine, company, person, folder or meeting names in tracked files or commits. Grep the diff before every push.
- Reading notes is gated by design (a session reads only what it watches; `logout` is typed-only). Keep that rule when changing `hooks/register.tsx`.
