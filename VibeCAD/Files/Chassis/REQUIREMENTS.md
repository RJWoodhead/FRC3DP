# Parametric swerve chassis requirements

> Portable handoff updated 2026-12-13: read HANDOFF.md first. User reports the Fusion file is now saved; older unsaved statements are historical. Local SHOP.md, STANDARDS.md, CAPABILITIES.md, AGENTS.md, References/ and Guides/ are included. Newest status and HANDOFF.md supersede historical proposals; inspect the supplied model before editing.

- Owner: Trebor; mentoring exercise conducted as though the designer is a new student.
- Explain design actions and their purpose; ask focused questions in small groups.
- Design a basic FRC chassis with length and width adjustable in Fusion before manufacture, not a physically telescoping chassis.
- Four corner-mounted SDS MK5n swerve modules. User reports motor-equipped A and B mirrored variants in the team workspace.
- Corrected corner assignments: A at front-left and rear-right; B at front-right and rear-left. Left/right use the robot's perspective facing forward.
- Intended for eventual manufacture and robot use with refinements.
- Authoritative CAD files will remain in the Fusion team workspace.
- Initial chassis width: 30 in; initial chassis length: 30 in. Confirmed measurement boundary: overall structural frame including swerve module plates, excluding bumpers. Bumper design is deferred.
- Selected tubing: `1" x 2" x 0.0625 2" Drilled (WCP-0895)` from `FRC / FRC Standard Parts / Tubing`, with the 2 in dimension vertical.
- User states the tubing fits between two plates in the swerve modules; verify plate spacing and mounting interfaces in the source geometry.
- Tubing terminates at the module connections rather than extending to the frame corners. Derive cut lengths from module placement and connection geometry.
- Use simple square-cut tube ends, following the team's previous construction. Ends must clear the wheel and rotating module parts throughout the full steering sweep; no end notches are planned.
- Design new custom 3D-printed tube-end plugs for the module connections. User clarified that last year's inserts were custom, not the standard printable SDS plug. Determine plug geometry, fit allowance, material, print settings, and fastener support as part of this project.
- Custom inserts must provide clearance for insertion and blind-side expansion of pop rivets used to attach plates to the tube's 2 in faces. Rivet part number (or diameter/grip range), plate thickness, and required usable hole locations must be established before sizing the relief.
- Preserve the selected tubing's 0.5 in hole spacing. User confirms the dense hole pattern, including holes on the 2 in faces, is the reason for choosing this stock.
- User cites a 120 in perimeter limit as the sizing rationale. A 30 in square has a geometric perimeter of 120 in; applicable competition rules and their measurement definition remain unverified.

## Unresolved

- Exact source documents for the module variants and motor configuration.
- Frame joining method, material specification verification, and adjustment range.
- Loads, mechanism interfaces, electronics layout, bumper provisions, and applicable competition season/rules.


## Longitudinal reinforcement

- Two additional 2 × 1 in tubes from the inside of the front rail to the inside of the rear rail.
- Symmetric adjustable inset, initially 7 in from each outside side perimeter to the nearer tube face (implementation interpretation).
- Use existing WCP-0895 stock as independent project geometry, 2 in vertical. Attachment method to be determined.

- Add a transverse battery-support tube between the two longitudinal reinforcing tubes. Current rear-perimeter-to-centerline offset is 8.5 in, changed by the user after fitting the battery (supersedes initial 12 in). Maintain 2 in vertical orientation and common rail elevation. Offset remains adjustable; the user accepts regenerating panel tabs, fillets and pilot holes after a change instead of requiring automatic panel updates over every offset.


## Tube-junction gussets

- Use linked WCP-1060 L and WCP-1069 T gussets from FRC Standard Parts / Brackets / WestCoastProducts.
- Fit gussets above and below every tube-to-tube junction; maintain placement when frame dimensions or internal rail offsets change.


## Polycarbonate enclosure plates — 2026-12-11

- Eventually sandwich the frame with top and bottom polycarbonate plates; current task is bottom-panel layout concepts.
- Prefer parts machinable in-house within approximately 17 × 17 in, including practical workholding/cutter margins. Outside CNC machining is possible but less attractive.
- Rear battery area is the only bottom-panel area intended to carry equipment load. Other bottom plates are removable electronics-access covers.
- Electronics will be mounted upside down within the space between the upper and lower plates. Confirm their attachment structure and required access before locating seams/fasteners.
- Removable bottom plates attach with screws into 10-32 rivnuts in the tubing, not rivets. Rivnut model, grip range, installation-hole size and flange dimensions remain to be chosen.
- Panel thicknesses, battery support/retention and clearances remain undecided.

- Polycarbonate stock: 1/4 in and 1/8 in. Battery has previously rested directly on 1/4 in polycarbonate successfully; use that as the battery-panel design basis.
- Seat bottom plates directly against tube bottoms. CNC pocket the tube-facing side for rivnut flanges and cut through around protruding gussets and swerve modules; no panel standoffs intended.
- Use McMaster 95105A135 as provisional rivnut dimensional reference pending verification against actual team hardware.

### Approved panel details (supersede undecided items above)

- Battery plate: 1/4 in polycarbonate, independently controlled by `batteryPlateThickness`; riveted attachment permitted.
- Removable bottom covers: start with 1/8 in polycarbonate, independently controlled by `bottomPanelThickness`.
- Electronics mount upside down to the top plates.
- Clear rivnut flanges with continuous channels along usable mounting rows; CNC 1/8 in through pilot holes at usable stock-hole positions for later enlargement.
- Alternating mounting tabs along shared rails are approved. Each tab must cover multiple usable rivnut positions, providing a fallback if a rivnut becomes unusable. Neighboring panels must remain independently removable.
- Gusset cutouts must follow gusset outlines to reduce debris entry; broad rectangular clearance areas are not acceptable as the final layout.
- Corner cutouts must closely follow the swerve module, both motors and the full wheel steering envelope, with approximately 1/4 in clearance. Existing 1/16 in panel-to-panel seams are acceptable.

### Top panels — requested 2026-12-11

- Use 1/8 in polycarbonate with a separate top-panel thickness parameter; attach with rivets, with no rivnut-flange channels.
- Provide corresponding swerve/gusset clearances, checked against hardware at top-panel height.
- User refinement: construct top swerve cutouts from the intersections of module `Component10` and both Kraken motor bodies with the tube-top plane, offset for clearance. Do not substitute full-height enclosing outlines or the bottom-panel steering cutout for these top sections.
- Provide a battery opening flush against the rear battery face touching the rear tube; allow 1/16 in on the other three sides. Preserve the user's battery placement and 8.5 in battery cross-tube offset.
- On the upper face, provide a rectangular grid of 1/8 in diameter, 1/16 in deep blind drill-guide divots at 0.5 in pitch, aligned with the stock rivet-hole grid. These support student experimentation with electronics layouts.
- Reuse the in-house-compatible seven-panel division. Keep through pilots at usable rivet positions; omit blind divots at those holes and near panel/cutout edges. This is the implementation assumption communicated during construction.


## Wire passages — requested 2026-12-12

- Initial hole diameter 1.25 in; user recalls owning this hole saw, actual size to confirm before manufacture. Pass wires between compartments through both broad walls of each tube.
- Battery cross tube: two passages near its ends, centered on existing stock holes but far enough inward to clear gussets and battery.
- Each longitudinal tube: proposed three passages, 3 in apart, centered along the tube.
- Design protective inserts for all passages. Largest wire bundle / preinstalled connector envelope and retention design remain to be confirmed.


### Approved sleeve direction — 2026-12-12

User approved initial thin one-piece flexible sleeve spanning both tube walls with retaining flanges; Bambu TPU for AMS is a candidate and 95A TPU is available. Wire installation remains TBD, likely threaded after sleeves are installed. Prototype fit and retention before producing the full set; no assembled-connector clearance requirement has been established.
