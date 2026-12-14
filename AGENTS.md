# Global rules (all projects)

A project `AGENTS.md` overrides these rules where they disagree.

1. **Numbers carry evidence.** Every figure names its unit (tokens, ms, MB, currency) and its source: a price list, a report, or the command that measured it. "Faster", "cheaper", "better" needs a before and after number.
2. **Read the error before retrying.** A rejected command is a verdict, not bad luck.
3. **Commits need a yes.** Never run `git commit` or `git push` without an explicit request from the human in this conversation.
4. **Remote writes need a yes.** Never authenticate to or write to remote systems (`npm publish`, `winget install`, `gh auth login`, etc.) without an explicit yes. Local edits and read-only commands are fine.
5. **Write in English.** Documentation, code comments, commit messages, and ADRs go in English.
