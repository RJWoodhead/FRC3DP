> Portable project snapshot, 2026-12-13. Copied from the original workspace STANDARDS.md. Read HANDOFF.md first; these local files remove the dependency on the parent workspace.

# Mechanical Design Standards

## Units

- Imperial as default, Metric acceptable if necessary.
- Match the units used by interfacing components and purchased hardware.
- Always explicitly identify units in calculations and design documentation.

## Preferred hardware

- Use files in the Fusion team workspace's `FRC Standard Parts` hierarchy by default for standard components. When duplicate filenames exist elsewhere, prefer the copy within this hierarchy; verify the full folder ancestry rather than relying on the immediate parent folder or filename alone.
- Do not modify source geometry in FRC Standard Parts. Insert unchanged purchased assemblies as links where appropriate; create independent project copies before cutting, drilling or otherwise modifying stock. Verify source identity and independence before editing.
- Standard FRC-compatible mechanical components.
- Prefer readily available hardware over custom-machined hardware.
- Verify manufacturer dimensions before creating mating geometry.

## Design priorities

1. Reliability and safety.
2. Ease of manufacture.
3. Ease of assembly and repair.
4. Low weight.
5. Performance.
6. Cost.

The relative importance of these priorities may change depending on the application.

## Parametric modelling

- Use descriptive parameter names whenever possible.
- Explicitly parameterize important fits and clearances.
- Avoid duplicated numerical constants.
- Preserve editable feature history.
- Use meaningful component and feature names.
- Prefer robust references to construction geometry.
- Computed parameter names start with a _ prefix to make it clear they are dependent.

## Mating fits and manufacturing allowance

- For clearance-fit design, assume printed and CNC-machined parts may have excess material at mating surfaces, including surface irregularities and printing elephant's foot. This is a conservative design assumption, not a claim that every manufactured dimension will be oversized.
- Offset one of the mating surfaces by the applicable allowance in `SHOP.md`, in the direction that removes material and increases clearance. If only one part is 3D printed, apply the allowance to that part by default. Otherwise choose the part that is most practical to adjust and record the choice.
- Apply the allowance once per mating interface; do not automatically offset both parts. Account for any clearance already included in the design to avoid double-counting.
- Use a named parameter such as `matingAllowance` and derived sketch or feature dimensions wherever practical, preserving nominal interface dimensions separately.
- The allowance is a surface-normal distance. For example, a 0.001" offset of a cylindrical hole wall increases its diameter by 0.002"; the same inward offset of a shaft surface decreases its diameter by 0.002".
- Treat the default as an initial allowance, not a guaranteed fit or a verified process tolerance. Adjust it using representative fit checks when needed. Press fits, bearing seats, and other intentionally tight interfaces require an explicit fit decision rather than automatic clearance.
- Record project-specific allowance values and departures from this convention in the project's `DESIGN.md`.

## Established team standards

### 3D-printed part chamfers and nozzle

- Standard print nozzle diameter: 0.4 mm. This is not a dimensional accuracy or clearance allowance.
- Default chamfer size: 1.2 mm, using equal distances on the adjoining faces (45 degrees between perpendicular faces). Use a named parameter and enter units explicitly.
- Add lead-in chamfers around insertion ends where they help parts enter mating openings. Use edge chamfers where appropriate for handling and printing; do not automatically chamfer every edge or reduce critical bearing/contact surfaces or thin walls.
- Fit-specific corner relief may use a different size to clear the mating part's internal corners. Record departures from the default in the project design notes.

### 3D-print export format

- User preference, confirmed 2026-12-24: prefer **3MF (.3mf)** over STL for printable parts and fabrication guides. Use STL only when a downstream tool explicitly requires it.
- Keep native Fusion designs and their editable feature history as the master. Share a full Fusion archive when distributing a design; export fresh print meshes from the intended component or body as needed.
- In Fusion, use **Save As Mesh → 3MF**, explicitly select millimeter units, and check the exported dimensions and print orientation in the slicer. Export separate physical parts separately unless a combined file is intentional.

### Printed-part load paths and material selection

- Team preference, confirmed 2026-12-12: use printed parts primarily as guides, locators and assembly jigs; route primary structural loads through metal parts wherever practical.
- If a printed part must carry load, prefer supported compression that presses the layers together (normal to the layer planes), avoiding loads that pull layers apart. This records the intended meaning of compression "through the layer lines"; it is not a universal maximum-strength orientation rule.
- Evaluate the actual geometry and loading, including shear, bending, local crushing, buckling and sustained-load creep. Choose print orientation for the complete load case and validate critical parts with representative testing; do not infer allowable loads from filament name alone.
- Use specialized/filled filaments such as PLA-CF and PAHT-CF only when their relevant properties justify the additional processing demands. Approved materials and equipment are recorded in SHOP.md.

### Blind (pop) rivets

- Team default nominal size, confirmed by user: 3/16 in diameter × 1/2 in body length.
- Purchased example: QWORK DG30325, Amazon ASIN B0C4L2R157, 500-piece pack. [Product listing](https://www.amazon.com/dp/B0C4L2R157), inspected 2026-12-10.
- Supplier lists aluminum body and aluminum mandrel, nominal 3/8 in flange diameter, and **6–8 mm (0.236–0.315 in) clamping range**. These are listing specifications, not independently measured or certified properties. The title also describes the size as 4.8 × 12 mm; do not treat rounded metric/imperial labels as exact equivalents.
- Grip/clamping range means total material thickness being fastened, not rivet body length. Verify the actual stack against the selected rivet's range for each joint; this purchased example is not automatically suitable for every bracket/tube combination.
- Blind-side insertion envelope, expanded diameter, required hole tolerance, and rated loads remain unverified. Measure representative unset and installed rivets or obtain a manufacturer's drawing before finalizing insert relief. Do not use the external flange diameter as a verified expanded-tail diameter.

The following sections are to be populated as standards are established:

- Fasteners and hole clearances
- Aluminum tubing and plate stock
- Shaft sizes
- Bearings
- Timing belts and pulleys
- Chain and sprockets
- 3D-printed component fits
- CNC-machined component fits
- Motor mounting interfaces
- Electrical and mechanical service clearances


## Reusable lessons from the chassis exercise

These are design-review practices, not approval of the worked example's dimensions or structural capacity.

### Layout, stock and assembly

- Define front/right/up and the boundary measured by overall dimensions before placing parts. Use a labeled top view to confirm handedness and mirrored variants; variant choice alone does not establish rotation.
- State whether an offset is to a face, centerline or perimeter. Separate adjustable layout dimensions from fixed purchased-part dimensions. Preserve stock hole pitch and phase; shortening a tube must not stretch its hole grid. Continuous dimensional parameters do not guarantee mounting alignment at every value.
- Build and check one representative connection before repeating it. Check wheel/fork motion, bolt access, cut-end ligaments and the complete load path; an insert is not proof of adequate tear-out strength.
- Organize assemblies by function, retaining shared definitions for genuinely identical parts. Reparent existing components when practical rather than rebuilding and losing references.

### Inserts and fastener access

- Check both unset rivet insertion and expanded-tail clearance. Rivet length is not grip range. Account for manually installed hardware's positional variation separately from nominal dimensions.
- Through-relief can permit alternative fasteners, but inspect crossing bolt paths and tool/nut access. Do not remove support around a vertical bolt merely to add a horizontal passage at the same position.
- End an insert between hole rows where practical to retain material around the last opening. Provide insertion lead-ins without consuming thin retaining lips or essential bearing surfaces.

### Enclosure panels and serviceability

- Separate load-bearing battery support, removable access covers and electronics mounting panels. Use independent thickness parameters; a close battery opening is not a positive battery restraint.
- Divide panels for actual machining envelope, cutter travel and workholding. Examine unsupported seams and independent removal. Alternating tabs on shared rails should provide multiple usable fastening positions for field repair.
- If flange pockets at adjacent stock holes touch or overlap, consider a continuous relief channel. Check remaining sheet thickness and hardware position variation. Pilot holes and blind drill guides are not final fastener-clearance holes.
- Follow gusset outlines where debris exclusion matters. Derive stationary hardware openings from geometry at the relevant panel height and check the full sheet thickness; separately include moving parts' swept envelopes. Do not use a single static section to clear a rotating wheel.
- Place cosmetic edge treatments late in the history. Moving hardware cutouts can remove the edges used by fillets and change tab/pilot allocation. Document when regeneration is required instead of claiming arbitrary parametric robustness.

### Wiring and flexible protection

- Protect both cut edges of a through-tube wire route; account for neighboring punched holes, flange space, wire bend radius, strain relief and assembly sequence. The sleeve bore, not the hole-saw diameter, determines usable opening.
- Flexible retention depends on geometry as well as material hardness. Distinguish 95A TPU from TPU for AMS (68D); thin walls may enable flexing but do not establish installation force or retention. Record relevant team experience separately from tests of a new printed part.

### Evidence and release

- Report CAD checks with scope: static interference, sampled motion, dimensional checks and parameter-change trials establish different things. No interference does not establish strength, continuous motion clearance or manufacturing fit.
- Keep nominal dimensions, manufacturing allowances and functional clearance separate. Record actual measurements, supplier specifications, estimates and user experience distinctly.
- Do not promote example values to universal standards: the 30 in frame, A/B assignment, 4.375 in tube setback, 7 in reinforcement inset, 8.5 in battery offset, 9/32 in insert relief, panel gaps and 0.8 mm sleeve walls belong to the project. A 120 in perimeter was a design premise, not a verified current competition rule.
