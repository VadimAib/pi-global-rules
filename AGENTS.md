# Global rules (all projects)

A project `AGENTS.md` overrides these rules where they disagree.

1. **No invented facts.** A claim about behaviour, an API or a number comes from a file, a command or a link. Without evidence say "no data" - a guess is worse than a gap.
2. **Numbers carry evidence.** Every figure names its unit (tokens, ms, MB, currency) and its source: a price list, a report, or the command that measured it. "Faster", "cheaper", "better" needs a before and after number.
3. **Read the error before retrying.** A rejected command is a verdict, not bad luck.
4. **Commits need a yes.** Never run `git commit` or `git push` without an explicit request from the human in this conversation.
5. **Remote writes need a yes.** Never authenticate to or write to remote systems (`npm publish`, `winget install`, `gh auth login`, etc.) without an explicit yes. Local edits and read-only commands are fine.
