# SVG Element Patterns

Ready-to-use SVG patterns for diagram elements. All coordinates use SVG's top-left
origin with Y increasing downward.

---

## Document Setup

### Minimal SVG with arrow marker and font styles

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 960 330" width="960" height="330">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#9CA3AF" />
    </marker>
    <marker id="arrow-accent" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#2563EB" />
    </marker>
  </defs>
  <style>
    text { font-family: "Helvetica Neue", Helvetica, Arial, sans-serif; }
  </style>

  <!-- content here -->
</svg>
```

Arrow markers with `orient="auto-start-reverse"` rotate automatically to match
line direction. Define one per color you need.

---

## Basic Shapes

### Rectangle
```xml
<rect x="48" y="100" width="240" height="210" fill="#FFFFFF"
      stroke="#D1D5DB" stroke-width="0.75" />
```

### Rounded rectangle
```xml
<rect x="48" y="100" width="240" height="210" rx="4" ry="4"
      fill="#FFFFFF" stroke="#D1D5DB" stroke-width="0.75" />
```

### Circle
```xml
<circle cx="100" cy="200" r="18" fill="#2563EB" />
```

### Ellipse
```xml
<ellipse cx="100" cy="200" rx="30" ry="20" fill="#2563EB" />
```

---

## Lines and Arrows

### Simple line
```xml
<line x1="48" y1="200" x2="288" y2="200"
      stroke="#D1D5DB" stroke-width="0.5" />
```

### Arrow (using marker)
```xml
<line x1="292" y1="153" x2="332" y2="153"
      stroke="#9CA3AF" stroke-width="1.5"
      marker-end="url(#arrow)" />
```

### Dashed line
```xml
<line x1="48" y1="200" x2="288" y2="200"
      stroke="#D1D5DB" stroke-width="0.5"
      stroke-dasharray="4 4" />
```

### Polyline (multi-segment path, no fill)
```xml
<polyline points="50,200 100,150 150,200 200,150"
          fill="none" stroke="#2563EB" stroke-width="1.5" />
```

### Elbow connector (right-angle path)
```xml
<path d="M 288,153 H 310 V 250 H 332"
      fill="none" stroke="#9CA3AF" stroke-width="1"
      marker-end="url(#arrow)" />
```

---

## Text

### Point text (single line)
```xml
<text x="48" y="52" font-size="22" font-weight="700" fill="#1F2937">
  Title Text
</text>
```

### Centered text
```xml
<text x="168" y="153" font-size="10" font-weight="500" fill="#6B7280"
      text-anchor="middle" dominant-baseline="central">
  Centered Label
</text>
```

### Right-aligned text
```xml
<text x="288" y="52" font-size="10" fill="#6B7280" text-anchor="end">
  Right-aligned
</text>
```

### Text anchoring reference
- `text-anchor="start"` — left edge at x (default)
- `text-anchor="middle"` — center at x
- `text-anchor="end"` — right edge at x
- `dominant-baseline="auto"` — baseline at y (default)
- `dominant-baseline="central"` — vertical center at y
- `dominant-baseline="hanging"` — top of text at y

### Wrapped text (foreignObject)
```xml
<foreignObject x="60" y="170" width="168" height="80">
  <div xmlns="http://www.w3.org/1999/xhtml"
       style="font-family: Helvetica Neue, sans-serif;
              font-size: 10px; line-height: 1.4; color: #6B7280;">
    This text wraps automatically within the available width,
    respecting word boundaries just like HTML.
  </div>
</foreignObject>
```

The `xmlns` attribute on the `<div>` is required — without it the HTML won't render.

### Multi-line text (manual positioning)
```xml
<text x="60" y="170" font-size="10" fill="#6B7280">
  <tspan x="60" dy="0">First line of text</tspan>
  <tspan x="60" dy="14">Second line of text</tspan>
  <tspan x="60" dy="14">Third line of text</tspan>
</text>
```

Use `dy` for relative line spacing. Set it to the leading value from the type scale.

---

## Composition Patterns

### Card-based framework

```xml
<!-- Card container -->
<rect x="48" y="96" width="240" height="280" rx="4" ry="4"
      fill="#FFFFFF" stroke="#D1D5DB" stroke-width="0.75" />

<!-- Accent strip (entry point marker) -->
<rect x="48" y="97" width="3" height="278" fill="#2563EB" />

<!-- Card step number -->
<text x="60" y="116" font-size="11" font-weight="500" fill="#9CA3AF">01</text>

<!-- Card title -->
<text x="60" y="134" font-size="14" font-weight="700" fill="#1F2937">
  Content Analysis
</text>

<!-- Card subtitle -->
<text x="60" y="150" font-size="10" fill="#2563EB">What to show</text>

<!-- Card body (wrapped) -->
<foreignObject x="60" y="160" width="216" height="80">
  <div xmlns="http://www.w3.org/1999/xhtml"
       style="font-family: Helvetica Neue, sans-serif;
              font-size: 10px; line-height: 1.4; color: #6B7280;">
    Body text with automatic wrapping.
  </div>
</foreignObject>
```

### Horizontal flow with arrows

```xml
<!-- Arrow between cards with label -->
<line x1="292" y1="236" x2="332" y2="236"
      stroke="#9CA3AF" stroke-width="1.5"
      marker-end="url(#arrow)" />
<text x="312" y="224" font-size="8" font-weight="500" fill="#6B7280"
      text-anchor="middle">Content</text>
<text x="312" y="234" font-size="8" font-weight="500" fill="#6B7280"
      text-anchor="middle">Spec</text>
```

### Grid system (visual)

```xml
<!-- 5×5 grid -->
<g stroke="#E5E7EB" stroke-width="0.5">
  <!-- Horizontal lines -->
  <line x1="640" y1="168" x2="780" y2="168" />
  <line x1="640" y1="196" x2="780" y2="196" />
  <line x1="640" y1="224" x2="780" y2="224" />
  <line x1="640" y1="252" x2="780" y2="252" />
  <line x1="640" y1="280" x2="780" y2="280" />
  <line x1="640" y1="308" x2="780" y2="308" />
  <!-- Vertical lines -->
  <line x1="640" y1="168" x2="640" y2="308" />
  <line x1="668" y1="168" x2="668" y2="308" />
  <line x1="696" y1="168" x2="696" y2="308" />
  <line x1="724" y1="168" x2="724" y2="308" />
  <line x1="752" y1="168" x2="752" y2="308" />
  <line x1="780" y1="168" x2="780" y2="308" />
</g>
```

### Color palette swatches

```xml
<g>
  <circle cx="652" cy="340" r="11" fill="#FFFFFF" stroke="#D1D5DB" stroke-width="0.5" />
  <circle cx="679" cy="340" r="11" fill="#F3F4F6" stroke="#D1D5DB" stroke-width="0.5" />
  <circle cx="706" cy="340" r="11" fill="#D1D5DB" stroke="#D1D5DB" stroke-width="0.5" />
  <circle cx="733" cy="340" r="11" fill="#6B7280" stroke="#D1D5DB" stroke-width="0.5" />
  <circle cx="760" cy="340" r="11" fill="#1F2937" stroke="#D1D5DB" stroke-width="0.5" />
  <circle cx="787" cy="340" r="11" fill="#2563EB" stroke="#D1D5DB" stroke-width="0.5" />
</g>
```

### Bar chart / priority bars

```xml
<rect x="64" y="300" width="170" height="14" rx="3" fill="#2563EB" />
<rect x="64" y="322" width="120" height="14" rx="3" fill="#6091E6" />
<rect x="64" y="344" width="75"  height="14" rx="3" fill="#93B2F4" />
```

### Perceptual channel examples

```xml
<!-- Position: dots at different heights -->
<line x1="416" y1="192" x2="416" y2="158" stroke="#E5E7EB" stroke-width="0.75" />
<line x1="416" y1="158" x2="536" y2="158" stroke="#E5E7EB" stroke-width="0.75" />
<circle cx="456" cy="178" r="6" fill="#2563EB" />
<circle cx="506" cy="164" r="6" fill="#6091E6" />

<!-- Length: two bars -->
<rect x="416" y="215" width="110" height="10" rx="2" fill="#2563EB" />
<rect x="416" y="231" width="60"  height="10" rx="2" fill="#6091E6" />

<!-- Area: two circles -->
<circle cx="438" cy="280" r="18" fill="#2563EB" />
<circle cx="488" cy="280" r="11" fill="#6091E6" />

<!-- Color: saturation gradient -->
<rect x="416" y="308" width="22" height="22" rx="2" fill="#2563EB" />
<rect x="442" y="308" width="22" height="22" rx="2" fill="#4C80EE" />
<rect x="468" y="308" width="22" height="22" rx="2" fill="#749DF1" />
<rect x="494" y="308" width="22" height="22" rx="2" fill="#9CBAF4" />
<rect x="520" y="308" width="22" height="22" rx="2" fill="#C4D7F7" />
```

---

## Document icon

```xml
<!-- Document body -->
<rect x="78" y="168" width="88" height="110" rx="2"
      fill="#F3F4F6" stroke="#D1D5DB" stroke-width="0.75" />
<!-- Folded corner (white triangle to cut corner + fold triangle) -->
<polygon points="152,168 166,168 166,182" fill="#FFFFFF" />
<polygon points="152,168 152,182 166,182" fill="#E5E7EB"
         stroke="#D1D5DB" stroke-width="0.5" />
<!-- Text lines inside -->
<rect x="88" y="182" width="58" height="4" rx="1" fill="#D1D5DB" />
<rect x="88" y="194" width="50" height="4" rx="1" fill="#D1D5DB" />
<rect x="88" y="206" width="62" height="4" rx="1" fill="#D1D5DB" />
<rect x="88" y="218" width="44" height="4" rx="1" fill="#D1D5DB" />
<rect x="88" y="230" width="56" height="4" rx="1" fill="#D1D5DB" />
```

---

## Code block representation

```xml
<!-- Code background -->
<rect x="924" y="168" width="148" height="125" rx="4"
      fill="#F8F9FA" stroke="#E5E7EB" stroke-width="0.5" />
<!-- Code lines (indented) -->
<rect x="932" y="180" width="70" height="4" rx="1" fill="#9CA3AF" />
<rect x="942" y="192" width="50" height="4" rx="1" fill="#9CA3AF" />
<rect x="942" y="204" width="60" height="4" rx="1" fill="#9CA3AF" />
<rect x="942" y="216" width="45" height="4" rx="1" fill="#9CA3AF" />
<rect x="932" y="228" width="55" height="4" rx="1" fill="#9CA3AF" />
<rect x="942" y="240" width="65" height="4" rx="1" fill="#9CA3AF" />
```

---

## Export badge

```xml
<rect x="988" y="370" width="64" height="22" rx="11" fill="#2563EB" />
<text x="1020" y="384" font-size="9" font-weight="500" fill="#FFFFFF"
      text-anchor="middle">.svg  .png</text>
```

---

## Mini diagram (rendered output representation)

```xml
<!-- Three connected boxes -->
<rect x="952" y="330" width="46" height="26" rx="3"
      fill="#DBE4FB" stroke="#2563EB" stroke-width="0.75" />
<rect x="1012" y="330" width="46" height="26" rx="3"
      fill="#DBE4FB" stroke="#2563EB" stroke-width="0.75" />
<rect x="1072" y="330" width="46" height="26" rx="3"
      fill="#DBE4FB" stroke="#2563EB" stroke-width="0.75" />
<!-- Connecting arrows -->
<line x1="998" y1="343" x2="1012" y2="343"
      stroke="#6091E6" stroke-width="0.75" marker-end="url(#arrow-accent)" />
<line x1="1058" y1="343" x2="1072" y2="343"
      stroke="#6091E6" stroke-width="0.75" marker-end="url(#arrow-accent)" />
```

---

## Utility: Groups with transform

### Translate a group of elements
```xml
<g transform="translate(48, 96)">
  <!-- Elements positioned relative to (0,0) within the group -->
  <rect x="0" y="0" width="240" height="280" ... />
  <text x="12" y="20" ...>Title</text>
</g>
```

### Scale a group
```xml
<g transform="scale(0.5)">
  <!-- Everything inside rendered at 50% size -->
</g>
```

Groups are useful for creating reusable card templates that can be positioned
with a single translate value.

---

## Python Generation Pattern

For complex diagrams with many repeated elements, generate SVG from Python:

```python
# Card generator
def card(x, y, num, title, subtitle, body, insight, foundation):
    return f'''<g transform="translate({x}, {y})">
  <rect x="0" y="0" width="240" height="280" rx="4"
        fill="#FFF" stroke="#D1D5DB" stroke-width="0.75" />
  <text x="12" y="20" font-size="11" font-weight="500" fill="#9CA3AF">{num}</text>
  <text x="12" y="38" font-size="14" font-weight="700" fill="#1F2937">{title}</text>
  <text x="12" y="54" font-size="10" fill="#2563EB">{subtitle}</text>
  <foreignObject x="12" y="62" width="216" height="80">
    <div xmlns="http://www.w3.org/1999/xhtml"
         style="font: 10px/1.4 Helvetica Neue, sans-serif; color: #6B7280;">
      {body}
    </div>
  </foreignObject>
  <text x="12" y="200" font-size="9" font-weight="500" fill="#2563EB">{insight}</text>
  <text x="12" y="256" font-size="8" fill="#9CA3AF">{foundation}</text>
</g>'''

# Generate 4 cards at different x positions
cards = [
    card(48, 96, '01', 'Content Analysis', 'What to show', ...),
    card(336, 96, '02', 'Visual Encoding', 'How to encode it', ...),
    card(624, 96, '03', 'Graphic Design', 'How it looks', ...),
    card(912, 96, '04', 'SVG Render', 'Make it real', ...),
]
```
