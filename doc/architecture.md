# AlifeCompanions Architecture

## Summary

AlifeCompanions adds two recruitable companions with permadeath: Anna, a Duty sniper at Rostok's Bar, and Mila, a mercenary at Dead City.
Each is a character with a profile, dialogs, rank, accuracy and immunities. The mod spawns her at her smart terrain and hands her to Anomaly's companion system once recruited.
The mod acts on the game in four ways:
- Spawn: `alife():create` places a missing companion at her default smart terrain, a few seconds after the first update of a load.
- Recruit: her dialogs check Duty goodwill or the hire money, then call vanilla `dialogs_axr_companion.become_actor_companion`.
- Permadeath: her death writes a flag on the actor's server object, and a dead companion never spawns again.
- Teleport: MCM buttons move her to the player or the player to her, across levels.

It runs on engine events: the first update of a load, an NPC death, a dialog, an MCM button. It builds on xlibs and on the vanilla companion scripts.

```
first update -> spawn check per companion -> alife():create at her smart terrain
dialog -> zzz_ac_dialogs precondition -> become_actor_companion
npc_on_death_callback -> set_dead -> the actor's save variable -> a PDA tip
```

## Glossary

- Companion: an entry of `zzz_ac_data.COMPANIONS`, keyed `anna` or `mila`, with her section, faction, default smart terrain and level, and her recruit rule.
- Section: `stalker_duty_girl` or `stalker_merc_girl`, the creature section `mod_system_companions.ltx` defines. Its `story_id` has the same name.
- Recruit rule: `goodwill` with a faction and a threshold (Anna, Duty, 2000), or `money` with a cost (Mila, 100,000).
- Permadeath flag: the save variable `ac_dead_<id>` on the actor's server object, read by `is_dead` and written by `set_dead`.
- Session mark: `spawned_this_session[id]`, set once a load has made its spawn decision for a companion.

## Core model

- A companion exists in the world, does not exist, or is dead. `find_companion` answers the first by story id, then by a scan of every server object for her section.
- A companion who does not exist and is not dead spawns once per load, when she is enabled and auto-spawn is on.
- Recruiting goes through vanilla's companion system. After it, the companion is a vanilla companion with the vanilla controls.
- Death is final until the debug reset clears the flag.

## Principles

- Data apart from logic. `zzz_ac_data.script` holds the companions, the timing and the messages, and the logic modules read it.
- Vanilla systems first. Recruiting, dismissing and following use `dialogs_axr_companion`, and the characters use the vanilla profile and dialog files through DLTX.
- State on the save. The permadeath flag lives on the actor's server object and survives a load.

## Boundaries

```
xray-monolith (C++): alife():create, TeleportObject, ChangeLevel, the dialog manager, se_save_var and se_load_var
  -> anomaly scripts: dialogs_axr_companion (recruit and dismiss), SIMBOARD (the smart terrains), news_manager (the PDA tips)
    -> AlifeCompanions: zzz_ac (spawn, teleport, permadeath), zzz_ac_dialogs (the recruit checks), zzz_ac_mcm (the settings and buttons), zzz_ac_data (the definitions)
  -> configs: mod_system_companions.ltx (the sections, profiles and dialogs through DLTX), the character, profile and dialog XML
xlibs: xlog (the logger), xmcm (the config), xcreature (the companion check), xlevel (the vertex and level reads), xconst (the invalid vertex id), xstring (the message templates),
  the gate's dependencies
```

- `zzz_ac_dialogs` owns the recruit decision, and `zzz_ac` owns the companion's place in the world and her death.
- `zzz_ac_mcm` holds settings and forwards the buttons to `zzz_ac`.

## Container: the MCM tree

The container level is the MCM tree in `zzz_ac_mcm.script`, 1:1 in grouping, order and names.

```
tab              page      module                     trigger
AlifeCompanions  General   zzz_ac                     on_option_change
                 Anna      zzz_ac, zzz_ac_mcm         the first update, the buttons
                 Mila      zzz_ac, zzz_ac_mcm         the first update, the buttons
```

## Runtime

```
actor_on_first_update -> a time event after spawn_delay_sec -> spawn_companions -> per companion: session mark, enabled, auto-spawn, dead, exists
  -> _try_spawn_delayed, staggered by spawn_stagger_sec -> spawn_at_default -> her smart terrain, or near the player on her default level -> alife():create
npc_on_death_callback -> on_npc_death -> her section matched -> set_dead -> the "has fallen" PDA tip
dialog precondition -> can_recruit or is_recruit_blocked or is_companion -> dialog action add_companion (money taken) or remove_companion
MCM button -> teleport_to_player, teleport_to_companion or reset_death
zzz_ac.on_game_start: the config -> the log level -> the version line; _ac_init.on_game_start: the asserts, the platform line, the update checks
```

- A level change reloads the Lua state. `spawned_this_session` empties, and the spawn check runs again on each level.
- `teleport_to_player` moves an existing companion with `TeleportObject`, and creates her at the player when she does not exist.
- `teleport_to_companion` moves the player with `set_actor_position` on the same level, and with `ChangeLevel` across levels.

## Rules and invariants

- `spawn_at` and `teleport_to_player` refuse a dead companion. `teleport_to_companion` reads no flag and takes the player to her body while it exists.
- Only `reset_death` clears the permadeath flag.
- A companion spawns only at a valid level vertex. `spawn_at` refuses an invalid one.
- The Duty goodwill rule passes at once for a player in Duty.
- The hire money moves from the player to the companion.
- `find_companion` scans every server object when the story id lookup fails. In that case `is_spawned` costs one full scan.
- Absent by design: a quest, a follower AI beyond vanilla's, a respawn after death.

## General

Does: the debug logging switch and the version line.
Changes: the log level.

- `alifecompanions.log`: the `AlifeCompanions` logger, created by `zzz_ac.script` and by the gate `_ac_init.script` under the same name.
  Its level is INFO, or DEBUG with the debug logging switch on, set in `on_game_start` and on every option change. The mod has no Log level setting.
  At INFO it records the version line, the gate's platform line, each spawn, teleport and death, and the warnings and errors of a failed spawn or teleport.
  DEBUG adds each lookup and each skipped spawn with its reason, and the gate's update checks.

## Anna and Mila

One page per companion, built from `zzz_ac_data.COMPANIONS`.

Does: the enable and auto-spawn switches, and the three buttons Teleport to Me, Go to her, and Reset Death Status.
Changes: the companion's spawn on the next load, her position or the player's, and her permadeath flag.
Stops: a disabled companion or one with auto-spawn off does not spawn.

## Hooks

The mod consumes no engine hook. It registers `actor_on_first_update`, `npc_on_death_callback` and `on_option_change`, and its dialogs call `zzz_ac_dialogs` from the dialog XML.

## Extension points

- A companion: a `COMPANIONS` entry, a creature section with its immunities in `mod_system_companions.ltx`, a character, profile and dialog XML set, and its MCM strings.
  The MCM page and the spawn, death and teleport logic read the entry and need no code change.

## Cross-cutting

- Compatibility floor: `_ac_init.script` asserts xlibs 1.10.1 or later and the modded exes, demonized 20250908 or later or AOEngine, at boot. `_ac_manifest.script` holds the identity.
- Persistence: the permadeath flags are save variables on the actor's server object. The settings are MCM values.
- Load order: the `zzz_` prefix starts the scripts late, after the vanilla companion and dialog scripts they call.

## File and config layout

```
AlifeCompanions/gamedata/
  scripts/
    zzz_ac.script                 spawn, teleport, permadeath, the death callback
    zzz_ac_dialogs.script         the dialog preconditions and actions
    zzz_ac_mcm.script             the MCM tree and the buttons
    zzz_ac_data.script            the companion definitions, the timing and the messages
    _ac_manifest.script           identity (name, version, xlibs)
    _ac_init.script               the dependency gate and the compatibility floor
  configs/
    mod_system_companions.ltx     DLTX: the dialog and profile files, the two creature sections and their immunities
    gameplay/                     the character, profile and dialog XML for each companion
    misc/squad_descr/, scripts/   squad_anna and its logic, which no script spawns
    ui/textures_descr/            Anna's icon
    text/eng                      the dialog and MCM strings
```
