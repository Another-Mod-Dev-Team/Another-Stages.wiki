# Stage Items — KubeJS

[← Home](Home) · [Datapack (JSON)](Stage-Items-Datapack)

## Declarative restrictions

Item gating is still **JSON datapack** (`another_stages:stage_item`). From KubeJS you can write those files under `kubejs/data/...` or reload packs; there is no event API that mutates rules at runtime.

## Query bindings (shipped)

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

Stage **add/remove/list** commands remain on Library (`/iska_lib_stage …`).

## Recipe viewer (JEI)

See [Datapack](Stage-Items-Datapack#recipe-viewer-rv) for the `rv` field (`overlay` / `hide` / `partial` / `none`). Overlay uses a lock decoration; `hide` removes the item from JEI while the rule is active for the local player.
