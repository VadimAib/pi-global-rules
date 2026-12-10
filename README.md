# pi-global-rules

Global rules for the [pi](https://github.com/mariozechner/pi-coding-agent) coding agent harness, installed as `~/.pi/agent/AGENTS.md`.

## Install

Copy `AGENTS.md` to `~/.pi/agent/AGENTS.md`. Pi reads it at session start for every project.

## Contents

The rules cover evidence over guessing, measurement, cost awareness, tool discipline, privacy on public surfaces, and a "least code that works" engineering stance. They are adapted to pi's capabilities: no subagents, no plan mode, no question tool by default.

## Rules (1‑10, rule 9 removed)

1. **No invented facts** – any claim about behaviour, an API or a number must come from a file, a command or a link. Without evidence say “no data” – a guess is worse than a gap.  
2. **Measure, don’t guess** – “faster”, “cheaper”, “better” are only acceptable with a before‑and‑after number and the command that produced it.  
3. **Numbers carry units** – every number must have a unit (tokens, milliseconds, megabytes, currency). Take the amount from the source’s own price list or report, never from a label on a screen. A duration in a skill or a document carries the date and the command that measured it; a number without both is a guess – delete it.  
4. **Volume sets the bill** – in a long session most tokens are the same context sent again; each token adds to the session cost. Read a file once and in slices (avoid re‑sending the whole file). Split long tasks into smaller subtasks so each step brings only the needed context. Keep answers concise – drop unnecessary fluff. Independent calls belong in one step: two reads or a read‑and‑grep in the same step are billed twice, so run them sequentially in separate steps. When passing a bulky file to a skill, give it only the relevant fragment, never the entire project.  
5. **Do not rewrite what was already sent** – tools that compress or edit the conversation drop the prompt cache: the next request is billed in full and costs more than it saves.  
6. **Read the error before retrying** – encoding, quoting and pipelines differ between shells and systems; a rejected command is a verdict, not bad luck. In PI, check stderr and exit‑code before re‑running any command; many errors stem from missing permissions, wrong paths or quoting issues – fix the root cause first.  
7. **One tool per job** – edit files with the editor, run commands in the shell, work on pages in the browser. A sandbox stand‑in drifts from the real workspace. In PI, treat each skill/edit/run as a separate step; do not combine a file edit with a command run in the same turn unless they are truly independent.  
8. **A bad call costs a step** – pass `path` and copy the exact anchor from the last `read`/`grep` of that file instead of retyping it; an `edit` whose `oldString` equals `newString` is a no‑op. Do not re‑read a file only to edit it: one extra step per edit costs more than the failures it prevents. A call whose answer is already in the context is a step paid for nothing.  
9. *[removed – “A new goal is a new session”]*  
10. **The heavy loop runs once per batch** – a full build, an acceptance suite or any check that takes minutes goes on a finished batch of edits, not after every one: an extra cycle costs minutes and steps. Cheap offline checks between iterations catch a regression without the full environment. A generator that writes already computed the answer. A check that recomputes the same thing right after it is the same battery twice – run one, not both.

## Local development material

Local‑only dev notes, design docs and journals live in `.dev/` – read `.dev/README.md` before starting work.

## License

MIT