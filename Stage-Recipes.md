# Stage Recipes

[← Home](Home) · [Supported mods ↓](#supported-mods-recipe-lock)

## What this system does

Another Stages can **lock recipes** so that:

1. **Craft / process does not succeed** while the rule applies (empty crafting result; furnace/campfire/crafter **never start** the cook; Unfamily machines that call `RecipeBlockBridge` refuse the recipe).
2. **JEI** can show a red wash + lock badge (`overlay`) or hide the recipe (`hide`).

Entry points for packdevs:

| Entry | Binding / type |
|-------|----------------|
| KubeJS (preferred) | `AnotherStages.recipes.restrict()…` in **`server_scripts`** |
| Datapack JSON | `"type": "another_stages:stage_recipe"` under any `data/<ns>/load/**/*.json` |

Library exposes `RecipeBlockBridge`; Another Stages registers as the provider when installed.

**Vanilla is fully supported** (see [Supported mods](#supported-mods-recipe-lock)). Mod coverage grows over time.

| Feature                                                   | Since                                   |
| --------------------------------------------------------- | --------------------------------------- |
| Library `RecipeBlockBridge` API                           | Library (consumed by Unfamily machines) |
| Datapack `another_stages:stage_recipe` + matchers         | Another Stages 26.1.2                   |
| KubeJS `AnotherStages.recipes`                            | Another Stages 26.1.2                   |
| `recipe_viewer` / overlay corner / tooltips               | Another Stages 26.1.2                   |
| Optional action-bar (`feedback.recipe_blocked_actionbar`) | Another Stages 26.1.2                   |

---

## How a rule is evaluated (read this)

A rule fires only when **all** of the following hold:

1. **Matchers** — every **non-empty** matcher list on the rule must match (**AND**). Empty list = that matcher is ignored.
2. **Not excluded** — recipe id is not in `exclude_recipes`.
3. **Stages** — `stages` + `stages_logic` say the lock is active (`is: false` means “lock while the player/world/team does **not** have this stage”).

**Matchers (AND):**

| Matcher | Matches when… |
|---------|----------------|
| `recipes` | Recipe **registry id** is in the list (e.g. `minecraft:torch`), or `regex:<pattern>`, or `@modid` |
| `recipe_types` | Recipe’s **`RecipeType` registry id** is in the list (e.g. `minecraft:smelting`, `minecraft:crafting`) — **not** the serializer (`crafting_shaped` is wrong); also `regex:` / `@mod` |
| `outputs` | Recipe **result item** (from `Recipe.display()`) matches id / `#tag` / `@mod` / `regex:` |
| `inputs` | At least one placement ingredient item matches id / `#tag` / `@mod` / `regex:` |

**`regex:` entries:** prefix `regex:` then a Java regex. Matched with `Pattern.find()` on the **full id string** (e.g. `minecraft:glass`). Invalid pattern → that entry never hits (no crash). Example: `regex:minecraft:.*_ingot`. Same convention as `AnotherStages.playerHasStageMatching`.

**Wrong assumptions:**

- `outputs: ["minecraft:glass"]` alone → only recipes whose **result** is glass (e.g. sand→glass), **not** every furnace recipe.
- `recipe_types: ["minecraft:smelting"]` alone → **every** smelting recipe.
- `recipe_types` + `outputs` → smelting **and** that result (both required).

**Menus vs machines:**

| Context | Who is checked | Effect of a lock |
|---------|----------------|------------------|
| Crafting table / inventory craft / stonecutter / smithing / recipe book | **Player** opening the menu (`RecipeStageGate.isBlockedForPlayer`) | No result / cannot place recipe |
| Furnace, smoker, blast furnace, campfire, crafter, most mod machines | **Machine process** (`isBlockedForMachine`; often **no owner**) | Recipe **must not start** (no cook progress) |
| Unfamily machines via bridge | Owner UUID when present; world stages without owner still apply | Machine refuses the recipe |

Anything that only crafts when a **player is interacting in a menu** (crafting table style) already uses the **player UUID** — no `MachineOwners` / owner attachment is required. Owner matters for **autonomous process** blocks (furnace-like) and bridge machines.

**No owner is normal** for many process machines. Missing owner does **not** skip stage locks there.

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
  .overlayCorner('top_right')
  .tooltip(Text.translate('another_stages.tooltip.locked_bronze'))
  .hideDefaultTooltips(false)
```

Calling `.restrict()` **enqueues** the builder; at end of script load the rule is committed into the recipe gate (same pool as datapack rules).

If `.id(...)` is omitted → auto-id `another_stages:kjs/recipe/<fingerprint>` (collision → `_2`, `_3`, …).

### Kube method reference

| Kube method | JSON field | Default | What it does |
|-------------|------------|---------|--------------|
| `.restrict()` | (starts a rule) | — | Creates one restriction builder and schedules commit on script flush. Without further matchers the rule matches nothing useful until you set stages + at least one matcher. |
| `.id('ns:path')` | (script rule key) | auto fingerprint id | Stable id for this script rule (reload/replace). Does **not** filter Minecraft recipes; only names the restriction. |
| `.logicAnd()` | `stages_logic: "AND"` | AND if omitted | **All** stage conditions must match their `is` flag for the lock to apply. |
| `.logicOr()` | `stages_logic: "OR"` | — | **Any** one stage condition matching its `is` flag activates the lock. |
| `.stages([...])` | `stages` | empty (= always apply if matchers hit) | List of `{ stage_type, stage, is }`. `stage_type`: `player` (default) \| `world` \| `team`. `is: false` = lock while stage **missing**; `is: true` = lock while stage **present**. |
| `.recipes([...])` | `recipes` / `recipe` | empty (ignored) | AND-filter: recipe registry ids that may be locked. Forms: exact id, `@mod`, `regex:pattern`. Example: `['minecraft:torch']`, `['regex:minecraft:.*_pickaxe']`. |
| `.recipeTypes([...])` | `recipe_types` / `recipe_type` | empty (ignored) | AND-filter: `RecipeType` ids (`minecraft:smelting`, `minecraft:crafting`, `minecraft:blasting`, …). Also `@mod` / `regex:`. Does **not** lock JEI category UIDs that are not recipe types. |
| `.outputs([...])` | `outputs` / `output` | empty (ignored) | AND-filter: result **item** id / `#tag` / `@mod` / `regex:`. Uses recipe display result, not “all recipes in a JEI tab”. |
| `.inputs([...])` | `inputs` / `input` | empty (ignored) | AND-filter: at least one ingredient item must match id / `#tag` / `@mod` / `regex:`. |
| `.excludeRecipes([...])` | `exclude_recipes` | empty | Recipe ids in this list are **never** locked by this rule (exact / `@mod` / `regex:`). |
| `.viewerOverlay()` | `recipe_viewer: "overlay"` | overlay | JEI: keep recipe visible; light red wash + corner lock badge. Does **not** by itself stop crafting (craft is always server-gated when the rule applies). |
| `.viewerHide()` | `recipe_viewer: "hide"` | — | JEI: hide the recipe from the lookup while the rule applies. Craft still blocked server-side. |
| `.overlayCorner('…')` | `overlay_corner` | `top_right` | Badge corner: `top_left` \| `top_right` \| `bottom_left` \| `bottom_right`. Only matters with overlay. |
| `.overlayTopLeft()` / `TopRight` / `BottomLeft` / `BottomRight` | same | — | Shortcuts for `.overlayCorner(...)`. |
| `.tooltip(Text…)` | (component tooltips) | none | Adds one Kube `Component` line on the JEI recipe / badge (in addition to string tooltips). Prefer `Text.translate` / `Text.of`. |
| `.tooltips([...])` | `tooltips` | empty | Replaces string tooltip list (lang key or literal). Non-empty custom tips replace the default “Recipe locked until stage …” line. |
| `.hideDefaultTooltips(bool)` | `hide_default_tooltips` | `false` | `true` = clear JEI’s own recipe tooltips before AS tips are applied. |

[Supported mods (recipe lock) ↓](#supported-mods-recipe-lock)

---

## 2. Datapack (JSON)

| Root | Value |
|------|--------|
| `type` | Must be `another_stages:stage_recipe` |
| Path | Any `data/<namespace>/load/**/*.json` (folder `another_stages_recipes/` is optional convention) |
| Shape | Prefer one file with many objects in `restrictions` |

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

### JSON field reference

| JSON field | Aliases | Default | What it does |
|------------|---------|---------|--------------|
| `stages_logic` | — | `AND` | How `stages` combine: `AND` or `OR` (same meaning as Kube `.logicAnd()` / `.logicOr()`). |
| `stages` | — | empty | Stage conditions. Each entry: `stage_type` (`player`\|`world`\|`team`), `stage` (id string), `is` (boolean). Empty stages ⇒ rule applies whenever matchers hit. |
| `recipes` | `recipe` | empty | See matcher table — registry recipe ids. |
| `recipe_types` | `recipe_type` | empty | See matcher table — `RecipeType` registry ids only. |
| `outputs` | `output` | empty | See matcher table — result item. |
| `inputs` | `input` | empty | See matcher table — ingredients. |
| `exclude_recipes` | — | empty | Ids skipped by this rule. |
| `recipe_viewer` | — | `overlay` | `overlay` = JEI wash+badge; `hide` = remove from JEI. |
| `overlay_corner` | — | `top_right` | Badge corner for overlay mode. |
| `tooltips` | — | empty | String tips (lang key if it translates, else literal). |
| `hide_default_tooltips` | — | `false` | Clear vanilla/JEI tips before AS tips. |

Optional load gates from Library (`mod` / mod conditions on the restriction object) still apply at load time — if the mod is missing the restriction is skipped.

### Recipe viewer (JEI) detail

| `recipe_viewer` | What the player sees |
|-----------------|----------------------|
| `overlay` (default) | Recipe stays listed; red tint; lock badge (`textures/stage_locking/recipe_locked.png`, 16×16) in `overlay_corner`. Hover badge for lock tip. |
| `hide` | Recipe removed from JEI while the rule applies. |

Craft/process enforcement is **always server-side** when the rule applies. REI/EMI are not wired yet.

**JEI tips:** listing only `minecraft:smelting` does not lock blasting/smoking — add those types too if needed. Prefer `recipes: ["mod:exact_id"]` for mod JEI wrappers that do not expose a clean `RecipeHolder`.

### Machines / no owner

- **Crafting-like menus:** gate uses the **player**.
- **Furnace / campfire / crafter / many mod machines:** gate must **stop the recipe from starting**. FastFurnace is covered by a dedicated mixin when present.
- **No owner:** still evaluate stage rules (world stages work). Player-scoped rules without an online owner → **blocked** (fail-closed).

### Offline owners

Player stages + owner offline → **blocked**. World/team stages still resolve via Library SavedData.

### Action-bar feedback (optional)

Default: **silent** (GUI/JEI already show the lock).  
Config `feedback.recipe_blocked_actionbar` (`false` by default): if `true`, online owner gets an action-bar message when a gate fires **and** they have no container menu open (~3s cooldown). Skipped while a GUI is open.

[Supported mods (recipe lock) ↓](#supported-mods-recipe-lock)

---

## 3. Queries (exceptional)

Not part of `restrict()` — script helpers to **read** stages (do not lock recipes by themselves):

```js
if (AnotherStages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (AnotherStages.worldHasStage(level, 'global_event')) { /* … */ }
```

Full query table: [Stage Items → Query](Stage-Items#3-query-bindings-exceptional).

---

## Reload — what each command does

| Command | What it reloads |
|---------|-----------------|
| `/iska_lib_dev reload` | Utils datapack content **and** AS stage JSON (items/recipes/blocks/guis) + Kube soft-reload of `server_scripts` when the stage chain runs |
| `/iska_lib_dev reload stages` | Stage block only (Library stage actions + AS chain) |
| `/iska_lib_stage reload` / `/another_stages reload` | Same AS stage chain (JSON + Kube soft-reload) |
| `/reload` | Full Minecraft datapack reload; AS JSON listeners run with the new `ResourceManager` |
| Edit under `bootstrap.datapack_paths` (e.g. `kubejs/data`) | Picked up on AS `loadAll` via filesystem merge (quick reload / stage reload), not only after full `/reload` |

---

## Supported mods (recipe lock)

Packs/mods whose **craft/process** Another Stages can gate today. Update this table when a new integration lands.

| Mod ID              | Display name                    | How                       | Coverage                                                                                                                                    |
| ------------------- | ------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `minecraft`         | Minecraft (Vanilla)             | Mixins                    | **Full** — crafting (3×3 + inventory 2×2), smelting, blasting, smoking, campfire cooking, stonecutter, smithing, crafter, recipe-book place |
| `fastbench`         | FastWorkbench (Shadows of Fire) | Mixin                     | Crafting bench (no bypass when mixin on)                                                                                                    |
| `fastfurnace`       | FastFurnace (Shadows of Fire)   | Mixin wrap of `getRecipe` | Furnace family (vanilla furnace CachedCheck mixin skipped when FastFurnace is present)                                                      |
| `iska_utils`        | Iskandert's Utilities           | `RecipeBlockBridge`       | Factory, Improved Pattern Crafter, Ancient Tablet / Table craft paths                                                                       |
| `colossal_reactors` | Colossal Reactors               | `RecipeBlockBridge`       | Melter / fuel / coolant / related indexed recipes                                                                                           |
| `rep_ae2_bridge`    | Replication AE2 Bridge          | `RecipeBlockBridge`       | Matter Foundry (and bridge machines that call the bridge)                                                                                   |

JEI overlay/hide follows the same rules when the recipe id resolves.
