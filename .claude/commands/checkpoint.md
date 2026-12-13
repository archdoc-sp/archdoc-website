Review this entire conversation — from the beginning, or since the last `/checkpoint` — and
extract everything worth persisting. Route each item using the table below. **Announce every
file before writing to it.**

The map of the three repositories, and the rule for confidential records, is
`../archdoc-platform/WORKSPACE.md`.

## Routing

| Item | Destination |
|---|---|
| Decision about the website — its pages, content, build, look | `docs/decisions.md`, dated entry, 3–6 lines |
| Decision about the product, or touching another repository | `../archdoc-platform/docs/decisions.md` |
| Decision **reversed** | Edit the original entry to point at the reversal. Never delete it |
| Anything confidential — pricing before it is public, business, infrastructure | `../archdoc-platform`, in the file that owns it |
| A page or step done, or a new open question | `PROGRESS.md` |
| A change deployed | `CHANGELOG.md` — what is different, not why |
| How the website is tested, or a new check | `docs/testing.md` |
| The website's plan changed | `../archdoc-platform/docs/platform-plan.md` §7 |
| The docs' text — install, CLI, rules | `../archdoc/docs/user/` — written in the engine, never here |
| New invariant, or where something lives | `CLAUDE.md` — and remove something stale |

## Drain `.claude/NOTES.md` — every time

Every open item gets one outcome: **promote** (route it, mark `[→ path]`, move it to *Recently
resolved*), **close** (`[x]`, move it), **drop** (`[-]` with the reason, move it), or **leave open**
if still genuinely undecided. Nothing marked stays under *Open*; delete what was already in
*Recently resolved* from a previous cycle.

## Pruning — every time

What in `CLAUDE.md` is now false or redundant? What in `PROGRESS.md` is stale? `CLAUDE.md` should
not grow across a checkpoint unless something was also removed.

## Rules

- Announce before writing, in the form `-> path/to/file — [what]`; list every file first
- Do not duplicate; terse — decisions 3–6 lines, progress one line
- Before writing to `../archdoc`, check that nothing confidential goes with it

## Output

A short summary of every file written and every line pruned. Then
`(nothing else worth capturing)` if that is the case.
