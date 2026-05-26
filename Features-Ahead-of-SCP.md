# OFP Features

The catalog of what OFP delivers beyond stock SCP.

**Upstream status** - `OFP-only` (not planned for SCP) · `PR open` · `Approved (unmerged)` · `Merged ✓`

| Feature | What it does | OFP | Upstream |
|---|---|---|---|
| **Sexp tree refactor** | Splits the two duplicate monolithic sexp-tree implementations into one shared `SexpTreeModel` with separate FRED2 / QtFRED UI views; shared annotations model + unified right-click menu. ~90 files. | PR #4 (`6de7a91`) | Approved (unmerged) |
| **Models for intel entries** | Lets intel (tech-room) entries display 3D models. ~17 files. | PR #3 (`f5260aa`) | OFP-only |