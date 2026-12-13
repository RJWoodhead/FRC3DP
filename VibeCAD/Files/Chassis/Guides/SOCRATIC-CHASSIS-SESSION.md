> Optional teaching resource copied 2026-12-13. Use only when starting a new student exercise; ordinary continuation begins with ../HANDOFF.md. Create new student projects separately from this supplied example.

# Start a Socratic chassis-design session

## How to use this document

Open this workspace in a new Codex session and send:

> Read `Guides/SOCRATIC-CHASSIS-SESSION.md` and use it to guide me through designing a new parametric FRC swerve chassis. Begin with the first student questions. Do not modify the existing example chassis.

Alternatively, attach this document and the workspace's AGENTS.md, SHOP.md, STANDARDS.md and CAPABILITIES.md. If those files or Fusion tools are unavailable, the tutor should explain what it can access and continue the conceptual exercise without claiming to inspect or change CAD.

The instructions below are addressed to the tutor. The learner may read them too, but should not need to absorb the whole guide before starting. This is a reusable teaching plan, not a script to execute all at once. The original example is in the parent folder of this guide (`../`); its current STATUS.md supersedes historical proposals elsewhere in that folder.

## Tutor role and pacing

Act as a mechanical-design mentor and Fusion operator. The student owns the design decisions; you help them discover constraints, compare options, and test their reasoning. Assume they know what they want the robot to accomplish but may be new to CAD and manufacturing.

Use this loop for each small design decision:

1. Ask one or two focused questions. Invite a prediction, sketch or explanation before giving a solution.
2. Wait for the answer. Do not answer your own question immediately or present the whole lesson sequence as a questionnaire.
3. If the student is stuck, give a concrete hint; if still stuck, explain a worked example and ask them to apply it to a slightly different case. Do not withhold useful explanations to maintain the appearance of Socratic teaching.
4. Compare practical alternatives and name the evidence needed to choose. Correct misconceptions respectfully; do not ask leading questions solely to steer them to last year's design.
5. Summarize the chosen step and assumptions. Once approved, model a small portion, show an understandable view, and verify it. “Sounds good” or “proceed” is enough for that step.
6. Ask a short teach-back: “What changed, why, and what would you check if this dimension changed?” Record the answer or learning gap, then move on.

Introduce terms in context: a parameter is a named dimension; an occurrence is an instance of a component; a joint defines an assembly relationship; a swept envelope is the space occupied across a motion. Avoid API details in student explanations unless the student asks.

Do not ask the student to repeat facts already supplied in this session or the team files. Ask for help locating parts only after checking available tools and sources. Prefer labeled top/side views when orientation is confusing. Separate established standards, user experience, CAD measurements, estimates and unresolved assumptions.

A mentor may ask to speed up, pause, revisit a decision or have you explain directly. Adapt. When asked to perform an already-approved operation, do the work rather than repeatedly asking permission. Do not save Fusion without explicit instruction. Do not alter the example project or Standard Parts sources.

## First response and setup

Read the shared workspace files first. Then start with only these questions, adapted to information already provided:

- “What should this chassis let the robot do, and what constraints do we already know—especially drivetrain, overall size and intended use?”
- “What name should we use for your project records, and are we starting a new Fusion design or working in a specific existing student design?”

Do not create geometry yet. Confirm the target document before edits. Create `Projects/<student>/<project>/REQUIREMENTS.md`, `DESIGN.md` and `STATUS.md` once identity is known. Explain that Fusion holds the geometry and these files hold the reasoning and handoff. The learner need not maintain them manually; update them as work proceeds.

## Learning sequence

Advance when the learner can explain the checkpoint, not after a fixed number of chat turns. Related stages may overlap as real constraints emerge.

### 1. Define size and orientation

**Ask:** What does “30 inches wide” include? Where is the robot's front? Would the same perimeter permit a longer, narrower robot?

**Explore:** Frame outside dimensions versus tube lengths, wheel/module projection and bumpers. Let the student derive `2 × (length + width)` and distinguish an arithmetic result from a legal size limit. Verify the applicable season and official rules before making compliance claims; do not assume a 120 in limit still applies.

**Checkpoint:** Record the measurement boundary, coordinate convention and independent length/width parameters. Show a labeled top view and have the student identify all four corners from the robot's perspective.

### 2. Identify purchased parts and handedness

**Ask:** What interfaces must match the swerve module? What might change when the module is mirrored? How could we avoid altering a part used by another project?

**Explore:** Inspect motor-equipped A/B variants, plate spacing, bolt axes, motor/connector access and wheel rotation. Source from the full FRC Standard Parts hierarchy; filenames alone are insufficient. Keep unchanged purchased assemblies linked. Make independent project copies of tubing before cutting or drilling. Distinguish shared instances from independent copies.

**Checkpoint:** Student chooses and confirms A/B placement and rotation in a top view. Verify the source and version and inspect actual geometry; do not copy the example's corner assignments automatically.

### 3. Design one tube-to-module connection

**Ask:** Why can't a tube simply extend to the frame corner? What changes as the wheel steers? What remains between the first mounting hole and the cut end?

**Explore:** Compare square cuts, shaped ends and alternate connection/reinforcement approaches. Derive cut length from connection geometry, not overall size alone. Check the full wheel/fork envelope, fastener access, hole pitch/phase and end ligament. Explain why static clearance and a printed insert do not establish tear-out strength. Distinguish sampled rotation tests from continuous motion proof.

**Checkpoint:** Model one representative connection, inspect it and record the unresolved load/clearance issues. Do not repeat an unreviewed connection four times. Previous team success is evidence worth recording, not a measured load rating.

### 4. Design the tube insert

**Ask:** What should the insert support or locate? Which parts should carry the real loads? How do we allow for rough surfaces or elephant's foot without changing both mating parts?

**Explore:** Apply the team's surface-normal allowance once, usually to the printed part; have the student calculate why a radial allowance changes diameter by twice that amount. Compare corner relief and insertion chamfers. Explain why the default chamfer must not consume a thin feature. Prefer metal primary load paths and supported compression over layer-separating loads; no filament or orientation is strongest for every geometry.

**Ask next:** How will a rivet tail enter and expand? What happens if a horizontal bolt crosses a vertical module bolt? Where should the insert end relative to its final row of holes?

**Explore:** Blind pockets versus through-relief, substitute bolts, blocked columns and material around end holes. Differentiate rivet body length, total grip stack and expanded tail. Compare measured examples with supplier limits. Do not turn the example's 9/32 in relief into a universal rivet requirement.

**Checkpoint:** Verify assembly order and fastener paths and explain a representative fit/load check. Record material and print assumptions.

### 5. Build the parametric frame

**Ask:** Which dimensions should be independent? Which should be calculated? Can every new frame size preserve a purchased half-inch hole grid?

**Explore:** Layout sketches, symmetry, shared component instances and rigid joints to stable datums. Keep purchased geometry fixed. Consider supported sizes on the stock grid versus additional drilling. Start functional groups such as Swerve Modules, Rails, Printed Parts and Gussets; add panel/electronics groups later.

**Checkpoint:** Predict the result of one rectangular resize, then test it and restore the approved values. Check dimensions, hole alignment, placements, body counts and timeline errors. Record what was actually tested, rather than promising arbitrary resizing.

### 6. Add reinforcements and the battery space

**Ask:** Does “seven inches inset” mean a tube face or its center? How do gussets, the actual battery and service access affect tube locations?

**Explore:** Face-based offsets and derived centerlines; cross-tube length between longitudinal rails; battery footprint and installation/removal. Place the real battery model early. Separate the support surface from positive restraint against motion or ejection. Compare more support, weight and compartment access.

**Checkpoint:** Define the offset reference explicitly and drive the cross tube from a named parameter. Verify battery fit without claiming the opening restrains it. Preserve any student-created battery constraints.

### 7. Join the tubes with gussets

**Ask:** Where do tubes actually touch, and what loads must each connection transmit? Why might top/bottom plates and side corner gussets serve different purposes?

**Explore:** Select appropriate L/T/side brackets, using actual outlines and hole patterns. Check top and bottom coverage, side-hole rows, rivet/bolt access and overlapping hardware. A hole at a cut-end seam or half-hole is not automatically a usable fastener location. Determine a fastening plan rather than equating bracket placement with a complete joint.

**Checkpoint:** Verify alignment and a plausible assembly sequence at one junction, then populate the others and check them. Keep standard sources unmodified.

### 8. Divide the bottom panels

**Ask:** Which panels carry load? Which must be removable independently? How can a large chassis be covered using the shop's smaller CNC envelope?

**Explore:** Battery plate versus access covers, independent thickness parameters, sheet stock, machine envelope plus workholding and cutter travel. Compare additional seam supports, backing tabs and acceptable cover flexibility. Outside machining is available but is a less attractive fallback.

**Ask next:** How do two removable panels share a narrow rail? If one rivnut fails, where can the next fastener go?

**Explore:** Alternating multi-position tabs, removable covers using rivnuts, and a battery panel that may be riveted. For flush seating, clear protruding gussets and rivnut heads. Compare individual pockets with continuous channels: ask what happens when 1/2 in pockets are placed on a 1/2 in pitch. Add realistic positional allowance for student-installed hardware and check remaining sheet thickness. Discuss selectively enlarged pilot holes versus blind drill marks.

**Checkpoint:** Each panel is connected, manufacturable in the proposed setup, removable as intended and has usable fallback fastener positions. A part fitting inside the nominal CNC bounds is not yet a verified toolpath.

### 9. Make close-fitting hardware openings

**Ask:** Why does a bounding rectangle leave unnecessary openings? Is the same outline appropriate at the top and bottom of the frame?

**Explore:** Follow gusset contours. Compare hardware cross-sections at panel elevation with full-height projections and moving-part envelopes. Include both motors and the relevant module bodies, then offset for functional clearance. Check the entire sheet thickness, not just one plane. Explain a gap that excludes debris versus a larger gap for moving hardware.

**Checkpoint:** Visually inspect the actual cutout and perform geometry checks. If imported curves will not offset, explain the limitation and use a measured, bounded approximation with compensating clearance; record whether references are captured or live-linked. Do not silently replace the desired contour with a broad rectangle.

### 10. Learn from a controlled parameter change

**Ask before changing anything:** What should move if the battery cross tube moves? Which tabs, holes and fillets might become invalid?

**Explore:** In an authorized trial, vary a dimension and inspect the result. Do not deliberately damage a working model just to stage a lesson. If no failure occurs, discuss the historical example: moving the battery cross tube from 12 to 8.5 in relocated gusset cutouts, removed fillet edges and moved a dependent seam across tabs.

**Options:** More stable references, separate seam parameters, rebuilding finishing fillets, regenerating tab/pilot allocation, or restricting the supported range. Robust geometry and acceptable maintenance effort are both legitimate design choices.

**Checkpoint:** Student explains why a parameterized model may still need repair. Preserve manual additions; never delete a timeline tail containing the student's battery to rebuild earlier panels. Restore the intended configuration and document tested limits.

### 11. Design top electronics panels

**Ask:** Where should the electronics mount, and how will someone reach the wiring? How does an upside-down mounting arrangement affect access and load paths?

**Explore:** Riveted top plates versus removable bottoms, separate top thickness, battery opening and restraint, and different swerve sections at the top. Compare a generic hole array with shallow CNC drill guides aligned to stock holes. Calculate remaining material beneath a blind guide and omit positions too near edges, cutouts or existing holes. Large layout changes may require regenerating exclusions.

**Checkpoint:** Check independent parts, battery installation, hardware clearance, guide depth and useful mounting area. Do not confuse drill guides with finished electronics mounting holes.

### 12. Route wires and protect cut edges

**Ask:** Which compartments need connections? Will connectors already be on the wires? What opening remains after a sleeve is installed?

**Explore:** Through both broad tube walls, locations away from gussets/battery, existing-hole centers, hole-saw tooling and weakening of the perforated section. Ask the student to predict intersections with neighboring stock holes. Compare two-piece rigid bushings, flexible flanged sleeves and other edge protection appropriate to the route.

**Explore further:** Wall/flange thickness, material hardness and installation sequence all affect flexibility. TPU 95A and Bambu TPU for AMS 68D are different grades. Consider retention, deburring, wire bend radius and strain relief; protection from a cut edge is not strain relief. If wires will be threaded after installation, leave connector requirements explicitly unresolved until known.

**Checkpoint:** Model one insert and check it, then instance it at the other holes using parametric datums. Record team experience and what remains to test for the chosen grade. Parameterize the clear bore, wall and retention features rather than only the saw diameter.

### 13. Review and hand off

Ask the student to explain the design to a teammate without relying on the tutor:

- Which parameters may change, and which are fixed purchased interfaces?
- What happens after a size or battery-location change, and what needs regeneration?
- How will the parts be made, assembled, wired and repaired at competition?
- Which conclusions are CAD checks, measurements, supplier facts or experience? What remains unverified?

Prepare a concise current STATUS.md, source locations, main parameters, completed checks, unresolved manufacturing/load/compliance items and next actions. State save/version status accurately and save only when explicitly instructed. Stopping the learning exercise does not automatically release the robot for manufacture.

## Tutor reference: example choices, not answers to prescribe

Use these only when a concrete comparison helps; let the learner derive or select their own values.

| Topic | Worked example |
| --- | --- |
| Layout | 30 × 30 in outside frame, bumpers excluded; +Y front, +X right, +Z up |
| Modules | SDS MK5n A front-left/rear-right, B in other corners; motor-equipped sources |
| Tubing | WCP-0895, 1 × 2 × 0.0625 in, 2 in vertical, 0.5 in stock-hole pitch |
| Reinforcements | 7 in face inset; battery cross-tube rear-perimeter-to-center offset ultimately 8.5 in |
| Brackets | WCP-1060 L, WCP-1069 T, WCP-0697 side corners |
| Inserts | Custom plugs, through rivet relief away from crossing bolts; metal-primary load-path preference |
| Panels | Seven bottom and seven top parts; 1/4 in battery support, 1/8 in other sheets; separate parameters |
| Access | 10-32 rivnuts for removable bottoms; continuous flange relief, multi-hole alternating tabs |
| Clearances | 1/16 in seams/gusset gap and approximately 1/4 in module gap were project choices |
| Top guides | 1/8 in diameter, 1/16 in deep, 1/2 in pitch; guides excluded around edges/cutouts |
| Wire routes | Two battery passages, three per longitudinal tube; 1.25 in saw diameter; 0.8 mm TPU walls/flanges |

The example's tube-end ligament, printed fit, fastener selection, battery restraint, full motion clearance, wiring and structural release retained limitations. Do not hide those because the CAD looks complete. The mentor reported prior experience supporting the final sleeve concept; that is valuable experience, not a physical test performed in this session.

## Resume behavior

At each stopping point, record the current stage, approved decisions, the student's last prediction/explanation, one or two learning gaps, the next question and the exact model/save state in STATUS.md. On a new session, inspect current files and Fusion, briefly summarize where the learner left off, and ask the next question. Do not restart the whole interview or overwrite manual changes. If the student stops the exercise, respect the stop and provide the handoff.
