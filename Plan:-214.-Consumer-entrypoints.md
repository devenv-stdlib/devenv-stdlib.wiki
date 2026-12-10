# Plan: 214. Consumer entrypoints

| Field | Value |
| --- | --- |
| Issue | [#214](https://github.com/devenv-stdlib/devenv-stdlib/issues/214) |
| PRD | [[214. Consumer entrypoints]] |
| Source | Project store `plans/prd-214.plan.md` |

## Landed

1. [#283](https://github.com/devenv-stdlib/devenv-stdlib/pull/283) — examples + docs (merged)
2. [#284](https://github.com/devenv-stdlib/devenv-stdlib/pull/284) — E1–E4 goldens (merged as `4fbd776`)

## Done

- Locked decisions 1–7
- Canonical `devenv.nix` entry documented; pin stays `lib` only
- #208 fixture pointer in `ci.md`
- Unit goldens for E1–E4 (`consumer-entry.nix` + packaging asserts)
- CodeRabbit findings on both PRs addressed before merge
- Both PRs squash-merged to `main` after Omer’s go-ahead
- Wiki: **214. Consumer entrypoints** + **Plan: 214. Consumer entrypoints**

## Left

- #208 job itself (separate issue; not this spike)
