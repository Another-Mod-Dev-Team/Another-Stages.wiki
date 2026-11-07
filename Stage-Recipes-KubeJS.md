# Stage Recipes — KubeJS

[← Home](Home) · [Datapack (JSON)](Stage-Recipes-Datapack)

## Declarative restrictions

Recipe gating uses datapack JSON (`another_stages:stage_recipe`). Prefer writing files under `data/<namespace>/load/another_stages_recipes/` (or generate them from a KubeJS datapack writer).

## Query bindings

There is no recipe-specific KubeJS event API. Use the shared stage query bindings from scripts:

```js
if (Stages.playerHasStage(player, 'bronze_age')) { /* … */ }
if (Stages.worldHasStage(level, 'global_event')) { /* … */ }
```

Full list: [Stage Items — KubeJS](Stage-Items-KubeJS).
