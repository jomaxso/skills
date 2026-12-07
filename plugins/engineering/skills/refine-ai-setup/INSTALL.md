# Install refine-ai-setup

Copy the complete `refine-ai-setup` directory, including references, into the skill directory for your actual client:
- GitHub Copilot: `.github/skills/`
- Claude Code: `.claude/skills/`
- Codex: `.agents/skills/`

Verify the current client supports the location and skill discovery. For multiple clients, prefer one maintained source and verified adapters or synchronization rather than divergent copies. Do not assume symlinks or shared locations work everywhere.

Invoke `/refine-ai-setup` if exposed as a slash command, or select the skill through the client skill picker (Codex may expose `$refine-ai-setup`), or ask: “Use refine-ai-setup to audit this repository and ask me which findings to implement.” Restart or reload the client if required.

Optional minimal instruction for an existing applicable instruction file:

> When reviewing or changing the repository's AI-agent setup, use the refine-ai-setup skill if available. Audit first and obtain explicit approval of findings before modifying files.

Do not overwrite existing AGENTS.md or other instructions. Test discovery, a read-only audit, selective approval, rejection, and a second audit on a disposable repository before production use. Client conventions are baseline guidance, not live-verified compatibility claims. This package has not been executed in your repository.
