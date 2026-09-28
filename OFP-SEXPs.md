> **Revision information**
> OFP Revision: [9d2d6d6](https://github.com/ofp-fs2open/fs2open.github.com/commit/9d2d6d6f1)
> *Please update the revision when the page is updated. If your edit had nothing to do with new code entries, please do not edit the revision.*

This page lists the SEXP operators that exist only in OFP, and the OFP changes to existing SCP operators. Every other operator works in OFP exactly as documented on the [FreeSpace Wiki SEXP page](https://wiki.hard-light.net/index.php/SEXP). Only the differences are listed here.

A mission that uses anything on this page needs an OFP build. Stock FreeSpace Open will report the new operators as unknown when it loads the mission.

## Contents

1. [New operators](#new-operators)
   1. [point-targeted](#point-targeted)
   2. [alter-point-flag](#alter-point-flag)
2. [Coordinate points in existing operators](#coordinate-points-in-existing-operators)
3. [Props in existing operators](#props-in-existing-operators)
   1. [replace-texture](#replace-texture)
   2. [activate-glow-maps / deactivate-glow-maps](#activate-glow-maps--deactivate-glow-maps)
   3. [Props that haven't spawned yet](#props-that-havent-spawned-yet)

---

## New operators

Both new operators work on coordinate points: named locations in a mission that can be drawn in-game as a shape and targeted by the player. See [coordinate_points.tbl](coordinate_points.tbl) for their shapes and mission-file fields.

Category and subcategory are where each operator appears in the editor's operator menus.

| Operator | Type | Category | Subcategory |
|---|---|---|---|
| [point-targeted](#point-targeted) | Boolean | Training | *(none; Training has no subcategories)* |
| [alter-point-flag](#alter-point-flag) | Action | Change | Special Effects |

### point-targeted

**OFP, 26.1:**

**Category:** Training (no subcategory)

```
( point-targeted <coordinate point> [seconds] )
```

True while the player has the coordinate point targeted. This is the coordinate-point version of `targeted` and `node-targeted`.

| # | Argument | Description |
|---|---|---|
| 1 | Coordinate point | The point to check. Only coordinate points are accepted. **Required.** |
| 2 | Seconds | Optional. The point must have been the player's target for at least this long. |

- False if the point doesn't exist or the player has no target.
- Target-in-front only picks up points that are drawn in-game (the `visible_in_mission` flag, set in the mission file or with [alter-point-flag](#alter-point-flag)).

### alter-point-flag

**OFP, 26.1:**

**Category:** Change → Special Effects

```
( alter-point-flag <flag> <true|false> <coordinate point> [<coordinate point> ...] )
```

Sets or clears a flag on one or more coordinate points. This is the coordinate-point version of `alter-ship-flag`.

| # | Argument | Description |
|---|---|---|
| 1 | Flag | A coordinate point flag name (see below). The editor lists the valid names. **Required.** |
| 2 | Set | `true` to set the flag, `false` to clear it. **Required.** |
| Rest | Coordinate points | One or more points to change. At least one is **required.** |

| Flag | Effect |
|---|---|
| `visible_in_mission` | The point is drawn in-game and target-in-front can pick it up. A hidden point is drawn only in the editor, can't stay targeted (clearing the flag drops it as the player's target), and isn't shown on the escort list. Same as `VisibleInMission` in [Lua](OFP-Lua-Scripting#coordinatepoint-object). |
| `always_render_labels` | While the point is visible, the HUD draws its display name and group beside it even when it isn't targeted. Same as `AlwaysRenderLabels` in [Lua](OFP-Lua-Scripting#coordinatepoint-object). |

- The flags are the same ones the mission file's `+Flags:` field uses (see [coordinate_points.tbl](coordinate_points.tbl#using-shapes-in-a-mission)).
- In multiplayer, the change is sent to all clients.
- This operator replaced `toggle-point-visibility`. A mission that used it needs editing by hand: `( toggle-point-visibility ( true ) "P" )` becomes `( alter-point-flag "visible_in_mission" ( true ) "P" )`.

---

## Coordinate points in existing operators

**OFP, 26.1:**

Operators whose arguments take a ship, wing or waypoint also accept a coordinate point's name. The point is used as a position, just as a waypoint is.

| Operator | What a coordinate point can be used as |
|---|---|
| `distance` | Either object |
| `distance-to-center` | Either object |
| `distance-to-bbox` | Either object |
| `distance-center-to-subsystem` | The object measured from |
| `distance-bbox-to-subsystem` | The object measured from |
| `get-object-x` / `get-object-y` / `get-object-z` | The object whose coordinate is returned |
| `angle-facing-object` | The target object |
| `is-in-box` | The object tested |
| `set-object-position` | The object moved. The move is sent to clients in multiplayer. |
| `set-object-facing-object` | The object to face only. A point given as the object to turn is ignored, as with waypoints. |
| `set-camera-facing-object` | The object the camera faces |
| `set-camera-host` | The camera host |
| `set-camera-target` | The camera target |

- If a name matches both a waypoint and a coordinate point, the waypoint wins. Give points names that no other object uses.

---

## Props in existing operators

### replace-texture

**OFP, 26.1:**

The objects the texture is replaced on (the third argument onward) can include props as well as ships and wings.

- On a prop that is in the mission, the change applies immediately to the prop's model, as it does for a ship already in the mission.
- On a prop that hasn't spawned yet, the replacement is queued and applied when the prop spawns.
- For a replacement set in the table instead, see [props.tbl: Texture replacement](OFP-Tables#propstbl-texture-replacement).

### activate-glow-maps / deactivate-glow-maps

**OFP, 26.1:**

These accept props as well as ships. The prop must be in the mission. A prop that hasn't spawned yet is skipped.

### Props that haven't spawned yet

**OFP, 26.1:**

A prop with a spawn cue exists in the mission file before it is actually in the mission. In-game, any operator argument that takes a prop now accepts the name of a prop that hasn't spawned yet, instead of rejecting it as invalid. What the operator does with such a prop is up to the operator (see above).

This applies to `prop-vanish`, `replace-texture`, the glow map operators, and the collision group operators (`add-to-collision-group`, `remove-from-collision-group`, their `-new` versions, and `get-collision-group`).

The ship-or-prop arguments of the glow map and collision group operators likewise accept a ship that hasn't arrived yet.
