# Content Writing for Diagrams

How to write text that works at diagram scale — constrained space, progressive
disclosure, standalone comprehension.

## Table of Contents

1. Compression: From Document to Diagram
2. Defining Terms of Art
3. Example Selection
4. Progressive Disclosure Layers
5. Writing Tight
6. Common Content Patterns

---

## 1. Compression: From Document to Diagram

A book chapter: ~5,000 words. A diagram: ~150-300 words of text plus visual encodings.
That's a 15-30× compression ratio. Compression this severe can't be done by shortening
sentences — it requires re-synthesis.

**The wrong approach:** Take the source text and cut words until it fits.
This produces text that reads like a telegram — technically accurate but missing the
connective tissue that makes concepts understandable.

**The right approach:** Read the source, close it, and write the diagram text from
memory. What you remember is what matters. What you forgot probably isn't essential.
Then check against the source for accuracy, but don't re-add the details you naturally
dropped.

**Compression hierarchy** (what survives, in priority order):
1. Core concepts and their relationships (always survives)
2. One concrete example per concept (survives if any space remains)
3. Definitions of unfamiliar terms (survives for standalone diagrams)
4. Key insights or "so what" per concept (survives if card space allows)
5. Action levers or implications (survives in annotation layer)
6. Evidence, citations, qualifications (usually cut — lives in source doc)
7. Historical context, tangents, elaborations (always cut)

## 2. Defining Terms of Art

When a diagram introduces vocabulary the viewer might not know, the definition must
be inline — there's no glossary to refer to. But the definition can't dominate the
card. It needs to be woven in naturally.

**Pattern: Term + one-sentence definition + grounding example**

Good:
> **Normalization** — converting varied input formats to a single standard.
> Like a mailroom sorting letters, packages, and emails into one filing system.

Bad (too abstract):
> **Normalization** — the process of standardizing data representations
> to ensure consistency across the system.

Bad (too long):
> **Normalization** — when data comes into a system, it arrives in many
> different formats depending on the source. Normalization is the step
> where all of these are converted to a common format so downstream
> systems can process them uniformly. For example, dates might arrive
> as "01/15/2024", "January 15, 2024", or "2024-01-15" and normalization
> converts them all to ISO 8601 format.

The first version works at diagram scale: one sentence of definition, one sentence
of example, done. The viewer understands enough to follow the rest of the diagram.

**When NOT to define:** If the audience definitely knows the term (e.g., "database"
for a software engineering audience), defining it wastes space and condescends. The
audience assessment from Phase A determines which terms need definitions.

## 3. Example Selection

Examples are the most powerful tool for making abstract concepts concrete. But they
have a failure mode: when multiple concepts use examples from the same domain, the
concepts become harder to distinguish, not easier.

**The domain diversity principle:** Each concept in a diagram should use an example
from a different domain. The domain contrast helps the viewer build separate mental
models for each concept.

Good (4 concepts, 4 domains):
- Concept A: example from cooking
- Concept B: example from architecture
- Concept C: example from sports
- Concept D: example from music

Bad (4 concepts, 1 domain):
- Concept A: example from software
- Concept B: different example from software
- Concept C: another software example
- Concept D: yet another software example

**Choosing the right example:** The example should make the concept's defining feature
obvious. If the concept is about bottlenecks, choose an example where the bottleneck
is viscerally clear (a highway merging from 4 lanes to 1) rather than technically
accurate but abstract (a database write lock).

**Example length at diagram scale:** One sentence. Two at most. The example exists to
ground the abstraction, not to tell a story.

## 4. Progressive Disclosure Layers

Each text element (card, node, callout) in a diagram should work at multiple levels
of engagement. A viewer who glances should get something. A viewer who reads carefully
should get more. This is progressive disclosure applied to diagram content.

**Layer 1: Term or headline** (Bold, ~3-5 words)
What is this thing called? The viewer scanning the diagram reads only this layer.
It must be meaningful on its own — not "Step 3" but "Data Normalization."

**Layer 2: Definition + example** (Regular weight, ~20-35 words)
What does this concept mean, concretely? This layer serves the viewer who pauses on
a card for 5-10 seconds. It should contain a one-line definition and a one-line example.

**Layer 3: Key insight** (Accent color or medium weight, ~10-15 words)
Why does this matter? What's the non-obvious takeaway? This is the "aha" moment for
the engaged viewer. Often phrased as a principle, trade-off, or counterintuitive truth.

**Layer 4: Action levers** (Secondary color/weight, ~15-25 words)
What can you do with this knowledge? This layer is optional and only appears when the
diagram has a practical/actionable purpose. It bridges understanding to behavior.

**Not every diagram needs all four layers.** Analytical diagrams (data visualizations)
often need only Layers 1-2. Educational diagrams benefit from all four. Persuasive
diagrams emphasize Layers 1 and 3.

## 5. Writing Tight

At diagram scale, every word must earn its place. Some patterns for tightening:

**Cut hedge words:** "can potentially," "in some cases," "it's worth noting that" —
these add length without information. In a 30-word card, 5 hedge words consume 17%
of the space.

**Cut meta-commentary:** "This is important because..." — the diagram's structure
already signals importance through visual encoding. Don't narrate the hierarchy; let
it work.

**Use active voice:** "Normalization converts formats" not "Formats are converted
through the normalization process." Active voice is shorter AND clearer.

**Prefer concrete over abstract:** "Reduces 2M events to 600K" not "Significantly
reduces data volume." Concrete is shorter AND more informative.

**Use parallel structure:** When listing or comparing, make items grammatically
parallel. This helps the viewer compare the content rather than parse the grammar.

## 6. Common Content Patterns

### The Framework Diagram
- 4-6 concepts in a grid
- Each concept: term, definition, example, insight
- Relationships between concepts shown with labeled arrows
- One synthesis/convergence point that ties concepts together
- Content challenge: making concepts distinguishable from each other

### The Process Diagram
- 3-7 stages in sequence
- Each stage: name, what happens, why it matters
- Transitions between stages labeled with what changes
- Content challenge: showing the transformation, not just the sequence

### The Comparison Diagram
- 2-4 things being compared
- Shared dimensions across all comparands
- Content challenge: choosing dimensions that reveal meaningful differences,
  not superficial ones

### The Architecture Diagram
- Layers or components and their interactions
- Each component: name, role, key characteristic
- Connections labeled with what flows between them
- Content challenge: deciding level of abstraction (too detailed = unreadable,
  too abstract = uninformative)

### The Analytical Diagram
- Data patterns made visible
- Annotations on the 2-3 most important observations
- Content challenge: writing annotations that explain what the pattern MEANS,
  not just what it IS ("costs diverge after Q3" → "costs diverge after Q3
  because the new pricing model kicked in")
