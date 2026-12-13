# Export and import the portable chassis

Prepared 2026-12-13. The user reports the source was saved and will perform the export. No archive has been supplied or inspected during this documentation step.

## Export

1. Open the intended complete `VibeChassis` assembly, confirm the saved state and allow the save/upload to finish. Review any missing/outdated-link notices; do not update purchased components blindly just to export a different version.
2. Use **File > Export**, choose the native **Fusion archive** format and export the whole design, not an individual rail/component or mesh. With external design references, expect **.f3z**. Autodesk documents F3Z as the archive package for a design and its referenced designs. Keep that package intact; do not extract and distribute only the top-level F3D. Do not break links simply to force F3D output.
3. A native archive is the editable handoff. STEP may be an optional geometry interchange copy; STL/3MF may be optional manufacturing meshes. Neither is the substitute for the native model's parameter/feature/joint editing workflow.
4. Copy this entire project folder, including AGENTS.md, local guidance, Guides/ and References/, with the archive to the destination repository. No parent-workspace files are needed. A suggested archive name is `VibeChassis-2026-12-13.f3z`; use the actual export extension rather than renaming a file to change its type.
5. Record the actual archive information below. An archive is a snapshot: Autodesk states exported designs do not retain associativity to the original design. Do not expect an imported copy to update the original team documents or original cloud version history. Keep the source cloud design for that history.

Sources checked 2026-12-13: [Autodesk export instructions](https://help.autodesk.com/view/fusion360/ENU/?contextId=TPD-DESIGN-EXPORT), [local archive explanation](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/How-to-make-a-local-archive-back-up-file-in-Fusion-360.html), and [packaging linked assemblies](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Is-there-a-Pack-And-Go-feature-in-Fusion-360.html).

## Verify the archive independently

Upload/import the intact archive into a separate test location in Fusion, keeping the working original untouched. Confirm the top assembly and its references resolve from the imported package, rather than relying on access to the original team's files. This is a recommended acceptance test; it has not yet been performed for the forthcoming export.

- Confirm editable parameters, native feature timeline, rigid joints and linked component copies are present.
- Compare the functional groups and counts in HANDOFF.md, including 7 top panels, 7 bottom panels, the user battery, 8 tube inserts and 8 wire sleeves. Toggle visibility: the panel groups were hidden in the last recorded view.
- Confirm chassis dimensions, 8.5 in battery offset and sleeve dimensions. Inspect for missing components and feature warnings; do not “repair” by deleting unexplained imported parts.
- Inspect a representative module, plate, insert and wire passage. Preserve prior test results as historical evidence, not proof that every future archive is correct.
- Record import success and any differences below. Resolve missing dependencies before claiming the combined CAD/document package is self-contained.

## Repository gotchas

The original workspace ignores `*.f3d` and `*.f3z`. The destination repository may also ignore them: check its ignore rules and verify that the archive actually appears in the committed/uploaded files. This packaging task has not changed ignore rules, committed files, or uploaded anything.

Native archives are binary and may be large. Check the destination host's file limits and choose its supported storage mechanism if necessary. If using Git LFS, ensure the recipient receives the real archive, not merely an LFS pointer. A complete filename/size/hash record helps detect accidental omissions or substitutions. Preserve the intact F3Z package regardless of storage method.

Original team-cloud IDs in STATUS.md will not serve as access links for another account. Inspect the imported document and record its new location; do not try to reuse old entity handles or timeline indices as stable identities.

## Export record — fill after export

| Field | State |
| --- | --- |
| User save confirmation | Saved, reported 2026-12-13 |
| Source document | VibeChassis, originally FRC / Vibe Designs |
| Saved source version | Not recorded; verify if available |
| Archive filename/location | Pending user export |
| Export date | Pending |
| Archive byte size | Pending |
| Archive SHA-256 | Pending |
| Test import location/date | Not performed |
| References resolved and model checks | Not performed |

On macOS, obtain the checksum with `shasum -a 256 /path/to/archive.f3z` (quote paths containing spaces). Record the result, not just the command. PACKAGE-MANIFEST.json covers the included documentation at packaging time; it deliberately does not certify an archive that has not yet been supplied. Regenerate documentation hashes after subsequent edits if using them to verify transfer integrity.
