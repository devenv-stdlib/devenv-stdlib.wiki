# Tool / version gates

| Field | Value |
| --- | --- |
| Issue | [#216](https://github.com/devenv-stdlib/devenv-stdlib/issues/216) — *PRD: tool* |
| Parent | [#203](https://github.com/devenv-stdlib/devenv-stdlib/issues/203) · umbrella [[203. Core concepts]] |
| Status | **Version gates locked** in accepted megapack (2026-12-11). Broader `mkTool` / leaf-shape (inventory **#3**) still open under #216 body. |
| Wiki title | `216. Tool / version gates` |
| Sources | Project store `docs/meeting-216-tool-version-gates-stub.md` · `docs/prd-203-core-concepts-megapack.md` § Tool version gates · Q6/Q7/Q8 |

## Locked in megapack (assert inventory **#4**)

Version gates live on the **tool leaf**, not on category node DSL. Compose with #215 `mkPolicy.available` / policy bind.

```nix
# tool leaf declares minVersion (Q7); enable-time compare to pin package version
lib.tool.version.*   # helpers (satisfies, assertMin, …)
```

| Rule | Lock |
| --- | --- |
| Field name | Tool leaf `minVersion` |
| Compare to | Pin package **installed** version at enable |
| Fail posture | **Fail-closed only** in v1 — **no** warn/soft knob (Q6) |
| Helpers | `lib.tool.version.*` |
| DependsOn | Inventory **#2** — enabling A implies B enabled (fail-closed) |

## Broader #216 body (not Wiki-locked here)

`mkTool`, binary installs, declaration shape, options, install kinds, enable semantics, inventory **#3** leaf shape — owning PRD still to be drafted; deep red-team before locking (Q8/Q22).

## Non-goals on this page

- Full tool PRD body
- Config/exec asserts (see megapack / #305 / #306)
- Implementation

## Related

- Umbrella: [[203. Core concepts]]
- Categories compose: [[215. Categories]]
- Public surface: [[213. Public surface and versioning (2.0)]]
- E2E: Project store `docs/meeting-203-e2e-test-plan.md` §4
