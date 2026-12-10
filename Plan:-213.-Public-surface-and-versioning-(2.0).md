# Plan: 213. Public surface and versioning (2.0)

| Field | Value |
| --- | --- |
| Issue | [#213](https://github.com/devenv-stdlib/devenv-stdlib/issues/213) |
| PRD | [[213. Public surface and versioning (2.0)]] |
| Source | Project store `plans/prd-213.plan.md` |

## Locked on 2026-12-07

First round:

1. Customization over concrete tools. Obligations are capabilities met by any leaf set that provides them.
2. 2.0 obligations, strict by default, with waivers that carry a reason.
3. The `.serena/project.yml` writer goes. The pin manages no MCP.
4. The `nix-log` input stays. Logging stays `log` on the attrset.
5. The flake output is `lib` only.
6. Spike scope C.

Second round:

7. `defaultRoots`, `mkRef`, `realize` and `refsFromPaths` stay private to the loader.
8. `ideExt` is deleted from the published attrset in 2.0.
9. Import guard: the framework tree and named tests only. No grace list for `tools/**`.
10. #94 uses the conventionalcommits preset, so `feat!` and `fix!` count as breaking.
11. The Wiki PRD number and title wait for draft approval.
12. Nothing auto-enables. Evaluation fails closed until obligations are met or waived. The docs carry a starter bundle.
13. The spike includes the minimum of #225, #221 and #219.
14. 35 obligation ids: the first 28 plus `javascript.lint`, `typescript.lint`, `typescript.types`, `python.types`, `shell.format`, `ci.tests` and `supply.advisories`. Ruff must not claim `python.types`. Prettier must not claim lint ids.

Third round:

15. The spike adds framework leaves for the five obligations that had no provider: `shfmt` for `shell.format`; `biome` for `javascript.lint` and `typescript.lint`; `tsc --noEmit` for `typescript.types`; `osv-scanner` on a CI schedule for `supply.advisories`.

Earlier direction still in force: thin leaves at the framework root, bundles private to the consumer, capabilities registered and not inherited.

## Done

- PRD: `docs/prd-213-public-surface-versioning.md`, reworked around all three rounds.
- Exploration and prototype: `internal/prd-213-api-ergonomics/`. The prototype predates the decisions. It covers the loader changes and one obligation, and not the defaults, the rename, the Serena removal or the new leaves.

## Go-ahead

Given on 2026-12-07 for steps 1 to 6 as one stack on `main`. Step 7 (#94) and the docs dependency advisories are separate PRs on `main` and stay out of the stack. Nothing is merged by the worker.

## Stack

Bottom first. Each rung is a PR based on the rung below it, registered as a native GitHub stack. The PR size check fails at 800 added product lines, so steps 3 and 5 are several rungs each.

| Rung | Plan step | PR | CI | Bot review |
| --- | --- | --- | --- | --- |
| 1 | `spike-1-goldens` | [#252](https://github.com/devenv-stdlib/devenv-stdlib/pull/252) | Green | CodeRabbit reviewed the head commit: no actionable comments. Qodo paused (billing). |
| 2 | `spike-2-lib-output` | [#253](https://github.com/devenv-stdlib/devenv-stdlib/pull/253) | Green | None. CodeRabbit rate-limited; Qodo paused. |
| 3 | `spike-3-loader`: move the project and versions helpers under `stdlib/` | [#255](https://github.com/devenv-stdlib/devenv-stdlib/pull/255) | Green | None. CodeRabbit skipped; Qodo paused. |
| 4 | `spike-3-loader`: `stdlib` handed to presets and modules | [#256](https://github.com/devenv-stdlib/devenv-stdlib/pull/256) | Green | Left unsplit (gate product ~105). Soft L⚠️ only. |
| 5a | `spike-3-loader`: tool declaration schema (dual-mode; mocks converted) | [#272](https://github.com/devenv-stdlib/devenv-stdlib/pull/272) | Running | Replaces part of closed [#257](https://github.com/devenv-stdlib/devenv-stdlib/pull/257). |
| 5b | `spike-3-loader`: convert 20 framework tools; reject module shape | [#273](https://github.com/devenv-stdlib/devenv-stdlib/pull/273) | Running | Replaces part of closed #257. |
| 5c | `spike-3-loader`: `mkRef` / `refsFromPaths` off published `mkTool` | [#274](https://github.com/devenv-stdlib/devenv-stdlib/pull/274) | Running | Replaces part of closed #257. |
| 5d | `spike-3-loader`: docs for tool declarations | [#275](https://github.com/devenv-stdlib/devenv-stdlib/pull/275) | Running | Replaces part of closed #257. |
| 6 | `spike-3-loader`: preset fields checked, `path` optional, `includes` | [#258](https://github.com/devenv-stdlib/devenv-stdlib/pull/258) | Retargeted onto #275 | None. |
| 7 | `spike-3-loader`: one `load` call with the framework catalog built in | [#259](https://github.com/devenv-stdlib/devenv-stdlib/pull/259) | Restacked | CodeRabbit finding fixed earlier. |
| 8 | `spike-3-loader`: import guard | [#260](https://github.com/devenv-stdlib/devenv-stdlib/pull/260) | Restacked | None. |
| 9 | `spike-4-serena` | [#261](https://github.com/devenv-stdlib/devenv-stdlib/pull/261) | Restacked | None. |
| 10 | `spike-5-obligations`: the 35 ids and `provides` on leaves | [#262](https://github.com/devenv-stdlib/devenv-stdlib/pull/262) | Restacked | None. |
| 11a | `spike-5-new-leaves`: status report lists treefmt formatter entries | [#264](https://github.com/devenv-stdlib/devenv-stdlib/pull/264) | Running | Split from closed [#263](https://github.com/devenv-stdlib/devenv-stdlib/pull/263). |
| 11b | `spike-5-new-leaves`: shfmt catalog entry | [#265](https://github.com/devenv-stdlib/devenv-stdlib/pull/265) | Running | Split from closed #263. |
| 11c | `spike-5-new-leaves`: Biome lint preset | [#267](https://github.com/devenv-stdlib/devenv-stdlib/pull/267) | Running | Split from closed #263. |
| 11d | `spike-5-new-leaves`: tsc type-check preset | [#268](https://github.com/devenv-stdlib/devenv-stdlib/pull/268) | Running | Split from closed #263. |
| 11e | `spike-5-new-leaves`: scheduled advisories scan | [#270](https://github.com/devenv-stdlib/devenv-stdlib/pull/270) | Running | Split from closed #263. |
| 11f | `spike-5-new-leaves`: docs for the four leaves | [#269](https://github.com/devenv-stdlib/devenv-stdlib/pull/269) | Running | Split from closed #263. |
| 12a | linter catalog through the loader (#225 minimum) | [#279](https://github.com/devenv-stdlib/devenv-stdlib/pull/279) | Running | Stacks on #269. |
| 12b | `spike-5-dogfood-bundle` private `bundle/` (#219) | [#280](https://github.com/devenv-stdlib/devenv-stdlib/pull/280) | Running | Stacks on #279. |
| 13 | `spike-5-obligations`: nothing auto-enables, fail closed | [#281](https://github.com/devenv-stdlib/devenv-stdlib/pull/281) | Green | Stacks on #280 (DS-36). Tip `f707264`. |
| 14 | `spike-6-docs` | [#282](https://github.com/devenv-stdlib/devenv-stdlib/pull/282) | Green | Stacks on #281 (DS-31). Tip `00c5cb2`; CodeRabbit threads resolved. |

Native GitHub stack tip: `#269` → `#279` → `#280` → `#281`. Closed oversized originals: `#257`, `#263`. `#256` left unsplit.

**Environment blocker (confirmed):** draft `bld-20261210-e56a604a-5f9c-432a-a2be-c75a15a7e61a` → FAILED / TERMINAL_FAILURE (~3s). Full log: `Build mode: full (reason: not_opted_in)`. No SUCCEEDED builds for env `945a4dab-…`. Cannot activate. **Working around:** `sudo /nix/var/nix/profiles/default/bin/nix` on this VM. Idle self-hosted Nix machine available: `omer-XPS-17-9710` worker `e8871cfd-…` (approved).

In the todo list, `completed` means every rung of that step is implemented with green CI. Nothing is merged. A rung is reported ready only when its CI is green and the bot reviews on it are handled. Review requests are not posted by the worker: CodeRabbit does not answer commands from `cursor[bot]`, allows this organisation one review an hour, and Qodo is paused until credits are added. Omer decides how reviews are requested.

## Notes from implementation

- Rung 2: the `devenv-vscode` row in `modules/non-nix/catalog.toml` has no reader in Nix once `ideExt` is gone. The PRD does not list it for removal, so it stays.
- Rung 3: split out of the loader step because Git counts a move onto an existing path as added lines (741 of the 800 allowed).
- Rung 4: the attrset gains `toolchainCatalog` and `debtmap.languagesFromPresets` (experimental tier), each replacing something a leaf or module read by path. The argument name `stdlib` overlaps with the `stdlib.*` option namespace inside modules; it works, and the PR body flags it.
- Rung 5: `mkTool.nixLeaf` and `mkTool.binaryLeaf` leave the attrset with the module shape they served. A before/after evaluation of all 20 tools is byte-identical. `install.kind` now decides whether a `nix` or `binary` tool installs its package; no framework tool relied on the old no-op.
- Rung 7: this repository reads its own `lib` output by calling the `outputs` function of `flake.nix` with the devenv inputs, so `modules/devenv.nix` needs no relative import of `stdlib/` and no guard exception. No consumer entry file was added; that stays with #214. The shell derivation is unchanged. A scratch consumer on the real devenv 2.4.0 CLI passes `devenv shell` and `devenv test` through the new call.
- Rung 8: the guard reads Nix with a small lexer, so comments and string text are not imports. It names 37 test files and checks its own list. It does not look inside shell scripts; `modules/update/pin-lib.sh` builds a Nix expression that imports `stdlib/catalog.nix` by path. One Python cell of the language matrix was run locally and passed with the new script.
- Rung 9: devenv removes the old `.serena/project.yml` by itself on the next shell entry (seen in the scratch consumer). The `mcp` category and its four children went with the writer.
- CodeRabbit on #259: a category directory passed as the presets directory, with files that declare no `path`, loaded under names without the category. Right, fixed. Its suggested check (`path` of length one) was declined because it also rejects `<category>/default.nix`.
- The committed `.github/workflows/test.yml` is reported stale by the shell on `main` as well: it carries Python and JavaScript cells that this repository's own configuration does not generate. Relevant to the bundle rung.
- #252 carries two review-request comments (`@coderabbitai review`, `/agentic_review`) posted before the instruction to stop. Qodo answered with its paused notice; CodeRabbit did not answer.


## Merge status (2026-12-10 Asia/Jerusalem)

- Merged via `gh stack merge` into `main`: #252–#256, #258–#262, #264–#265, #267–#270, #272–#275, #279–#282.
- Independent: #250, #251 merged.
- Wiki: number **213**, title **Public surface and versioning (2.0)**. Cannot publish (`has_wiki=false`, token lacks write). Paste-ready: `docs/wiki-prd-213-public-surface-and-versioning-2.0.md`.
