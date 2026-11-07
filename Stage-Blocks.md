# Stage Blocks

[← Home](Home)

Lock blocks (break / look / loot) behind stages. Locked blocks can **mimic** another block for client appearance and loot.

Block gating is **new in Another Stages** (not a Utils → Library migrate). Stage CRUD still comes from Library.

| Feature | Since |
|---------|--------|
| Datapack `another_stages:stage_block` | Another Stages 26.1.2 |
| `mimic` / `unbreakable` / messages / tooltips | Another Stages 26.1.2 |
| KubeJS `AnotherStages.blocks` | Another Stages 26.1.2 |

---

## 1. KubeJS (preferred)

```js
AnotherStages.blocks.restrict()
  .id('pack:locked_ores') // optional
  .logicAnd()
  .stages([
    { stage_type: 'player', stage: 'bronze_age', is: false },
  ])
  .blocks(['minecraft:diamond_ore', '#c:ores']) // also @modid / regex:pattern
  .exclude(['minecraft:coal_ore'])
  .mimic('minecraft:stone')
  .unbreakable(true)
  .breakMessage('another_stages.message.block_locked')
  .tooltip(Text.of('Locked until bronze age'))
  .hideDefaultTooltips(false)
```

Auto-id: `another_stages:kjs/block/<fingerprint>`.

---

## 2. Datapack (JSON)

| `type` | Notes |
|--------|--------|
| `another_stages:stage_block` | Canonical |

**Path:** any `data/<namespace>/load/**/*.json` with matching `type` (recommended `another_stages_blocks/` optional).

```json
{
  "type": "another_stages:stage_block",
  "restrictions": [
    {
      "stages_logic": "AND",
      "stages": [
        { "stage_type": "player", "stage": "bronze_age", "is": false }
      ],
      "blocks": ["minecraft:diamond_ore", "#c:ores"],
      "exclude": ["minecraft:coal_ore"],
      "mimic": "minecraft:stone",
      "unbreakable": true,
      "break_message": "another_stages.message.block_locked",
      "tooltips": ["Locked until bronze age"],
      "hide_default_tooltips": false
    }
  ]
}
```

- `blocks` / `exclude` — block id, `#tag`, `@modid`, or `regex:<javaPattern>` (`Pattern.find()` on full block id).
- `mimic` — replacement block for **client appearance** and **loot** while locked (default `minecraft:stone`).
- `unbreakable` — break speed 0 + cancel break when the rule applies.
- Tick stop is best-effort / not guaranteed.

JSON `tooltips` use lang-key / literal strings (Library-style). Kube prefers `.tooltip(Text…)` Components.

---

## 3. Queries (exceptional)

```js
if (AnotherStages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (AnotherStages.teamHasStage(player, 'team_unlock')) { /* … */ }
```

Full table: [Stage Items → Query](Stage-Items#3-query-bindings-exceptional).

---

## Reload

- `/iska_lib_dev reload` — Utils quick reload **and** AS stage JSON + Kube soft-reload
- `/iska_lib_stage reload` or `/another_stages reload` · KubeJS server script reload for script rules
- `/reload` — full datapack reload
