# pi-global-rules

Global rules for the [pi](https://github.com/mariozechner/pi-coding-agent) coding agent harness, installed as `~/.pi/agent/AGENTS.md`.

## Install

Copy `AGENTS.md` to `~/.pi/agent/AGENTS.md`. Pi reads it at session start for every project.

## Contents

Five rules that apply to any request, coding or not: evidence over guessing, units and sources for numbers, reading the error, no commit without a request, no remote writes without a request.

The file is deliberately small. Every line is loaded into every request of every session, so a rule that does not change behaviour costs attention and buys nothing. A 2026-12-12 audit measured each old rule against a control run and removed the ones the model already follows.

## Rules (short descriptions)

The full wording lives in `AGENTS.md`; this list only explains what each rule is for.

1. **No invented facts** – never assert behaviour, APIs or numbers without evidence; say "no data" instead of guessing.
2. **Numbers carry evidence** – every figure needs a unit (tokens, ms, MB, currency) and a real source; "faster/cheaper/better" needs a before and after number.
3. **Read the error before retrying** – a rejected command is a verdict; fix the root cause first.
4. **Commits need a yes** – never commit or push without an explicit request.
5. **Remote writes need a yes** – never authenticate to or write to remote systems (`npm publish`, `winget install`, `gh auth login`, etc.) without an explicit yes. Local edits are fine.

## Local development material

Local-only dev notes, design docs and journals live in `.dev/` – read `.dev/INDEX.md` before starting work.

## License

MIT
