> Portable project snapshot, 2026-12-13. Copied from the original workspace SHOP.md. Read HANDOFF.md first; these local files remove the dependency on the parent workspace.

# Manufacturing Capabilities

## CNC machining

- Available machines: Shapeoko 4, Carvera.
- Available tooling: 1/8" endmills.
- Preferred machining materials: Polycarbonate sheet, aluminum.
- Team polycarbonate stock includes 1/8 in and 1/4 in sheet; verify actual thickness for machining and fits.
- Maximum workpiece dimensions: For Shapeoko 4, 17"x17".
- Larger polycarbonate panels can be outsourced to an outside CNC shop if needed. Prefer in-house manufacture; outsourcing is a less-attractive fallback. Confirm outside-shop capacity, cost and lead time per job.
- Default mating-surface allowance: 0.001"; apply using the fit convention in `STANDARDS.md`. This is a design allowance, not a verified machine accuracy.

## 3D printing

- Available printers: Bambu Lab X1C.
- Standard nozzle diameter: 0.4 mm (see `STANDARDS.md` for printed-part chamfers).
- Approved available materials: PLA, PETG, TPU (including 95A and Bambu TPU for AMS), PLA-CF and PAHT-CF. Other TPU grades can be considered when needed. User confirmed 2026-12-12.
- Bambu TPU for AMS is often used for feeding convenience, but is a distinct, harder grade: manufacturer specifies Shore 68D, not 95A. Verify the actual spool before designing flexible retention features. [Manufacturer data sheet](https://store.bblcdn.eu/s8/default/0b83dc5419534babb4287686cb8c7375/Bambu_TPU_for_AMS_Technical_Data_Sheet.pdf), checked 2026-12-12.
- Prefer ordinary filaments when suitable; justify moving to PLA-CF, PAHT-CF or other specialized grades by the application's needs. Availability does not establish structural suitability or mean a filled grade is stronger in every loading direction. Verify grade-specific nozzle, drying and feeding requirements before use.
- Printed parts generally serve as guides and assembly jigs with primary structural loads carried by metal; see STANDARDS.md for load-path and orientation guidance.
- Default mating-surface allowance: 0.001"; apply using the fit convention in `STANDARDS.md`. This is a design allowance, not a verified printer accuracy.

## Other manufacturing equipment

- Saws
- Drill presses
- Hole saw: user recalls a 1.25 in saw; confirm actual size and availability before fabrication. This is not yet a measured tool inventory entry.
- Hand tools
- Most woodworking and metalworking tools available.

## Manufacturing guidelines

Prefer manufacturing operations that can be reliably performed by students.

Do not assume industrial machining capabilities or precision beyond what has been established for our equipment.

When designing parts, consider workholding, tool access, cutter diameter, internal corner radii, material thickness variation and required post-processing.

If manufacturing capability is uncertain, consult the user before committing to the design.
