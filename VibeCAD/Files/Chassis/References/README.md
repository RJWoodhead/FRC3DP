# Reference provenance

This portable package contains the engineering values and limitations used in the project within DESIGN.md, STATUS.md and STANDARDS.md. Original team-cloud IDs/paths are provenance only; they do not grant access and need not be preserved when importing the supplied native archive. No separate reference CAD files existed in the source workspace's References folder.

External sources below are for later verification, not files needed to read this handoff. Manufacturer PDFs/websites and current competition rules are not bundled; recheck them when changing an interface or releasing parts. CAD measurements are not certified specifications.

| Source | Where the used information is recorded |
| --- | --- |
| [SDS MK5n](https://www.swervedrivespecialties.com/products/mk5n-swerve-module) and [REV1 layout](https://cdn.shopify.com/s/files/1/0065/4308/1590/files/MK5n_Layout_Drawing_REV1.pdf?v=1746412936), accessed 2026-12-10 | DESIGN.md: initial geometry and steering/connection notes; STATUS.md: source identities |
| [QWORK rivet listing](https://www.amazon.com/dp/B0C4L2R157), accessed 2026-12-10 | STANDARDS.md: nominal size, listed grip range, evidence limitations; DESIGN.md: measured tails and relief |
| [McMaster 95105A135](https://www.mcmaster.com/95105A135/), accessed 2026-12-11 | DESIGN.md: provisional rivnut dimensions; not confirmed team inventory |
| [Bambu TPU for AMS data sheet](https://store.bblcdn.eu/s8/default/0b83dc5419534babb4287686cb8c7375/Bambu_TPU_for_AMS_Technical_Data_Sheet.pdf), checked 2026-12-12 | SHOP.md: 68D distinction from 95A |
| Autodesk archive/export guidance, checked 2026-12-13 | ../EXPORT-AND-IMPORT.md |

The included native chassis archive must carry its component dependencies. The Markdown files alone do not reproduce the geometry or a CAD execution environment.
