# Engineering Plugin

Engineering planning and decision-support skills for GitHub Copilot.

## Install

```bash
copilot plugin install engineering@jomaxso
```

## Included skills

| Skill | Description |
|-------|-------------|
| `grilly` | Grills the user on a plan or design, walks the decision tree branch by branch, and recommends sensible defaults while uncovering missing requirements |
| `refine-ai-setup` | Audits and refines a repository's AI-agent setup (AGENTS.md, client instructions, skills, scopes, orchestration), recommends concrete improvements, and implements only user-approved findings |

## Usage

After installing the plugin, the skills are available automatically. Verify with:

```
/skills list
```

Then ask Copilot to grill you on a plan, design, requirements draft, migration idea, architecture decision, or implementation approach.

To review a repository's AI-agent setup, invoke `/refine-ai-setup` or ask: “Use refine-ai-setup to audit this repository and ask me which findings to implement.” The skill stays read-only until you approve specific findings. Its reference material lives in `skills/refine-ai-setup/references/`.

Starter eval prompts for iterating on the skill live in `skills/grilly/evals/evals.json`.
