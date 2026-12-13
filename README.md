# archdoc-website

The static site at archdoc's root domain: what archdoc is, how it works, the gallery of generated
repositories, and the docs. Built with Astro; the docs' text comes from the
[engine](https://github.com/cruzambrociogl/archdoc) at the version this site pins.

**Status:** nothing built yet — `PROGRESS.md`. The plan is `docs/platform-plan.md` §7, "The website",
in the platform repository; its pages are in the engine's `docs/platform-surface.md` §5.1 and §14.

Cloned beside `archdoc/` and `archdoc-platform/` in one folder — the platform's
`scripts/workspace.sh` sets that up, and its `WORKSPACE.md` is the map of all three. Work happens on
`develop`; `main` advances only by pull request.
