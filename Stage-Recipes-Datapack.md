# Stage Recipes — Datapack (JSON)

[← Home](Home) · [KubeJS](Stage-Recipes-KubeJS)

When Another Stages is installed it registers as the Library `RecipeBlockBridge` provider. Unfamily machines (Utils / Colossal / Rep AE2 Bridge) already call the bridge — no extra mixin required for those.

Vanilla crafting (3×3 + inventory 2×2), furnaces, stonecutter, smithing, crafter, campfire, and recipe-book place are gated via mixins. FastWorkbench / FastFurnace have dedicated optional mixins (no bypass).

## Type

| `type` | Notes |
|--------|--------|
| `another_stages:stage_recipe` | Canonical |

**Recommended path:** `data/<namespace>/load/another_stages_recipes/your_file.json`

## Example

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
      "exclude_recipes": []
    }
  ]
}
```

Matchers (any combination): `recipes` / `recipe`, `recipe_types` / `recipe_type`, `outputs` / `output`, `inputs` / `input` (id, `#tag`, `@modid`).

### Offline owners

If a rule uses **player** stages and the machine owner is offline, the recipe is **blocked** (Phase 2 policy). World/team stages still resolve via Library SavedData.

## Reload

`/iska_lib_stage reload` or `/another_stages reload`
