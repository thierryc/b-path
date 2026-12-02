# B-Path

*From paper to editable Bézier paths*

## What we’re exploring

Move one arm of a traced crossing. Which other arm should follow? Two traces can match the same sketch and give different answers.

B-Path is an early study of how AI could help turn sketches, handwriting, and glyphs into editable Bézier paths that reflect the artist’s intent. We’re starting with the choices an edit exposes. Where should a curve stay smooth? Which route should a stroke take through a crossing? Which points should move together? Research on sketch connectivity and single-line vectorization gives us ways to describe these ambiguities. [[6]](#ref-connectivity) [[7]](#ref-single-line)

How to train an AI system to infer those choices is still open.

![Figure 1. A sketch with four apparent arms can represent two paths crossing or two nearby elbows. The intended reading changes which arm follows when a path is edited.](figures/four-arms.svg)

## A taxonomy of segments and curves

A **segment** is one span of a path. Its definition tells us what can be edited directly. The shape of the span tells us what the artist may want to preserve.

| Segment | What defines it | Where it fits |
|---|---|---|
| Line | Two endpoints | Straight edges and the spans of a polyline. |
| Quadratic Bézier | Two endpoints and one off-curve control | A curved span with a single shared control for both ends. |
| Cubic Bézier | Two endpoints and two off-curve controls | A curved span whose two end directions and handle lengths can be adjusted independently. |
| Elliptical arc | An endpoint pair, ellipse axes and orientation, and a choice of sweep | A piece of an ellipse, including circular arcs. |

**Shape features** can occur inside a segment. A bend can turn in one direction or pass through an inflection where curvature changes sign. A path can reverse through a rounded hairpin or at a sharp turn. An extremum marks a local high, low, leftmost, or rightmost point. These features can guide where to place an editable anchor. At a **join**, the path can keep a common tangent or change direction abruptly. A path can mix straight and curved spans, have two free ends, or close into a contour. The same straight span can be encoded as a line or as a cubic with controls at one-third and two-thirds of its length. [[3]](#ref-svg)

![Figure 2. Four segment types and two features within a curve. Squares mark endpoints, rings mark off-curve controls, and diamonds mark an extremum or an inflection.](figures/segment-and-curve-taxonomy.svg)

## Where the drawing leaves room for interpretation

**A kink.** A small turn may be a deliberate corner or a wobble on a curve the artist wants smooth. An editable corner gives each side its own direction. A smooth join lets the sides share a tangent. The distinction matters when the artist reshapes the path.

![Figure 3. Four editable joins, from a corner between two lines to curves with independent or aligned handles and a tangent transition from line to curve.](figures/node-joins.svg)

**A tip near a line.** Freehand placement is approximate. A tip can stop short or extend a little past the line even when the artist meant it to land. The same marks can express a deliberate gap or crossing. An edit can reveal a further choice. When the receiving line moves, should the tip move with it?

![Figure 4. Endpoint and interior encounters, including a tip stopping short, landing, and overshooting. These are illustrative geometries.](figures/centerline-contacts.svg)

**A loop.** A path can circle back without joining at its seam. In handwriting, a pen can cross the same place twice in one continuous gesture. In type design, a closed contour can enclose the unfilled counter of a glyph.

![Figure 5. Three seam states. The tips may be separated, share coordinates as two open ends, or join as a closed curve. The last two states can have the same centerline.](figures/contour-seams.svg)

### Exact alignment and superposition

In vector geometry, two anchors can have exactly the same coordinates, two handles can lie on the same tangent, and two paths can coincide along a span. On paper, the pen has a footprint and the eye has finite resolution. Two tips can look superposed even when their centerlines end apart. A scan may record the same pixel for both tips. That establishes their sampled position and leaves the physical separation uncertain.

![Figure 6. Redrawn from the close-path sketch and its enlarged seam. A shows distinct tips under overlapping ink. B shows two independent vector anchors at exactly the same position. C shows a deliberate separation between freely editable ends. The seam is enlarged.](figures/alignment-and-superposition.svg)

For two independent ends, a designer may choose a small gap that makes both anchors easy to select, provided the gap suits the drawing and falls within its visual tolerance. If the outline needs an exact seam or the arms should move together, preserve the closure or shared vertex. When two independent anchors must stay coincident, an editor can expose each by path identity so selection leaves their positions intact.

## What a good edit looks like

The trace should serve the next edit. In handwriting, a centerline should follow the pen through a loop so a single gesture stays selectable. In an icon, dragging an intentional corner should preserve the adjoining directions the designer cares about. In typography, shaping a bowl should leave the inner counter and outer contour available for separate edits.

![Figure 7. Three editing targets. A sketch has a selectable corner, handwriting has an ordered route through a loop, and a glyph has two contours around a counter.](figures/tracing-targets.svg)

### Related experiments

**Bryan.** Jon Hicks based the typeface on his father’s handwriting. In a related experiment, we’re exploring how a real pen could redraw those letters along editable centerlines while keeping the character of the handwriting. [[17]](#ref-bryan)

**BezTrace.** Our glyph and symbol tracer gives us a way to study the outline itself. We’re looking at how few anchors a curve needs, where to put them, and which should remain corners so a designer can reshape the outline without losing its character. [[18]](#ref-beztrace)

## A first look at the data

The comparison covers seven cohorts across doodles, handwriting, and authored type specimens. Each source defines an example differently.

- **Doodles.** About 156,000 Quick, Draw! drawings in the study sample. One example is one drawing with its recorded pen strokes. [[13]](#ref-quickdraw)
- **Latin handwriting.** About 45,000 PluColl word recordings and 2,800 UNIPEN AGA isolated character samples. The 11,640 UJI v2 samples also cover isolated letters, digits, and symbols. [[8]](#ref-uji) [[14]](#ref-plucoll) [[15]](#ref-unipen)
- **Japanese handwriting.** Omniglot has 1,040 hiragana and 940 katakana samples here. One example is one handwritten character copy. [[9]](#ref-omniglot)
- **AP.CX PlotFont.** About 3,200 groups from 87 SVG specimens prepared for the catalog. Each group contains consecutive paths with the same glyph label and can include repeated glyphs. These are authored SVG paths with their existing path boundaries. [[16]](#ref-plotfont)

![Figure 8. Share of examples with one, two, or three or more paths. Paths are recorded pen strokes for doodles and handwriting, and SVG subpaths for AP.CX.](figures/preview-stroke-counts.svg)

![Figure 9. Share of individual paths with at least one crossing of another path in the example, or at least one self-crossing. A path can count in both series.](figures/preview-stroke-crossings.svg)

Quick, Draw! had the highest share of examples with three or more paths (89%) and the highest rate of paths crossing another path (52%). In PluColl, 42% of word strokes crossed themselves, compared with 17% crossing another stroke. The AP.CX SVGs show a different pattern, with 4% self-crossing and 27% crossing another path. For BezTrace, these are two editing cases to get right: preserve the continuous route through a handwritten loop, and keep overlapping paths separately selectable when the drawing calls for it. The figures describe the geometry of these cohorts. The intended edit still needs evidence from the drawing or the drafter.

<details>
<summary>Read chart values</summary>

The first three columns count examples. The last two count paths. Values are rounded to whole percentages.

| Cohort | 1 path | 2 paths | 3+ paths | Crosses another | Self-crosses |
|---|---:|---:|---:|---:|---:|
| Quick, Draw! | 3% | 8% | 89% | 52% | 10% |
| PluColl words | 12% | 12% | 76% | 17% | 42% |
| UNIPEN AGA | 62% | 32% | 6% | 27% | 20% |
| UJI v2 | 51% | 39% | 10% | 24% | 22% |
| Omniglot hiragana | 18% | 30% | 52% | 47% | 13% |
| Omniglot katakana | 7% | 32% | 61% | 32% | 1% |
| AP.CX PlotFont | 38% | 20% | 42% | 27% | 4% |

</details>

## What carries across editors

Editors give similar geometry different editing rules. A pair of handles can lie on the same tangent while resting, for example. Dragging one handle reveals whether the other is free, rotates with it, or also changes length.

| Editor | Node and handle vocabulary | What the rule controls |
|---|---|---|
| Glyphs | Corner and smooth on-curve points, plus off-curve controls | Smooth keeps handles aligned. A corner permits independent directions, including handles that happen to line up. [[1]](#ref-glyphs) |
| Illustrator | Corner and smooth anchors | Splitting the direction handles at a smooth point makes the two sides independently adjustable. [[10]](#ref-illustrator) |
| Inkscape | Cusp, smooth, symmetric, and auto-smooth | Cusp leaves handles independent. Smooth links their directions, symmetric links direction and length, and auto-smooth recalculates the handles as the node moves. [[11]](#ref-inkscape) |
| FontForge | Corner, curve, tangent, and horizontal/vertical curve points | A tangent point keeps a curve tangent to an adjoining straight segment. The horizontal/vertical mode constrains the curve’s tangent to an axis. [[12]](#ref-fontforge) |
| Figma | Vector-network vertices with independent, angle-linked, or angle-and-length-linked handles | A vertex can also be shared by three or more edges. Dragging it can move several arms together. [[2]](#ref-figma) |
| Blender | Free, Vector, Aligned, and Automatic modes for the left and right handles of a Bézier spline point | Vector points a handle toward its neighbor. Aligned keeps a common tangent. Automatic computes the handle, and Free allows independent movement. A 2D Curve is planar, while a 3D Curve can also carry depth. [[4]](#ref-blender) |
| Excalidraw | Ordered points, freehand pressure settings, and connector bindings | An alternative for capturing gestures and attaching diagram elements. Its point lists and bindings describe a different kind of edit from explicit Bézier handles. [[5]](#ref-excalidraw) |

![Figure 10. Four handle rules in action. An independent handle leaves the opposite side alone. Aligned handles share a tangent. Symmetric handles also share a length. Automatic handles are recalculated when the anchor moves.](figures/node-controls.svg)

SVG can preserve positions, control points, and closure as exported. It leaves editor rules such as handle mirroring, automatic recalculation, and shared vertex identity unspecified. For a round-trip check, move one handle on a smooth join and move the center of a Y. These edits reveal which constraints the receiving editor retained. In Blender, also check whether a crossing in the view is a contact in space. Two paths can cross in projection while passing at different depths. [[2]](#ref-figma) [[3]](#ref-svg) [[4]](#ref-blender)

## Consultation

We are looking for examples from people who draw, letter, or design type. A small crop of a sketch and a short description of what you would want to edit are enough to discuss a case.

- **Corner or smooth join?** Point to a place where keeping or removing a kink would change the drawing.
- **Landing or gap?** Say whether a nearby tip should join the line and whether it should move with the line.
- **Which path should a click select?** At a crossing or loop, describe where selection should continue.

Pairs of similar-looking marks are especially valuable when you would edit them differently. A tip you would attach and a tip you would leave free can look nearly identical on paper.

## References

1. <span id="ref-glyphs"></span>Glyphs Handbook. [Drawing paths and editing nodes](https://handbook.glyphsapp.com/drawing-paths/).
2. <span id="ref-figma"></span>Figma Developer Docs. [Vector networks and shared vertices](https://developers.figma.com/docs/plugins/api/VectorNetwork/) and [Handle mirroring](https://developers.figma.com/docs/plugins/api/HandleMirroring/).
3. <span id="ref-svg"></span>W3C. [SVG 2 path geometry](https://www.w3.org/TR/SVG2/paths.html).
4. <span id="ref-blender"></span>Blender 4.5 LTS. [Bézier spline point API](https://docs.blender.org/api/4.5/bpy.types.BezierSplinePoint.html) and [shape settings for 2D and 3D curves](https://docs.blender.org/manual/en/4.5/modeling/curves/properties/shape.html).
5. <span id="ref-excalidraw"></span>Excalidraw. [Native element definitions](https://github.com/excalidraw/excalidraw/blob/master/packages/element/src/types.ts).
6. <span id="ref-connectivity"></span>Yin et al. (2022). [Detecting Viewer-Perceived Intended Vector Sketch Connectivity](https://www.cs.ubc.ca/labs/imager/tr/2022/SketchConnectivity/).
7. <span id="ref-single-line"></span>Magne et al. (2025). [Single-Line Drawing Vectorization](https://doi.org/10.1111/cgf.70228).
8. <span id="ref-uji"></span>UCI Machine Learning Repository. [UJI Pen Characters, version 2](https://archive.ics.uci.edu/dataset/177/uji%2Bpen%2Bcharacters%2Bversion%2B2).
9. <span id="ref-omniglot"></span>Lake, Salakhutdinov, and Tenenbaum (2015). [Omniglot dataset and recorded strokes](https://github.com/brendenlake/omniglot).
10. <span id="ref-illustrator"></span>Adobe Illustrator. [Two curved segments connected by a corner](https://helpx.adobe.com/uk/illustrator/desktop/draw-shapes-and-paths/draw-shapes/draw-two-curved-segments-connected-by-a-corner.html).
11. <span id="ref-inkscape"></span>Inkscape documentation. [About node types](https://inkscape-manuals.readthedocs.io/en/latest/node-types.html).
12. <span id="ref-fontforge"></span>FontForge documentation. [The Point menu](https://fontforge.org/docs/ui/menus/pointmenu.html) and [Outline Glyph View](https://fontforge.org/docs/ui/mainviews/charview.html).
13. <span id="ref-quickdraw"></span>Google Creative Lab. [The Quick, Draw! Dataset](https://github.com/googlecreativelab/quickdraw-dataset).
14. <span id="ref-plucoll"></span>Schomaker and the UNIPEN/NICI/HP contributors. [PluColl recorded handwriting](https://zenodo.org/records/7894283).
15. <span id="ref-unipen"></span>UNIPEN Consortium. [Recorded handwriting archive, including the AGA contribution](https://zenodo.org/records/1195803).
16. <span id="ref-plotfont"></span>Another Planet Creative eXperience. [AP.CX](https://ap.cx/). Analysis uses SVG specimens prepared for the PlotFont catalog.
17. <span id="ref-bryan"></span>Jon Hicks. [Bryan, the original typeface](https://hicks.design/shop/bryan).
18. <span id="ref-beztrace"></span>BezTrace. [Glyph and symbol tracing project](https://github.com/thierryc/beztrace).
