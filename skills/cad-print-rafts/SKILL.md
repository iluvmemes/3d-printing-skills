---
name: cad-print-rafts
description: Design and verify custom FDM rafts, peel-away pads and breakaway supports in CAD, including Fusion. Use for Slant 3D's raft method, corner lift, first-layer relief, removable tie-downs, or raised faces that must keep their fit. Includes a PETG example.
---

# Design removable print geometry in CAD

Start with the intended print orientation and an unchanged copy of the finished part. Identify the mating faces, stops, wall thicknesses and cosmetic surfaces that must survive removal. Record the build plane, first-layer height, subsequent layer heights and extrusion width.

## Choose the smallest intervention

- **No disposable material allowed.** Try reorientation, a self-supporting slope or a common flat back. Check each change against the mating surfaces and remaining wall thickness. If the constraints conflict, explain the tradeoff before changing a critical dimension.
- **Corners lifting from the bed.** Try local ears or a brim at the lifting corners. For a full raft, project the footprint, extend it where adhesion is needed and raise the part by the raft thickness plus its release gap. Check that the part can grip the raft during printing and separate afterward.
- **A raised underside must stay at its measured height.** Leave the part in position. Put a removable pad under just that face. The part can still touch the bed elsewhere. Describe this as a print with modeled support even when slicer supports are off.

## Design the raft in Fusion

Diagnose the two interfaces separately. If the raft stays flat while the part curls, adjust the top contact. If the raft lifts with the part, investigate bed contact and shrinkage. Change one feature at a time so the next print identifies what helped.

### Start with a rounded sheet ([2:51](https://www.youtube.com/watch?v=7KVh19WpOcc&t=171s))

Project the part footprint onto the build plane. Offset it outward for adhesion and removal access. Use a circle where practical or give the raft generous corner radii. Fillet sharp vertical edges on the part only where the design permits. Extrude the raft as a separate solid. For a full raft place the part underside at `RaftThickness + ReleaseGap` above the bed.

Start with one local layer height of separation. For example, test a 0.20 mm gap at 0.20 mm layers. To increase grip, try a smaller gap only if the slice shows the intended change. A full air gap with no anchoring can leave the entire first part layer floating. Inspect where its first extrusion will attach.

### Part lifting off the raft ([3:38](https://www.youtube.com/watch?v=7KVh19WpOcc&t=218s))

Sketch small circles just inside the vulnerable corners of the part footprint. Try the video's approximately 1 mm diameter struts. Extrude across the gap to physically connect the raft and part at those points. Keep the rest of the gap open. Place the struts where a cutter can reach and a small witness mark is acceptable. Arrange successive ties so they can release one at a time during peeling. Inspect the gap layer for actual pin paths before adding more ties.

### Raft curling off the bed ([4:22](https://www.youtube.com/watch?v=7KVh19WpOcc&t=262s))

Long uninterrupted first-layer lines can shrink enough to lift the raft. Inspect their direction in the sliced preview. On the **bed-facing side**, sketch a large central circle and cut upward by **one actual first-layer height**. Retain contact near the perimeter and beneath the corner loads. Leave enough solid material above the pocket to carry the part.

If long runs remain, add shallow diagonal slots in an X pattern across the contact regions, as shown at [5:37](https://www.youtube.com/watch?v=7KVh19WpOcc&t=337s). Keep the upper sheet connected. Compare the first two sliced layers. The recess should interrupt the long lines while the next layer reconnects the raft. If that span sags, shrink or subdivide the pocket. Skip this treatment on thin pads that cannot bridge the opening reliably.

### When pins cannot hold the part ([6:16](https://www.youtube.com/watch?v=7KVh19WpOcc&t=376s))

Try a thicker, stiffer raft with parallel breakaway contacts. In a side sketch, center a circle on the raft top and cut horizontally across it to form a semicircular trough. Rectangular-pattern the cut with `Pitch = GrooveDiameter + LandWidth`. Keep continuous stock beneath the grooves. The narrow strips left between troughs touch the part directly. Omit the air gap at those strips and avoid broad uncut contact under the part.

Target one printable extrusion across each strip. For a profile printing 0.4–0.5 mm lines, test a land in that range. This is a horizontal width, independent of Z layer height. Verify in section and sliced paths that the lands survive as individual lines and the channels stay open. Check the [cross section](https://www.youtube.com/watch?v=7KVh19WpOcc&t=426s) and [removal demonstration](https://www.youtube.com/watch?v=7KVh19WpOcc&t=444s). Test release on a coupon before committing a large PETG face.

Keep the original part editable. For intentional connections, join copies in a print variant or verify the slicer unites the intended contacts. Confirm no extra joins across the release gap.

## Adapt the sheet to a local raised face

1. In Fusion, keep the finished solid separate. Sketch on the build plane, project the underside boundary and dimension the offsets. Extrude each aid as a named new body. Keep the features independently suppressible.
2. Give the pad enough area to catch the first unsupported paths. Extend one accessible edge for peeling. Leave lateral clearance from the adjacent part, accounting for first-layer spread. Avoid trapped pads, delicate removal points and contact with fit surfaces where possible.
3. For a local pad, measure the underside height above the bed, `H`. Choose an air gap `G` and set `PadHeight = H - G`. If the result cannot hold a printable layer, change orientation or layer settings. Never fill the gap by moving a mating face.
4. Align the pad top and underside with actual layer boundaries. For constant layers, the top of layer n is `firstHeight + (n - 1) × layerHeight`. With adaptive layers, inspect the sliced heights directly. A nominal CAD gap can disappear during slicing.
5. Choose the contact pattern deliberately. A solid pad gives continuous coverage. Spaced ribs reduce contact but require bridges across their openings. Orient those bridges across the short span. Check the actual perimeter and raster directions in preview. A solid CAD body alone does not determine the slicer's raster.

## Verify before printing

- Compare the finished body with the original, including stop positions, cross sections and reach. Check for fused bodies, missing pads and inaccessible removal edges.
- Keep a part-only export. Export the print assembly in millimeters with relative positions intact. Import as one object with multiple parts when prompted. Avoid auto-arranging the pads or dropping the raised part independently onto the bed.
- Disable duplicate slicer rafts and automatic supports for the covered regions. Inspect the first layer, last pad layer, gap and first part layer above it. Verify separation, anchoring, bridge direction and coverage. Check for unsupported islands elsewhere.
- For PETG, test a short representative section with the same filament, gap, span and print profile. If it welds, reduce contact area or increase the gap by one printable increment. If it sags, shorten the unsupported span or reduce the gap. Change one variable at a time. Measure the cleaned surfaces and test the fit before printing a batch.
- Report separately what was verified in CAD, in the slicer and on a physical print. Flag any untested release or fit assumptions.

## PETG example from the screen corner

The head sits on the bed. Two tongue backs start 0.60 mm above it. With a 0.20 mm first layer and 0.20 mm subsequent layers, try two 0.40 mm pads. The pads end at Z 0.40, the pad footprint stays empty through Z 0.60, and the first tongue paths print at Z 0.80. Leave 0.60 mm horizontally between the pads and head. These are trial dimensions. Verify PETG release on the target printer.

The head already anchors the tongue roots. Start with plain pads and inspect how the tongue paths start at the shoulders. A large underside pocket would leave just one layer to span it. Keep tie-down scars off the sliding surfaces. Reserve the grooved interface for a design with enough room for the grooves and a rigid base.

For a fully support-free alternative, trimming 0.60 mm from the head back kept the tongue profiles but reduced head thickness from 7.70 to 7.10 mm and recess floor thickness from 1.60 to 1.00 mm. Check whether the frame needs the original back face and whether the thinner floor is adequate.

## Source

[Slant 3D, Design Rafts in CAD](https://www.youtube.com/watch?v=7KVh19WpOcc) demonstrates the rounded sheet, corner ties, underside relief and grooved contacts. The linked moments refer to the video and its automatic English captions. The Fusion parameter formulas and PETG screen-corner trial are design adaptations. Treat the example dimensions as starting points for the chosen printer and material.
