# Client layout and scope

These are baseline conventions, not a universal precedence table or a requirement to create every file. Verify actual client/version support before recommending changes. Paths below are relative to the repository unless explicitly marked otherwise.

| Client | Conventional path | Purpose |
|---|---|---|
| General agents | `AGENTS.md` | Repository guidance where supported |
| General agents | `<directory>/AGENTS.md` | Local guidance where hierarchical discovery is supported |
| GitHub Copilot | `.github/copilot-instructions.md` | Repository-wide instructions |
| GitHub Copilot | `.github/instructions/*.instructions.md` | Path-specific guidance using `applyTo` |
| GitHub Copilot | `.github/skills/<name>/SKILL.md` | Task-specific skills |
| Claude Code | `CLAUDE.md` or `.claude/CLAUDE.md` | Project guidance |
| Claude Code | `.claude/rules/*.md` | Modular rules, optionally scoped using `paths` |
| Claude Code | `.claude/skills/<name>/SKILL.md` | Task-specific skills |
| Codex | `AGENTS.md`, `AGENTS.override.md` | Hierarchical guidance; override takes precedence at its directory level |
| Codex | `.agents/skills/<name>/SKILL.md` | Task-specific skills |

## AGENTS.md
Root guidance should describe verified build/test/lint commands, repository-wide invariants, architecture boundaries and working conventions. Keep it concise. Do not invent commands or copy the entire README. Add nested guidance only for real local differences; derive paths from discovery. Verify how the target client discovers and combines nested instructions. Codex searches from project root toward its working directory; do not assume all clients follow that model. Claude Code uses its own memory conventions; do not assume native AGENTS.md loading. Where supported, use a small explicit bridge or reference to canonical guidance, and verify that the reference is actually loaded. Do not remove necessary client-specific guidance merely because another file exists.

## Scoped examples (illustrative only)
Copilot frontmatter: `applyTo: "**/*.test.ts"` for an actual TypeScript test convention. Claude rules can use a YAML `paths` list for applicable files. Confirm glob syntax and real matching files. Do not create these examples unless relevant.

## Official verification sources
- https://docs.github.com/en/copilot
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills
- https://developers.openai.com/codex/guides/agents-md
- https://developers.openai.com/codex/skills
- https://agents.md/
- https://agentskills.io/specification

Record client, version if known, source and verification status. If offline, label conventions unverified and avoid speculative migrations. User-level locations and cross-client shared skill discovery vary; do not modify them by default.
