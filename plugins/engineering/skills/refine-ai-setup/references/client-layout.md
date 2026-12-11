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
| Gemini CLI | `.gemini/skills/<name>/SKILL.md` | Task-specific skills |

## AGENTS.md
Root guidance should describe verified build/test/lint commands, repository-wide invariants, architecture boundaries and working conventions. Keep it concise. Do not invent commands or copy the entire README. Add nested guidance only for real local differences; derive paths from discovery. Verify how the target client discovers and combines nested instructions. Codex searches from project root toward its working directory; do not assume all clients follow that model. Claude Code uses its own memory conventions; do not assume native AGENTS.md loading. Where supported, use a small explicit bridge or reference to canonical guidance, and verify that the reference is actually loaded. Do not remove necessary client-specific guidance merely because another file exists.

## Scoped examples (illustrative only)
Copilot frontmatter: `applyTo: "**/*.test.ts"` for an actual TypeScript test convention. Claude rules can use a YAML `paths` list for applicable files. Confirm glob syntax and real matching files. Do not create these examples unless relevant.

## Discovery, activation and loading
Test skill discovery separately from automatic activation: inspect the skills actually visible to the client, then try representative matching and non-matching requests and record whether the intended skill activates or remains inactive. Check explicit invocation separately where supported. Record client, version and results; do not infer activation from discovery alone.

On skill-budget warnings, first shorten descriptions and resolve overlapping triggers without losing valid coverage. Copilot CLI v1.0.123 warns when skill information is shortened or omitted; v1.0.124 suppresses repeated warnings in the same session. Absence of a repeated warning does not prove that every skill is visible.

Distinguish immediate includes from resources intended for conditional loading. Copilot CLI immediately and recursively expands `@path` in supported `.github/copilot-instructions.md`, `AGENTS.md` and `CLAUDE.md` files, not in `GEMINI.md` or `*.instructions.md`; verify boundaries and behavior for the actual client and version. For conditional resources, use a supported reference and verify that the client reliably follows the instruction to read it when needed, without assuming deferred loading.

Context isolation is client-dependent: Claude Code supports `context: fork`, while VS Code marks it experimental. Verify support before recommending it. Programmatic Tool Calling is an optional public preview for Copilot CLI, Copilot App, VS Code and SDK, not a prerequisite for this audit; keep checks portable with available tools.

## Official verification sources
- https://docs.github.com/en/copilot
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
- https://github.com/github/copilot-cli/releases/tag/v1.0.123
- https://github.com/github/copilot-cli/releases/tag/v1.0.124
- https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills
- https://code.visualstudio.com/docs/agents/reference/agent-skills-reference
- https://developers.openai.com/codex/guides/agents-md
- https://developers.openai.com/codex/skills
- https://learn.chatgpt.com/docs/agent-configuration/subagents
- https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md
- https://agents.md/
- https://agentskills.io/specification

Record client, version if known, source and verification status. If offline, label conventions unverified and avoid speculative migrations. User-level locations and cross-client shared skill discovery vary; do not modify them by default.
