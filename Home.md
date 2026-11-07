# Another Stages

Stage gating for pack developers (items, blocks, recipes, GUIs, dimensions, and more).

**Requires:** [Iskandert's Library](https://github.com/Unfamily/Iskandert-Library) + Another Config Manager.

## Heritage

Stage **item** gating did **not** start here:

1. **Iskandert's Utilities** — original datapack surface (`iska_utils:stage_item`, folder `load/iska_utils_stage_items/`, …).
2. **Iskandert's Library** — shared stage registry / CRUD (`/iska_lib_stage`), free `load/` paths + `iska_lib:` type aliases (**Library `1.12.0.0.0+`**).
3. **Another Stages** — owns item / recipe / block / GUI **gating** when installed; Library skips its item handler to avoid double-filter. Pre-AS JSON `type` values and load folders still work.

Stage **CRUD** (add/remove/list/…) and **stage actions** stay on Library / Utilities. This mod adds gating + packdev APIs (Kube managers, JEI, …).

## Packdev docs

Prefer **KubeJS fluent managers** under `AnotherStages.items` / `.recipes` / `.blocks` / `.guis`. Datapack JSON remains fully supported. Stage **queries** are exceptional (script logic only).

**Datapack tip:** bundle many rules in one JSON file (`restrictions` array) rather than one file per item.

- [Stage Items](Stage-Items) — managers → datapack → queries (migrated from Utils / Library)
- [Stage Recipes](Stage-Recipes)
- [Stage Blocks](Stage-Blocks)
- [Stage Guis](Stage-Guis) — menu open / force-close / slots

| Version | Support Status |
|--------|---------------|
| 26.1.2 | Supported |
| 1.21.1 | Supported |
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
