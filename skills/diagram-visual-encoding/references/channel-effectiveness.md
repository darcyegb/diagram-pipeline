# Visual Channel Effectiveness

Rankings, capacity limits, and dynamic range verification for all visual channels
used in information design. Based on Cleveland & McGill's perceptual experiments
and Bertin's visual variable taxonomy.

## Table of Contents

1. Channel Rankings by Data Type
2. Channel Capacity Limits
3. Dynamic Range Verification
4. Channel Independence
5. Bertin's Visual Variables (Complete Taxonomy)

---

## 1. Channel Rankings by Data Type

### Quantitative Data

Ranked by perceptual accuracy — how precisely viewers can decode the value:

| Rank | Channel | What it looks like | Precision | When to use |
|------|---------|-------------------|-----------|-------------|
| 1 | Position on common scale | Bar chart, dot plot, scatter axis | Highest | When exact comparison matters |
| 2 | Length / width | Bar length, Sankey band width | High | When proportional comparison matters |
| 3 | Angle / slope | Pie slice, slope chart line | Medium | When change direction matters more than magnitude |
| 4 | Area | Circle size, treemap cell | Low | When rough magnitude comparison suffices |
| 5 | Color luminance | Light-to-dark shading | Very low | When only ~5 levels need distinguishing |
| 6 | Color saturation | Pale-to-vivid | Lowest | When only ~3-4 levels need distinguishing |

**Key insight from Cleveland & McGill's 1984 paper:** Viewers decode position
on a common scale about 2× more accurately than length, and about 5× more
accurately than area. This means choosing area over position doesn't just "look
different" — it measurably reduces how accurately the viewer reads the data.

**Stevens' power law and area perception:** Perceived area ≈ actual area^0.7.
A circle with 2× the area looks only ~1.6× larger. A circle with 4× the area
looks ~2.6× larger. This systematic underestimation means area encodings require
larger data ratios to produce visible visual differences.

### Categorical Data

Ranked by how many categories can be reliably distinguished:

| Rank | Channel | Max categories | How it works |
|------|---------|---------------|-------------|
| 1 | Spatial grouping | Unlimited | Proximity clusters elements into groups |
| 2 | Color hue | 5–7 | Distinct hues (red, blue, green...) |
| 3 | Shape | 4–5 | Circle, square, triangle, diamond... |
| 4 | Line style | 3 | Solid, dashed, dotted |
| 5 | Texture/pattern | 3–4 | Hatching, dots, stripes (rarely used in modern design) |

**Why spatial grouping beats everything:** It's pre-cognitive. The viewer doesn't
have to decode a legend or remember a color mapping — proximity automatically
signals "these belong together." The Gestalt proximity principle is the strongest
grouping cue humans have.

**Why color hue caps at 5–7:** Beyond 7 hues, viewers confuse similar colors
(is that cyan or light blue? teal or green?). The 5-7 limit assumes maximally
distinct hues. If hues must be aesthetically coordinated (e.g., all warm tones),
the limit drops to 3-4.

### Relational Data

Ranked by clarity of connection:

| Rank | Channel | Use for | Capacity |
|------|---------|---------|----------|
| 1 | Connection (line/edge) | Flow, dependency | ~15-20 edges before spaghetti |
| 2 | Containment (nesting) | Hierarchy, belonging | 3-4 nesting levels |
| 3 | Proximity (closeness) | Association, similarity | No hard limit but subtle |

**Connection capacity:** Once a diagram has more than ~15-20 crossing edges,
the viewer can't trace individual paths. Solutions: bundle edges, use a matrix
representation instead, or filter to the most important connections.

**Containment depth:** Each nesting level adds visual weight (borders, background
tints) that accumulates. Beyond 3-4 levels, the nesting chrome overwhelms the
content. If hierarchy is deeper than 4 levels, consider collapsing levels or
using indentation instead of visual nesting.

### Ordinal Data

Ranked by how clearly order is conveyed:

| Rank | Channel | Use for | Notes |
|------|---------|---------|-------|
| 1 | Spatial position (left→right, top→bottom) | Stages, sequences, timelines | Most natural for Western readers |
| 2 | Color luminance gradient | Levels, phases, intensity | Light-to-dark or cool-to-warm |
| 3 | Size progression | Growth, accumulation | Small-to-large, but limited precision |

**Position is dominant for ordinal:** Left-to-right and top-to-bottom are so
strongly associated with sequence that using them for non-ordinal data can
mislead (viewers will assume left=first, top=most important even if that's not
the intention).

---

## 2. Channel Capacity Limits

How much information each channel can carry before it becomes noise:

| Channel | Hard limit | Practical limit | What happens at overflow |
|---------|-----------|----------------|------------------------|
| Position (common scale) | ~50-100 data points | 20-30 for readability | Overplotting, can't distinguish points |
| Length/width | ~20 bars | 10-15 for comparison | Bars too thin, labels overlap |
| Color hue | 12 perceptually distinct | 5-7 for fast decoding | Confusion between similar hues |
| Color luminance | 7-9 JNDs (just-noticeable differences) | 5 levels | Adjacent levels indistinguishable |
| Shape | 8-10 geometrically distinct | 4-5 for scanning | Shapes blur together at small sizes |
| Line style | 4 (solid, dash, dot, dash-dot) | 3 for clarity | Patterns too similar |
| Area (circle size) | Continuous in theory | 5-7 distinguishable sizes | Small circles invisible, large ones dominate |
| Connection (edges) | ~50 | 15-20 without crossing | Spaghetti |
| Containment (nesting) | ~6 levels | 3-4 levels | Chrome overwhelms content |
| Spatial grouping | Unlimited groups | 7±2 (Miller's law) | Too many groups to hold in working memory |

---

## 3. Dynamic Range Verification

The most common encoding failure: the visual channel doesn't have enough range
at the diagram's actual scale to show the differences that matter.

### Verification Procedure

For each dimension→channel assignment:

**Step 1: Calculate visual extremes**
Map the data's minimum and maximum values to their visual representation at the
diagram's actual pixel/point dimensions.

```
min_visual = mapping_function(min_data_value, diagram_scale)
max_visual = mapping_function(max_data_value, diagram_scale)
ratio = max_visual / min_visual
```

**Step 2: Check against minimum ratios**

| Channel | Minimum ratio for readability | Why |
|---------|------------------------------|-----|
| Length/width | 2:1 | Below 2:1, elements look "about the same" |
| Area | 4:1 | Stevens' power law — perceived area ≈ actual^0.7 |
| Color luminance | N/A (use level count instead) | Max 5 levels |
| Line width | 3:1 with minimum 1pt for thin end | Below 1pt, lines vanish on screen/print |
| Position | Depends on axis length | Points must be >3px apart |

**Step 3: Test at actual scale**
The acid test: "At the diagram's rendered dimensions, can a viewer see the
difference WITHOUT reading the labels?" If the answer is no, the encoding fails.

### Real Failure Examples

**Area at small scale:** Circles representing $200/mo vs $2,000/mo. At diagram
scale, radii were 2.2px and 7px. The 10:1 data ratio produced only a 3.2:1
radius ratio (because area scales as radius²), and at those absolute sizes,
both looked like small dots. **Fix:** Switched to length encoding (bar heights).

**Line width at small range:** Sankey bands for 1.4M vs 0.6M events/day. At
diagram scale, widths were 2pt and 0.9pt. Both looked like thin lines. **Fix:**
Increased the width range to 2pt–8pt by changing the scale factor.

**Color luminance with 8 levels:** Heatmap with 8 data bins. Adjacent bins
(level 4 vs level 5) were indistinguishable. **Fix:** Reduced to 5 bins.

### Fallback Strategies

When a channel fails dynamic range:

1. **Switch to a higher-precision channel.** Area → length. Color → position.
2. **Increase diagram scale.** Make the diagram physically larger so the channel
   has more room. A Sankey that's 1200pt wide can show subtler width differences
   than one that's 600pt wide.
3. **Bin the data.** Reduce continuous values to 3-5 bins that DO have sufficient
   visual contrast. Trade precision for readability.
4. **Demote to annotation.** If no channel works, move the dimension to text
   labels. Not every dimension can or should be visually encoded.

---

## 4. Channel Independence

Two dimensions assigned to different channels must be **perceptually independent**
— the viewer must be able to read each encoding without the other interfering.

### Independent Pairs (safe to combine)

- Position × color hue — reading bar height doesn't affect reading bar color
- Length × shape — reading bar length doesn't affect reading marker shape
- Spatial grouping × color hue — reading cluster membership is separate from reading color
- Connection × color hue — reading edge paths is separate from reading node colors
- Position × line style — reading a point's location is separate from reading line pattern

### Non-Independent Pairs (AVOID combining)

- Color hue × color luminance — changing luminance shifts perceived hue (Bezold effect)
- Area × color luminance — larger areas appear lighter than small areas of the same color
- Length × width — for rectangles, viewers conflate length and width into "area"
- Color saturation × color luminance — these interact perceptually; controlling one while
  varying the other is nearly impossible for the viewer

### Interference Cases (use with caution)

- Position × connection — edges crossing data points create visual noise
- Area × containment — circles inside circles create ambiguous area readings
- Shape × area — at small sizes, shape differences become invisible regardless of area

---

## 5. Bertin's Visual Variables (Complete Taxonomy)

Jacques Bertin identified 7 visual variables that exhaust the ways a mark on a
plane can differ from another mark. Every visual encoding is a combination of these:

| Variable | Can encode | Can't encode | Notes |
|----------|-----------|-------------|-------|
| **Position** (x, y) | Quantitative, ordinal, categorical | — | Most versatile; highest precision for quantitative |
| **Size** | Quantitative (approximate) | Nominal with precision | Includes length, width, area. Precision varies. |
| **Shape** | Categorical | Ordinal, quantitative | Circle, square, triangle... No inherent order |
| **Value** (lightness) | Ordinal, quantitative (binned) | Categorical (well) | Dark=more, light=less feels natural |
| **Color** (hue) | Categorical | Ordinal, quantitative | No inherent order among hues |
| **Orientation** | Categorical (limited) | Quantitative | Rotated marks: /, \, |, — . Max 4 values |
| **Texture** | Categorical (limited) | Quantitative, ordinal | Hatching, dots, stripes. Rarely used today |

**Bertin's key insight:** Position is the ONLY variable that provides both
selectivity (pick out one value), associativity (group same values), and
quantitative comparison (judge ratios). All other variables sacrifice at least
one of these properties. This is why position-based encodings (charts, maps,
scatter plots) are more powerful than decoration-based encodings (icon arrays,
color-coded lists).
