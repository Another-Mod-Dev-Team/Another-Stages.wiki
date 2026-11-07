# Stage Blocks — Datapack (JSON)

[← Home](Home) · [KubeJS](Stage-Blocks-KubeJS)

## Type

| `type` | Notes |
|--------|--------|
| `another_stages:stage_block` | Canonical |

**Recommended path:** `data/<namespace>/load/another_stages_blocks/your_file.json`

## Example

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

- `mimic` — replacement block for **client appearance** and **loot** while locked (required conceptually; default `minecraft:stone`).
- `unbreakable` — break speed 0 + cancel break when the rule applies.
- Tick stop is best-effort / not guaranteed.

## Reload

`/iska_lib_stage reload` or `/another_stages reload`
