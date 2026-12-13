> Portable project snapshot, 2026-12-13. Copied from the original workspace CAPABILITIES.md. Read HANDOFF.md first; these local files remove the dependency on the parent workspace.

# Fusion interface capabilities and limitations

Observed in the Parametric Swerve Chassis exercise, 2026-12-10 through 2026-12-12. These are session observations, not guarantees for every Fusion version, document or connector. Inspect the tools and live document available in the next session. Equipment limits belong in [SHOP.md](SHOP.md).

## Available and exercised

- Fusion MCP read/execute tools can inspect documents, query API documentation, run Python Fusion API scripts and capture viewport screenshots.
- Scripts inspected nested occurrences, transformations, BRep bodies/faces/edges, hole axes, user parameters and timeline health. Traverse the assembly hierarchy; physical parts need not be root children.
- Native fully constrained sketches, expression-driven dimensions, offset construction planes, extrudes/cuts, joins, fillets, rigid joints, component instances and rectangular feature patterns were created successfully. Shared definitions update their instances.
- Occurrence reparenting preserved the tested joints and histories. Reorganizing did not require reconstructing the chassis.
- Exact interference queries, point-containment checks and parameter-change/recompute trials were useful verification tools. Include hidden physical parts; exclude construction cutters deliberately and state exclusions.
- A viewport image can help verify orientation and geometry. It is not proof of feature health, dimensional accuracy or strength. A Fusion viewport screenshot does not establish which Data Panel item is selected; use available UI observation or ask for the exact source when selection is not exposed.

## Safe execution and repair

- Read relevant API documentation before scripting unfamiliar operations. Fusion internal length values are centimeters; use explicit units in expressions and deliberate conversions. Prefer `0.25 in` to ambiguous fractional unit strings.
- Python tool scripts use `def run(_context: str):` and `print()` for output. Use readOnly only for genuinely non-mutating inspection. Do not hide exceptions; inspect failures and the resulting document before retrying. Failed scripts rolled back in this exercise, but verify actual state rather than assuming rollback in every environment.
- Cut extrudes should name their participant bodies explicitly to prevent accidental cuts in neighboring components. Check resulting body counts and feature health after each important operation.
- Ground organizational frames or constrain physical occurrences appropriately; use native joints to stable sketch datums for relationships that should follow parameter changes. A captured placement transform is not a parametric assembly relationship.
- Before timeline repair, inspect dependencies and identify the exact owned features. Preserve later user geometry and joints. Rebuild only affected finishing features when possible; never blindly truncate from an old timeline index.
- Test a meaningful parameter perturbation, check expected geometry and placement, restore the approved values, then recheck. Record the tested configuration and scope. Imported group containers may report Unknown health; distinguish those from actual feature warnings/errors.
- Save only with explicit user instruction. Tool success, recomputation and updating Markdown files do not save a Fusion cloud version.

## Geometry-specific limits encountered

- Direct sketch intersection/offset of complex imported motor geometry can fail or create unusable tiny profiles. In this exercise a temporary BRep slice supplied the exact section boundary; complex X60 curves required bounded simplification before a native offset would solve. Native offset direction depended on loop orientation: verify the resulting region/area, not just a returned feature.
- Record source body, section plane, approximation error and compensating clearance. The example used 0.00025 in sampling plus 0.00075 in simplification with 0.001 in added clearance. These are example tolerances, not a universal recipe. Do not silently replace a close-fitting contour with a broad enclosing shape.
- Captured section geometry is editable reference geometry but is not automatically associative to later source changes. Replacing hardware or changing section height can require recapture. Check clearance through the panel's full thickness.
- Some complex projected geometry needed a completed tool call before downstream offsets/profiles became usable. If profiles are absent, inspect and separate construction stages rather than assuming an empty result is valid.
- Moving hardware cutouts changed edge identities and invalidated panel fillets. Tab ownership and filtered hole/grid patterns were generated for a specific layout; resizing the frame did not make that allocation universally adaptive. Document regeneration limits.
- Remove construction-only cutter occurrences from the final physical assembly with history-preserving native features where practical; hiding them alone can still affect quantities or mass calculations.
- Geometry and body attributes after moves were not always available on the expected proxies. Verify references in their current assembly context; do not assume a stale handle or attribute lookup identifies the intended body.

## What these tools did not establish

CAD interference and sampled steering checks did not establish structural capacity, fatigue life, collision resistance, fastener suitability, physical fit, print retention, continuous swept clearance or current FRC compliance. No machining toolpaths or manufacturing release were completed. Use live manufacturer/rule sources and physical evidence appropriate to the decision.
