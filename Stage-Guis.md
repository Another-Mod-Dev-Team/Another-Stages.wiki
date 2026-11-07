# Stage Guis

[← Home](Home) · [KubeJS ↑](#1-kubejs-preferred) · [Datapack ↓](#2-datapack-json)

Block opening machine / chest / merchant menus by stage, force-close when stages change, and optionally gate slots.

GUI gating is **new in Another Stages** (not migrated from Utils / Library). Stage CRUD still comes from Library.

`PlayerContainerEvent.Open` is not cancellable: **block open** and **force close** use the same `closeContainer()` path.

---

## 1. KubeJS (preferred)

```js
AnotherStages.guis.restrict()
  .id('pack:no_chest_early') // optional
  .logicAnd()
  .stages([
    { stage_type: 'player', stage: 'bronze_age', is: false },
  ])
  .menus(['net.minecraft.world.inventory.ChestMenu'])
  .menuTypes(['minecraft:generic_9x3', 'minecraft:merchant'])
  .blockOpen(true) // default
  .message('another_stages.tooltip.need_bronze') // lang key or literal
  // Slot limits (menu stays open only if blockOpen(false)):
  .blockedSlots([0, 1, 2])
  .blockedItems(['minecraft:diamond', '#c:ores'])
  .maxSlots(9)
```

Auto-id: `another_stages:kjs/gui/<fingerprint>`.

Villager trades: include `net.minecraft.world.inventory.MerchantMenu` and/or `minecraft:merchant` — no separate trade system.

| JSON | Kube |
|------|------|
| `menus` | `.menus([...])` |
| `menu_types` | `.menuTypes([...])` |
| `block_open` | `.blockOpen(bool)` |
| `message` | `.message(...)` |
| `blocked_slots` | `.blockedSlots([...])` |
| `blocked_items` | `.blockedItems([...])` |
| `max_slots` | `.maxSlots(n)` |

---

## 2. Datapack (JSON)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_gui` | Canonical |

**Path:** any `data/<namespace>/load/**/*.json` with matching `type` (recommended `another_stages_guis/` optional).
Prefer **bundling**: one file, many entries in `restrictions`.

```json
{
  "type": "another_stages:stage_gui",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "menus": ["net.minecraft.world.inventory.ChestMenu"],
      "menu_types": ["minecraft:merchant"],
      "block_open": true,
      "message": "This menu is locked",
      "blocked_slots": [],
      "blocked_items": [],
      "max_slots": 0
    }
  ]
}
```

### Fields

- `menus` — FQCN of `AbstractContainerMenu` (same idea as stage_item `containers_list`); also `regex:` / `@mod` via string match on the class name.
- `menu_types` — `MenuType` registry ids.
- `block_open` — default `true`; close immediately on open when the rule applies.
- `message` — lang key (dotted, no spaces) or literal.
- `blocked_slots` — slot indices that reject clicks (mixin `gui_slots`, config-gated).
- `blocked_items` — id / `#tag` / `@mod` / `regex:` not placeable in the menu content.
- `max_slots` — soft cap on non-player filled slots; excess dropped to the player (`0` = off).

Matching: if both `menus` and `menu_types` are set, either may match. At least one list must be non-empty.

Reload: world start, `/iska_lib_dev reload` (with AS), `/reload`, `/another_stages reload`, `/iska_lib_stage reload`.
