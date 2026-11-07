# Another Stages

Stage gating for pack developers (items, blocks, recipes, GUIs, dimensions, and more).

**Requires:** [Iskandert's Library](https://github.com/Unfamily/Iskandert-Library) + Another Config Manager.

## Packdev docs

Prefer **KubeJS fluent managers** under `AnotherStages.items` / `.recipes` / `.blocks` / `.guis`. Datapack JSON remains fully supported. Stage **queries** are exceptional (script logic only).

**Datapack tip:** bundle many rules in one JSON file (`restrictions` array) rather than one file per item.

- [Stage Items](Stage-Items) — managers → datapack → queries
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
| Items | Managers + JSON; `recipe_viewer`; `hide_item_name` / `hidden_item_name`; `other_case: ["all"]` |
| Recipes | Managers + JSON matchers; JEI hide/overlay |
| Blocks | Managers + JSON mimic/unbreakable |
| Guis | Managers + JSON; close on open; slot gates |
| Kube binding | `AnotherStages` only |

## Commands

Stage CRUD stays in Library: `/iska_lib_stage …`  
Another Stages mirror: `/another_stages …` (same CRUD via redirect)  
Manual stage actions: `/another_stages call_action …` (not on Library)
