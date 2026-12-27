Русский: [README.md](README.md)

<img src="https://raw.githubusercontent.com/Global-War-Addons/gwd_interaction_marks/main/catalog/icon.webp" width="112" align="right" alt="Interaction Marks">

# gwd_interaction_marks — Interaction Marks

**Global-War-Dev** · [Player guide](https://github.com/Global-War-Addons/gwd_interaction_marks/blob/main/catalog/description.en.md) · [Latest release](https://github.com/Global-War-Addons/gwd_interaction_marks/releases/latest)

In the launcher, open **Addons → Catalog**, or download `gwd_interaction_marks-<version>.zip` and install it from **Addons → Installed**.

A GlobalWar addon: small dots over the objects near the player that you can interact with. Settings — the tab "Interaction marks".

Idea: Interaction Dot Marks (ModDB, Anomaly). No code was taken, this is a clean implementation.

## Features

- **What is marked:** items on the ground, corpses (stalkers and mutants) with loot, boxes and stashes that are not empty. Living stalkers and artefacts on the ground — by options (off by default: artefacts would give away the ones hidden in anomalies).
- The colour by kind (item / corpse / box / NPC, `configs/gwd_interaction_marks/classes.ltx`), the nearest dot is bigger.
- Radius 12 m (option 4–30), limit 24 dots (4–48, the nearest), scan period 500 ms (200–2000).
- **Not through walls:** a `level.ray_pick` from the camera to the object (the option "Line of sight only").
- Hidden in the inventory, the PDA, dialogs and when the HUD is off; with the option off the windows are hidden and no scan runs.
- You take an item — its dot goes away at once (the event `actor_on_item_take`), anything else — within the scan period.

## Options (the tab "Interaction marks", order 996)

Show the marks, hide in windows, items / corpses / boxes (on), living NPCs (off), artefacts on the ground (off), line of sight only (on), radius (12 m), scan period (500 ms), mark limit (24).

## How it works

- `addons.register_hud_widget`: a pool of 48 dot windows is created once per level (`create`), the first `max_marks` of them are used.
- Every `scan_period_ms` one `level.objects_in_radius(pos, R)` without `with_inventory`. The objects are tested by `game_object` methods (`gwd_interaction_marks_classify`, the answer by section is cached), the nearest first, until `max_marks` are collected. A corpse with loot — `object_count() > 0` (checked on every scan so the dot goes away when the corpse is looted). The line of sight — one `ray_pick` per candidate, at most 48 per scan, the answer is kept in the object data.
- Position: `level.ui_anchor` (the engine moves the window every frame, no jitter) when the engine has it; otherwise `game.world2ui` from `update` (every 50 ms, the dots lag a bit). Neither — no dots (a line in the log).
- The anchors are removed one by one (`level.ui_anchor_remove`); the addon never calls `level.ui_anchor_clear` so the anchors of other windows stay.
- Exceptions (item sections without a dot) — `[ignore] sections` in `classes.ltx` (`bolt` by default).

## Textures (temporary)

`gamedata/textures/ui/ui_gwd_im_dot.dds` — a round dot (white, tinted by the code), drawn by a script (Pillow), DXT5. Replace it with your own.

## Test plan

1. Come to an item on the ground: a dot within 12 m, it goes away behind a wall (turn behind a corner).
2. Take the item: its dot is gone at once.
3. A corpse with loot has a dot; an empty (looted) corpse has none.
4. A box / stash with contents — a blue dot; empty — none.
5. 50+ items around (spawn by a debug command): no more than the limit is shown, the nearest; the nearest is bigger.
6. Turn the option off: the dots are gone, no scan.
7. On the new engine the dots do not lag when the camera turns; on the old one they do (`world2ui`).
8. Open the inventory / PDA — the dots are hidden; close — they are back.
9. Load a save, change the level: no duplicates or leftover anchors.
10. `addon_reload gwd_interaction_marks` — no duplicated window or subscriptions.
