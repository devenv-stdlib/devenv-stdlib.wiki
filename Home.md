# devenv-stdlib Wiki

Product requirements, locked design notes, and execution plans for [devenv-stdlib/devenv-stdlib](https://github.com/devenv-stdlib/devenv-stdlib).

**Sources of truth (Project store):**
- PRDs: Library `docs/prd-*.md` (prefer `docs/wiki-prd-*.md` when present)
- Plans: `plans/prd-*.plan.md`
- Core concepts index: `docs/meeting-203-wiki-and-issues.md`

Publish or refresh Wiki pages after a PRD locks or a plan materially changes. Strip HTML instruction comments before push.

## Core concepts (Shape M megapack)

Umbrella + children per Q19 (published 2026-12-11), then the slice PRDs (each page keeps its own status line):

| Issue | Wiki page |
| --- | --- |
| [#203](https://github.com/devenv-stdlib/devenv-stdlib/issues/203) | [[203. Core concepts]] *(umbrella)* |
| [#215](https://github.com/devenv-stdlib/devenv-stdlib/issues/215) | [[215. Categories]] |
| [#213](https://github.com/devenv-stdlib/devenv-stdlib/issues/213) | [[213. Public surface and versioning (2.0)]] |
| [#216](https://github.com/devenv-stdlib/devenv-stdlib/issues/216) | [[216. Tool - version gates]] *(Q19 title: `216. Tool / version gates`; `/` not usable in Wiki page names)* |
| [#217](https://github.com/devenv-stdlib/devenv-stdlib/issues/217) | [[217. Tasks]] |
| [#218](https://github.com/devenv-stdlib/devenv-stdlib/issues/218) | [[218. Preset]] |
| [#220](https://github.com/devenv-stdlib/devenv-stdlib/issues/220) | [[220. Test harness]] |
| [#221](https://github.com/devenv-stdlib/devenv-stdlib/issues/221) | [[221. Language]] |
| [#222](https://github.com/devenv-stdlib/devenv-stdlib/issues/222) | [[222. Generated files]] |
| [#223](https://github.com/devenv-stdlib/devenv-stdlib/issues/223) | [[223. CI support]] |

## Other PRDs

| Issue | Wiki page |
| --- | --- |
| [#214](https://github.com/devenv-stdlib/devenv-stdlib/issues/214) | [[214. Consumer entrypoints]] |
| [#336](https://github.com/devenv-stdlib/devenv-stdlib/issues/336) | [[336. VCS agent stack]] |

## Execution plans

| Issue | Wiki page |
| --- | --- |
| [#213](https://github.com/devenv-stdlib/devenv-stdlib/issues/213) | [[Plan: 213. Public surface and versioning (2.0)]] |
| [#214](https://github.com/devenv-stdlib/devenv-stdlib/issues/214) | [[Plan: 214. Consumer entrypoints]] |

## Docs site

User-facing package docs stay on [GitHub Pages](https://devenv-stdlib.github.io/devenv-stdlib/). This Wiki holds PRDs, execution plans, and related process notes — not the consumer handbook.
