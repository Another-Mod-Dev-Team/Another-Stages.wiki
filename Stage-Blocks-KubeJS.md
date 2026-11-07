# Stage Blocks — KubeJS

[← Home](Home) · [Datapack (JSON)](Stage-Blocks-Datapack)

## Declarative restrictions

Block gating uses datapack JSON (`another_stages:stage_block`). Prefer `data/<namespace>/load/another_stages_blocks/`.

## Query bindings

No block-specific KubeJS event API. Use shared stage queries:

```js
if (Stages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (Stages.teamHasStage(player, 'team_unlock')) { /* … */ }
```

Full list: [Stage Items — KubeJS](Stage-Items-KubeJS).
