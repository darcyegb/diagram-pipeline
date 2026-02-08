# Design Rules Audit Checklist

24 rules for evaluating diagram graphic design, organized by what they govern.
Each rule names the principle, the perceptual theory behind it, and how to verify
compliance. Run through this after every render.

## Table of Contents

1. Grid & Layout — Müller-Brockmann (rules 1–5)
2. Typography — Lupton (rules 6–11)
3. Color — Albers & Itten (rules 12–16)
4. Visual Elements — Gestalt & Tufte (rules 17–20)
5. Composition — integrated principles (rules 21–24)
6. Quick Audit Checklist

---

## 1. Grid & Layout

### Rule 1: Align everything to a base grid unit

Pick a unit — 8pt or 12pt — and make every margin, padding, gutter, and element
position a multiple of it. No exceptions.

**Theory (Müller-Brockmann):** The modular grid creates visual order that viewers
perceive as coherence. Off-grid placement by 3pt here and 5pt there registers as
sloppiness even when nobody can articulate why. The grid is invisible infrastructure
that makes the visible content feel organized.

**Verify:** All position and spacing values are multiples of the chosen unit.
Define the unit as a constant and derive all spacing from it.

### Rule 2: Margins ≥ gutters

Page-edge margins must be at least as generous as internal gutters.

**Theory (Müller-Brockmann):** The edge of the page is a hard visual boundary. When
gutters exceed margins, content feels like it's pushing against the edge — spilling
off rather than resting comfortably within the frame. Margins are the diagram's
breathing room.

**Verify:** Compare margin values against gutter values. Margins ≥ largest gutter.

### Rule 3: Use proximity to encode grouping

Related elements within 1-2 grid units. Unrelated elements separated by 3+ units.

**Theory (Gestalt proximity):** The strongest pre-cognitive grouping signal. The
viewer doesn't decide that nearby elements are related — their visual system
perceives it automatically, before conscious thought engages. A 12pt gap says
"together." A 36pt gap says "separate." The ratio between intra-group and inter-group
spacing should be at least 1:2.

**Verify:** Measure within-group spacing vs. between-group spacing. Ratio ≥ 1:2.

### Rule 4: Content fills 70-85% of the artboard

**Theory (Müller-Brockmann + practical):** Content-to-whitespace ratio affects
perceived density. Too sparse (<70%) and viewers question whether the information
justified the space. Too dense (>85%) and viewers feel overwhelmed before reading
begins. For fixed page sizes, this determines your maximum content rectangle.

**Verify:** Total content bounding box area / artboard area = 0.70-0.85.

### Rule 5: Establish a clear entry point

The eye needs exactly one place to start. Top-left wins by default for Western
readers, but you can override with size, color, or spatial isolation.

**Theory (Gestalt figure-ground + continuity):** Without a dominant entry point,
the viewer's eye bounces between elements of similar visual weight. A strong
entry point converts "something to study" into "something to read" — it initiates
the reading path that continuity then maintains.

**Verify:** View at 25% zoom (or squint). One element should dominate. If two
compete, strengthen the intended entry point or weaken the competitor.

---

## 2. Typography

### Rule 6: One font family, three weights maximum

Bold for titles, Regular for body, Medium or Light for secondary text.

**Theory (Lupton):** Font weight is a hierarchy signal. When there are too many
weights, the signal-to-noise ratio drops — viewers can't distinguish "slightly bold"
from "medium" from "semi-bold" at body text sizes. Three weights gives three clear
hierarchy levels. A fourth weight can work if each serves a distinct, non-adjacent
function.

**Verify:** Count unique font weights used. If >3, consolidate. Ask: which
weights are truly distinguishable at their rendered size?

### Rule 7: Derive type sizes from a consistent scale ratio

Pick a ratio — Minor Third (1.2×) for compact, Major Third (1.25×) for spacious —
and derive all sizes from the base.

**Theory (Lupton):** Mathematically related sizes create visual rhythm, just as
musical intervals create harmony through frequency ratios. Arbitrary sizes (12pt,
10.5pt, 9.5pt) produce hierarchy that feels muddy because the differences between
adjacent levels aren't perceptually proportional.

**Verify:** All text sizes are derivable from the base size via the chosen ratio
(within ±0.5pt rounding). Sizes that don't fit the scale need justification.

### Rule 8: Minimum text size — 9pt print, 12px screen

Below these thresholds, text becomes unreadable at normal viewing distance.

**Theory (visual acuity + Lupton):** The human eye resolves ~1 arcminute at
reading distance (~16 inches for print). 9pt is at the perceptual floor. If the
diagram will be reduced (printed at 75%), the effective minimum is higher: 12pt.
For presentations, 18pt minimum.

**Verify:** No `size` value below minimum for the target medium.

### Rule 9: Line length 45-75 characters for multi-line text

Optimal is 66 characters. Applies to card explanations, captions, paragraphs.

**Theory (Lupton + readability research):** Lines >75 characters cause the eye
to lose its place on return. Lines <45 characters break reading rhythm with
too-frequent returns. Both reduce comprehension speed. This is one of the
best-established findings in typography research.

**Verify:** For text frames, measure width and estimate characters at the given
font size (Helvetica Neue at 9pt ≈ 5.3pt per character). 240pt ≈ 45 chars.

### Rule 10: Line spacing ≥ 1.3× font size

For 9pt text, ≥ 12pt between baselines.

**Theory (Lupton):** Tight leading causes the eye to jump lines accidentally.
Loose leading wastes space and weakens grouping. 1.3× is the functional minimum
for comfortable reading while maintaining visual density.

**Verify:** For stacked text elements, measure vertical offset between baselines.
Divide by font size. Should be ≥ 1.3.

### Rule 11: Track uppercase text +50 to +120

All-caps text needs extra letter-spacing.

**Theory (Lupton):** Capital letters have more vertical strokes competing for
horizontal space than lowercase. Default tracking crowds the letterforms. Extra
tracking gives each letter room to breathe and signals "label" or "category" —
distinguishing these elements from body text functionally.

**Verify:** All-caps text frames have tracking 50-120. Body text tracking is 0.

---

## 3. Color

### Rule 12: Text contrast ratio ≥ 4.5:1 (WCAG AA)

Normal text on its background must meet 4.5:1 contrast. Large text (≥14pt bold
or ≥18pt regular) can use 3:1 minimum.

**Reference values on white (255,255,255):**
```
rgb(31,41,55)      ~14:1  ✓  primary text
rgb(55,65,81)       ~9:1  ✓  still strong
rgb(107,114,128)   ~4.7:1 ✓  secondary text (barely passes)
rgb(156,163,175)   ~3.2:1 ✗  FAILS for body text
rgb(37,99,235)     ~4.6:1 ✓  accent blue
```

**Theory (Albers + accessibility):** Albers showed that colors change in context —
what looks readable in a swatch may fail on a tinted background. The 4.5:1 threshold
is the legal accessibility standard and accounts for ~15% of people over 65 who have
reduced contrast sensitivity.

**Verify:** Calculate relative luminance of text and background. Compute ratio.

### Rule 13: 60-30-10 color distribution

60% dominant (white background), 30% secondary (grays), 10% accent (one hue).

**Theory (Itten + practical):** Itten's color harmony principles show that a small
amount of a vivid color against a large neutral field creates emphasis precisely
because of the imbalance. When accent exceeds ~10%, it stops functioning as emphasis.
If everything is blue, nothing is blue.

**Verify:** Visually estimate color distribution. Accent should appear only on
entry-point labels, insight text, accent strips, and emphasis elements.

### Rule 14: Two functional gray levels, not three

Primary dark for text that matters. Mid-gray for secondary text. No third gray.

**Theory (Albers — simultaneous contrast):** At 9pt, the perceptual difference between
gray-700 (55,65,81) and gray-800 (31,41,55) is negligible. The "hierarchy" exists
only in the code, not in the viewer's experience. Adding a third indistinguishable gray
is like adding a musical note the audience can't hear — it clutters without informing.

**Verify:** Count unique gray values for text. If >2, can you reliably tell them
apart in the rendered output at body text size? If not, merge.

### Rule 15: Color encodes meaning, not decoration

Every colored element should answer: "What information does this color communicate?"

**Theory (Tufte data-ink + Itten):** Itten's framework treats color as a functional
tool — each color does a job (distinguish, group, emphasize, quantify). Decorative
color competes with meaningful color for the viewer's limited chromatic attention.
A blue accent strip that signals hierarchy earns its color. A blue top bar that
signals nothing steals attention from strips that do.

**Verify:** For each non-gray element, write what information the color encodes.

### Rule 16: Color is never the sole differentiator

Every color distinction must also be encoded by position, shape, weight, or text.

**Theory (accessibility + Itten):** ~8% of men have color vision deficiency.
Diagrams are often printed in black and white. If color is the only way to
distinguish two elements, those elements are indistinguishable for some viewers.

**Verify:** Convert the output to grayscale. If any two meaningful elements
become indistinguishable, add a non-color differentiator.

---

## 4. Visual Elements

### Rule 17: Smallest effective difference

Use the thinnest rule, lightest tint, and smallest size gap that creates a
*perceptible* difference. No more.

**Theory (Tufte — data-ink ratio + Gestalt closure):** Every unit of visual weight
beyond the minimum needed is wasted ink competing with content. Closure means the
viewer's mind fills gaps — a 0.5pt rule that separates sections works because the
mind perceives the boundary even at that weight. Heavier rules don't separate better;
they just draw more attention to the separator.

**Verify:** For each stroke weight, ask: "Would half the weight still work?" If
yes, reduce it.

### Rule 18: Stroke weight hierarchy — maximum 4 levels

```
0.25-0.5pt   structural (separators, gridlines)
0.5-1pt      containment (card outlines, region boundaries)
1-2pt        connectors (arrows, flow lines)
2-3pt        emphasis (accent lines, pull-quote bars)
```

**Theory (Gestalt similarity + Lupton):** More than 4 weight levels become
indistinguishable at typical viewing distance, just as more than 3-4 type weights
blur together. The hierarchy should be obvious — viewers should rank elements by
importance from stroke weight alone.

**Verify:** List all stroke widths. Group into ≤4 functional levels. If two
widths within 0.5pt serve the same function, consolidate.

### Rule 19: Labels sit on their elements, not in gutters

Arrow labels within 4pt of their arrow. Titles at the top of their card. Axis
labels adjacent to their axis.

**Theory (Gestalt proximity):** Labels near an element are perceived as belonging
to it. Labels equidistant from two elements belong to neither. The 4pt threshold
ensures unambiguous association even at small sizes.

**Verify:** For each label, distance to parent vs. distance to nearest unrelated
element should be ratio ≥ 1:3.

### Rule 20: Consistent treatment for same-type elements

Elements of the same type share identical dimensions, stroke weight, internal
spacing, and type treatment.

**Theory (Gestalt similarity):** Viewers automatically group similar-looking
elements. If four cards have identical styling, they read as peers. If one card
has a subtly different title size, it reads as a mistake. Intentional differences
must be large enough to be obviously deliberate — change 2+ attributes, not just one.

**Verify:** For arrays of same-type elements, verify all dimensional constants
are shared.

---

## 5. Composition

### Rule 21: 3-4 hierarchy levels maximum

Each level visually distinct from adjacent levels.

**Theory (Lupton + cognitive load):** The human visual system reliably distinguishes
~4 levels of typographic emphasis at body-text scales. A 5th level erodes the
distinctions between levels 2-4. If two styles serve different functions at the same
level, differentiate by color rather than creating a false 5th level.

**Verify:** List all text styles. Classify by hierarchy level. ≤4 levels.

### Rule 22: Hierarchy signals must align

Size, weight, color, and position should all agree about what's most important.

**Theory (Gestalt + integrated perception):** Aligned signals create instant
importance recognition. Conflicting signals (small but bold, large but light) create
cognitive dissonance — attention oscillates instead of flowing.

**Verify:** For top 3 elements, check: largest size, heaviest weight, highest
contrast, most prominent position all point to the same element.

### Rule 23: Choose symmetrical or asymmetrical balance deliberately

Symmetrical = stability and equivalence. Asymmetrical = dynamism and hierarchy.
Don't mix within a section.

**Theory (Müller-Brockmann + Gestalt):** A 2×2 card grid says "these are peers."
A full-width conclusion card says "this is the synthesis." Breaking symmetry
signals a different functional role. Accidental asymmetry (one card slightly
wider) feels unstable.

**Verify:** Identify balance approach per section. Symmetrical elements should
truly mirror. Asymmetrical breaks should be large and in 2+ attributes.

### Rule 24: Every element must earn its place

Before finalizing, audit every line, shape, tint, and text element: "If I remove
this, does the viewer lose information or structure?" If not, remove it.

**Theory (Tufte — data-ink ratio applied to all elements):** Decorative rules,
tint boxes that don't group, accent bars that don't encode — all compete with
content for limited attention. Pass: "card border defines containment." Fail:
"top bar adds visual polish."

**Verify:** For each shape-creation call, state what it communicates. If the
answer is aesthetic, remove it.

---

## Quick Audit Checklist

Run through after every render. Items marked ★ are most commonly violated.

**Grid & Layout:**
- [ ] All spacing is multiples of base unit
- [ ] ★ Margins ≥ largest gutter
- [ ] Intra-group < inter-group spacing (ratio ≥ 1:2)
- [ ] Content fills 70-85% of artboard
- [ ] One clear entry point at 25% zoom

**Typography:**
- [ ] ≤3 font weights (4 if each clearly distinct)
- [ ] ★ Type sizes follow consistent scale ratio
- [ ] No text below minimum (9pt print / 12px screen)
- [ ] Multi-line text: 45-75 characters per line
- [ ] Line spacing ≥ 1.3× font size
- [ ] ALL-CAPS tracked +50 to +120

**Color:**
- [ ] ★ All body text ≥ 4.5:1 contrast on background
- [ ] Accent color ≤ 10% of visual area
- [ ] ★ ≤2 text gray levels
- [ ] Every color answers "what does this encode?"
- [ ] ★ Diagram readable in grayscale

**Visual Elements:**
- [ ] Stroke weights at smallest effective size
- [ ] ≤4 stroke weight levels, clearly differentiated
- [ ] ★ Labels within 4pt of parent element
- [ ] Same-type elements identical in treatment

**Composition:**
- [ ] ★ ≤4 hierarchy levels, each visually distinct
- [ ] Size + weight + color + position agree on importance
- [ ] Symmetry/asymmetry deliberate per section
- [ ] ★ Every element earns its place
