# OFP Features

The catalog of what OFP delivers beyond stock SCP.

## Documentation

- [OFP Tables](OFP-Tables): directory of OFP-only tables and OFP additions to existing tables
  - [coordinate_points.tbl](coordinate_points.tbl): custom shapes for coordinate points
  - [editor.tbl](editor.tbl): editor settings and typed custom data fields for missions, campaigns and ships (editor only)
- [OFP SEXPs](OFP-SEXPs): new SEXP operators and OFP changes to existing ones
- [OFP Lua Scripting](OFP-Lua-Scripting): Lua API added by OFP

## Features

**Engine features** change what a mission or mod can do in the game. Many of them also add editor support, but they are listed here because the game uses them.

**QtFRED features** are editor enhancements: they change how you work in QtFRED, not what the game does.

### Engine

| Feature | What it does | Commit |
|---|---|---|
| **Models for intel entries** | Lets intel (tech-room) entries display 3D models. | [79c8519](https://github.com/ofp-fs2open/fs2open.github.com/commit/79c85193a903a4caeab58566078dec4f1cd74e16) |
| **MP4 & OGG support for anims** | Video files are now a supported animation type in the UI | [1056720](https://github.com/ofp-fs2open/fs2open.github.com/commit/1056720c8da14e18966fe5c2b5d9fcdcbc65f706) |
| **APNGs support looping keyframes** | APNGs built with AnimStudio can have and fully support looping keyframes | [4cecacb](https://github.com/ofp-fs2open/fs2open.github.com/commit/4cecacb11c0184eeb194c9ce480112b47c090208) |
| **Coordinate Points Object Type** | New Coordinate Points objects are 2D rendered shapes that can be targeted by players | [6e394af](https://github.com/ofp-fs2open/fs2open.github.com/commit/6e394af2d469ce34725558281a6a72bbc53b185b) |
| **Props Feature Upgrades** | Props fully support texture replacement and spawn/despawn sexps | [d2753c1](https://github.com/ofp-fs2open/fs2open.github.com/commit/d2753c1f98e00649cf09add37bd5df7f5e3cfa44) |
| **Ship Instance Custom Data** | Individual ships carry named custom data values (e.g. `Bounty = 75`), set in qtFRED and read or changed during the mission by [SEXPs](OFP-SEXPs#ship-custom-data-operators) and [Lua](OFP-Lua-Scripting#ship-custom-data) | [aac4194](https://github.com/ofp-fs2open/fs2open.github.com/commit/aac4194d37093270aefd5f1792058a80340b462c) |

### QtFRED

| Feature | What it does | Commit |
|---|---|---|
| **Full Undo System** | All actions in QtFRED are now routed through a full undo/redo system | [f691deb](https://github.com/ofp-fs2open/fs2open.github.com/commit/f691debbdc7439b56ec28313caf16998601afe26) |
| **Background Mouse Drag** | Background elements in QtFRED can be moved around using the mouse | [a4617e0](https://github.com/ofp-fs2open/fs2open.github.com/commit/a4617e0dbbdbbcf4c6efaab6dc13da130f93f792) |
| **Briefing Map Controls** | The briefing map works like the main viewport: mouse orbit/pan/zoom, context menus, box select, and multi-icon drag, nudge and editing | [50ec893](https://github.com/ofp-fs2open/fs2open.github.com/commit/50ec8935f092a0f5038a957e8b67123d129a0afe) |
| **Briefing Editor Stage Hotkeys** | F6 / Shift+F6 step through stages in the Briefing, Command Briefing and Debriefing editors | [38c9d16](https://github.com/ofp-fs2open/fs2open.github.com/commit/38c9d167b56454ae96785dda898e4c6b3f29e953) |
| **Environment Gizmos** | The volumetric nebula and asteroid field can be selected, moved and resized in the viewport with draggable handles, and appear in the Scene Browser | [2a395b7](https://github.com/ofp-fs2open/fs2open.github.com/commit/2a395b7a377414aa98eb652510e922d9aa13be33) |
| **Events Editor Upgrades** | Name filters, a Tree / Graph / Advanced view switcher, an Advanced view that edits events as mission-file text with syntax highlighting (colors customizable in Preferences), and a graph view with Radial, Swimlanes and editable Basic modes | [6cc7379](https://github.com/ofp-fs2open/fs2open.github.com/commit/6cc7379470c226df6619164a738a1afac0b60c12) |
| **Operator Search Arrow Keys** | In the sexp operator search popup (Space on an operator slot), Up/Down/PageUp/PageDown move the selection while you keep typing, so an operator can be picked without the mouse | [fed93bd](https://github.com/ofp-fs2open/fs2open.github.com/commit/fed93bd496c2c8e0718a5361602331862a032ea9) |
| **Typed Custom Data (editor.tbl)** | A mod can define its mission, campaign and ship custom data fields in [editor.tbl](editor.tbl) with a type, default and description; the Custom Data dialogs check values by type, and new missions, campaigns and ships start with the defaults | [aac4194](https://github.com/ofp-fs2open/fs2open.github.com/commit/aac4194d37093270aefd5f1792058a80340b462c) |
| **Editor Settings (editor.tbl)** | The editor-only game_settings.tbl `#FRED SETTINGS` entries (message head anis, scripting in FRED, Music Player ignore list, spacemouse curves) can be set in [editor.tbl](editor.tbl#settings) and its modular tables; game_settings.tbl still works | [82e03a2](https://github.com/ofp-fs2open/fs2open.github.com/commit/82e03a20181199e8ef3ff88c78c12b32d83d6c3c) |
| **Campaign Editor Workflow** | An **Add >>** button places the selected mission in the visible part of the campaign graph; branch arrows can be started from anywhere on or near a connector and dropped anywhere on or near the target mission or the END node; new branches are added above a Repeat Mission branch so it stays the last fallback | [8243c3e](https://github.com/ofp-fs2open/fs2open.github.com/commit/8243c3e13afcea7e3f5e8b669f074b0298b1040f) |
| **Search for Replacement on Data** | <kbd>Space</kbd> / <kbd>Ctrl</kbd>+<kbd>S</kbd> on a SEXP data argument (ship, wing, message, event, sound, ...) opens a type-to-filter list of its valid values, the same choices as the right-click Replace Data menu; free text is accepted where the argument takes it | [46b1f2c](https://github.com/ofp-fs2open/fs2open.github.com/commit/46b1f2c202cb129251ccdb8affa84dceafadb303) |
| **Event and Tree Keyboard Shortcuts** | In the Events editor, <kbd>Ctrl</kbd>+<kbd>+</kbd> inserts an event above the selected one and <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>+</kbd> below it; in any SEXP tree, <kbd>+</kbd> expands a node, <kbd>*</kbd> expands everything below it and <kbd>-</kbd> collapses it | [46b1f2c](https://github.com/ofp-fs2open/fs2open.github.com/commit/46b1f2c202cb129251ccdb8affa84dceafadb303) |
| **Error Checker Copy & Go To** | Each error checker result has a copy button and there is a Copy All button for sharing reports; results tied to a ship, wing, waypoint, coordinate point, event or goal have a Go to button that closes the checker, selects the item and opens its editor | [12c9e57](https://github.com/ofp-fs2open/fs2open.github.com/commit/12c9e57b33c7a5adb54b8e0816b70d72be52286f) |

## Bug Fixes

Fixes for bugs in code OFP shares with SCP. Fixes to OFP's own features are covered by those features.

| Fix | What it fixes | Commit |
|---|---|---|
| **QtFRED message name warnings while typing** | The Events editor checked a message name on every keystroke, so typing a name like "Helprin" was interrupted by a warning at "Help" (a built-in message). A clashing name is now outlined in red while typing, and the warning only appears if you leave the field that way ([#50](https://github.com/ofp-fs2open/fs2open.github.com/issues/50)). | [8c7e078](https://github.com/ofp-fs2open/fs2open.github.com/commit/8c7e078fb04c8c71dcdaca3a862b0b0998d820b3) |
| **QtFRED autosave recovery crash** | Accepting "An autosave file for this mission is newer" asserted ("We have full path, but no separator!?"). After a recovery, Save also wrote into the autosave folder instead of the mission file. The recovered mission now keeps its own file name and asks before replacing the original. | [62ef2ea](https://github.com/ofp-fs2open/fs2open.github.com/commit/62ef2ea4e81d65ce6503cead8c7b7fc3ad4f7572) |
| **QtFRED Space after New/Insert Event added another event** | The New and Insert Event buttons kept keyboard focus, so pressing Space inserted yet another event instead of editing the new event's name ([#45](https://github.com/ofp-fs2open/fs2open.github.com/issues/45)). | [46b1f2c](https://github.com/ofp-fs2open/fs2open.github.com/commit/46b1f2c202cb129251ccdb8affa84dceafadb303) |
| **QtFRED typed value lost when clicking away** | A number typed into the SEXP operator search was discarded if the search was closed by clicking elsewhere instead of pressing Enter ([#46](https://github.com/ofp-fs2open/fs2open.github.com/issues/46)). | [46b1f2c](https://github.com/ofp-fs2open/fs2open.github.com/commit/46b1f2c202cb129251ccdb8affa84dceafadb303) |
| **QtFRED event name reset to the first event** | An event added or renamed in the Events editor, then used as an argument (e.g. in `is-event-true-delay`), was replaced with the first saved event when another argument of the same operator was edited, and wasn't offered in the event lists ([#47](https://github.com/ofp-fs2open/fs2open.github.com/issues/47)). | [46b1f2c](https://github.com/ofp-fs2open/fs2open.github.com/commit/46b1f2c202cb129251ccdb8affa84dceafadb303) |
| **QtFRED campaign graph drawing leftovers** | Moving mission cards or arrows in the Campaign Editor graph left fragments of ports, lines and arrowheads behind until the view was fully redrawn. | [8243c3e](https://github.com/ofp-fs2open/fs2open.github.com/commit/8243c3e13afcea7e3f5e8b669f074b0298b1040f) |
| **QtFRED campaign editor close crash** | Closing the Campaign Editor, or QtFRED with it open, could assert or crash ("Called object is not of the correct type") when a mission was selected in the graph. Closing QtFRED now also asks about unsaved campaign changes. | [8243c3e](https://github.com/ofp-fs2open/fs2open.github.com/commit/8243c3e13afcea7e3f5e8b669f074b0298b1040f) |
| **QtFRED crash on exit** | Closing QtFRED could crash after editing an arrival or departure cue, or with the Briefing or Debriefing editor still open, because undo history and open dialogs were cleaned up after the SEXP data they referred to was already freed. | [9998832](https://github.com/ofp-fs2open/fs2open.github.com/commit/9998832c7748862081aca5ab0dbe0a0a19df459d) |
| **QtFRED event repeat count of -1 lost** | An event repeat count of -1 (repeat forever) was reset to 1 whenever the Events editor opened, so pressing OK saved it as 1, and a -1 entered in the Advanced view never reached the Tree or Graph views. | [e19db86](https://github.com/ofp-fs2open/fs2open.github.com/commit/e19db869470b16bb0be783a9e7396ec1ead5d8e6) |
| **QtFRED unreadable hint text in dark mode** | Placeholder hints in input fields (search and filter boxes, the Events editor message text and validation results, and others) were nearly invisible in dark mode, and the Mission Specs squadron logo field showed its filename in black. | [d511259](https://github.com/ofp-fs2open/fs2open.github.com/commit/d511259784d40edb0b93a396d038d3415462b8d1) |
| **QtFRED Save As didn't switch to the new file** | After Save As, the window title (and Recent Files) still showed the old mission name even though you were now editing the new file, and a new mission stayed "Untitled" after its first save. Cancelling Save As also made the next Save ask for a filename again, and saving after Load Template could overwrite the previously open mission. | [2235dcb](https://github.com/ofp-fs2open/fs2open.github.com/commit/2235dcbd3f1f880e4bf29ba228f0c9aaa7bd7551) |
| **QtFRED orientation editor Z position capped** | The Object Orientation editor's Z position field only accepted values between -9999 and 9999, while X and Y were effectively unlimited, so objects further out on Z couldn't be placed from the dialog. | [b07a6d7](https://github.com/ofp-fs2open/fs2open.github.com/commit/b07a6d7ebe6fbdd492dafc0ed3ae252574291674) |
| **QtFRED transform bar X/Y/Z fields unusable** | The position/orientation spin boxes below the viewport lost focus the moment they got it, so values couldn't be typed in and Up/Down acted on the viewport. Enter now applies and returns to the viewport; arrow steps still apply live. | [01349be](https://github.com/ofp-fs2open/fs2open.github.com/commit/01349be53cddf98c3a5f7d3f6547aa46d64d1712) |
| **QtFRED docked ships not moving together** | Dragging, rotating or nudging a docked ship (or moving it from the Orient or Wing editors) left its docked partners behind. | [61abd91](https://github.com/ofp-fs2open/fs2open.github.com/commit/61abd91de41a486e459212384703bb1b7c01f2a2) |
| **QtFRED Initial Status dockee point list empty** | In Ship Initial Status, selecting a dockpoint left the dockee-point dropdown empty (or listing the wrong ship's points) until the dockee dropdown was changed by hand. | [61abd91](https://github.com/ofp-fs2open/fs2open.github.com/commit/61abd91de41a486e459212384703bb1b7c01f2a2) |
| **QtFRED sexp tree Space-to-edit going dead** | After escaping an inline node edit, confirming it unchanged, or pressing Space on a non-editable node, Space, double-click editing, Ctrl+S and the clipboard shortcuts silently stopped working in every sexp tree until some later edit changed text. | [fed93bd](https://github.com/ofp-fs2open/fs2open.github.com/commit/fed93bd496c2c8e0718a5361602331862a032ea9) |
| **QtFRED Enter key in dialogs** | Pressing Enter in a dialog field clicked the default button, which applied and closed OK/Cancel editors or pressed an unrelated first button (such as Prev in the Ship editor, Add in Background, or Reset to Default in Preferences). Enter now does nothing in editor dialogs unless a button has focus; small pickers and prompts still accept on Enter. | [6f95aad](https://github.com/ofp-fs2open/fs2open.github.com/commit/6f95aad079714356469a4126ca6fb48052d7dd87) |
| **QtFRED Weapons dialog Secondary tab** | On a ship with no primary banks (such as a turret-only ship), the Secondary tab showed a greyed-out page and couldn't be edited. | [a9dda2b](https://github.com/ofp-fs2open/fs2open.github.com/commit/a9dda2bf68bbba3bcd2163704032a1acf2e9e009) |
| **QtFRED briefing icons vanish after an instant stage change** | Icons that moved between stages disappeared after a cut, a multi-stage jump, or a stage with a zero camera time, until the camera was moved. A zero move time gave them NaN positions. | [50ec893](https://github.com/ofp-fs2open/fs2open.github.com/commit/50ec8935f092a0f5038a957e8b67123d129a0afe) |
