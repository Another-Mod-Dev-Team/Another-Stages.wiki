# Kube Stage API (`AnotherStages.*`)

[← Home](Home) · [Stage-Runtime](Stage-Runtime) · [Stage-Items](Stage-Items)

**Canonical catalog** of the KubeJS binding `AnotherStages`: **query**, **mutate**, and **registerStage** helpers. Use them with normal JavaScript control flow (`if` / `else` / `for` / `while` / …) in **`server_scripts`**.

These call **IskaLib `StageRegistry` only**. They are **not** KubeJS’s built-in stage system — do not mix the two.

| Feature | Since |
|---------|--------|
| Query / mutate binding | Another Stages 0.1.0.0.0 |
| `registerStage` / `registerStages` | Another Stages 0.1.0.0.0 |

---

## Two systems (do not confuse)

| System | What it is | Where |
|--------|------------|--------|
| **Script control flow** | Classic JS: `if`, `else`, `for`, `for…of`, `while`, `&&` / `\|\|` / `!`, early `return` — with `AnotherStages.playerHasStage` / `addPlayerStage` / … | **This page** |
| **Restriction managers** | Persistent gating rules: `.logicAnd()` / `.logicOr()` / `.logicDefOr()` / `.logicDefAnd()` / `.stages([...])` / `.when([...], …)` (and JSON equivalents) | [Stage-Items](Stage-Items), [Stage-Recipes](Stage-Recipes), [Stage-Blocks](Stage-Blocks), [Stage-Guis](Stage-Guis) |
| **JSON Stage Actions** | Datapack actions on stage add/remove | [Stage-Actions](Stage-Actions) |
| **Lifecycle / commands** | `stageChanged`, `call_action`, sync | [Stage-Runtime](Stage-Runtime) |

Fluent `.logic*` / `.stages` / `.when` remain **fully valid** — they define rules that re-evaluate over time (server + JEI/client). Script `if` / `for` is for **one-shot or reactive** logic when you already have a `player` / `level`. Both coexist.

You need a live `player` or `level` from an event (or command context). Bare top-level script load has neither — do not call query/mutate there without one.

---

## Full example (classic JS control flow)

```js
// server_scripts — any server event that gives a player
PlayerEvents.loggedIn(event => {
  const player = event.player
  const level = player.level

  if (AnotherStages.playerHasStage(player, 'bronze_age')) {
    // already unlocked
  } else {
    AnotherStages.addPlayerStage(player, 'bronze_age')
  }

  if (AnotherStages.worldHasStage(level, 'raid_week')
      && !AnotherStages.teamHasStage(player, 'raid_ready')) {
    AnotherStages.setTeamStage(player, 'raid_ready', true)
  }

  for (const id of ['tool_wood', 'tool_stone', 'tool_bronze']) {
    if (!AnotherStages.playerHasStage(player, id)) {
      AnotherStages.addPlayerStage(player, id, true) // hideLog
    }
  }

  let n = 0
  while (n < 3 && !AnotherStages.playerHasStageMatching(player, '^quest_')) {
    // … pack-specific loop body …
    n++
  }
})

AnotherStagesEvents.stageChanged(event => {
  if (event.stageType === 'player' && event.added && event.stage === 'bronze_age') {
    AnotherStages.addPlayerStage(event.player, 'bronze_tools', true)
  }
})
```

---

## Query methods

All return `boolean`. Read-only. `null` / empty stage / missing server context → `false`.

### `AnotherStages.playerHasStage(player, stage)`

| | |
|--|--|
| **What it does** | `true` if the player has that **personal** stage id |
| **Default / null** | `player == null` or blank `stage` → `false` |
| **Accepted** | `Player`, stage id string |
| **How it combines** | Use with `&&` / `\|\|` / `!` / `if` / loops like any boolean |
| **Side effects** | None |
| **Does *not* do** | Does **not** check team or world stages |

### `AnotherStages.teamHasStage(player, stage)`

| | |
|--|--|
| **What it does** | `true` if the player's **current** shop/FTB team has that stage (Library team stages) |
| **Default / null** | Invalid player/stage → `false` |
| **Accepted** | `Player`, stage id string |
| **How it combines** | Same as other booleans |
| **Side effects** | None |
| **Does *not* do** | Does **not** check personal stages; needs a resolved team |

### `AnotherStages.worldHasStage(level, stage)`

| | |
|--|--|
| **What it does** | `true` if the **world** has that stage |
| **Default / null** | `level == null` or blank `stage` → `false` |
| **Accepted** | `Level` (server level in practice), stage id string |
| **How it combines** | Same as other booleans |
| **Side effects** | None |
| **Does *not* do** | Does **not** check player/team |

### `AnotherStages.playerHasStageMatching(player, regex)`

| | |
|--|--|
| **What it does** | `true` if **any** personal stage id matches the regex (`Pattern.find`) |
| **Default / null** | Non-server player / blank / invalid regex → `false` |
| **Accepted** | `Player` (server), Java regex string |
| **How it combines** | Same as other booleans |
| **Side effects** | None |
| **Does *not* do** | Does **not** grant stages; invalid pattern never throws to the packdev script (returns `false`) |

### `AnotherStages.teamHasStageMatching(player, regex)`

| | |
|--|--|
| **What it does** | `true` if any of the player's **team** stage ids match the regex |
| **Default / null** | Same failure → `false` as player matching |
| **Accepted** | `Player` (server), Java regex string |
| **How it combines** | Same as other booleans |
| **Side effects** | None |
| **Does *not* do** | Does **not** match personal/world ids |

### `AnotherStages.worldHasStageMatching(level, regex)`

| | |
|--|--|
| **What it does** | `true` if any **world** stage id matches the regex |
| **Default / null** | Non-server level / blank / invalid regex → `false` |
| **Accepted** | `Level` (server), Java regex string |
| **How it combines** | Same as other booleans |
| **Side effects** | None |
| **Does *not* do** | Does **not** match player/team ids |

---

## Mutate methods — player

All call Library `StageRegistry`. On success: hooks, JSON Stage Actions, S2C sync, and `AnotherStagesEvents.stageChanged` still run (nested mutators inside a `stageChanged` handler do **not** re-post the event — anti-recursion). Returns `boolean` (`false` on client / invalid args).

### `AnotherStages.addPlayerStage(player, stage[, hideLog])`

| | |
|--|--|
| **What it does** | Grants a **personal** stage |
| **Default** | `hideLog = false` |
| **Accepted** | `Player`, stage id; optional boolean `hideLog` |
| **How it combines** | Use after `if (!playerHasStage(…))` or inside loops |
| **Side effects** | Hooks / Stage Actions / `stageChanged` / client sync. `hideLog=true` skips Library INFO log only |
| **Does *not* do** | Does **not** add team/world stages |

### `AnotherStages.removePlayerStage(player, stage[, hideLog])`

| | |
|--|--|
| **What it does** | Revokes a personal stage |
| **Default** | `hideLog = false` |
| **Accepted** | Same as add |
| **How it combines** | Same |
| **Side effects** | Same family as add |
| **Does *not* do** | Does **not** clear team/world |

### `AnotherStages.setPlayerStage(player, stage, value)`

| | |
|--|--|
| **What it does** | `true` → add, `false` → remove |
| **Default** | — |
| **Accepted** | `Player`, stage id, boolean |
| **How it combines** | Useful when a flag is already computed |
| **Side effects** | Same as add/remove |
| **Does *not* do** | Does **not** accept a third hideLog arg (use add/remove for that) |

---

## Mutate methods — world

### `AnotherStages.addWorldStage(level, stage)`

| | |
|--|--|
| **What it does** | Grants a **world** stage |
| **Default / null** | Invalid level/stage → `false` |
| **Accepted** | `Level`, stage id |
| **How it combines** | Same boolean / `if` / loop patterns |
| **Side effects** | Hooks / Stage Actions / `stageChanged` (player may be null on the event) / sync |
| **Does *not* do** | Does **not** grant personal/team |

### `AnotherStages.removeWorldStage(level, stage)`

| | |
|--|--|
| **What it does** | Revokes a world stage |
| **Default / null** | Invalid → `false` |
| **Accepted** | `Level`, stage id |
| **How it combines** | Same |
| **Side effects** | Same family as add |
| **Does *not* do** | — |

### `AnotherStages.setWorldStage(level, stage, value)`

| | |
|--|--|
| **What it does** | `true` → add, `false` → remove |
| **Accepted** | `Level`, stage id, boolean |
| **Side effects** | Same as add/remove |
| **Does *not* do** | — |

---

## Mutate methods — team

### `AnotherStages.addTeamStage(player, stage)` / `removeTeamStage` / `setTeamStage`

| | |
|--|--|
| **What it does** | Add / remove / set a stage on the player's **current** team (Library `team_player` path) |
| **Default / null** | Non-server player / no server / blank stage → `false` |
| **Accepted** | `Player`, stage id; `setTeamStage` also takes boolean `value` |
| **How it combines** | Prefer these over named-team helpers when FTB/shop team sync is on |
| **Side effects** | Same mutate family |
| **Does *not* do** | Does **not** change personal stages; fails if the player has no team |

### `AnotherStages.addNamedTeamStage(level, teamName, stage)` / `removeNamedTeamStage`

| | |
|--|--|
| **What it does** | Add / remove a stage on an explicit team key/name (Library `team <name>`) |
| **Default / null** | Blank team/stage/level → `false` |
| **Accepted** | `Level`, team name string, stage id |
| **How it combines** | Use when you already know the team key |
| **Side effects** | Same mutate family |
| **Does *not* do** | Prefer `addTeamStage(player, …)` when the acting player’s team is the target |

---

## Catalog — `registerStage` / `registerStages`

### `AnotherStages.registerStage(stageType, stage)`

| | |
|--|--|
| **What it does** | Registers a stage id for **typed Tab suggestions** (`/iska_lib_stage add\|remove …`) |
| **Default / null** | Invalid type/id ignored |
| **Accepted** | `stageType`: `player` / `world` / `team` (`team_player` → `team`); stage id string |
| **How it combines** | Unions with datapack `iska_lib:known_stages` and other contributors |
| **Side effects** | Memory catalog; Kube regs persist for the process until cleared/reload patterns apply |
| **Does *not* do** | Does **not** grant the stage to anyone; **no** `/register_stage` command |

### `AnotherStages.registerStages(stageType, stages)`

| | |
|--|--|
| **What it does** | Batch of `registerStage` for one typed branch |
| **Accepted** | `stageType`, collection/array of ids |
| **Side effects** | Same as single register |
| **Does *not* do** | Does **not** grant stages |

Datapack alternative and Stage Generator export: [Stage-Runtime — registerStage](Stage-Runtime#binding--registerstage-tab-catalog), [Stage-Generator](Stage-Generator#known-stages-tab-catalog).

---

## Mapping note (JSON logics ↔ JS)

| Restriction / JSON idea | Script-flow equivalent (this page) |
|-------------------------|-------------------------------------|
| `stages_logic: AND` + several `is: true` | `a && b && c` with `playerHasStage` / `worldHasStage` / … |
| `is: false` (lock while missing) | `!AnotherStages.playerHasStage(player, '…')` |
| `OR` | `a \|\| b` |
| `DEF_*` + `.when([i], …)` branches | Nested `if` / separate blocks for **script** reactions — **not** a replacement for persistent restrict rules |

For **gating** items/recipes/blocks/guis that must stay active and show in JEI, keep using [Stage-Items](Stage-Items) (and sibling) managers or datapack JSON.

---

## See also

- [Stage-Runtime](Stage-Runtime) — `stageChanged`, `call_action`, client sync, reload
- [Stage-Items](Stage-Items) — restriction fluent (`.logic*` / `.when`) still valid
- [Stage-Recipes](Stage-Recipes) · [Stage-Blocks](Stage-Blocks) · [Stage-Guis](Stage-Guis)
- [Stage-Actions](Stage-Actions) — JSON actions on add/remove
