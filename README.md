# Trustbird Assurance Checks

Practical, read-only checks for security and compliance. Each check includes an agent skill, a prompt you can copy, and a synthetic example showing what a useful report looks like.

| Check | What it answers |
| --- | --- |
| [Post-quantum readiness](checks/post-quantum-readiness/SKILL.md) | Where does this project rely on cryptography, what should migrate first, and what still needs runtime evidence? |

## Run your first check

1. Open a repository you are authorized to review in your coding agent. Prefer an isolated checkout with no real secrets or customer data.
2. Have the agent load the check's `SKILL.md` and use the [starter prompt](checks/post-quantum-readiness/prompt.md). You can also give it the skill text directly.
3. Compare the structure with the [synthetic example report (PDF)](checks/post-quantum-readiness/examples/report.pdf). Review every finding before sharing it.

Source findings are not runtime verification, a penetration test, or a certification. Nothing here requires installing a scanner or changing the target repository. Do not send sensitive source to an unapproved provider.

See [Contributing](CONTRIBUTING.md) to add a check.
