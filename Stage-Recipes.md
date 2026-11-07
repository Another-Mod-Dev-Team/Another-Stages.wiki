# Stage Recipes

[← Home](Home)

Recipe **gating rules** are an Another Stages feature. The shared `RecipeBlockBridge` API lives in **Iskandert's Library**; when AS is installed it registers as the provider. Unfamily machines (Utils / Colossal / Rep AE2 Bridge) already call that bridge.

Vanilla crafting (3×3 + inventory 2×2), furnaces, stonecutter, smithing, crafter, campfire, and recipe-book place are gated via mixins. FastWorkbench / FastFurnace have optional mixins (no bypass).

| Feature | Since |
|---------|--------|
| Library `RecipeBlockBridge` API | Library (consumed by Unfamily machines) |
| Datapack `another_stages:stage_recipe` + matchers | Another Stages 26.1.2 |
| KubeJS `AnotherStages.recipes` | Another Stages 26.1.2 |
| `recipe_viewer` (`overlay` / `hide`) + `overlay_corner` + tooltips | Another Stages 26.1.2 |

---

## 1. KubeJS (preferred)

```js
AnotherStages.recipes.restrict()
  .id('pack:bronze_smelting') // optional
  .logicAnd()
  .stages([
    { stage_type: 'player', stage: 'bronze_age', is: false },
  ])
  .recipes(['minecraft:iron_pickaxe'])
  .recipeTypes(['minecraft:smelting'])
  .outputs(['minecraft:iron_ingot'])
  .inputs(['#c:ores'])
  .excludeRecipes([])
  .viewerOverlay() // default; or .viewerHide()
  .overlayCorner('top_right') // or .overlayTopLeft() / TopRight / BottomLeft / BottomRight
  .tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
  .hideDefaultTooltips(false)
```

Auto-id: `another_stages:kjs/recipe/<fingerprint>`.

Logic verbs: `.logicAnd()` / `.logicOr()`.

| JSON | Kube verb |
|------|-----------|
| `recipe_viewer: "overlay"` | `.viewerOverlay()` |
| `hide` | `.viewerHide()` |
| `overlay_corner` | `.overlayCorner('…')` / `.overlayTopLeft()` etc. |
| `tooltips` / Component tips | `.tooltips([...])` / `.tooltip(Text…)` |
| `hide_default_tooltips` | `.hideDefaultTooltips(bool)` |

---

## 2. Datapack (JSON)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_recipe` | Canonical |

**Path:** `data/<namespace>/load/another_stages_recipes/your_file.json`  
Prefer **bundling**: one file, many entries in `restrictions`.

```json
{
  "type": "another_stages:stage_recipe",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "recipes": ["minecraft:iron_pickaxe"],
      "recipe_types": ["minecraft:smelting"],
      "outputs": ["minecraft:iron_ingot"],
      "inputs": ["#c:ores"],
      "exclude_recipes": [],
      "recipe_viewer": "overlay",
      "overlay_corner": "top_right",
      "tooltips": ["Requires bronze age"],
      "hide_default_tooltips": false
    }
  ]
}
```

Matchers (any combination): `recipes` / `recipe`, `recipe_types` / `recipe_type`, `outputs` / `output`, `inputs` / `input` (id, `#tag`, `@modid`).

### Recipe viewer (JEI)

| Value | Behavior |
|-------|----------|
| `overlay` (default) | Recipe stays visible; light red wash over the layout + badge in a corner (`textures/stage_locked.png` 24×24, or `stage_fish.png` 32×32 on 1 April). No progress-bar / arrow placement. |
| `hide` | Recipe hidden entirely in JEI while the rule applies |

- `overlay_corner` — `top_left` \| `top_right` (default) \| `bottom_left` \| `bottom_right`.
- `tooltips` — lang key or literal (same rules as stage items).
- `hide_default_tooltips` — clear JEI recipe tooltips before appending custom / stage lock lines.
- Custom tooltips replace the default “Recipe locked until stage …” line when present. Hover the corner badge for the default lock tip.

Craft enforcement remains server-side. REI/EMI not wired yet.

### Offline owners

If a rule uses **player** stages and the machine owner is offline, the recipe is **blocked**. World/team stages still resolve via Library SavedData.

---

## 3. Queries (exceptional)

```js
if (AnotherStages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (AnotherStages.worldHasStage(level, 'global_event')) { /* … */ }
```

Full table: [Stage Items → Query](Stage-Items#3-query-bindings-exceptional).

---

## Reload

`/iska_lib_stage reload` or `/another_stages reload` · KubeJS server script reload for script rules.
