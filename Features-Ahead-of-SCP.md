# OFP Features

The catalog of what OFP delivers beyond stock SCP.

**Upstream status** - `OFP-only` (not planned for SCP) · `PR open` · `Approved (unmerged)` · `Merged ✓`

| Feature | What it does | OFP | Upstream |
|---|---|---|---|
| **Sexp tree refactor** | Splits the two duplicate monolithic sexp-tree implementations into one shared `SexpTreeModel` with separate FRED2 / QtFRED UI views; shared annotations model + unified right-click menu. | PR #4 (`6de7a91`) | Approved (unmerged) |
| **Fix Arrival Distance Checks in QtFRED** | Fixes erroneous warnings in QtFRED regarding arrival distances | PR #8 (`861a4c8`) | Approved (unmerged) |
| **Fix head ani buttons in QtFRED** | Fixes head ani variant selection buttons in QtFRED | PR #9 (`be08e2d`) | Approved (unmerged) |
| **Dynamic Texture Replace in QtFRED** | Texture replace dialog in QtFRED is now built more dynamically and surfaces a better UX. | PR #5 (`37a902c`) | PR open |
| **Fixed Object Cloning in Mission Editors** | The object cloning code, used by both FRED and QtFRED now correctly clones all fields for relevant object types. | PR #12 (`8e10bef`) | PR open |
| **Support DDS files in QtFRED Image Picker** | The image picker in QtFRED supports DDS files and prevents crashing on squad logos in newer mods. | PR #10 (`cd04e45`) | PR open |
| **Volumetric Nebula Visualizer in QtFRED** | Shows a representation of volumetric nebula in the QtFRED viewport | PR #7 (`553fcfa`) | Approved (unmerged) |
| **Clean up Shield System dialog in QtFRED** | Makes the Shield System dialog in QtFRED a batch edit dialog with clear editing paths in the UX | PR #11 (`43d449d`) | Approved (unmerged) |
| **Models for intel entries** | Lets intel (tech-room) entries display 3D models. | PR #3 (`f5260aa`) | OFP-only |