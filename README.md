# ScreenCheck v0.1

An offline first look at thin ink and tight transparent gaps in one-colour screen prints. This estimate cannot certify printability. Confirm critical widths with your printer and a physical proof.

## Run on Windows

1. Double-click **index.html** or open it from current Chrome or Edge with Ctrl+O. No installation, server, account or network connection is needed. The HTML works by itself.
2. Select **Try demo**. At 290 mm and 1.2 mm minima, look for an orange ring and arc plus a blue slit between the top blocks.
3. Drop one local SVG copy on the page or use **Open SVG**. Keep artwork outside this checkout. The page reads the file into memory and draws only the silhouette. Refresh to clear it.
4. Enter the finished **full artboard width** including margins (1–3000 mm). Enter the printer's ink and gap limits independently (0.05–50 mm). Wait for recalculation after each edit. Toggle the layers to compare them with the underlying artwork. Zoom in and scroll to inspect, then select **Fit**.

Orange marks potentially thin ink. Blue marks potentially narrow openings. The area in mm² estimates the highlighted pixels, not a count of defects or a measured minimum width. Hidden layers still contribute to the results.

## Prepare a copy

Use a UTF-8 plain SVG with a transparent background, numeric viewBox and one solid ink (black, white or a 3/6-digit hex colour). All ink displays dark. Make holes transparent with compound paths, for example with fill-rule="evenodd". Outline fonts, expand effects and linked content, remove backgrounds and export with presentation attributes. Check the preview against the source.

Supported geometry includes groups, paths (including Béziers and arcs with separate flags), rectangles, circles, ellipses, lines, polygons and polylines. Use unitless geometry, fill, stroke, stroke-width, fill-rule, standard caps, miter/round/bevel joins and miter limits. Groups and shapes accept translate, scale, rotate and matrix. Root width and height are ignored. The viewBox origin and aspect determine the crop and uniform scale. If your intended viewport stretches or pads the viewBox, first flatten that layout into the artboard.

Plain `<title>` and `<desc>` elements without attributes are accepted and omitted from drawing. For example, `<title>Ink &amp; paper</title>` needs no preparation. The five predefined XML escapes (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`) are allowed in that text. Nested elements, numeric references, custom entities, DTDs and escaped attribute values are rejected.

The restricted reader checks a text allowlist before using a detached XML document to check syntax. It discards that tree. Only validated geometry and paint instructions reach Canvas. The app never mounts input, resolves URLs or loads SVG as an image. A page security policy blocks external loads. No upload, analytics, persistent artwork storage or remote dependencies.

The parser accepts a subset of SVG. Other metadata, classes, CSS, units on shapes, masks, clipping, gradients, opacity and reusable symbols can stop a check. Remove unsupported features from a copy. Limits include 1 MiB, 4,000 elements, 32 levels, 100,000 path and point coordinate values and 40:1 aspect. Very complex paths can still pause the page.

## Calibration and limits

One viewBox unit equals print width divided by viewBox width in mm. A 100-unit artboard printed at 200 mm gives 2 mm per unit. The screen's DPI, browser zoom, file DPI and printer DPI do not set print width.

The raster targets 12 samples across the smaller minimum, capped at 3,200 samples on the longer side and about 4 million pixels before rounding. For example 10 px/mm corresponds to 254 sampling DPI (multiply by 25.4). Read actual mm/px below the preview. A layer with fewer than four pixels across its limit is skipped. Crop a copy and enter the corresponding smaller physical width to inspect finer detail. Preview zoom adds no samples.

Canvas coverage is thresholded at 50%. Two Euclidean distance transforms per layer locate centres where a disk of the requested diameter fits and reconstruct the region from those centres. A corner allowance of √2 radii plus 0.75 px suppresses isolated square tips. Uncovered pixels are highlighted. The displayed two-pixel tolerance is a sampling guide, not an error bound.

- Sharp angles, pointed terminals, stair steps and tight curves may flag even when acceptable.
- Short necks, tiny breaks, tapered gaps, near-limit widths and subpixel features can disappear or be missed. Edges have no samples beyond the artboard. Add clear margins and adjust print width accordingly.
- Four filled corners or at least 95% ink stop analysis as a possible backing. This can reject dense designs and miss inset or partial backgrounds. Verify transparency by eye.
- No simulation of mesh, stencil, ink spread, fabric, trapping, registration or curing. A clear result still needs review.

## Test

Open index.html, append `#test` to its file URL and reload. Scroll below the footer for the browser report. Tests use only generated data. They exercise the demo, local File reader, offset artboard, 0.8 and 1.6 mm bars, gaps, diagonal and curved strokes, changes in physical width, transforms, sampling limits, background detection and rejection of malformed or active input. Remove the fragment and reload for normal use.

For a manual check, set the demo minima to 0.5 mm and verify the long orange and blue warnings disappear. Restore 1.2 mm, hide each layer independently and check the silhouette. Try an invalid width and confirm the preview clears.

The metadata regression compares every silhouette and warning pixel with and without escaped title and description text. Negative cases include valid geometry alongside malformed metadata, so an empty drawing cannot accidentally satisfy those rejection tests.

## Roadmap

Add zoom-region resampling, local width probes and more synthetic corner and curve benchmarks. Evaluate broader plain SVG export support against the same offline safety tests.
