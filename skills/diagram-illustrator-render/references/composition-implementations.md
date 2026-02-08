# Composition Implementation Patterns

ExtendScript code for rendering each diagram composition in Adobe Illustrator. These patterns implement the visual designs specified by the upstream skills. The design spec provides all parameters (colors, fonts, sizes, spacing); these patterns provide the drawing logic.

## Table of Contents

1. Sankey / Band Diagram
2. Layered Architecture
3. Flowchart
4. Bubble Network
5. Small Multiples
6. Slope Chart
7. Matrix / Heatmap
8. Shape Progression
9. Timeline
10. Treemap
11. Multi-Series Line Chart
12. Card-Based Framework
13. General Patterns

---

## 1. Sankey / Band Diagram

Renders flows as colored bands with width proportional to data volume. Bands can narrow, widen, split, or merge to represent filtering, aggregation, or distribution of flows.

```javascript
// Band as a filled polygon (trapezoid for narrowing)
// x1,y1 = left edge center; x2,y2 = right edge center
// bandW1 = width at left; bandW2 = width at right
function drawBand(doc, x1, y1, x2, y2, bandW1, bandW2, color) {
    var band = doc.pathItems.add();
    band.setEntirePath([
        [x1, y1 + bandW1/2],
        [x2, y2 + bandW2/2],
        [x2, y2 - bandW2/2],
        [x1, y1 - bandW1/2]
    ]);
    band.closed = true;
    band.fillColor = color;
    band.stroked = false;
    band.opacity = 80;
    return band;
}

// Split: one band divides into two
// Draw a polygon from the single band's right edge to each child band's left edge
// The width ratio IS the data encoding
```

**Notes:**
- Band width directly proportional to data volume
- Labels ON the band if wide enough (check: bandWidth > labelHeight * 1.5), otherwise adjacent
- Opacity 70-85% for overlapping readability
- Narrowing bands = filtering/reduction — the shape IS the story

---

## 2. Layered Architecture

Renders horizontal layers (swimlanes) with contained components. Each layer represents a system tier or conceptual boundary with internal structure.

```javascript
// Layer background with label
function drawLayer(doc, x, y, w, h, label, tintColor, labelColor) {
    var bg = doc.pathItems.rectangle(y + h, x, w, h);
    bg.fillColor = tintColor; // e.g., rgb(243, 244, 246) for gray-100
    bg.stroked = false;
    bg.zOrder(ZOrderMethod.SENDTOBACK);

    var tf = doc.textFrames.add();
    tf.contents = label.toUpperCase();
    var ca = tf.textRange.characterAttributes;
    ca.size = 10;
    ca.tracking = 100; // small caps tracking
    ca.fillColor = labelColor;
    try { ca.textFont = app.textFonts.getByName('HelveticaNeue'); } catch(e) {}
    tf.left = x + 8;
    tf.top = y + h - 6;

    return { bg: bg, label: tf };
}
```

**Notes:**
- Components within a layer: evenly spaced, identical size
- Bus/rail pattern for many-to-many: single horizontal line with vertical stubs to each component

---

## 3. Flowchart

Renders process diagrams with specialized node shapes for different operation types: rectangles for processes, diamonds for decisions, ellipses for terminals.

```javascript
// Diamond for decision node
function drawDiamond(doc, cx, cy, w, h) {
    var d = doc.pathItems.add();
    d.setEntirePath([
        [cx, cy + h/2],    // top
        [cx + w/2, cy],    // right
        [cx, cy - h/2],    // bottom
        [cx - w/2, cy]     // left
    ]);
    d.closed = true;
    return d;
}

// Process node (rounded rectangle)
function drawProcess(doc, x, y, w, h, cornerR) {
    return doc.pathItems.roundedRectangle(y + h, x, w, h, cornerR, cornerR);
}

// Terminal node (ellipse)
function drawTerminal(doc, cx, cy, w, h) {
    return doc.pathItems.ellipse(cy + h/2, cx - w/2, w, h);
}
```

**Notes:**
- Branch labels ("Yes"/"No") must be within 4pt of their branch line
- Maximum 2 branches per decision node
- Merge points: single node where branches reconverge; never merge directly without a node

---

## 4. Bubble Network

Renders node-link diagrams where node area (or radius) encodes quantitative data. Use sparingly — area perception is nonlinear.

```javascript
// Radius from value: area proportional to data
function radiusForValue(value, scaleFactor) {
    return Math.sqrt(value / scaleFactor);
}

// ALWAYS verify before drawing:
// Math.sqrt(maxValue/scaleFactor) / Math.sqrt(minValue/scaleFactor) > 2
// If ratio < 2, switch to length encoding

function drawBubble(doc, cx, cy, radius, fillColor) {
    return doc.pathItems.ellipse(cy + radius, cx - radius, radius * 2, radius * 2);
}
```

**Notes:**
- Label nodes OUTSIDE circles; no overlapping labels on nodes
- Include legend with 2-3 reference sizes for scale calibration
- This composition fails more often than it works at typical scales — verify dynamic range before committing
- Minimum bubble radius: 8pt (readability threshold)

---

## 5. Small Multiples

Renders a grid of identical small charts, one per category or time period. Critical for comparison across many conditions.

```javascript
// Grid layout for N panels
function smallMultiplesGrid(n, artboardW, artboardH, margin, gap, titleH) {
    var cols = Math.ceil(Math.sqrt(n));
    var rows = Math.ceil(n / cols);
    var cellW = (artboardW - 2 * margin - (cols-1) * gap) / cols;
    var cellH = (artboardH - titleH - 2 * margin - (rows-1) * gap) / rows;

    var cells = [];
    for (var i = 0; i < n; i++) {
        var col = i % cols;
        var row = Math.floor(i / cols);
        cells.push({
            x: margin + col * (cellW + gap),
            y: artboardH - titleH - margin - row * (cellH + gap),
            w: cellW,
            h: cellH
        });
    }
    return { cells: cells, cols: cols, rows: rows, cellW: cellW, cellH: cellH };
}
```

**Notes:**
- ALL panels MUST share identical scales, axes, and visual mappings — misalignment destroys comparability
- Shared legend at top or side, never per-panel
- Spatial alignment is critical — row/column misalignment creates false patterns
- Minimum cell size: 80×80pt for legibility

---

## 6. Slope Chart

Renders before-and-after comparisons as two vertical axes with connecting lines. The slope direction and angle encode change.

```javascript
// Two vertical axes with connecting lines
function slopeChartSetup(margin, labelSpace, artboardW, artboardH, titleH) {
    return {
        leftX: margin + labelSpace,
        rightX: artboardW - margin - labelSpace,
        scaleTop: artboardH - titleH - margin,
        scaleBottom: margin
    };
}

function yForValue(val, min, max, scaleBottom, scaleTop) {
    return scaleBottom + (val - min) / (max - min) * (scaleTop - scaleBottom);
}

// For each item: line from (leftX, yForValue(before)) to (rightX, yForValue(after))
// Color by category. Uniform stroke width (1-1.5pt).
// Labels: right-aligned at left axis, left-aligned at right axis
```

**Notes:**
- Steep slopes emphasize change; gentle slopes de-emphasize
- Always include numeric values with axis labels for scale calibration
- Line color encodes category; use consistent palette across all items
- Avoid crossing lines when possible — reorder items by start value if practical

---

## 7. Matrix / Heatmap

Renders tabular data as a color-coded grid. Cell color intensity encodes magnitude; row/column order is critical for pattern visibility.

```javascript
// Cell color interpolation
function lerpColor(val, min, max) {
    var t = (val - min) / (max - min);
    // White (low) to accent (high)
    return rgb(255 - t * (255-37), 255 - t * (255-99), 255 - t * (255-235));
}

// Grid with row/column headers
function drawHeatmapCell(doc, x, y, w, h, value, min, max) {
    var cell = doc.pathItems.rectangle(y + h, x, w, h);
    cell.fillColor = lerpColor(value, min, max);
    cell.strokeColor = rgb(229, 231, 235); // gray-200
    cell.strokeWidth = 0.5;
    return cell;
}
```

**Notes:**
- Thin cell borders (0.5pt) for structure without visual noise
- Consider sorting rows/columns by total to reveal clusters and correlations
- Include color scale legend with min/mid/max values labeled
- Maximum cells: 30×30 for legibility; beyond that, aggregate or use small multiples

---

## 8. Shape Progression

Renders the transformation of data through a pipeline as visual stages. Shape density and organization encode the stage of processing.

```javascript
// Stage 1: Scattered dots (raw/chaotic)
function drawScatteredDots(doc, baseX, baseY, spread, count, dotSize, color) {
    for (var i = 0; i < count; i++) {
        var dot = doc.pathItems.ellipse(
            baseY + Math.random() * spread,
            baseX + Math.random() * spread,
            dotSize, dotSize
        );
        dot.fillColor = color;
        dot.stroked = false;
    }
}

// Stage 2: Organized rows (queued/buffered)
function drawOrganizedRows(doc, baseX, baseY, rows, cols, spacing, dotSize, color) {
    for (var r = 0; r < rows; r++) {
        for (var c = 0; c < cols; c++) {
            var dot = doc.pathItems.ellipse(
                baseY - r * spacing, baseX + c * spacing, dotSize, dotSize
            );
            dot.fillColor = color;
            dot.stroked = false;
        }
    }
}

// Stage 3: Rectangles in grid (structured)
// Stage 4: Perfect grid (indexed)
// Stage 5: Bar shapes (aggregated)
```

**Notes:**
- More shapes = higher volume track (visual density = data magnitude)
- Each stage must be visually distinct from neighbors in organization
- Labels below shapes: "Raw," "Queued," "Filtered," "Indexed," "Aggregated"
- Shapes decrease in count through pipeline to show data loss/aggregation

---

## 9. Timeline

Renders events along a horizontal spine with alternating labels above/below to avoid collision. Connector lines link labels to spine events.

```javascript
// Horizontal spine with event markers
function drawTimelineSpine(doc, startX, endX, spineY, color) {
    var spine = doc.pathItems.add();
    spine.setEntirePath([[startX, spineY], [endX, spineY]]);
    spine.strokeWidth = 1;
    spine.strokeColor = color;
    spine.filled = false;
    return spine;
}

function drawEventMarker(doc, x, spineY, aboveBelow, markerColor, connectorColor) {
    // Dot on spine
    var dot = doc.pathItems.ellipse(spineY + 3, x - 3, 6, 6);
    dot.fillColor = markerColor;
    dot.stroked = false;

    // Vertical connector
    var conn = doc.pathItems.add();
    conn.setEntirePath([[x, spineY], [x, spineY + aboveBelow * 40]]);
    conn.strokeWidth = 0.5;
    conn.strokeColor = connectorColor;
    conn.filled = false;
    conn.closed = false;

    return { dot: dot, connector: conn };
}
```

**Notes:**
- Alternate labels above/below spine to avoid overlap
- Time scale: linear unless data spans orders of magnitude (use logarithmic in rare cases)
- Event colors should match category/type when possible
- Include year or date labels on spine at major intervals

---

## 10. Treemap

Renders hierarchical data as nested rectangles. Area encodes magnitude; nesting encodes hierarchy.

**Notes:**
- For simple 2-level treemaps, manually calculate proportional rectangles
- Color by top-level category, luminance variation for depth (darker = deeper)
- Minimum cell size: 40×30pt (must fit a label)
- Consider squarified layout for easier aspect ratio (not too tall/narrow)
- Padding between cells: 1-2pt to clarify hierarchy
- Top-level category labels outside cells; leaf labels inside

---

## 11. Multi-Series Line Chart

Renders multiple data series as lines. Encodes data through position (y-axis), line color, and line weight. Areas between lines show gaps/differences.

```javascript
// Data line as polyline
function drawDataLine(doc, data, color, weight, xFn, yFn) {
    var pts = [];
    for (var i = 0; i < data.length; i++) {
        pts.push([xFn(i), yFn(data[i])]);
    }
    var line = doc.pathItems.add();
    line.setEntirePath(pts);
    line.closed = false;
    line.stroked = true;
    line.filled = false;
    line.strokeWidth = weight;
    line.strokeColor = color;
    return line;
}

// Area fill between two series (the gap IS the encoding)
function drawAreaBetween(doc, seriesA, seriesB, N, xFn, yFn, fillColor, opacity) {
    var gapPts = [];
    for (var i = 0; i < N; i++) {
        gapPts.push([xFn(i), yFn(seriesA[i])]);
    }
    for (var i = N - 1; i >= 0; i--) {
        gapPts.push([xFn(i), yFn(seriesB[i])]);
    }
    var gapArea = doc.pathItems.add();
    gapArea.setEntirePath(gapPts);
    gapArea.closed = true;
    gapArea.fillColor = fillColor;
    gapArea.opacity = opacity || 50;
    gapArea.stroked = false;
    return gapArea;
}

// Horizontal gridlines
function drawGridlines(doc, levels, leftX, rightX, yFn, color) {
    for (var i = 0; i < levels.length; i++) {
        var gl = doc.pathItems.add();
        gl.setEntirePath([[leftX, yFn(levels[i])], [rightX, yFn(levels[i])]]);
        gl.strokeWidth = 0.5;
        gl.strokeColor = color;
        gl.filled = false;
        gl.closed = false;
    }
}
```

**Notes:**
- Direct labels at endpoints — never a separate legend
- Line weight hierarchy: primary series 2-2.5pt, secondary 1-1.5pt
- Area fill 40-60% opacity for distinction without obscuring lines beneath
- Mark structural moments (crossovers, inflections, peaks) with small dots + text
- Label collision avoidance: see General Patterns section below

---

## 12. Card-Based Framework

Renders information as bounded containers with accent strips. Used for synthesis, recommendations, or structured insight presentation.

```javascript
// Card with accent strip and internal text hierarchy
function drawCard(doc, x, y, w, h, accentWidth, colors, spec) {
    // Card background
    var bg = doc.pathItems.roundedRectangle(y + h, x, w, h, spec.cornerRadius, spec.cornerRadius);
    bg.fillColor = colors.background;
    bg.stroked = true;
    bg.strokeWidth = spec.strokeWeights.containment;
    bg.strokeColor = colors.border;

    // Accent strip (left edge inside card)
    var strip = doc.pathItems.rectangle(
        y + h - 1, x + spec.strokeWeights.containment/2,
        accentWidth, h - 2
    );
    strip.fillColor = colors.accent;
    strip.stroked = false;

    return { bg: bg, strip: strip };
}

// Card text layers (call after all shapes are drawn)
function addCardText(doc, x, y, w, h, accentWidth, content, type, colors) {
    var textLeft = x + accentWidth + type.internalPadding;
    var textWidth = w - accentWidth - type.internalPadding * 2;

    // Title (Bold)
    var title = doc.textFrames.add();
    title.contents = content.title;
    var ca = title.textRange.characterAttributes;
    ca.size = type.levels[1].size; // level 2: card titles
    ca.fillColor = colors.primaryText;
    try { ca.textFont = app.textFonts.getByName('HelveticaNeue-Bold'); } catch(e) {}
    title.left = textLeft;
    title.top = y + h - type.internalPadding;

    // Definition + example (Regular)
    // ... similar pattern with level 3 size, Regular weight

    // Key insight (Medium, accent color)
    // ... level 3b size, Medium weight, accent color

    // Action levers (Regular, secondary color)
    // ... level 4 size, Regular weight, secondary text color
}
```

**Notes:**
- Accent strip width encodes hierarchy: thin (2pt) for concepts, thick (4pt) for synthesis outputs
- Arrow labels within 4pt of arrow line — NOT floating in gutters
- Convergence arrows need ≥1.4pt weight to be visible at 200% export scale
- Max 3-4 cards per row; beyond that, use small multiples or a list

---

## 13. General Patterns

### Label Collision Avoidance

When end values cluster (within ~30pts vertical), stack labels rather than overlapping.

```javascript
// When end values cluster (within ~30pts vertical), stack labels
function stackLabels(doc, series, chartRight, yFn, labelSpacing) {
    // Sort by end value, highest first
    series.sort(function(a, b) { return b.endValue - a.endValue; });

    var clusterTop = yFn(series[0].endValue) + 15;

    for (var i = 0; i < series.length; i++) {
        var label = doc.textFrames.add();
        label.contents = series[i].name + '  ' + series[i].endValue;
        label.left = chartRight + 10;
        label.top = clusterTop - (i * labelSpacing);
        label.textRange.characterAttributes.fillColor = series[i].color;
        // Color connects label to line — no leader lines needed
    }
}
```

**Rules:**
- If end values within 30pts vertical, stack them vertically
- Label color MUST match line/element color (establishes visual connection)
- Sort stacked labels to match data order (highest at top)
- Isolated outliers: place at their actual data position, not in stacks

---

### Auto-size Artboard

Resize artboard to fit all drawn content with optional padding.

```javascript
function autoSizeArtboard(doc, padding) {
    var minX = Infinity, minY = Infinity, maxX = -Infinity, maxY = -Infinity;
    for (var i = 0; i < doc.pageItems.length; i++) {
        var b = doc.pageItems[i].visibleBounds;
        if (b[0] < minX) minX = b[0];
        if (b[1] > maxY) maxY = b[1];
        if (b[2] > maxX) maxX = b[2];
        if (b[3] < minY) minY = b[3];
    }
    doc.artboards[0].artboardRect = [
        minX - padding, maxY + padding,
        maxX + padding, minY - padding
    ];
}
```

---

### Specification-Driven Constant Setup

Translate the design spec YAML into JSX constants at the start of every script.

```javascript
// Translate the design spec YAML into JSX constants
// This should be the first section of every script after helpers

// From grid spec
var BASE = 12;  // grid.base_unit
var ML = 48, MR = 48, MT = 48, MB = 48;  // grid.margins
var GX = 36, GY = 24;  // grid.gutters
var PAD_X = 12, PAD_Y = 8;  // grid.internal_padding

// From type spec
var FONT = 'HelveticaNeue';  // type.family
var T1_SIZE = 18, T1_FONT = FONT + '-Bold';  // type.levels[0]
var T2_SIZE = 11, T2_FONT = FONT + '-Bold';  // type.levels[1]
var T3_SIZE = 9,  T3_FONT = FONT;            // type.levels[2]
var T3B_SIZE = 9, T3B_FONT = FONT + '-Medium'; // type.levels[3]

// From color spec
var BG = rgb(255, 255, 255);  // color.background
var TEXT_PRIMARY = rgb(31, 41, 55);  // color.primary_text
var TEXT_SECONDARY = rgb(107, 114, 128);  // color.secondary_text
var ACCENT = rgb(37, 99, 235);  // color.accent
var BORDER = rgb(209, 213, 219);  // color.structure_border
var RULE = rgb(229, 231, 235);  // color.structure_rule

// From elements spec
var SW_STRUCTURAL = 0.5;  // elements.stroke_weights.structural
var SW_CONTAINMENT = 0.75;  // elements.stroke_weights.containment
var SW_CONNECTORS = 1.5;  // elements.stroke_weights.connectors
var SW_EMPHASIS = 2.5;  // elements.stroke_weights.emphasis
var CORNER_R = 4;  // elements.corner_radius
```

---

## ExtendScript Gotchas & Best Practices

- **Coordinate system**: Illustrator y-axis increases downward; use `(artboardHeight - y)` when converting from typical charting coordinates
- **Bounds**: `visibleBounds` includes strokes; use sparingly for layout decisions
- **Group opacity**: Opacity on groups affects children; use on individual shapes only
- **Text frames**: Always set width explicitly for multi-line text; otherwise content overflows silently
- **Color consistency**: RGB values in JSX must be created fresh (`rgb(r,g,b)`) — storing and reusing color objects can cause issues
- **Path direction**: Closed paths should wind counterclockwise for correct fill behavior
- **Artboard order**: All operations should reference `doc.artboards[0]` unless multi-artboard support is intentional
