# Plan: 214. Consumer entrypoints

| Field | Value |
| --- | --- |
| Issue | [#214](https://github.com/devenv-stdlib/devenv-stdlib/issues/214) |
| PRD | [[214. Consumer entrypoints]] |
| Source | Project store `plans/prd-214.plan.md` |

## Stack (bottom → tip)

1. [#283](https://github.com/devenv-stdlib/devenv-stdlib/pull/283) `cursor/consumer-entrypoints-0bf3` — examples + docs
2. [#284](https://github.com/devenv-stdlib/devenv-stdlib/pull/284) `cursor/consumer-entry-tests-0bf3` — E1–E4 goldens

## Done

- Locked decisions 1–7
- Canonical `devenv.nix` entry documented; pin stays `lib` only
- #208 fixture pointer in `ci.md`
- Unit goldens for E1–E4 (`consumer-entry.nix` + packaging asserts)
- #283 CI green tip `436b9c4`
- #284 CI green tip `432210a` (nixfmt stabilized via shared `calledOutputs`)

## Left (blocked on Omer)

- Merge go-ahead for #283 then #284 (still open; no merge without yes)
- Wiki number/title
- CodeRabbit: Omer triggers manually (worker does not wait)
- #208 job itself (separate issue; not this spike)
