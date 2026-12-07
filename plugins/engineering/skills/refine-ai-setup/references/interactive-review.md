# Interactive review and approval

Present a compact findings table with stable IDs, severity, evidence, affected or proposed paths, scope, concrete action, rationale, dependencies and recommendation. For new files, provide a proposed outline or short draft and distinguish required from optional. State which findings are recommended and why. Include compatibility uncertainties and potential behavior changes.

Example (illustrative):
- F01 | High | AGENTS.md absent and verified shared guidance needed | Create root AGENTS.md with verified commands and invariants | Recommended.
- F02 | Medium | Duplicate rule in two active instruction files | Consolidate only if both clients retain coverage | Recommended after verification.
- F03 | Low | Possible specialized workflow | Add skill only if repeated need is confirmed | Optional.

Ask: Which measures should I implement?
1. Recommended findings (list exact IDs).
2. Selected findings (ask for IDs).
3. All actionable findings (list exact IDs).
4. Revise the proposals or discuss details.
5. No changes.

Use native choice UI when supported, otherwise ordinary chat. Wait for explicit approval of a clearly defined set. Silence, invocation, or vague assent to an ambiguous set is not approval. Resolve dependencies and destructive changes explicitly before writing. If new findings arise during implementation, pause the affected work and request separate approval; continue independent approved work only if safe. Never silently broaden scope. Respect rejection or cancellation. Do not ask again for declined changes unless requested.

After implementation report approved IDs, files changed, validation results, remaining issues and any limitations. Do not claim tests passed unless executed. If no changes are approved, return the audit only.
