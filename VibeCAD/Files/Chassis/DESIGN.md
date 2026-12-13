# Design decisions

> Portable handoff updated 2026-12-13: read HANDOFF.md first. User reports the Fusion file is now saved; older unsaved statements are historical. Local SHOP.md, STANDARDS.md, CAPABILITIES.md, AGENTS.md, References/ and Guides/ are included. Newest status and HANDOFF.md supersede historical proposals; inspect the supplied model before editing.

## Top panels — section-based cutouts, 2026-12-11

User requested riveted 1/8 in top polycarbonate panels with a close-fitting battery opening and a rectangular drill-guide grid. The seven-panel division follows the bottom panel envelope and tab sketches; top components have their own solid geometry, thickness, hardware cutouts and hole features. Top-panel lower faces sit at `_topPanelBottom = moduleTubeBottom + tubeHeight = 3.75 in`; upper faces are `_topPanelTop = _topPanelBottom + topPanelThickness = 3.875 in`. There are no rivnut channels in these parts.

The user corrected the first top-cutout attempt: use sections through swerve Component10 and both Kraken motors at the tube-top plane, then offset the section contours. The rebuilt design follows this instruction, rather than reusing bottom-panel wheel envelopes or full-height enclosing motor outlines. Exact BRep slices provide the outer boundaries at Z = 3.75 in. Component10 and X44 retain their section curves with native 0.25 in offsets. Fusion's direct X60 intersection did not produce a usable closed outline, and an offset of its exact sliced perimeter failed. Its sliced perimeter was therefore sampled to 0.00025 in curve tolerance and simplified by at most 0.00075 in; a native offset of 0.251 in includes the combined 0.001 in cleanup allowance. This follows the section rather than a convex enclosing outline. Section references are captured native BRep geometry; module replacements or changes to the section height require regeneration. Corner placement follows chassis width and length through named expressions.

Top gussets use captured outer CAD outlines with `panelGussetGap = 0.0625 in`, placed parametrically at their respective tube junctions. Hardware cutter construction is retained upstream for editing and excluded from the final physical assembly. Reconstructed panel corners use `panelCornerRadius = 0.0625 in` for the available 1/8 in endmill.

Battery opening: installed ES17-12 CAD bounding dimensions captured as `topBatteryWidth = 181 mm`, `topBatteryLength = 167 mm`, centered on X = 0 with rear face at `-chassisLength/2 + tubeWidth`. `topBatteryRearGap = 0 in` gives the requested nominal flush rear edge; `topBatterySideGap = 0.0625 in` applies to left, right and front. The opening has 1/16 in internal corner radii, which clear the modeled rounded battery corners. These dimensions describe the current battery, not a universal battery standard or a restraint design. If the user moves/replaces the battery, inspect and update the opening rather than assuming it follows arbitrary battery occurrence changes.

Drill guides use `topGuideDiameter = 0.125 in`, `topGuideDepth = 0.0625 in`, and `topGuidePitch = 0.5 in`. Their centers lie at integer multiples of the pitch from the chassis XY origin, matching the existing stock-hole grid at this chassis configuration. `topGuideEdgeMargin = 0.125 in` is the minimum sampled center-to-edge margin; it leaves at least approximately 1/16 in material outside the divot radius at retained positions. Existing through pilot locations are excluded from the blind grid. The divots have flat bottoms and leave 1/16 in web at nominal sheet thickness. They are drill guides, not countersinks or completed electronics fastener holes.

Usable rivet positions retain linked 1/8 in through pilots for selective enlargement. The blind guides use fully constrained seed sketches and native rectangular feature patterns, grouped around cutouts and holes. Counts and exclusions are generated for this layout; large outline changes need the guide allocation regenerated. Changing grid pitch independently would also lose alignment with fixed purchased-tube hole spacing.

Final validation results and outstanding manufacturing checks are recorded in the latest STATUS.md section.

## Current bottom-panel implementation and repair — 2026-12-11

This section supersedes the earlier panel concept and provisional discrete-pocket proposals below. Seven native, editable polycarbonate components are grouped under Bottom Panels. Panel upper surfaces seat at `moduleTubeBottom = 1.75 in`; thickness extends downward. Battery plate uses `batteryPlateThickness = 0.25 in`; the six removable covers use `bottomPanelThickness = 0.125 in`. `panelSeamGap = 0.0625 in`, `panelTabReach = 0.375 in`, and `panelCornerRadius = 0.0625 in` control mating seams, overlap and CNC corner radii.

The user added and constrained an ES17-12 battery, then changed `batteryCrossTubeRearOffset` from 12 to 8.5 in. Battery cross-tube center is now Y = -6.5 in. The existing special tab allocation was arranged around the former Y = -3 in T-gussets; the moving cutouts removed some edges referenced by five fillets, causing cached-geometry warnings. The former center seam also moved across a mounting tab because it was defined as half the battery offset.

Repair retained the seven panel component identities, frame and user battery constraint. Longitudinal tab ownership was rearranged around the new gusset locations; missing-edge fillets and filtered pilot-hole features were regenerated. `panelCenterSplit = 5.25 in` now independently positions the center-cover seam on a tab boundary. `panelSideSplit = 0.75 in` remains unchanged. Every usable shared-rail mounting tab has at least two stock-grid positions; most have three, and the center rear cover has a six-position tab on each longitudinal rail. The current allocation is a maintained layout for the 8.5 in offset, not a general automatic tab-allocation algorithm. The user explicitly accepts regeneration after future offset changes. Thickness parameters remain independently editable and were tested.

| Panel | Bounding envelope, in | Unique 1/8 in pilot holes |
| --- | --- | --- |
| Battery | 15.6875 × 8.8125 | 39 |
| Center rear cover | 15.6875 × 12.0625 | 33 |
| Center front cover | 15.6875 × 9.6875 | 33 |
| Each side rear cover | 7.8125 × 15.46875 | 28 |
| Each side front cover | 7.8125 × 13.96875 | 26 |

213 unique through pilots were checked against actual tube-hole locations and surviving panel material. A 0.18 in radius material ring was required around candidate centers; hardware-obstructed locations were omitted. Pilot holes are for later selective enlargement, not final screw clearance. The six covers have continuous `rivnutChannelWidth = 0.5 in` × `rivnutChannelDepth = 0.031 in` relief on the tube-facing side, avoiding tangent individual pockets and allowing additional field-installed rivnuts. The battery plate has no rivnut channels because it may be riveted. Actual installed rivnut dimensions and fit remain to be confirmed.

Bottom gusset cutouts use captured exact outer CAD contours, offset by `panelGussetGap = 0.0625 in`, and parameter-driven placement. Corner clearances use the module plate outline, conservative enclosing motor/connector silhouettes, and a circular full steering envelope. `panelSwerveGap = 0.25 in`; motor silhouette sampling adds `panelEnvelopeSamplingAllowance = 0.01 in`. The wheel/fork reference radius `panelWheelSweepRadius = 2.30 in` exceeds the sampled maximum CAD radius of approximately 2.29422 in. These are conservative CAD envelopes, not physical steering or structural validation. Captured shapes must be regenerated if the source hardware geometry changes. `panelEndLipRelief = 0.25 in` trims narrow side-panel end lips. Disconnected corner offcuts are removed with native features.

Construction cutters remain editable upstream but a final native Remove feature excludes their component from the finished assembly. Final checks: seven single-body panels, healthy timeline after Compute All, 79 candidate exact interference checks with no overlaps, all 213 pilot centers open, unchanged user battery transform, and successful temporary thickness changes to 0.375/0.250 in followed by restoration to 0.250/0.125 in. All envelopes fit inside the nominal 17 × 17 in CNC limit; workholding/CAM still require review. No save was issued.

For later battery-offset changes, inspect the live assembly first. Adjust tab ownership around the relocated gussets, keep transverse seams at suitable tab boundaries, regenerate affected fillets and filtered pilot positions, and verify channel targets. Preserve the battery and its constraints; do not truncate the timeline to rebuild panels. Recheck multiple fallback holes per tab, one connected body per panel, interference, seating and CNC envelopes. Arbitrary offset/width/length changes have not been qualified for these repaired panel details.

- Confirmed: parametric length and width; four SDS MK5n corner modules.
- Initial length and width are each 30 in. Tubing is oriented with its 2 in dimension vertical and is intended to fit between module plates. Verify the interface before constructing frame members.
- Keep chassis length and width independent; derive rectangular perimeter as `2 * (chassisLength + chassisWidth)`. A competition limit, if applicable, is a separate verified requirement rather than a fixed relationship between these dimensions.
- Confirmed: overall frame dimensions include the corner module plates and exclude bumpers. Tubing stops at module connections; derive each cut length from the actual connection locations, not from the overall frame dimension alone. Do not assume A/B connection offsets are identical before inspection.
- User corrected the corner arrangement after reviewing the top-view diagram: A at front-left and rear-right; B at front-right and rear-left. This supersedes the original assignment. Left/right are defined from the robot's perspective facing forward. Verify module rotations, mounting alignment, and clearance before construction; variant assignment alone does not define rotation.
- Use the existing motor-equipped source assemblies once identified; do not infer exact motor specifications from filenames alone.
- Follow root manufacturing and fit standards. No structural calculations or manufacturing validation performed yet.
- User reports last year's tubing used simple square cuts shortened enough to avoid the steering wheel assembly. Use this as the intended fabrication approach, while independently verifying the full rotating envelope, mounting-hole retention, and end clearance for this model. Exact cut setback and operating clearance remain undetermined.

## Initial source geometry inspection — 2026-12-10

Read-only inspection of A v5, B v4, and tubing v1; these are CAD measurements, not physical-stock or manufacturer verification.

- Module source models use Y as the vertical direction. Lower plate upper face Y = 1.75 in; upper plate mating face Y = 3.75 in on both variants: nominal separation 2.000 in.
- Both assemblies contain components labeled Kraken X60 Powerpole and Kraken X44.
- Lower plate mounting axes include positions 4.5 and 6.0 in from the corner along each arm, offset 0.5 in from the adjacent outer edge (signs differ between variants). These give 1.5 in spacing; final connection/cut geometry remains unverified.
- Tubing model bounds: 47 in long, 2 in tall, 1 in wide; planar wall offsets indicate 0.0625 in wall thickness.
- Modeled holes through the narrow faces are 0.196 in diameter on 0.5 in longitudinal centers. User confirms the team chooses this tubing for its many holes on 0.5 in centers, including holes on the 2 in faces; user believes `2" Drilled` distinguishes those drilled faces, not longitudinal pitch. No filename/pitch conflict is established. Manufacturer naming interpretation remains unverified.
- Existing holes impose a discrete alignment constraint when frame dimensions change. Proposed approach: preserve hole pitch and flag sizes requiring additional drilling, rather than stretching the hole pattern. User preference pending.
- Cut lengths, end clearance, full steering envelope, fastener access, and assembled interference have not yet been verified.

## Preliminary steering-clearance estimate

- Read-only tessellation of A-module Component1 and Component2 at requested 0.001 in surface tolerance, clipped to tube height Y=1.75–3.75 in, gave maximum sampled radii of 2.01621 and 2.29422 in about the inferred steering axis X=-2.625, Z=2.625 in. This is an approximate geometric screening calculation, not an exact interference test or physical validation. Other parts and B-module sweep still require validation.
- With a 1 in wide tube flush to the outer frame edge, a cut 4.25 in from the corner places its nearest inner corner about 2.29810 in from that axis: only about 0.004 in nominal radial margin in this screening calculation. This is not sufficient evidence to release that cut for manufacture.
- Moving the cut to 4.375 in increases estimated radial margin to about 0.094 in, but leaves the mounting hole at 4.5 in only 0.125 in from the end (approximately 0.027 in ligament beyond a 0.196 in hole). Do not approve this alternative without assessing the connection and reinforcement.
- User confirmed custom 3D-printed inserts were used inside the tube ends for support and requested new custom plugs for this project. The standard printable SDS plug is a reference only, not a selected component. Develop the custom plug and bolt load path alongside the cut and mounting details; an insert does not automatically establish adequate strength at the thin aluminum end ligament. Neither candidate cut is approved.
- SDS product page confirms compatibility with 2 x 1 in tubing with 0.5 in pitch 10-32 clearance holes. Reviewed its REV1 layout drawing; it does not specify a tube cut length. Sources accessed 2026-12-10: https://www.swervedrivespecialties.com/products/mk5n-swerve-module and https://cdn.shopify.com/s/files/1/0065/4308/1590/files/MK5n_Layout_Drawing_REV1.pdf?v=1746412936.

## Trial connection proposal — pending approval

- Repeated the mesh screening on B-module Component2 and Component4 about X=-2.625, Z=-2.625 in. Results match A: 2.01621 and 2.29422 in sampled radii within tube height. This confirms the preliminary A/B symmetry for these two bodies, not full assembly clearance.
- Candidate `tubeEndSetback = 4.375 in` measured along either frame edge from the outer corner. Derived side-tube length = `chassisLength - 2 * tubeEndSetback`; front/rear-tube length = `chassisWidth - 2 * tubeEndSetback`. At 30 x 30 in all four are 21.25 in.
- Hole centers along each candidate tube: 0.125, 1.625, 19.625, and 21.125 in from its first cut end, for module holes 4.5 and 6 in from each frame corner. All lie on one 0.5 in stock-hole grid; end cuts must preserve this phase rather than center arbitrarily on the source stock.
- Estimated radial clearance for the two screened rotating bodies is approximately 0.094 in; not a full interference check, tolerance budget, or strength verification.
- First-hole center is only 0.125 in from the cut; with 0.196 in diameter this leaves only 0.027 in aluminum beyond the hole. This connection is NOT released for manufacture. A printed insert alone does not prove adequate tear-out resistance or long-term clamp retention.
- Proposed custom insert concept: one insert at each tube end (eight total), extending beyond both module bolts (1.5 in spacing), with clearance holes for the through-bolts and exterior relief for the tube's internal corners. Length, clearance, print material/settings, and whether rigid compression spacers are needed remain to be designed. Preserve source Standard Parts and create new project components.
- Next approval is for a trial CAD connection using these provisional cuts and insert concept, followed by assembly/interference and connection review; it is not approval to manufacture.

## Trial connection built in VibeChassis

### Rivet relief measurements and proposal — 2026-12-10

- User reports typical attached plates are 0.100 or 0.125 in, sometimes 0.250 in polycarbonate; the team's nominal 1/2 in rivets have worked well in practice.
- User measured several expanded tails at approximately 0.230 in diameter. This is sample evidence, not a maximum specified envelope across all grip thicknesses.
- A 0.250 in insert pocket gives 0.010 in radial clearance around a centered 0.230 in tail. Proposed prototype pocket diameter: 0.28125 in (9/32), giving approximately 0.0256 in radial clearance before print/alignment variation; apply the workspace manufacturing allowance separately and once. This is insert relief only; preserve existing aluminum rivet holes. Proposal not yet modeled or approved.
- Pocket depth must clear the unset tail during insertion as well as the expanded tail, with local checks against module bolt passages and remaining insert material. Actual blind-side protrusion remains to be measured.
- With a 0.0625 in tube wall, total stacks are 0.1625, 0.1875, and 0.3125 in respectively. First two are below the purchased listing's 6–8 mm range; the last is within it. Record successful team experience without treating it as rated joint strength or changing supplier specifications.

User approved construction of the trial connection. Created one front-left A module reference, one independent copied WCP-0895 rail, and one new custom insert. Standard source documents remain unmodified. The trial is Z-up, with +Y toward robot front and +X to robot right. Module outer corner is at X=-15, Y=15 in; ground contact reference is Z=0. Occurrences are grounded for this isolated study; full-frame parametric placement is not implemented yet.

- Rail: 21.25 in long, front cut 4.375 in from corner. An editable intersection feature trims the copied stock while retaining its original hole pattern. No scale/stretch operation is used.
- Insert: trial length 2.25 in; section 0.873 x 1.873 in; four longitudinal 0.0625 in corner chamfers. Two 0.201 in through-holes at 1.5 in centers. These are prototype choices, not manufacturing standards. Print material/settings remain unset.
- Named parameters include `chassisLength`, `chassisWidth`, `tubeEndSetback`, `plugLength`, `plugAllowance`, `plugHoleDiameter`, and `plugCornerRelief`; derived names use `_`. Chassis width is recorded for future assembly but does not reposition this isolated connection. Stock section and module interface dimensions should not be edited independently of the purchased parts.
- All three created sketches are fully constrained. Feature history has no warnings/errors; the imported stock timeline group reports Unknown health (a group container, not a failed feature).
- Static pairwise interference checks found no volumetric overlaps between the rail/insert and modeled module bodies, or between rail and insert. Nominal measured rail-to-insert minimum gap is 0.001 in.
- Exact BRep distance checks on temporary copies of the two identified rotating bodies at 5-degree steps over 360 degrees found sampled minimum distances of 0.37373 in (Component1) and 0.11095 in (Component2) to the rail/insert. This is sampled geometry validation, not a continuous-motion proof or physical load test. The earlier radial-envelope estimate remains a conservative screening reference.
- Changed length/setback/allowance to 29.5/4.4/0.003 in and recomputed successfully: rail 20.7 in, insert section 0.869 x 1.869 in. Restored 30/4.375/0.001 in and confirmed nominal dimensions and healthy features. This verifies local feature response, not full-frame mounting compatibility at arbitrary sizes.
- Visually inspected the assembly and isolated insert; restored assembly visibility afterward.
- Open document changes have NOT been saved to a new Fusion version. Source documents were verified unmodified after construction.

Outstanding: the 0.027 in aluminum end ligament and approximately 0.0245 in insert ligament beyond the first hole remain structural concerns. The custom insert is a fit prototype, not a validated solution for tear-out, impact loading, or clamp creep. Confirm reinforcement/load path and physical tests before release or repeating this connection throughout the chassis.


## Full parametric assembly and approved through-relief — 2026-12-10

This section supersedes earlier trial-only placement and pending relief proposals.

User approved 9/32 in nominal relief, a longer insert ending between stock holes, and through-passages at the three unobstructed columns. Insert length is now 2.375 in. Nine transverse passages use `rivetReliefDiameter = 0.28125 in` and `_rivetReliefDiameter = rivetReliefDiameter + 2 * plugAllowance`, giving 0.28325 in modeled diameter. The cut extends symmetrically beyond both faces. `rivetReliefDepth` was removed because there are no blind pockets. Hole centers retain the fixed purchased-stock grid. Both vertical bolt columns remain solid around their existing vertical bores; horizontal fasteners at those columns would cross the module bolts. Final column-to-end ligament is approximately 0.1084 in. Physical print and load validation remain required.

Assembly contains four linked modules, two side-rail occurrences sharing one project-copy definition, two cross-rail occurrences sharing a separate project-copy definition, and eight insert occurrences sharing one definition. Sources remain unmodified. Rails retain punched-stock geometry and native editable cut features. Sixteen rigid joints locate all parts on fully constrained layout sketches and oriented joint origins. Module corner layout follows half-width/half-length. Rail and insert anchors use moduleFirstBolt and half tube width; elevation is `_tubeCenterHeight = moduleTubeBottom + tubeHeight / 2`, with measured `moduleTubeBottom = 1.75 in`.

Change `chassisWidth` and `chassisLength` to resize the frame. Side rail length is `_trialTubeLength = chassisLength - 2 * tubeEndSetback`; cross rail length is `_crossTubeLength = chassisWidth - 2 * tubeEndSetback`. The legacy side-length parameter name is retained to preserve existing expressions. Other useful prototype parameters are plugLength, plugAllowance, rivetReliefDiameter, and tubeEndSetback. Do not change purchased stock/module dimensions independently. Fixed hole spacing means arbitrary frame dimensions may need extra drilling; resizing is not a hole-alignment guarantee.

Validation: at 28 in wide × 29 in long, all 16 part transforms matched their intended layout datums; side/cross rails measured 20.25/19.25 in. Restored 30 × 30 in and verified all transforms again, with four 21.25 in rails. No timeline warnings/errors; imported group containers may report Unknown. Static interference checks examined 834 bounding-box candidate body pairs across distinct rail/insert/module groups and found no overlaps. Internal module contacts and module-to-module pairs were excluded. Visually inspected isolated insert and complete top-view frame. Full continuous steering and structural validation remain open. Latest CAD edits are unsaved.


## Insertion lead-in and retained tubing — 2026-12-10

User elected to leave tubing lengths unchanged based on successful similar construction last year. Retain current setback and tube lengths; previous concerns remain unverified engineering notes, not a request to change the accepted geometry. User identified a Carvera-machined aluminum insert end as a possible fallback reinforcement. No aluminum end is currently designed or required.

Added `plugLeadInChamfer = 1.2 mm`, equal-distance, around the eight-edge perimeter of the insert's inward end (local X maximum). This creates a tapered entry while retaining the existing tube-corner relief of 0.0625 in along the longitudinal edges. That earlier relief serves the mating tube's internal corners and is a documented exception to the new general 1.2 mm chamfer default. The lead-in is shared by all eight insert instances. Recomputed successfully: one insert body, eight instances, no timeline feature warnings/errors. Tube geometry unchanged. CAD remains unsaved.

User explicitly authorized recording 1.2 mm printed-part chamfers and the 0.4 mm nozzle in shared standards; STANDARDS.md and SHOP.md now reflect these preferences.


## Longitudinal reinforcing tubes — 2026-12-10

Added two WCP-0895 project-copy reinforcing rails spanning the inside faces of the front/rear rails, with the 2 in section vertical and the same elevation as the perimeter tubing. Interpretation of requested inset: distance from outside side perimeter to the nearer reinforcement face, not centerline. `reinforcementInset = 6 in`; `_reinforcementCenterOffset = chassisWidth / 2 - reinforcementInset - tubeWidth / 2`. Initial centerlines X = ±8.5 in. Nominal length `_reinforcementLength = chassisLength - 2 * tubeWidth` is 28 in. Ends are at Y = ±14 in and touch the inner perimeter rail faces. No manufacturing end clearance has been applied to this nominal layout.

Both occurrences share a separate independent copied-stock component, with editable square-cut feature, fully constrained placement sketches, and rigid placement joints. Perimeter rails and Standard Parts remain unchanged. Stock hole grid is preserved; at the current centered cuts, end cuts pass through stock-hole centers. Connection brackets, fastening holes, any necessary end adjustments, and attachment hardware are not yet designed.

Validation: at chassisWidth 28 in, chassisLength 29 in, reinforcementInset 5.5 in, the braces measured 27 in long and centers X = ±8 in; no joint errors. Restored 30/30/6 in; measured bounds X [-9,-8] and [8,9], Y [-14,14], Z [1.75,3.75] in. Static interference analysis found no overlaps among 11 bounding-box candidate pairs against existing assembly bodies. No feature warnings/errors. Motion/load/attachment validation remains pending. Latest CAD changes remain unsaved. Camera explicitly oriented +Y upward for the final top view.


## Battery cross tube and 7 in reinforcement inset — 2026-12-10

User changed the longitudinal reinforcement inset to 7 in to allow more gusset space. Inset still means outside side perimeter to nearer tube face; centerlines now X = ±7.5 in for the 30 in chassis. Longitudinal tubes remain 28 in long.

Added an independent project-copy WCP-0895 cross tube between the inner faces of these reinforcements, 2 in vertical at the common rail elevation. `_batteryCrossTubeLength = chassisWidth - 2 * reinforcementInset - 2 * tubeWidth` gives 14 in. `batteryCrossTubeRearOffset = 12 in` is interpreted as rear outside frame perimeter to cross-tube centerline, so Y = -3 in initially. This is a battery mounting support location; battery tray, restraint, gussets and fasteners are not included. Nominal butt-contact geometry has no end allowance yet.

A fully constrained sketch references the rear perimeter and measures forward to the cross-tube centerline, including positions forward of chassis center. Rigid joint locates the copied component; stock hole spacing remains unchanged. At width/length/inset/rear-offset = 28/29/6.5/17 in, cross tube measured 13 in long with center Y = 2.5 in, no joint errors. Restored 30/30/7/12 in: bounds X [-7,7], Y [-3.5,-2.5], Z [1.75,3.75] in. Static interference checks of the changed internal rails versus the assembly found no overlaps among six bounding-box candidate pairs. No feature errors. CAD remains unsaved.


## Browser hierarchy cleanup — 2026-12-10

Reorganized the existing model rather than rebuilding. Root now has four identity-position, grounded organizational subassembly occurrences: Swerve Modules (4 linked module instances), Rails (7 tube instances), Printed Parts (8 insert instances), and Gussets (empty, ready for next task). Used Fusion occurrence reparenting, retaining native part feature histories, shared component definitions, linked standard modules, and all 19 root placement joints. Layout datums remain at root because they define relationships across the subassemblies.

After reparenting, tested width/length/inset/battery rear offset = 28/29/6.5/17 in; all 19 physical part transforms matched their intended datums and no joint errors occurred. Restored 30/30/7/12 in and repeated checks successfully. No feature warnings/errors. No geometry redesign or Standard Parts edits. CAD remains unsaved. Future scripts must traverse these subassembly occurrences rather than expect physical parts directly at root.


## Top/bottom tube-junction gussets — 2026-12-10

Added 12 linked Standard Parts gussets within Gussets: eight WCP-1060 L gussets at the four perimeter-to-longitudinal junctions, and four WCP-1069 T gussets at the two battery cross-tube junctions. Each junction has top and bottom coverage. L arms face toward the chassis interior to avoid the swerve module plates. Perimeter rails do not directly touch one another at the swerve corners, so no additional tube-to-tube gussets were added there.

Verified source ancestry for both files: FRC / FRC Standard Parts / Brackets / WestCoastProducts. WCP-1060 ID urn:adsk.wipprod:dm.lineage:ZBFhb4khRVeg-UWEEUIGlg; WCP-1069 ID urn:adsk.wipprod:dm.lineage:SOI8a5GFRHmJJe-mmYcKSA. Both library models measure 2.5 mm thick (not exactly 0.100 in), with 0.196 in diameter holes on a 0.5 in grid. These are measurements of the selected CAD, not independently certified manufacturer dimensions. `gussetThickness = 2.5 mm` positions the plates against tube top/bottom surfaces. Sources were inserted as links, not edited.

Twelve fully constrained root anchor sketches and rigid joints drive placement from chassis dimensions, reinforcement inset and battery cross-tube offset. Parts were moved into Gussets with joints retained. All hole centerlines coincide with existing tube-hole axes at the initial geometry. However, one hole per gusset lies at a tube-end seam/half-hole: exclude that location from the fastening plan. No fasteners were inserted or fastening strength established.

Static interference checked 24 bounding-box candidate pairs against existing components with no overlaps. Combined resize test at width/length/inset/battery offset 28/29/6.5/17 in passed all 31 placement-transform checks; restored 30/30/7/12 in and repeated successfully. All gusset anchors fully constrained. This verifies placement response, not hole alignment for arbitrary non-grid dimensions. CAD changes remain unsaved.


## Bottom panel layout concept — 2026-12-11, not yet approved or modeled

Current frame has longitudinal tube centers X = ±7.5 in and battery cross-tube center Y = -3 in. Proposed seven-panel scheme uses boundaries over longitudinal tube centerlines: one central rear battery panel with nominal 15 × 12 in envelope, two central forward covers approximately 15 × 9 in each, and four side covers approximately 7.5 × 15 in each. All are below the 17 × 17 in machining envelope before corner/service cutouts and fit gaps. These are layout envelopes, not released cut sizes. Top plates are outside the present layout task.

Central rear seam sits over the battery cross tube. The two forward central covers need a transverse seam within the 18 in front section: no existing rail supports that seam. Options are a free seam with each panel independently screwed along both longitudinal rails (subject to thickness/deflection checks), removable backing tabs, or an additional transverse support. Side cover transverse seams likewise have no continuous cross-rail beneath them. No additional rail or backing has been selected.

Bottom gussets protrude 2.5 mm below tube bottoms, and rivnut flanges will also affect the seating plane. Establish a consistent panel mounting plane with suitable spacing or designed relief, rather than forcing polycarbonate over local steps. Provide swerve sweep/service cutouts, sensible fastener edge distances, and separate screw positions for independently removable neighboring covers. A 15 in central panel is a nominal allocation, not automatically sufficient overlap for two screw rows along a shared 1 in rail.

Battery load path and positive restraint require separate design; enclosure covers must not inadvertently carry upside-down electronics or a battery load. Thickness decision and whether the battery rests directly on the lower plate are pending. No panel geometry created in this concept step.


## Provisional panel rivnut reference — 2026-12-11

### Subsequent mounting-tab decision

User approved alternating mounting tabs and requires multiple usable rivnut locations per tab for field repair. Start with three consecutive positions on the 0.5 in stock grid (1.0 in between first and last centers), plus adequate end margins and rounded internal corners. Three is a modeling assumption, not a team standard. Stagger complementary tabs between neighboring panels; keep relief channels and pilot holes within each panel's material. Exclude hardware-obstructed positions and adjust tab extent/location rather than leaving a tab with only one usable position. Final tab envelopes, edge distances, CNC clearance and interference checks remain to be modeled and verified.

User selected McMaster-Carr 95105A135 as a dimensional guide, not a confirmed match for team inventory. Product page inspected: https://www.mcmaster.com/95105A135/ . Listed 10-32 ribbed, zinc-yellow-chromate-plated steel rivnut: flange diameter 0.415 in, flange thickness 0.030 in, body diameter 0.296 in, under-flange length 0.475 in, installed length 0.315 in, grip range 0.020–0.130 in, drill size 19/64 in (listed decimal 0.2968 in). The nominal 0.0625 in tube wall falls within this grip range. Existing 0.196 in stock holes must be enlarged at selected rivnut locations; do not enlarge all holes indiscriminately.

Provisional flange-pocket geometry following workspace 0.001 in per-surface CNC allowance: diameter 0.417 in, depth 0.031 in. Keep flange diameter/thickness and allowance separate named parameters when modeling. These are starting fit dimensions, not verified as-installed clearance; actual hardware and a test pocket must be checked before manufacture. Remaining thickness under the pocket is 0.219 in in a 0.250 in plate, or 0.094 in in a 0.125 in plate. These arithmetic values do not establish pull-through or battery support strength.

User confirmed stock polycarbonate thicknesses 0.250 and 0.125 in, with successful previous battery support on 0.250 in. Bottom plates should seat directly against tube bottoms: pocket tube-facing surfaces for rivnut flanges and make through-cutouts around protruding gussets/swerve modules, rather than using spacers. Cover thickness 0.125 in remains a proposal; 0.250 in battery panel is the working design basis. No panel geometry created yet.


## Wire passage proposal — 2026-12-12 (not modeled)

Live VibeChassis inspection confirms battery cross tube X=-7..7 in, Y=-7..-6 in; longitudinal tubes X=-8..-7 and 7..8 in, Y=-14..14 in. Tube Z=1.75..3.75 in. Proposed centers all Z=2.75 in. Existing 0.196 in stock holes verified at battery X=±5 in and longitudinal Y=-3,0,3 in. These give two passages 2 in from the battery tube ends and three centered passages per longitudinal tube, all through both broad walls.

Proposed protective sleeve envelope: maximum flange OD 1.5 in, two mating halves spanning the 1 in tube width, rounded wire entrances. At battery X=±5, a 1.5 in flange has at least 0.375 in lateral separation from the nearby WCP-0697 gusset bounding box and 0.687 in from the battery bounding box. These are conservative axis separations, not completed insert interference or wire bend-radius validation. Nominal 1.25 in holes leave 0.375 in to the tube top/bottom exterior, before existing perforations; no strength qualification performed.

The hole-saw circle slightly intersects diagonal neighboring stock holes: center distance sqrt(0.5^2+0.5^2)=0.7071 in, less than 0.625+0.098=0.723 in. Thus the cut perimeter has small notches; sleeve flanges should cover them and retention must not rely on an uninterrupted circular edge. Sleeve ID, wall thickness, retention and printed material remain proposals pending connector needs. Test on real drilled stock before producing the set. No CAD geometry changed during this inspection.


### Wire-sleeve material refinement — 2026-12-12

User confirms 95A TPU is available, often uses Bambu TPU for AMS for convenience, and can use other grades. Manufacturer specifies TPU for AMS as Shore 68D; do not treat it as 95A or assume identical flange flexibility. Proposed one-piece flexible sleeve spans both tube walls with end flanges and rounded wire entrances; installation requires compressing a flange through the holes. Prototype insertion and retention on drilled scrap before committing to this approach, especially with the harder AMS grade; the earlier two-piece approach remains a fallback. No sleeve geometry created or retention validated yet.

Wire installation remains TBD, likely threading wires after sleeve installation. Largest connector clearance is not established; do not claim assembled battery connectors will pass. Shared SHOP.md and STANDARDS.md updated with user-authorized materials and metal-primary-load-path preference.


## Wire passages and flexible sleeves completed — 2026-12-12

Supersedes earlier unmodeled/two-piece proposals. User approved proceeding with thin one-piece flexible TPU sleeves, accepting Bambu TPU for AMS as a candidate despite its higher hardness. No new Fusion save performed.

- Eight 1.25 in passages cut through both broad tube walls: battery cross tube at X=±5 in (2 in from each end), Y=-6.5 in; longitudinal tubes at X=±7.5 in, Y=-3,0,3 in. All centers Z=2.75 in. Two fully constrained native midplane sketches and symmetric cuts modify only the project-copy tubes. Both longitudinal instances share one component and update together.
- Eight occurrences of one native editable `Wire passage sleeve - flexible TPU` component are under `Printed Parts`. Eight rigid joints reference the hole sketch circles, preserving placement when the hole parameters change. Each sleeve is one connected body, with a barrel spanning both walls and a flange outside each wall.
- Initial wall and flange thickness: 0.8 mm each. Flange OD 1.5 in. Barrel OD 1.248 in (nominal hole minus the standard 0.001 in radial printed-part allowance, once). Clear bore approximately 1.1850 in. Grip length between flanges is tubeWidth + 0.2 mm total axial clearance; total sleeve length approximately 1.07087 in. Entrances and flange outer edges have 0.3 mm radii. The standard 1.2 mm chamfer is intentionally not used on these thin flexible lips. Internal flange/barrel shoulders remain unfilleted to avoid adding material into the tube fit.
- Parameters: `wirePassageDiameter`, `wireBatteryEndInset`, `wireLongitudinalPitch`, `wireSleeveAllowance`, `wireSleeveWall`, `wireSleeveFlangeDiameter`, `wireSleeveFlangeThickness`, `wireSleeveAxialClearance`, `wireSleeveEdgeRadius`; derived `_wireSleeveOD`, `_wireSleeveID`, `_wireSleeveGrip`. Keep edge radius compatible with flange thickness; arbitrary parameter ranges are not qualified. Material intent is recorded as a component attribute, not a verified material/strength simulation model.
- Verified one body per tube/component, fully constrained new sketches, clear passage centers and off-center samples through both metal walls, and clear sleeve bore samples. Exact interference checks of all eight bounding-box candidate sleeve/assembly pairs found no overlaps, including hidden panel geometry. No timeline warnings/errors. Battery transform preserved.
- Parameter trial: diameter 1.3 in, longitudinal pitch 3.5 in, battery end inset 2.5 in recomputed without warnings and all eight sleeve centers followed correctly. Restored 1.25/3/2 in and rechecked final placement and health. This tests geometry dependencies, not strength or every possible layout.
- Visually inspected assembly; left existing top/bottom panel visibility off as found, fitted oblique view, new joint glyphs hidden.

Manufacturing remains prototype-dependent: confirm actual hole-saw size, deburr all cut edges and neighboring notches, then test insertion, pull-out retention and wire abrasion on drilled stock with the intended TPU grade. The 0.001 in radial allowance is an initial team default, not a guaranteed hole-saw fit. One flange must flex through both walls and recover outside the far wall; CAD interference checks do not validate that deformation. Threading wires after sleeve installation is the current expectation; connector fit, wire fill, bend radii and strain relief remain undefined. No structural load rating is claimed for the perforated tubes or sleeves. If printing with sleeve axis vertical, evaluate support/bridging of the upper flange. Prototype before printing all eight.
