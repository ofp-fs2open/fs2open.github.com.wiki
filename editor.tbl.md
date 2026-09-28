> **Revision information**
> OFP Revision: [f19b4b0](https://github.com/ofp-fs2open/fs2open.github.com/commit/f19b4b0d1)
> *Please update the revision when the page is updated. If your edit had nothing to do with new code entries, please do not edit the revision.*

<details>
<summary><b>List of OFP tables and related code files</b></summary>

\* Notes Modular Tables

| Table | Code |
|---|---|
| [coordinate_points.tbl](coordinate_points.tbl)\* | /coordinate_points/coordinate_shapes.cpp |
| [editor.tbl](editor.tbl)\* | /mission/missionparse.cpp |

See [OFP Tables](OFP-Tables) for OFP additions to existing SCP tables.
</details>

The **editor.tbl** defines the **custom data** fields a mod expects its missions, campaigns and ships to use: each field's name, type, default value and description.

Custom data is a set of named values attached to a mission, a campaign, or an individual ship. It has no built-in effect on gameplay; scripts and SEXPs read it. Ship custom data is the headline use: a ship can carry values like `Bounty = 75`, `Role = escort` or `Veteran = true`, set in qtFRED and changed during the mission by [SEXPs](OFP-SEXPs#ship-custom-data-operators) and [Lua](OFP-Lua-Scripting#ship-custom-data). This table is optional: without it, custom data still works as free-form text.

This table is one of the Modular Tables and can be extended with **xxx-edt.tbm**.

**Editor only.** FRED2 and qtFRED read this table; the game never does. At runtime every custom data value is plain text, and a key exists only if the mission or campaign saved it or a SEXP or script set it.

## Contents

1. [Format](#format)
2. [Sections](#sections)
3. [Fields](#fields)
   1. [$Key:](#key)
   2. [+Type:](#type)
   3. [+Default:](#default)
   4. [+Description:](#description)
4. [#End](#end)
5. [What the editor does with it](#what-the-editor-does-with-it)
6. [Loading rules](#loading-rules)
7. [Ship custom data in the mission file](#ship-custom-data-in-the-mission-file)
8. [Sample](#sample)

---

## Format

- Up to three sections, `#MissionCustomData`, `#CampaignCustomData` and `#ShipCustomData`, each ending with `#End`.
- Sections can appear in any order, and any of them can be left out.
- Each section holds any number of entries, each beginning with `$Key:`.

## Sections

| Section | Applies to | Edited in qtFRED from |
|---|---|---|
| `#MissionCustomData` | the mission | Mission Specs → Custom Data |
| `#CampaignCustomData` | the campaign | Campaign Editor → Custom Data |
| `#ShipCustomData` | each individual ship | Ship Editor → Custom Data |

## Fields

### $Key:

**OFP, 26.1:**
- The field's name. Scripts and SEXPs refer to the value by it.
- Keys can't contain spaces or tabs.
- Keys are unique within a section, like `$Name:` in the object tables. Repeating a key that already exists (typically in a `*-edt.tbm`) modifies that entry: any field left out, including `+Type:`, keeps its current value. Repeating a key within the same file gives a warning.
- **Syntax:** *String*
- **Required.**

### +Type:

**OFP, 26.1:**
- `string`, `int` or `bool`. Controls how the editor lets you enter the value: plain text, whole numbers only, or a true/false dropdown.
- An unknown type gives a warning and is treated as `string`.
- **Syntax:** *String*
- **Required** for a new key; optional when modifying an existing one.

### +Default:

**OFP, 26.1:**
- The value a new mission, campaign or ship starts with, and the value the dialog's **Reset to Default** button restores.
- If omitted: empty for `string`, `0` for `int`, `false` for `bool`.
- A default that doesn't match the type (e.g. `many` for an `int`) gives a warning and falls back to `0` or `false`. `bool` defaults are stored as lowercase `true` / `false`.
- **Syntax:** *String*
- Optional.

### +Description:

**OFP, 26.1:**
- Help text shown in the Custom Data dialog when the key is selected.
- One line. `XSTR` is supported.
- **Syntax:** *String*
- Optional.

## #End

Closes each section.

## What the editor does with it

- **Defaults:** a new mission gets every `#MissionCustomData` key, a new campaign (and one opened without them) gets the missing `#CampaignCustomData` keys, and a newly placed ship gets every `#ShipCustomData` key, each at its default. Missions and ships loaded from a file keep exactly the keys that were saved.
- **The Custom Data dialog** uses the table for its value control (text, number-only, or true/false), key completion, the description box and Reset to Default.
- **Free-form keys:** any key can still be added. A key that isn't in this table shows its type as *free-form*: it has no type, default or description. The mission and campaign files only store a key and its value, never its type, so define a key here if it needs type checking.
- **SEXP editor:** the key argument of the [ship custom data SEXPs](OFP-SEXPs#ship-custom-data-operators) offers the `#ShipCustomData` keys (plus keys already used on ships in the mission) as a dropdown, while still accepting any typed key.
- Scripts can also register mission keys with `mn.addDefaultCustomData()` in an On Game Init hook; those are added alongside the table's.

## Loading rules

- The editor loads `editor.tbl` and then every `*-edt.tbm`, once at startup, before scripts run.
- Entries from modular tables are added to those from `editor.tbl`; a key that already exists is modified instead (see [$Key:](#key)).

## Ship custom data in the mission file

qtFRED writes a ship's custom data as a block on the ship entry (not in retail-format saves):

```
$begin_custom_data
	+Val: Bounty 75
	+Val: Role patrol
$end_custom_data
```

Each `+Val:` line is the key, a space, then the value (the rest of the line).

## Sample

```
#MissionCustomData

$Key:         Theater
+Type:        string
+Default:     Aquitaine
+Description: Operational theater shown in the briefing.

$Key:         HardMode
+Type:        bool
+Default:     false

#End

#CampaignCustomData

$Key:         Act
+Type:        int
+Default:     1
+Description: Current campaign act.

#End

#ShipCustomData

$Key:         Bounty
+Type:        int
+Default:     50
+Description: Credits paid for the kill.

$Key:         Role
+Type:        string
+Default:     escort

$Key:         Veteran
+Type:        bool
+Default:     false

#End
```
