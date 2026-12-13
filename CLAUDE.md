# archdoc-website

The static site at archdoc's root domain: what archdoc is, how it works, the gallery, the docs.
Astro, with Starlight for the docs. Private and closed. One of three repositories — the map and the
plan live in `../archdoc-platform` (`WORKSPACE.md`).

**Phase:** no site yet — only its records, which CI checks (links, and the engine files they name).
The website is not part of the development-environment phase; it is planned in
`../archdoc-platform/docs/platform-plan.md` §7, "The website", and designed in a Claude Design round
of its own.

---

## New here?

1. **`../archdoc-platform/WORKSPACE.md`** — the three repositories, and where every record goes.
2. **`PROGRESS.md`** — where the website stands.
3. **`../archdoc-platform/docs/platform-plan.md` §7, "The website"** — origins, pages, what it
   settles, where the docs' text comes from.
4. **`../archdoc/docs/platform-surface.md` §5.1, §14** — the website's pages as the design brief has
   them.

**Token discipline.** Load the section a task needs, never a document whole.

---

## Hard rules

1. **The website depends on the engine, never on the platform.** The engine gives it the app
   package (tokens, diagram components), the CLI that builds the gallery, and the docs' text — all
   from one pinned engine tag. The app is reached by URL only.
2. **The docs' text is written in the engine** (`../archdoc/docs/user/`), versioned with the code it
   describes — never here, where it would drift.
3. **Never ahead of the platform.** The website takes a new engine version only after the platform
   has (`platform-plan.md` §2): a gallery card opens the app, which must show what the card shows.
4. **Confidential goes to `../archdoc-platform`** — pricing before it is published, business,
   infrastructure (`WORKSPACE.md` §2).
5. **Branches:** work on `develop`; `main` advances only by pull request; never force-push.

---

## Vocabulary

Always announce the file before writing to it, in the form `-> path — [what]`.

| Say | Means |
|---|---|
| "add a note" / "add a TODO" / "remember this" | `.claude/NOTES.md` — the inbox, one line |
| "log this decision" | `docs/decisions.md`, dated, 3–6 lines — the website's own; product-level ones go to the platform's |
| "mark this done" | `PROGRESS.md` |
| "update the context" | this file — and remove something stale in the same edit |
| "checkpoint" | `/checkpoint` |

There is no `TODO.md`; "TODO" means `.claude/NOTES.md`.
