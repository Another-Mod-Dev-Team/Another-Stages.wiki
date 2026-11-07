# Stage Items — Datapack (JSON)

[← Home](Home) · [KubeJS](Stage-Items-KubeJS)

When **Another Stages** is installed it owns item gating. Library no longer applies its own item handler (avoids double-filter). Old pack files keep working.

## Types (all accepted)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_item` | Canonical (new packs) |
| `iska_utils:stage_item` | Legacy |
| `iska_lib:stage_item` | Legacy |

**Recommended path:** `data/<namespace>/load/another_stages_items/your_file.json`  
Legacy folder `load/iska_utils_stage_items/` still works.

## Example

```json
{
  "type": "another_stages:stage_item",
  "overwritable": true,
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "containers_whitelist": false,
      "containers_list": [],
      "other_case": ["right_click", "left_click", "main_hand", "off_hand"],
      "items": ["minecraft:diamond_sword", "#c:tools", "@ae2"],
      "exclude": ["minecraft:wooden_sword"],
      "consequence": "block_drop",
      "tooltips": [
        "another_stages.tooltip.locked_bronze",
        "Requires bronze age"
      ],
      "hide_default_tooltips": false,
      "rv": "overlay"
    }
  ]
}
```

### New optional fields

- `tooltips` — string array (lang key or literal). Default empty.
- `hide_default_tooltips` — if `true`, clears default item tooltip lines before appending `tooltips`.
- `rv` (alias `viewer`) — recipe-viewer / client presentation when the rule is **active** for the local player. See below.

### Recipe viewer (`rv`)

| Value | Behavior |
|-------|----------|
| `overlay` (default) | Lock icon overlay on the item (inventory + JEI) + locked tooltip |
| `partial` | Darken + barrier overlay (generic “blocked” look) |
| `hide` | Remove from JEI ingredient list while the rule applies |
| `none` | No RV presentation (enforcement still runs server-side) |

Stages are synced to the client for overlays/hide. REI/EMI are not wired yet (JEI only when present).

### Unchanged fields

`stages_logic`, `stages`, `containers_*`, `items`, `exclude`, `other_case`, `consequence`, `if` / `DEF_OR` / `DEF_AND`, mod gates — same semantics as Library stage items.

## Reload

`/iska_lib_stage reload` (or `/another_stages reload`) reloads stage actions + Another Stages item restrictions.
