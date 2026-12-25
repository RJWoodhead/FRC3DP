# Reinforcement insert prototype

The Fusion design **Reinforced Rail Idler** contains two aluminum inserts, matching printed-body pockets, and **Templates → Insert Unthreaded Template / Insert Threaded Template**. Dimensions are controlled by the `RI_` user parameters.

Make one **Reinforcement Insert Unthreaded** and one **Reinforcement Insert Threaded** from 3/4 × 1/4 inch aluminum flat bar, each 1 inch long. The modeled material is 6061 aluminum. Viewed square-on to the broad face, with the axle hole toward the right edge:

| Hole | From left edge | From bottom edge | Operation |
| --- | ---: | ---: | --- |
| Lower mounting hole | 0.3125 in | 0.2500 in | 0.1595 in drill, then tap 10-32 |
| Upper mounting hole | 0.3125 in | 0.7500 in | 0.1595 in drill, then tap 10-32 |
| Axle, unthreaded insert | 0.50813 in | 0.5000 in | Finish drill/ream 0.250 in to suit actual axle |
| Axle, threaded insert | 0.50813 in | 0.5000 in | #7 (0.201 in) drill, then tap 1/4-20 UNC-2B |

The mounting holes carry cosmetic 10-32 UNF-2B thread features; threads are not physically modeled. Fusion's thread definition displays a 0.160 inch minor bore, while the fabrication drill parameter and template specify 0.1595 inch. The matching screw extensions in the printed idler are 0.196 inch close-clearance holes. The former positive-side insert retains its clearance axle hole. The former negative-side insert has a cosmetic, unmodeled 1/4-20 UNC-2B axle thread. “Unthreaded” and “Threaded” refer to the axle hole; both inserts retain their 10-32 mounting threads.

## Exporting and printing the guides

The editable master is the full **Reinforced Rail Idler** Fusion assembly. Distribute its Fusion archive rather than maintaining separate STL copies. Export fresh **3MF** meshes from that design when printing.

1. Open the assembly in Fusion and expand **Templates** in the Browser.
2. Right-click **Insert Unthreaded Template** and choose **Save As Mesh**. Select that component only, not the root assembly or the entire Templates group.
3. Set **Format: 3MF**, **Unit Type: Millimeter**, and **Structure: One File**. Use **High** refinement if the option is shown. Save as `Insert Unthreaded Template.3mf`.
4. Repeat for **Insert Threaded Template**, saving `Insert Threaded Template.3mf`. The same procedure applies to the other guide components; choose the intended body if a component contains alternate guides.
5. Open each file in the slicer and orient the broad, flat outside of the drill-guide plate on the bed, with the recess and fences upward. Check scale: each insert guide is approximately **26.924 × 9.525 × 29.210 mm** overall, regardless of its orientation in the assembly. Print one of each and check the fit on actual bar stock.

This uses Autodesk's [Save As Mesh workflow](https://help.autodesk.com/cloudhelp/ENU/Fusion-Mesh/files/MESH-SAVE-AS-MESH.htm). The Fusion assembly remains the source of editable geometry; 3MF is the preferred print interchange format.

## Cutting and drilling the inserts

Each guide has a **0.125 inch deep recess**, driven by `RI_JIG_DEPTH = RI_THICKNESS / 2`. It fits over the top half of the 1/4 inch bar, leaving the lower half accessible to the vise. The channel is 0.760 inch wide. The assembly's seated display retains a nominal 0.005 inch fit gap above the stock; press the actual guide down onto the bar and against its end when using it.

1. Square and deburr the starting end of the 3/4 × 1/4 inch bar. Place the appropriate guide on top and push its end stop firmly against the squared end.
2. With the chop saw stopped, align the blade's cutting edge to the **open end face** of the guide. Put the kerf on the waste side so the retained blank is 1.000 inch long. Reference the straight face, not the boundary of its edge chamfer.
3. Clamp the metal stock securely using suitable short-part workholding; the printed guide is a length reference, not the clamp. Keep the guide clear of the blade's swept path and make the cut. Check the first blank's length before repeating.
4. Deburr the cut and put the blank in a drill-press vise, gripping its exposed lower half. Place the guide on top, seat its stop against the same reference end, and secure it against lifting or rotating. Confirm that it sits on the stock rather than on the vise jaws.
5. Locate and drill the holes using the guide. The unthreaded guide has a **0.255 inch** axle-guide throat for the 1/4 inch drill; the threaded guide has a **0.201 inch** throat for the #7 tap drill. Both have **0.1595 inch** mounting-hole guides. The tap-drill guides have no added printing allowance, so check their printed fit before use. These are plastic guides without hardened bushings; clear chips and replace a guide if its holes wear. Remove the guide for final reaming and tapping.
6. Tap both small holes 10-32 in each insert. Tap the axle hole **1/4-20 only in Reinforcement Insert Threaded**; finish the other insert's axle hole to suit the smooth 1/4 inch axle.
7. Deburr the inserts. On each insert, file the **long outside corner where its broad outer face meets the narrow face against the adjacent tube wall**. The model shows a **0.030 inch equal-distance chamfer** there, controlled by `RI_TUBE_CORNER_CHAMFER`, as a reminder of this operation. File only as much as the actual tube's inside radius requires; the modeled size is not a measured tube-radius allowance. Preserve the broad bearing/contact faces.
8. Seat the inserts in the idler pockets with their axle holes aligned. Their outer faces are nominally 1.875 inches apart and extend 0.005 inch beyond the printed side faces to contact the tubing. Fasten each through the two existing tube holes on 0.500 inch pitch. Screw tips may project slightly into the printed body's 0.196 inch close-clearance holes, but must not reach the moving mechanism.

All guide edges remain chamfered: 0.020 inch on exterior edges and hole mouths, and 0.004 inch at concave channel edges. Check fit and cut length on the first part before making a batch.

## Template slider joints

The root assembly contains four named slider joints. Drive a joint to zero to show its working position, or drag it toward its offset limit:

- Insert Unthreaded Template: Y axis, 0 to +1.875 inches, relative to Reinforcement Insert Unthreaded.
- Insert Threaded Template: Y axis, -1.875 to 0 inches, relative to Reinforcement Insert Threaded. Its orientation is reversed to approach from the opposite tube wall.
- Axle template: Y axis, -1.500 to 0 inches, relative to the idler.
- Face template: X axis, 0 to +1.500 inches, relative to the idler.

The idler is grounded and both inserts are rigidly jointed to it. Both insert sliders were driven between seated and offset positions while verifying that neither insert moved; both seated template/insert interference checks passed. The original tube templates use their existing working locations as zero; their tube is not included in this copied design.

Pocket clearance is 0.005 inch per edge. Check the actual stock, tube interior, print fit, axle fit, and screw engagement before loading. The CAD check found no interference between the inserts and the idler assembly; the tube was not present in this copied design. This is an initial fabrication prototype, not a load-tested design. Pulley hubs and bearing positions have not been changed.

Separate STL exports are not maintained; generate 3MF files from the current Fusion archive when needed.
