# pi-global-rules

Global rules for the [pi](https://github.com/mariozechner/pi-coding-agent) coding agent harness, installed as `~/.pi/agent/AGENTS.md`.

## Install

Copy `AGENTS.md` to `~/.pi/agent/AGENTS.md`. Pi reads it at session start for every project.

## Contents

The rules cover evidence over guessing, measurement, cost awareness, tool discipline, privacy on public surfaces, and a "least code that works" engineering stance. They are adapted to pi's capabilities: no subagents, no plan mode, no question tool by default.

## Rules (short descriptions)

The full wording lives in `AGENTS.md`; this list only explains what each rule is for.

1. **No invented facts** – never assert behaviour, APIs or numbers without evidence; say "no data" instead of guessing.
2. **Measure, don't guess** – "faster/cheaper/better" only with a before/after number and the command that produced it.
3. **Numbers carry units** – every figure needs a unit (tokens, ms, MB, currency) and a real source.
4. **Volume sets the bill** – context size costs tokens: read in slices, split tasks, keep answers short, avoid repeated calls.
5. **Do not rewrite what was already sent** – rewriting the conversation drops the prompt cache and costs more.
6. **Read the error before retrying** – a rejected command is a verdict; fix the root cause (paths, quoting, permissions) first.
7. **One tool per job** – separate file edits, shell commands and browser work into distinct steps.
8. **A bad call costs a step** – reuse paths/anchors from the last `read`/`grep`; don't re-read a file just to edit it.
9. **The heavy loop runs once per batch** – run full builds/tests once per batch of edits; cheap checks in between.
10. **Commits need a yes** – never commit or push without an explicit request; ask and stop when the task is done.

## Local development material

Local‑only dev notes, design docs and journals live in `.dev/` – read `.dev/INDEX.md` before starting work.

## License

MIT
