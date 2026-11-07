# Stage Items

[← Home](Home)

When **Another Stages** is installed it owns item gating. Library no longer applies its own item handler (avoids double-filter). Old pack files keep working.

## KubeJS

Restrictions are still **declarative JSON** (`another_stages:stage_item`). From KubeJS write them under `kubejs/data/...` (or any datapack writer); there is no event API that mutates rules at runtime.

### Query bindings

With **KubeJS** present, scripts get bindings `AnotherStages` and `Stages` (same class):

```js
PlayerEvents.loggedIn(event => {
  const player = event.player
  if (Stages.playerHasStage(player, 'bronze_age')) {
    player.tell('Welcome back to the bronze age')
  }
  if (Stages.teamHasStage(player, 'team_unlock')) {
    // personal + team stages (Library FTB sync)
  }
  if (Stages.worldHasStage(player.level, 'global_event')) {
    // …
  }
  // Optional regex on stage ids
  if (Stages.playerHasStageMatching(player, '^age_')) { /* … */ }
  if (Stages.teamHasStageMatching(player, 'quest_.*')) { /* … */ }
  if (Stages.worldHasStageMatching(player.level, 'event_.*')) { /* … */ }
})
```

| Method | Notes |
|--------|--------|
| `playerHasStage(player, stage)` | Personal stages only |
| `teamHasStage(player, stage)` | Player team stages (Library) |
| `worldHasStage(level, stage)` | World stages |
| `playerHasStageMatching(player, regex)` | Any personal stage id matching regex |
| `teamHasStageMatching(player, regex)` | Any team stage id matching regex |
| `worldHasStageMatching(level, regex)` | Any world stage id matching regex |

Stage **add/remove/list** stay on Library (`/iska_lib_stage …`). Manual `call_action` is on `/another_stages call_action …`.

## Datapack (JSON)

### Types (all accepted)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_item` | Canonical (new packs) |
| `iska_utils:stage_item` | Legacy |
| `iska_lib:stage_item` | Legacy |

**Recommended path:** `data/<namespace>/load/another_stages_items/your_file.json`  
Legacy folder `load/iska_utils_stage_items/` still works.

### Example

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

### Optional fields

- `tooltips` — string array (lang key or literal). Default empty.
- `hide_default_tooltips` — if `true`, clears default item tooltip lines before appending `tooltips`.
- `rv` (alias `viewer`) — recipe-viewer / client presentation when the rule is **active** for the local player.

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

`/iska_lib_stage reload` or `/another_stages reload` reloads stage actions + Another Stages item restrictions.
