# Output Specification Format

The content analysis skill produces a YAML specification that the visual encoding skill
(Skill 2) consumes. This file documents the schema and provides annotated examples.

## Schema

```yaml
# Required fields
story:
  type: explanatory | analytical | persuasive
  message: "One-sentence story — the 'so what'"
  audience: "Who, what they know, what they need"

# Dimensions, ranked by priority
dimensions:
  - name: "dimension_name"
    type: quantitative | categorical | relational | ordinal | conceptual
    priority: primary | secondary | tertiary | annotation | cut
    values: ["list", "of", "values"]           # for categorical/ordinal
    range: [min, max]                           # for quantitative
    unit: "events/day"                          # for quantitative
    encoding_hint: "optional suggestion for Skill 2"
    notes: "any context Skill 2 needs"

# Relationships between dimensions or concepts
relationships:
  - type: flow | hierarchy | dependency | association | causal | temporal
    from: "source_name"
    to: "target_name"
    label: "what the relationship means"
    attributes: ["optional", "qualifiers"]

# For educational/standalone diagrams — the actual text content
concepts:
  - term: "Concept Name"
    definition: "One-sentence definition"
    example: "One-sentence concrete example"
    insight: "Non-obvious takeaway (optional)"
    levers: "What you can do with this (optional)"
    relationships_to: ["other_concept_names"]

# Metadata
content:
  title: "Diagram Title"
  subtitle: "Optional subtitle"
  footnotes: ["Source notes", "Caveats"]
  attribution: "Source document or author"

constraints:
  standalone: true | false     # Must the diagram be understood without source material?
  medium: print | screen       # Affects minimum text sizes
  page_size: letter | A4 | custom  # If print, what page size
  custom_size: [width_pt, height_pt]  # If custom
```

## Annotated Examples

### Example 1: Educational Framework (from a book chapter)

```yaml
story:
  type: explanatory
  message: >
    Strategic narratives succeed by controlling four levers — origin stories,
    frame selection, authority signals, and repetition mechanics — and the
    most powerful strategies use all four in concert.
  audience: >
    Business professionals who want to understand how narratives shape
    organizational decisions. Familiar with strategy concepts but not
    with narrative theory.

dimensions:
  - name: narrative_lever_type
    type: categorical
    priority: primary
    values: [origin_stories, framing, authority, repetition]
    notes: "These are the four core concepts; each gets a card"
  - name: lever_interactions
    type: relational
    priority: secondary
    notes: "How the four levers connect and reinforce each other"
  - name: convergence_principle
    type: conceptual
    priority: secondary
    notes: "The synthesis point — all four levers working together"
  - name: specific_techniques
    type: categorical
    priority: annotation
    values: ["metaphor selection", "credentialing", "spacing effect"]
    notes: "Listed as text within cards, not visually encoded"
  - name: historical_examples
    type: categorical
    priority: cut
    notes: "Cut — too detailed for the diagram; lives in the chapter"

relationships:
  - type: causal
    from: origin_stories
    to: framing
    label: "shapes the frame"
  - type: causal
    from: framing
    to: authority
    label: "determines who's credible"
  - type: causal
    from: authority
    to: repetition
    label: "amplifies through repetition"
  - type: causal
    from: [origin_stories, framing, authority, repetition]
    to: convergence_principle
    label: "converge into"

concepts:
  - term: "Origin Stories"
    definition: >
      Foundational narratives that establish why an organization,
      practice, or belief exists.
    example: >
      'The weekend is an invention' — reframing rest as designed,
      not natural, changes how we think about work schedules.
    insight: >
      Origin stories are hardest to change because they feel like
      facts, not choices.
    levers: "Audit existing origin stories. Identify which are
      serving you and which are constraining you."
    relationships_to: [framing]

  - term: "Frame Selection"
    definition: >
      Choosing which aspects of reality to highlight and which
      to omit when presenting a situation.
    example: >
      'Tax relief' vs. 'tax shift' — the same policy, but one
      frame makes taxes a burden and the other makes them a
      redistribution.
    insight: >
      The first frame to reach an audience usually wins.
      Reframing is 10× harder than framing.
    levers: "Name your frames explicitly. Test alternative frames
      before committing."
    relationships_to: [authority]

  - term: "Authority Signals"
    definition: >
      Cues that establish a narrator's credibility — credentials,
      social proof, demonstrated competence.
    example: >
      A chef's white coat works in a kitchen but fails in a
      boardroom. Authority signals are context-dependent.
    insight: >
      Borrowed authority (citing experts) depreciates. Demonstrated
      authority (showing results) compounds.
    levers: "Map whose authority your narrative depends on. Build
      owned authority through demonstrated outcomes."
    relationships_to: [repetition]

  - term: "Repetition Mechanics"
    definition: >
      How narratives gain strength through structured retelling —
      not mere repetition but strategic reinforcement.
    example: >
      Jazz standards are played thousands of times but each
      performance reinterprets the melody. Strategic repetition
      is variation on a theme, not a loop.
    insight: >
      Repetition without variation creates fatigue. Variation
      without repetition creates confusion. The sweet spot is
      a recognizable core with fresh details.
    levers: "Design your narrative's 'chorus' — the part that
      stays the same — and its 'verses' — what changes each time."
    relationships_to: [origin_stories]

content:
  title: "The Four Levers of Strategic Narrative"
  subtitle: "How stories shape organizational reality"
  footnotes: ["Adapted from Chapter 7"]
  attribution: "Source: Strategic Narratives in Practice"

constraints:
  standalone: true
  medium: print
  page_size: letter
```

### Example 2: Analytical Data Visualization

```yaml
story:
  type: analytical
  message: >
    Data volume drops 70% between ingestion and serving because most
    raw events are duplicates or below the quality threshold.
  audience: >
    Engineering managers evaluating pipeline efficiency. Know what a
    data pipeline is; want to understand where volume is lost.

dimensions:
  - name: pipeline_stage
    type: ordinal
    priority: primary
    values: [ingest, deduplicate, validate, enrich, serve]
    encoding_hint: "left-to-right spatial sequence"
  - name: event_volume
    type: quantitative
    priority: primary
    range: [600000, 2000000]
    unit: "events/day"
    encoding_hint: "band width proportional to volume — the narrowing IS the story"
  - name: processing_type
    type: categorical
    priority: secondary
    values: [batch, realtime]
    encoding_hint: "two parallel tracks or color differentiation"
  - name: cost_per_stage
    type: quantitative
    priority: annotation
    range: [200, 2000]
    unit: "$/month"
    notes: "Show as text labels, not visually encoded — dynamic range too small for area encoding at diagram scale"
  - name: technology_names
    type: categorical
    priority: annotation
    values: [Kafka, Spark, Postgres, Redis]
    notes: "Label only — not a dimension the viewer compares"
  - name: latency_per_stage
    type: quantitative
    priority: cut
    notes: "Cut — adds a dimension without advancing the volume-drop story"

relationships:
  - type: flow
    from: ingest
    to: deduplicate
    label: "2M → 1.4M"
    attributes: [volume_reduces]
  - type: flow
    from: deduplicate
    to: validate
    label: "1.4M → 900K"
  - type: flow
    from: validate
    to: enrich
    label: "900K → 800K"
  - type: flow
    from: enrich
    to: serve
    label: "800K → 600K"

content:
  title: "Where the Data Goes"
  subtitle: "Event volume through the processing pipeline"
  footnotes:
    - "Volume in events/day (30-day average)"
    - "Cost estimates based on Q4 2024 usage"

constraints:
  standalone: false
  medium: screen
```

## Notes for Skill 2 Consumers

The spec intentionally includes `encoding_hint` fields. These are suggestions from the
content analysis phase, not mandates. Skill 2 should evaluate them against the visual
channel hierarchy and dynamic range requirements — sometimes the content analyst's
intuition about encoding will be right, and sometimes the information design principles
will override it.

The `priority: cut` entries are included deliberately. They document what was excluded
and why, so Skill 2 doesn't re-introduce them thinking they were accidentally omitted.

The `concepts` section only appears for educational/standalone diagrams where the text
content is as important as the visual structure. For analytical diagrams, the `dimensions`
and `relationships` sections carry the full specification.
