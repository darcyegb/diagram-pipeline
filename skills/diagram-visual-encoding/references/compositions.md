# Composition Gallery

Proven visual compositions organized by what they encode. Each entry describes the
visual channels used, when the composition works, when it fails, and design
considerations. Implementation code lives in the rendering skill, not here.

Read `references/channel-effectiveness.md` first to determine which channels you need.

## Table of Contents

1. Sankey / Band Diagram — flow + volume
2. Layered Architecture — hierarchy + grouping + sequence
3. Flowchart — sequence + decisions
4. Bubble Network — relationships + node magnitude
5. Small Multiples — comparison across a dimension
6. Slope Chart — change between two states
7. Matrix / Heatmap — two categorical dims + one quantitative
8. Shape Progression — data state transformation
9. Timeline — sequence + duration
10. Treemap — hierarchy + proportional size
11. Multi-Series Line Chart — trends + spread between series
12. Card-Based Framework — conceptual categories + relationships

---

## 1. Sankey / Band Diagram

**Encodes:** flow direction (connection), volume (band width), splits/merges
(branching geometry)

**Visual channels used:** Width = volume. Spatial left→right = sequence.
Branching geometry = data splitting.

**When it works:** When volume differences are the primary story. The 70/30
split is VISIBLE — one band is much wider. Works when the minimum width ratio
between branches is ~2:1 or greater.

**When it fails:**
- Volumes are nearly equal (48/52 split — bands look the same width)
- More than 3-4 parallel paths (bands overlap, become unreadable)
- Feedback loops needed (bands flow one direction only)
- Small absolute diagram size (width differences become invisible)

**Key design decisions:**
- Band width directly proportional to data volume — no logarithmic scaling
- Labels on the band (if wide enough) or immediately adjacent
- Opacity 70-85% so overlapping regions remain readable
- Narrowing bands visually show filtering/reduction — the shape IS the data
- Color used for category (batch vs. realtime), not decoration

**Capacity:** 3-5 stages, 2-4 parallel tracks, 1-3 splits per stage.

---

## 2. Layered Architecture

**Encodes:** hierarchy/containment (spatial layers), grouping (proximity +
background), flow between layers (connectors)

**Visual channels used:** Vertical position = hierarchy level. Background
regions = grouping. Connectors = data flow between layers.

**When it works:** When the primary story is "what talks to what" across
architectural layers. Clear when there are 3-5 distinct layers with 2-4
components per layer.

**When it fails:**
- Trying to also encode volume, cost, or other quantitative dimensions
  (box-and-arrow can't support those channels without clutter)
- More than 6 layers (vertical space gets cramped)
- Many-to-many connections between all layers (spaghetti)

**Key design decisions:**
- Layer backgrounds: subtle tints, never saturated
- Layer labels: small caps, positioned in left margin
- Components within a layer: evenly spaced, identical size
- Use bus/rail pattern for many-to-many connections (single horizontal
  bus with vertical stubs) instead of direct point-to-point

**Capacity:** 3-6 layers, 2-5 components per layer, ~15 connections max.

---

## 3. Flowchart

**Encodes:** sequence (spatial position), decisions/branching (diamond shapes),
process steps (rectangles)

**Visual channels used:** Position = sequence. Shape = node type (diamond =
decision, rounded rect = process, ellipse = terminal). Connection = flow.

**When it works:** When the primary story is a PROCESS with decision points.
5-15 steps with 1-3 decision branches.

**When it fails:**
- No meaningful decisions (a linear pipeline as a flowchart adds nothing
  over a simple sequence diagram)
- Many parallel paths or complex merges
- Process has loops (flowcharts handle loops but they're hard to read)

**Key design decisions:**
- Branch labels ("Yes"/"No") must be unambiguous — clearly adjacent to
  their branch, not floating between branches
- Maximum 2 branches per decision point
- Merge points: use a single node where branches reconverge
- Keep branch columns narrow — wide branches create dead space

**Capacity:** 5-15 steps, 1-3 decision points, 2 branches per decision.

---

## 4. Bubble Network

**Encodes:** relationships (connections), node magnitude (circle area),
optionally edge magnitude (line width)

**Visual channels used:** Area = quantitative dimension. Line width =
throughput/strength. Spatial position = grouping.

**When it works:** When node sizes vary dramatically (10:1+ ratio) AND the
diagram is large enough for circles to be meaningfully different. 5-15 nodes.

**When it FAILS (common):**
- Size ratio below 4:1 (circles look similar due to area perception)
- Circles are small in absolute terms (under 15px radius — area
  differences invisible)
- Line width also encodes data (two simultaneous magnitude channels
  overwhelm the viewer)

**IMPORTANT:** This is the most frequently misused composition. It "looks
sophisticated" but the area channel fails at typical diagram scales more often
than it works. Always verify dynamic range before committing.

**Key design decisions:**
- ALWAYS calculate and verify the radius ratio before choosing this composition
- Label nodes outside circles (small circles can't contain text)
- Legend showing 2-3 reference circle sizes if area is precise
- Consider whether a bar chart with a network overlay would serve better

**Capacity:** 5-15 nodes, ~15 edges, minimum circle radius 8pt.

---

## 5. Small Multiples

**Encodes:** comparison across a categorical dimension (same visual repeated
per category)

**Visual channels used:** Spatial grid = categories. Each cell uses identical
internal channels for direct comparison.

**When it works:** When comparing the same structure across 3-8 instances.
Each panel must be complex enough to justify its space but simple enough to
parse quickly.

**When it fails:**
- Differences between panels are subtle (can't spot them)
- More than ~8 panels (too many to compare simultaneously)
- Internal structure varies between panels (comparison impossible)

**Key design decisions:**
- ALL panels share identical scales, axes, and visual mappings — no exceptions
- Label each panel clearly (category name at top)
- Shared legend, not per-panel legends
- Spatial alignment is everything — misaligned panels destroy comparability
- Grid layout: cols = ceil(sqrt(n))

**Capacity:** 3-8 panels. Beyond 8, consider interactive filtering instead.

---

## 6. Slope Chart

**Encodes:** change between two states (line angle), magnitude at each state
(position on aligned scales)

**Visual channels used:** Position on aligned scales = value. Slope = direction
and magnitude of change. Color = category.

**When it works:** When the story is "what changed between before and after."
5-15 items. Crossing lines highlight rank reversals — the visual intersection
IS the data story.

**When it fails:**
- More than ~15 lines (spaghetti)
- Most lines are parallel (no interesting changes to show)
- More than 2 comparison points (use a line chart instead)

**Key design decisions:**
- Labels at both ends (right-aligned on left axis, left-aligned on right)
- Uniform stroke width (1-1.5pt) — thickness doesn't encode data here
- Color used to distinguish categories or highlight specific items
- When lines cluster, use label stacking with color-matching

**Capacity:** 5-15 items, exactly 2 comparison points (before/after).

---

## 7. Matrix / Heatmap

**Encodes:** two categorical dimensions (rows + columns) + one quantitative
dimension (cell color intensity)

**Visual channels used:** Spatial position = two categories. Color luminance =
quantity. Text in cells = precise values.

**When it works:** Comparing many-to-many relationships between two categorical
sets. Teams × skills, features × platforms, months × metrics.

**When it fails:**
- Quantitative dimension needs precise reading (luminance has low precision)
- Cells too small for labels
- One categorical dimension has >15 values (matrix becomes unwieldy)

**Key design decisions:**
- Color interpolation from white/light (low) to saturated (high)
- Thin cell borders (0.5pt) in light gray for structure
- Row and column headers clearly labeled
- Consider sorting rows/columns by total or pattern to reveal clusters
- Include a color scale legend

**Capacity:** 4-15 rows, 4-15 columns. ~5 distinguishable color levels.

---

## 8. Shape Progression

**Encodes:** data state transformation (shape morphology), processing stages
(position)

**Visual channels used:** Shape form = data organization state. Position =
stage. Shape density = volume.

**When it works:** When the story is about how data TRANSFORMS through a
pipeline — from raw/chaotic to structured/organized. The visual progression
IS the message.

**When it fails:**
- Data doesn't meaningfully change state (just moves between systems)
- Volume differences between tracks are small (tracks look similar)
- More than 5-6 stages (progression becomes tedious)

**Key design decisions:**
- More shapes = higher volume (visual density is data)
- Each stage's shape obviously different from neighbors (scattered dots →
  organized rows → grid → chart shapes)
- Label data states below shapes (Raw, Queued, Filtered, Indexed, Aggregated)
- Thin connectors between stages — the shapes are the story, not the lines

**Capacity:** 3-6 stages, 1-3 parallel tracks.

---

## 9. Timeline

**Encodes:** sequence (position), optionally duration (segment width),
events (labeled markers)

**Visual channels used:** Horizontal position = time. Markers = events.
Segment width = duration. Vertical offset = category (for multiple tracks).

**When it works:** When temporal sequence is the primary story. When events
have meaningful duration differences.

**When it fails:**
- Events are evenly spaced (timeline adds nothing over a list)
- Durations are dramatically different (short events invisible next to long ones)
- More than ~20 events on a single track

**Key design decisions:**
- Alternate labels above/below spine to avoid overlap
- Markers on the spine with vertical connectors to labels
- For multiple tracks, use parallel spines with clear track labels
- Time scale: linear unless data range spans orders of magnitude

**Capacity:** 8-20 events per track, 1-3 parallel tracks.

---

## 10. Treemap

**Encodes:** hierarchy (containment/nesting), proportional size (rectangle area)

**Visual channels used:** Area = quantitative value. Nesting = hierarchy.
Color = category.

**When it works:** Showing how a whole breaks into parts AND sub-parts
simultaneously. Budgets, disk usage, organizational breakdown.

**When it fails:**
- Areas are near-equal (all rectangles look the same)
- Hierarchy deeper than 3 levels (nesting becomes unreadable)
- Precise comparison matters (area has low precision)

**Key design decisions:**
- Color by top-level category, luminance variation for depth
- Minimum cell size: 40×30pt (must fit a label)
- Consider squarified layout (cells closer to square are easier to compare)
- Include area values as text — don't rely on area alone for precision

**Capacity:** 2-3 nesting levels, 3-20 leaf nodes visible.

---

## 11. Multi-Series Line Chart

**Encodes:** change over time (X position), value (Y position), series
identity (color/weight), spread between series (filled area)

**Visual channels used:** X = time. Y = value. Color = series. Line weight =
emphasis hierarchy. Filled area between lines = gap or spread.

**When it works:** 2-5 series sharing a time axis, story about relative
movement — convergence, divergence, crossovers, gap changes. Area fill
is powerful when the gap between series IS the primary story.

**When it fails:**
- More than 5-6 series (spaghetti)
- Series values so close they overlap into one visual band
- Interesting action at a single point in time (use a bar chart)

**Key design decisions:**
- Direct labels at line endpoints — never a separate legend
- Line weight hierarchy: primary 2-2.5pt, secondary 1-1.5pt
- Area fill at 40-60% opacity so grid and secondary series remain visible
- Mark structural moments (crossovers, inflection points) with small dots + text
- Earn every annotation — if it doesn't highlight a structural break, remove it
- Horizontal gridlines only, 0.5pt, light gray
- Color grouping IS data encoding: monochromatic family for a group,
  distinct hue for outlier

**Label collision:** When series converge at endpoints, stack labels at fixed
intervals from an anchor point. Color connects label to its line — no leader
lines needed.

**Capacity:** 2-5 series, 6-50 time points, 2-4 annotations.

---

## 12. Card-Based Framework / Toolkit

**Encodes:** conceptual categories (cards), causal relationships (arrows
between cards), functional hierarchy (accent weight), actionable levers
(text within cards)

**Visual channels used:** Spatial grid = concept categories. Card accent
strip width = functional hierarchy. Directional arrows = causal flow.
Text layers = progressive disclosure.

**When it works:** Information is a framework or toolkit — related concepts
that the viewer needs to understand, distinguish, and act on. 4-6 concepts in
a 2×2 or 2×3 grid with arrows showing relationships. Effective for book
chapters, training materials, educational one-pagers.

**When it fails:**
- Data is quantitative (use a chart)
- More than 6-7 concepts (cards too small for definitions)
- Relationships aren't causal or sequential (arrows become misleading)
- All concepts are truly independent (just use a list)

**Key design decisions:**
- **Standalone clarity essential.** Every card defines its term, includes
  a concrete example, and provides an insight. Assume viewer hasn't read
  the source material.
- **Card internal hierarchy:** Title (Bold) → Definition + example (Regular) →
  Key insight (accent) → Action levers (secondary). Progressive disclosure
  within each card.
- **Accent strips encode hierarchy.** Thinner for peer concepts, wider for
  the synthesis/convergence card.
- **Arrow labels sit on their arrows** — within 4pt of the line, not floating
  in gutters between cards.
- **Domain-diverse examples.** Each concept uses an example from a different
  domain so concepts don't blur together.
- **Convergence point.** Most frameworks have a "where it all comes together"
  card — full width, thicker accent, receives arrows from concept cards.

**Capacity:** 4-6 concept cards, 1 synthesis card, 4-8 labeled arrows.

---

## Choosing Between Compositions

When the channel assignments point to multiple possible compositions, use
these tiebreakers:

1. **Story fit.** Which composition's visual metaphor matches the story?
   If the story is about flow and reduction, a Sankey's narrowing bands
   *are* the story. A layered architecture could show the same data but
   the metaphor wouldn't reinforce the narrative.

2. **Audience familiarity.** A bar chart is understood instantly. A Sankey
   requires a moment of orientation. Choose the simplest composition that
   serves the encoding needs.

3. **Element count.** Each composition has a capacity range. If you have 3
   things to compare, don't use a matrix (too sparse). If you have 20
   nodes, don't use a bubble network (too dense).

4. **Available space.** Sankey diagrams are wide. Layered architectures are
   tall. Card frameworks fit a page. Match the composition to the medium.

5. **Composition composability.** If no single composition fits, compose.
   Layered architecture with embedded mini-charts. Card framework with
   a timeline across the top. The composition is a container, not a prison.
