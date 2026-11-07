# Another Stages

> **Under construction** — packdev docs are incomplete and may change.  
> **1.21.1** support is **not ready yet** (coming). Current work targets **26.1.2**.

Stage gating for pack developers (items, blocks, recipes, GUIs, dimensions, and more).

**Requires:** [Iskandert's Library](https://www.curseforge.com/minecraft/mc-mods/iskanderts-library) + Another Config Manager.

## Heritage

Stage **item** gating did **not** start here:

1. **Iskandert's Utilities** — original datapack surface (`iska_utils:stage_item`, …). Historical pages: [Stage-Items](https://github.com/unfamily/iskandert_utilities/wiki/Stage-Items), [Stage-Actions](https://github.com/unfamily/iskandert_utilities/wiki/Stage-Actions) (and other `Stage-*` on the [Utils wiki](https://github.com/unfamily/iskandert_utilities/wiki)).
2. **Iskandert's Library** — shared stage registry / CRUD (`/iska_lib_stage`), free `load/` paths + `iska_lib:` type aliases (**Library `1.12.0.0.0+`**).
3. **Another Stages** — owns item / recipe / block / GUI **gating** when installed; Library skips its item handler to avoid double-filter. Pre-AS JSON `type` values still work under any `data/<ns>/load/**`.

Stage **CRUD** (add/remove/list/…) and **stage actions** stay on Library / Utilities ([Stage-Actions](https://github.com/unfamily/iskandert_utilities/wiki/Stage-Actions)). This mod adds gating + packdev APIs (Kube managers, JEI, …).

## Packdev docs

Prefer **KubeJS fluent managers** under `AnotherStages.items` / `.recipes` / `.blocks` / `.guis`. Datapack JSON remains fully supported. Stage **queries** are exceptional (script logic only).

**Datapack tip:** any folder under `data/<ns>/load/` is fine if `"type"` matches; recommended subfolders are conventions only. Bundle many rules in one JSON (`restrictions` array). Library `bootstrap.datapack_paths` (KubeJS / Open Loader / Global Packs / zips) are scanned at bootstrap.

- [Stage Items](Stage-Items) — managers → datapack → queries (migrated from Utils / Library)
- [Stage Recipes](Stage-Recipes) — includes [supported mods (recipe lock)](Stage-Recipes#supported-mods-recipe-lock)
- [Stage Blocks](Stage-Blocks)
- [Stage Guis](Stage-Guis) — menu open / force-close / slots

| Version | Support Status |
|--------|---------------|
| 26.1.2 | Supported |
| 1.21.1 | Not yet (coming) |
| 1.20.1 | Not Supported |
| Older Versions | Not Supported |

### Feature matrix (26.1.2)

| Area | Notes |
|------|--------|
| Items | Migrated Utils→Library→AS; managers + JSON; AS adds `recipe_viewer`, `hide_item_name` / `hidden_item_name`, `other_case: ["all"]` |
| Recipes | New in AS (Library bridge API); managers + JSON matchers; JEI hide/overlay |
| Blocks | New in AS; managers + JSON mimic/unbreakable |
| Guis | New in AS; managers + JSON; close on open; slot gates |
| Kube binding | `AnotherStages` only |

## Commands

Stage CRUD stays in Library: `/iska_lib_stage …`  
Another Stages mirror: `/another_stages …` (same CRUD via redirect)  
Manual stage actions: `/another_stages call_action …` (not on Library)
