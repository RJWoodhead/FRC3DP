# Resume this chassis project

## Authority and scope

This is the standalone continuation package for Trebor's Parametric Swerve Chassis / Fusion document `VibeChassis`. Read this file, local AGENTS.md, the latest STATUS.md sections and local manufacturing/standards/capabilities files. No original repository path or prior chat is required.

The supplied, successfully imported native Fusion model is authoritative for geometry. Inspect it before editing; it may contain user changes made after these notes. Original cloud location was FRC / Vibe Designs; original cloud IDs in STATUS.md are provenance, not a requirement to access that hub. Confirm the imported document with the user instead of choosing by name alone.

Current decisions here and the newest dated STATUS.md sections supersede older proposals. DESIGN.md preserves the reasoning and history; do not interpret old “pending,” “not modeled,” or “unsaved” statements as the latest state. User instructions in the receiving session govern new work. Local guidance files are frozen copies from 2026-12-13, not automatically synchronized with the original workspace.

## Save and export state

The user reports saving the Fusion file on 2026-12-13, superseding all earlier unsaved-state notes. The assistant has not independently checked the saved cloud version or the forthcoming archive. Export/import verification is pending; see EXPORT-AND-IMPORT.md. Do not claim a successful imported archive until checked. Do not automatically save subsequent edits without explicit instruction.

## Current design baseline

- Frame: 30 × 30 in outside structural envelope, excluding bumpers. Front +Y, right +X, up +Z. A modules front-left/rear-right, B front-right/rear-left; motor-equipped SDS MK5n assemblies.
- Tubes: WCP-0895 project copies, 1 × 2 × 0.0625 in, 2 in vertical. Fixed 0.5 in hole pitch. Tube bottom Z=1.75 in, top Z=3.75 in. Four perimeter rails at 21.25 in with 4.375 in end setback. Two longitudinal rails span 28 in at X=±7.5 in (7 in inset measured to nearer face). Battery cross tube is 14 in long at Y=-6.5 in; rear-perimeter-to-center offset 8.5 in.
- Four linked swerve modules, seven rail occurrences, eight tube-end insert occurrences, 24 gussets (12 top/bottom L/T and 12 side corners), seven bottom panels, seven top panels, the user's battery and eight wire-sleeve occurrences. These are top-level physical-part counts within functional groups, not counts of all nested motor bodies. Printed Parts contains both insert types. Construction cutters are removed from the finished assembly while retained upstream in the history.
- Tube-end inserts: shared custom component; 2.375 in length, 1.2 mm insertion chamfer, nine transverse relief passages at unobstructed columns. Vertical bolt columns remain protected. Preserve the accepted tube length; see historical end-ligament concerns before any manufacturing release.
- Bottom panels: 0.25 in battery plate, six 0.125 in removable covers; 213 pilot holes total, alternating tabs with fallback mounting locations, 0.5 in wide × 0.031 in deep rivnut channels in covers only. Gusset outline relief and steering/motor clearances. Separate thickness parameters.
- Top panels: seven 0.125 in riveted sheets, 213 through pilots and 2,221 blind drill guides (0.125 in diameter, 0.0625 in deep, 0.5 in pitch). Section-based module/motor cutouts at tube-top elevation. Battery opening flush rear, 0.0625 in clearance other three sides. No rivnut channels.
- Battery: user-added ES17-12 with assembly constraint; preserve it. Captured envelope 181 × 167 mm, rear against rear-tube inner face. The opening is not a complete battery restraint.
- Wiring: eight 1.25 in passages through both tube walls. Battery centers X=±5 in; longitudinal centers Y=-3,0,3 in. All Z=2.75 in. Eight shared one-piece flexible sleeves with 0.8 mm walls/flanges, 1.5 in flange OD, 1.248 in barrel OD, approximately 1.185 in clear bore and 0.3 mm edge radii. Rigid joints follow hole sketches. User accepted this design based on prior experience; no physical test was performed by the agent.

## Editing map and limits

| Topic | Main parameters / cautions |
| --- | --- |
| Frame | chassisWidth, chassisLength, tubeEndSetback; preserve fixed stock dimensions and hole phase |
| Interior rails | reinforcementInset, batteryCrossTubeRearOffset; offsets have specific face/center definitions above |
| Inserts | plugLength, plugAllowance, rivetReliefDiameter, plugLeadInChamfer; retain crossing-bolt exclusions |
| Panels | batteryPlateThickness, bottomPanelThickness, topPanelThickness, panelCenterSplit, panelSideSplit, panelSeamGap, panelCornerRadius |
| Hardware clearance | panelGussetGap, panelSwerveGap; captured references may require regeneration |
| Top layout | topGuideDiameter, topGuideDepth, topGuidePitch, topGuideEdgeMargin, topBatteryWidth/Length, topBatterySideGap/RearGap |
| Wiring | wirePassageDiameter, wireBatteryEndInset, wireLongitudinalPitch and wireSleeve* parameters; derived names begin with _ |

Frame/rail/joint and local sleeve parameter tests passed in the recorded configurations. This is not a guarantee for arbitrary sizes. Panel tab ownership, surviving pilot/divot positions and fillet edges are layout-dependent. Moving the battery cross tube previously broke fillets and tab allocation; the user accepts regeneration. Thickness parameters were separately tested. Inspect DESIGN.md for the exact trials and compensating contour-approximation allowances.

The user's battery and constraints must survive repairs. Do not truncate the timeline from an old index to rebuild panels. Identify and repair only affected features, retain component identities and revalidate. Do not edit FRC Standard Parts source documents. Imported archive copies are not live links back to the original team's library; decide explicitly how future library updates will be handled.

## Resume checklist

1. Identify the supplied archive and imported top assembly. Verify archive dependencies, functional groups, parameters, feature timeline and joints. A text-only agent without a Fusion interface can review documents but cannot validate or edit native geometry; disclose that limitation.
2. Read current state and inspect for manual additions, changed parameters and warnings. Last recorded view had Top Panels and Bottom Panels hidden; hidden is not absent. Do not hide or delete unfamiliar geometry to make counts match notes.
3. Ask the user for the next objective; the teaching exercise itself concluded. Do not automatically re-run all construction steps or create a replacement design.
4. For edits, summarize significant decisions, model incrementally, verify geometry, then update these local records. Record tested limits, remaining assumptions and save/version state.

## Remaining engineering boundaries

CAD checks found no reported warnings or tested interferences at the recorded configuration. These checks do not establish structural strength, continuous steering clearance, grip suitability, battery restraint, print retention, machining workholding/toolpaths or competition compliance. Full fastener installation, electronics layout, connector routing, strain relief and bumpers remain unfinished or deferred. A 120 in perimeter was an initial premise, not a verified current rule. Respect the user's previous successful construction experience while preserving the distinction between experience, calculations, CAD checks and physical testing.
