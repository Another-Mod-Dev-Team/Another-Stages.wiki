# Stage Items

[← Home](Home)

Restrict items based on player, team, or world stages.

### Heritage

Same feature as the old Utils / Library wiki ([Stage-Items](https://github.com/unfamily/iskandert_utilities/wiki/Stage-Items)):

1. **Utilities** — `iska_utils:stage_item` (any `load/**`; recommended `load/iska_utils_stage_items/`).
2. **Library `1.12.0.0.0+`** — alias `iska_lib:stage_item`.
3. **Another Stages** — owns gating when installed (Library skips its handler). Old packs keep working without edits.

Canonical new type: `another_stages:stage_item`. **Path:** any `data/<ns>/load/**/*.json` with matching `type` (subfolders are conventions only).

| Feature | Since |
|---------|--------|
| Core JSON gating (`stages`, `items`, `exclude`, containers, `other_case`, consequences, DEF_*) | Utilities → Library (see [old wiki](https://github.com/unfamily/iskandert_utilities/wiki/Stage-Items)); still valid; **moved to Another Stages** when AS is installed |
| Types `iska_utils:stage_item` / `iska_lib:stage_item` | Pre-AS (legacy, still accepted) |
| Mod conditions on load JSON | Utilities **3.5.0.0.0+** (still valid); owned by AS when installed |
| Datapack `another_stages:stage_item` | Another Stages 26.1.2 |
| KubeJS fluent managers (`AnotherStages.items`) | Another Stages 26.1.2 |
| `tooltips` / `hide_default_tooltips` | Another Stages 26.1.2 |
| `recipe_viewer` (`overlay` / `hardcore` / `hide`) | Another Stages 26.1.2 |
| `hide_item_name` / `hidden_item_name` (Unfamiliar or custom) | Another Stages 26.1.2 |
| `other_case: ["all"]` shorthand | Another Stages 26.1.2 |

`overwritable` is obsolete and ignored if present.

---

## 1. KubeJS (preferred)

Binding: **`AnotherStages` only** (no `Stages` alias). Put restrictions in **`server_scripts`**.

### Classic AND

```js
AnotherStages.items.restrict()
  .id('pack:bronze_swords') // optional; otherwise auto-id
  .logicAnd()
  .stages([
    { stage_type: 'player', stage: 'bronze_age', is: false },
  ])
  .items(['minecraft:diamond_sword', '#c:tools', '@ae2'])
  .exclude(['minecraft:wooden_sword'])
  .rightClick().mainHand()
  // or .otherCaseAll()
  .blockDrop()
  .tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
  .tooltip(Text.of('Requires bronze age'))
  .hideDefaultTooltips(false)
  .viewerOverlay() // or .viewerHardcore() / .viewerHide()
  .hideItemName(true) // default: Unfamiliar Item (red); false = real name + lock chars
  .hiddenItemName(Text.translate('pack.custom.locked_name')) // optional custom name
```

Prefer **bundled** datapack files (one JSON, many `restrictions`) when not using Kube.

Auto-id form: `another_stages:kjs/item/<fingerprint>` (collisions get `_2`, `_3`, …).

### DEF_OR (branches)

Indices in `.when([...], …)` match positions in `.stages([...])` (same model as JSON `if` / `conditions`).

```js
AnotherStages.items.restrict()
  .id('pack:def_or_demo')
  .logicDefOr()
  .stages([
    { stage_type: 'player', stage: 'example_stage', is: false },       // 0
    { stage_type: 'world', stage: 'example_world_stage', is: false }, // 1
    { stage_type: 'player', stage: 'admin', is: true },               // 2
  ])
  .when([0], branch => branch
    .containersWhitelist(true)
    .containers(['net.namespace.inventory.container.ExampleCraftingContainer'])
    .items(['minecraft:diamond_sword'])
    .drop()
  )
  .when([1], branch => branch
    .containers(['net.namespace.inventory.container.ExampleChestContainer'])
    .rightClick().leftClick()
    .items(['minecraft:nether_star'])
    .blockDelete()
  )
```

`.logicDefAnd()` + several `.when(...)` requires every branch to pass.

### Verb ↔ JSON

| JSON | Kube verb |
|------|-----------|
| `other_case: ["right_click"]` | `.rightClick()` |
| `left_click` | `.leftClick()` |
| `main_hand` | `.mainHand()` |
| `off_hand` | `.offHand()` |
| `other_case: ["all"]` | `.otherCaseAll()` |
| `consequence: "drop"` | `.drop()` |
| `delete` | `.delete()` |
| `block` | `.block()` |
| `block_drop` | `.blockDrop()` |
| `block_delete` | `.blockDelete()` |
| `recipe_viewer: "overlay"` | `.viewerOverlay()` |
| `hardcore` | `.viewerHardcore()` |
| `hide` | `.viewerHide()` |
| `hide_item_name: true` (default) | `.hideItemName(true)` |
| `hide_item_name: false` | `.hideItemName(false)` / `.showRealName()` |
| `hidden_item_name` | `.hiddenItemName(Text…)` / `.hiddenItemName('lang.or.literal')` |
| `stages_logic: "AND"` | `.logicAnd()` (default if omitted) |
| `OR` / `DEF_OR` / `DEF_AND` | `.logicOr()` / `.logicDefOr()` / `.logicDefAnd()` |

Multiple other-case verbs = union (same as a JSON list).

### Tooltips (Kube)

Use KubeJS `Text` / `Component` — not JSON string heuristics:

```js
.tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
.tooltip(Text.of('Requires bronze age'))
.hideDefaultTooltips(false)
```

Optional `.tooltips(['lang.key', 'literal'])` mirrors datapack string arrays.

### Arrays

Wherever JSON has an array, the builder takes an array: `.stages([...])`, `.items([...])`, `.exclude([...])`, `.containers([...])`, `.tooltips([...])`.

---

## 2. Datapack (JSON)

### Types (all accepted)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_item` | Canonical (new packs) |
| `iska_utils:stage_item` | Legacy |
| `iska_lib:stage_item` | Legacy |

**Path:** any `data/<namespace>/load/**/*.json` with a matching `type` (recommended `another_stages_items/` or legacy `iska_utils_stage_items/` — conventions only).

### Example

```json
{
  "type": "another_stages:stage_item",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "containers_whitelist": false,
      "containers_list": [],
      "other_case": ["all"],
      "items": ["minecraft:diamond_sword", "#c:tools", "@ae2"],
      "exclude": ["minecraft:wooden_sword"],
      "consequence": "block_drop",
      "tooltips": [
        "another_stages.tooltip.locked_bronze",
        "Requires bronze age"
      ],
      "hide_default_tooltips": false,
      "hide_item_name": true,
      "hidden_item_name": "",
      "recipe_viewer": "overlay"
    }
  ]
}
```

### Optional fields

- `tooltips` — string array (lang key if dotted with no spaces, otherwise literal).
- `hide_default_tooltips` — clear default tooltip lines before appending custom ones.
- `hide_item_name` — default `true`. When the item stays visible (`overlay` / `hardcore`), replace the display name. Set `false` to keep the real name with lock characters.
- `hidden_item_name` — optional custom name when hiding (lang key or literal, same rules as tooltip strings). Empty = red **Unfamiliar Item**. Kube: `.hiddenItemName(Text…)` takes priority.
- `recipe_viewer` — `overlay` (default), `hardcore`, or `hide` (no aliases).
- `other_case: ["all"]` — expands to right/left click + main/off hand.

### Recipe viewer (JEI)

| Value | Behavior |
|-------|----------|
| `overlay` (default) | Item stays visible + lock overlay (`textures/stage_locking/stage_locked.png`, 24×24) + locked tooltip |
| `hardcore` | Real item model is never shown: replaced by the flat 2D lock (`textures/stage_locking/stage_locked_hardcore.png`) in GUI, JEI, hand, item frames, pedestals |
| `hide` | Removed from JEI ingredient list while the rule applies |

**Display name** (when `overlay` / `hardcore` and `hide_item_name` is true):

- Custom `hidden_item_name` / `.hiddenItemName(...)` if set
- Else red **Unfamiliar Item**

Custom `tooltips` / component tooltips replace the default “locked until stage …” line. Stages sync to the client for overlays/hide. REI/EMI not wired yet.

### Logic

- `AND` — all stage conditions must match  
- `OR` — any stage condition  
- `DEF_OR` / `DEF_AND` — use `if[]` with `conditions` indices into `stages[]`

### Items / exclude

Each entry: item id, `#tag`, `@modid`, or `regex:<javaPattern>` (`Pattern.find()` on full item id; invalid pattern = no hit).

### Consequences

`drop`, `delete`, `block`, `block_drop`, `block_delete`.

### DEF_OR example

```json
{
  "type": "another_stages:stage_item",
  "restrictions": [
    {
      "stages_logic": "DEF_OR",
      "stages": [
        { "stage_type": "player", "stage": "example_stage", "is": false },
        { "stage_type": "world", "stage": "example_world_stage", "is": false },
        { "stage_type": "player", "stage": "admin", "is": true }
      ],
      "if": [
        {
          "conditions": [0],
          "containers_whitelist": true,
          "containers_list": ["net.namespace.inventory.container.ExampleCraftingContainer"],
          "items": ["minecraft:diamond_sword"],
          "consequence": "drop"
        },
        {
          "conditions": [1],
          "containers_list": ["net.namespace.inventory.container.ExampleChestContainer"],
          "other_case": ["right_click", "left_click"],
          "items": ["minecraft:nether_star"],
          "consequence": "block_delete"
        }
      ]
    }
  ]
}
```

---

## 3. Query bindings (exceptional)

Prefer managers for pack gating. Queries are for rare script logic:

```js
if (AnotherStages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (AnotherStages.teamHasStage(player, 'team_unlock')) { /* … */ }
if (AnotherStages.worldHasStage(player.level, 'global_event')) { /* … */ }
if (AnotherStages.playerHasStageMatching(player, '^age_')) { /* … */ }
```

| Method | Notes |
|--------|--------|
| `playerHasStage(player, stage)` | Personal stages only |
| `teamHasStage(player, stage)` | Player team stages (Library) |
| `worldHasStage(level, stage)` | World stages |
| `*HasStageMatching(..., regex)` | Any matching stage id |

Stage CRUD stays on Library (`/iska_lib_stage …`). Manual actions: `/another_stages call_action …`.

---

## Reload

- `/iska_lib_dev reload` — Utils quick reload **and** AS stage JSON + Kube soft-reload
- `/iska_lib_stage reload` or `/another_stages reload` — datapack restrictions
- `/reload` — full datapack reload  
KubeJS script reload re-runs `server_scripts` (script rules cleared then re-committed).
