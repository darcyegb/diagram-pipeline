# Illustrator ExtendScript API Reference

Complete reference for diagram-relevant ExtendScript APIs.

## Table of Contents

1. Execution Methods (CRITICAL — read first)
2. Documents and Artboards
3. Coordinate System
4. Colors
5. Shapes (Path Items)
6. Text Frames
7. Grouping
8. Layers
9. Transform and Position
10. Export and Save
11. Reading Document Structure
12. Utility Patterns
13. Known Errors and Fixes

---

## 1. Execution Methods

### Preferred: JSX File Execution

Write the complete script to a `.jsx` file, then execute via AppleScript. This avoids ALL string escaping issues and timeout problems.

**Step 1 — Write JSX file** (use the Write tool):
```javascript
// <session>/my_diagram.jsx
var doc = app.documents.add(DocumentColorSpace.RGB, 900, 400);
// ... full script ...
var opts = new ExportOptionsPNG24();
opts.antiAliasing = true; opts.transparency = false;
opts.artBoardClipping = true; opts.horizontalScale = 200; opts.verticalScale = 200;
doc.exportFile(new File('~/Desktop/my_diagram.png'), ExportType.PNG24, opts);
'OK';
```

**Step 2 — Copy to Mac Desktop** (JSX file must be on the Mac filesystem):
```bash
cp <session>/my_diagram.jsx <session>/mnt/<user>/Desktop/my_diagram.jsx
```

**Step 3 — Execute via osascript**:
```applescript
tell application "Adobe Illustrator" to activate
delay 1
tell application "Adobe Illustrator"
    set jsxPath to POSIX file "/Users/<user>/Desktop/my_diagram.jsx"
    do javascript file (jsxPath as text)
end tell
```

**Why this pattern works:**
- `activate` + `delay 1` prevents the script from stalling/timing out when Illustrator isn't the frontmost application. Without it, the user has to manually click Illustrator to unblock execution.
- The `set jsxPath to POSIX file "..." / (jsxPath as text)` pattern is the one that works. Other patterns like `(POSIX file "..." as alias)` throw `-1700` type coercion errors.

**Step 4 — View the export**:
Read `<session>/mnt/<user>/Desktop/my_diagram.png` with the Read tool.

**Why this works better than inline:**
- No AppleScript string escaping needed (no `\"`, no `\\n` issues)
- Unicode characters work directly in JSX files (`\u2014`, `\u00D7`, etc.)
- No 30-second osascript timeout for long scripts
- Full script is visible and editable as a file

### Fallback: Inline AppleScript (for short operations only)

For quick reads or single operations (< 10 lines):
```applescript
tell application "Adobe Illustrator"
    do javascript "var doc = app.activeDocument; doc.textFrames.length;"
end tell
```
Escape double quotes with `\"`. Use `\\n` for newlines inside JSX strings. Avoid Unicode — use ASCII alternatives.

### Before Execution: Close Stale Documents

Always close any leftover documents before creating a new diagram. **Prefer the inline JS approach** — it cleans up more reliably than AppleScript close:
```applescript
tell application "Adobe Illustrator"
    do javascript "while(app.documents.length>0){app.documents[0].close(SaveOptions.DONOTSAVECHANGES);}"
end tell
```
Wait 2-3 seconds after closing before executing a new script (`sleep 2` in bash).

Fallback (AppleScript close, if the above fails):
```applescript
tell application "Adobe Illustrator"
    repeat while (count of documents) > 0
        close document 1 saving no
    end repeat
end tell
```

---

## 1b. Working with Existing AI Files

### Step 1 — Open the file

Use AppleScript with the HFS path format (more reliable than POSIX for `open`):
```applescript
tell application "Adobe Illustrator" to activate
delay 2
tell application "Adobe Illustrator"
    open file "Macintosh HD:Users:<user>:Documents:Power:Graphics:MyDiagram.ai"
end tell
```
Wait 3-5 seconds after opening, then verify:
```applescript
tell application "Adobe Illustrator"
    do javascript "app.documents.length;"
end tell
```
If `0`, the file didn't load. Check the path.

### Step 2 — Discover the actual file path

The workspace mount point varies between sessions. To find where files actually live on the Mac:
```applescript
tell application "Adobe Illustrator"
    do javascript "app.activeDocument.fullName.fsName;"
end tell
```
This returns the real Mac filesystem path. Use this to construct correct paths for `do shell script "cp ..."` operations.

### Step 3 — Read the document structure

Write a JSX file that dumps all text frames and path items to a text file, then read it:
```javascript
var doc = app.activeDocument;
var info = 'Size: ' + Math.round(doc.width) + 'x' + Math.round(doc.height) + '\n\n';

info += '=== TEXT FRAMES ===\n';
for (var i = 0; i < doc.textFrames.length; i++) {
    var tf = doc.textFrames[i];
    var content = tf.contents.substring(0, 100).replace(/\n/g, '|');
    var sz = 0;
    try { sz = Math.round(tf.textRange.characterAttributes.size); } catch(e) {}
    info += 'TF[' + i + ']: "' + content + '"\n';
    info += '  pos=(' + Math.round(tf.left) + ',' + Math.round(tf.top)
         + ') w=' + Math.round(tf.width) + ' size=' + sz + '\n';
}

info += '\n=== PATH ITEMS ===\n';
for (var i = 0; i < doc.pathItems.length; i++) {
    var p = doc.pathItems[i];
    var b = p.geometricBounds;
    var fillStr = 'none';
    if (p.filled) {
        try {
            var fc = p.fillColor;
            if (fc.typename === 'RGBColor')
                fillStr = 'rgb(' + Math.round(fc.red) + ',' + Math.round(fc.green) + ',' + Math.round(fc.blue) + ')';
        } catch(e) {}
    }
    info += 'P[' + i + ']: ' + Math.round(b[2]-b[0]) + 'x' + Math.round(b[1]-b[3])
         + ' at (' + Math.round(b[0]) + ',' + Math.round(b[1]) + ')'
         + ' fill=' + fillStr + '\n';
}

var f = new File('~/Desktop/doc_structure.txt');
f.open('w');
f.write(info);
f.close();
'OK';
```

### Step 4 — Copy to Mac Desktop via osascript

When the VM-to-Mac mount path is unclear, use `do shell script` via osascript instead of `cp` from the VM:
```applescript
do shell script "cp '<session>/my_script.jsx' '/Users/<user>/Desktop/my_script.jsx'"
```
This always works because it runs on the Mac filesystem directly, bypassing any mount point ambiguity.

---

## 2. Documents and Artboards

```javascript
// Create new document (RGB, 1200×800pt)
var doc = app.documents.add(DocumentColorSpace.RGB, 1200, 800);

// Access active document
var doc = app.activeDocument;

// Close without saving
doc.close(SaveOptions.DONOTSAVECHANGES);

// Artboard properties
doc.artboards[0].name = 'Diagram';
doc.artboards[0].artboardRect; // [left, top, right, bottom]

// Add artboard
doc.artboards.add([0, 800, 1200, 0]); // [left, top, right, bottom]
```

## 3. Coordinate System

- Origin: bottom-left of artboard
- X: increases rightward
- Y: increases upward
- All units in points (72pt = 1 inch)
- `rectangle(top, left, width, height)`: `top` is Y of the top edge

For an 800pt-tall artboard:
- Top of artboard = Y 800
- Bottom = Y 0
- To place a box at visual row 1 (near top): top ≈ 750

## 4. Colors

```javascript
// RGB color helper
function rgb(r, g, b) {
    var c = new RGBColor();
    c.red = r; c.green = g; c.blue = b;
    return c;
}

// Apply to shape
shape.filled = true;
shape.fillColor = rgb(59, 130, 246);
shape.stroked = true;
shape.strokeColor = rgb(29, 78, 216);
shape.strokeWidth = 1.5;

// No fill/stroke
shape.filled = false;
shape.stroked = false;

// CMYK
var c = new CMYKColor();
c.cyan = 50; c.magenta = 0; c.yellow = 100; c.black = 0;

// Grayscale
var g = new GrayColor();
g.gray = 50; // 0=black, 100=white

// Stroke properties
shape.strokeCap = StrokeCap.ROUNDENDCAP;
shape.strokeJoin = StrokeJoin.ROUNDENDJOIN;
shape.strokeDashes = [6, 3]; // dashed line pattern
```

## 5. Shapes (Path Items)

```javascript
// Rectangle
var rect = doc.pathItems.rectangle(top, left, width, height);

// Rounded rectangle
var rr = doc.pathItems.roundedRectangle(top, left, width, height, cornerRadiusX, cornerRadiusY);

// Ellipse / circle
var ellipse = doc.pathItems.ellipse(top, left, width, height);

// Polygon
var poly = doc.pathItems.polygon(centerX, centerY, radius, numSides);

// Star
var star = doc.pathItems.star(centerX, centerY, outerRadius, innerRadius, numPoints);

// Custom path (line, polyline)
var path = doc.pathItems.add();
path.setEntirePath([[x1, y1], [x2, y2], [x3, y3]]);
path.closed = false; // open path (line)
path.closed = true;  // closed path (polygon)

// Diamond (rotated square) via custom path
function drawDiamond(doc, cx, cy, w, h) {
    var d = doc.pathItems.add();
    d.setEntirePath([
        [cx, cy + h/2],
        [cx + w/2, cy],
        [cx, cy - h/2],
        [cx - w/2, cy]
    ]);
    d.closed = true;
    return d;
}

// Hexagon via custom path
function drawHexagon(doc, cx, cy, r) {
    var pts = [];
    for (var i = 0; i < 6; i++) {
        var angle = (i * 60 - 90) * Math.PI / 180;
        pts.push([cx + r * Math.cos(angle), cy + r * Math.sin(angle)]);
    }
    var hex = doc.pathItems.add();
    hex.setEntirePath(pts);
    hex.closed = true;
    return hex;
}
```

## 6. Text Frames

```javascript
// Create point text
var tf = doc.textFrames.add();
tf.contents = 'Hello';
tf.left = 100;
tf.top = 500;

// Character styling
var ca = tf.textRange.characterAttributes;
ca.size = 14;
ca.fillColor = rgb(255, 255, 255);
ca.tracking = 0;
ca.baselineShift = 0;

// Set font by name
ca.textFont = app.textFonts.getByName('HelveticaNeue-Medium');
// Common font names:
//   HelveticaNeue, HelveticaNeue-Bold, HelveticaNeue-Medium, HelveticaNeue-Light
//   HelveticaNeue-LightItalic, HelveticaNeue-MediumItalic
//   ArialMT, Arial-BoldMT
//   Myriad-Roman, MyriadPro-Regular, MyriadPro-Bold

// Paragraph styling
var pa = tf.paragraphs[0].paragraphAttributes;
pa.justification = Justification.CENTER;

// Center text inside a box
function centerTextInBox(tf, boxLeft, boxTop, boxWidth, boxHeight) {
    tf.left = boxLeft + (boxWidth - tf.width) / 2;
    tf.top = boxTop - boxHeight/2 + tf.height/3;
}

// Area text (wrapping inside a shape)
var rect = doc.pathItems.rectangle(top, left, width, height);
var areaText = doc.textFrames.areaText(rect);
areaText.contents = 'This text wraps inside the rectangle';

// Style individual characters/words
tf.characters[0].characterAttributes.size = 20;
tf.words[0].characterAttributes.fillColor = rgb(255, 0, 0);
```

## 7. Grouping

```javascript
var group = doc.groupItems.add();
item1.move(group, ElementPlacement.PLACEATEND);
item2.move(group, ElementPlacement.PLACEATEND);
item3.move(group, ElementPlacement.PLACEATEND);

group.pageItems.length;
group.pageItems[0];
group.pathItems;
group.textFrames;

group.name = 'NodeGroup';
group.opacity = 100;
group.left; group.top; group.width; group.height;
group.translate(deltaX, deltaY);
```

## 8. Layers

```javascript
var layer = doc.layers.add();
layer.name = 'Connectors';
item.move(layer, ElementPlacement.PLACEATEND);
layer.zOrder(ZOrderMethod.BRINGTOFRONT);
layer.zOrder(ZOrderMethod.SENDTOBACK);
layer.locked = true;
layer.visible = false;
```

## 9. Transform and Position

```javascript
item.left = 100;
item.top = 500;
item.position = [100, 500];
item.width = 200;
item.height = 60;
item.geometricBounds; // [left, top, right, bottom] — excludes stroke
item.visibleBounds;   // includes stroke width
var cx = item.left + item.width / 2;
var cy = item.top - item.height / 2;
item.translate(deltaX, deltaY);
item.rotate(45); // degrees, counterclockwise
item.resize(150, 150); // percent width, percent height
item.zOrder(ZOrderMethod.BRINGTOFRONT);
item.zOrder(ZOrderMethod.SENDTOBACK);
```

## 10. Export and Save

```javascript
// Export PNG (2× resolution)
var opts = new ExportOptionsPNG24();
opts.antiAliasing = true;
opts.transparency = false;
opts.artBoardClipping = true;
opts.horizontalScale = 200;
opts.verticalScale = 200;
doc.exportFile(new File('/path/to/output.png'), ExportType.PNG24, opts);

// Export SVG
var svgOpts = new ExportOptionsSVG();
svgOpts.embedAllFonts = true;
svgOpts.embedRasterImages = true;
svgOpts.fontType = SVGFontType.OUTLINEFONT;
doc.exportFile(new File('/path/to/output.svg'), ExportType.SVG, svgOpts);

// Save as .ai
doc.saveAs(new File('/path/to/output.ai'));

// Save as PDF
var pdfOpts = new PDFSaveOptions();
pdfOpts.compatibility = PDFCompatibility.ACROBAT5;
pdfOpts.preserveEditing = true;
doc.saveAs(new File('/path/to/output.pdf'), pdfOpts);
```

## 11. Reading Document Structure

```javascript
var doc = app.activeDocument;
var info = 'Document: ' + doc.name + '\\n';
info += 'Size: ' + doc.width + ' x ' + doc.height + '\\n';
info += 'Layers: ' + doc.layers.length + '\\n';
info += 'Path items: ' + doc.pathItems.length + '\\n';
info += 'Text frames: ' + doc.textFrames.length + '\\n';
info += 'Groups: ' + doc.groupItems.length + '\\n';

for (var i = 0; i < doc.textFrames.length; i++) {
    var tf = doc.textFrames[i];
    info += 'Text[' + i + ']: \"' + tf.contents + '\" at (' +
            Math.round(tf.left) + ', ' + Math.round(tf.top) +
            ') size=' + Math.round(tf.textRange.characterAttributes.size) + '\\n';
}

for (var i = 0; i < doc.pathItems.length; i++) {
    var p = doc.pathItems[i];
    var b = p.geometricBounds;
    info += 'Path[' + i + ']: ' + Math.round(b[2]-b[0]) + 'x' +
            Math.round(b[1]-b[3]) + ' at (' + Math.round(b[0]) + ',' +
            Math.round(b[1]) + ') closed=' + p.closed + ' filled=' + p.filled + '\\n';
}

info;
```

## 12. Utility Patterns

### Labeled box (node)
```javascript
function drawNode(doc, x, y, w, h, fill, stroke, label, textColor, fontSize) {
    var rect = doc.pathItems.roundedRectangle(y + h, x, w, h, 6, 6);
    rect.fillColor = fill;
    rect.stroked = true;
    rect.strokeWidth = 1.5;
    rect.strokeColor = stroke;

    var tf = doc.textFrames.add();
    tf.contents = label;
    tf.textRange.characterAttributes.size = fontSize || 13;
    tf.textRange.characterAttributes.fillColor = textColor;
    try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue-Medium'); } catch(e) {}
    tf.left = x + (w - tf.width) / 2;
    tf.top = y + h/2 + tf.height/3;

    return { rect: rect, text: tf };
}
```

### Arrow connector
```javascript
function drawArrow(doc, x1, y1, x2, y2, color, weight) {
    var line = doc.pathItems.add();
    line.setEntirePath([[x1, y1], [x2, y2]]);
    line.closed = false;
    line.stroked = true;
    line.filled = false;
    line.strokeWidth = weight || 1.5;
    line.strokeColor = color;

    var a = Math.atan2(y2 - y1, x2 - x1);
    var sz = (weight || 1.5) * 3;
    var head = doc.pathItems.add();
    head.setEntirePath([
        [x2, y2],
        [x2 - sz * Math.cos(a - Math.PI/5.5), y2 - sz * Math.sin(a - Math.PI/5.5)],
        [x2 - sz * Math.cos(a + Math.PI/5.5), y2 - sz * Math.sin(a + Math.PI/5.5)]
    ]);
    head.closed = true;
    head.fillColor = color;
    head.stroked = false;

    return { line: line, head: head };
}
```

### Orthogonal (elbow) connector
```javascript
function drawElbow(doc, x1, y1, x2, y2, color, weight) {
    var midY = (y1 + y2) / 2;
    var path = doc.pathItems.add();
    path.setEntirePath([[x1, y1], [x1, midY], [x2, midY], [x2, y2]]);
    path.closed = false;
    path.stroked = true;
    path.filled = false;
    path.strokeWidth = weight || 1.5;
    path.strokeColor = color;
    return path;
}
```

### Background region (grouping box)
```javascript
function drawRegion(doc, x, y, w, h, label) {
    var bg = doc.pathItems.roundedRectangle(y + h, x, w, h, 4, 4);
    bg.fillColor = rgb(243, 244, 246);
    bg.stroked = true;
    bg.strokeWidth = 0.5;
    bg.strokeColor = rgb(209, 213, 219);
    bg.zOrder(ZOrderMethod.SENDTOBACK);

    if (label) {
        var tf = doc.textFrames.add();
        tf.contents = label;
        tf.textRange.characterAttributes.size = 10;
        tf.textRange.characterAttributes.fillColor = rgb(107, 114, 128);
        try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue'); } catch(e) {}
        tf.left = x + 8;
        tf.top = y + h - 6;
    }

    return bg;
}
```

### Title
```javascript
function addTitle(doc, text, x, y) {
    var tf = doc.textFrames.add();
    tf.contents = text;
    tf.textRange.characterAttributes.size = 24;
    tf.textRange.characterAttributes.fillColor = rgb(31, 41, 55);
    try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue-Bold'); } catch(e) {}
    tf.left = x;
    tf.top = y;
    return tf;
}
```

### Auto-size artboard to content
```javascript
var minX = Infinity, minY = Infinity, maxX = -Infinity, maxY = -Infinity;
for (var i = 0; i < doc.pageItems.length; i++) {
    var b = doc.pageItems[i].visibleBounds;
    if (b[0] < minX) minX = b[0];
    if (b[1] > maxY) maxY = b[1];
    if (b[2] > maxX) maxX = b[2];
    if (b[3] < minY) minY = b[3];
}
var pad = 30;
doc.artboards[0].artboardRect = [minX - pad, maxY + pad, maxX + pad, minY - pad];
```

## 13. Known Errors and Fixes

### MRAP Error (Error 1200, code 1346458189)

Illustrator internal error when setting `characterAttributes` on text frames. Common triggers:
- Too many open documents from previous failed scripts
- Modifying `characterAttributes` on *existing* text frames after creating many pathItems
- Document state corruption from partial script execution

**Prevention:** Close stale documents before each script run (see Section 1). Create elements in visual layer order — backgrounds first, then arrows, then text last.

**Important z-order note:** Creating ALL text frames BEFORE pathItems can prevent MRAP but causes text to render BEHIND card backgrounds. In practice, creating shapes first then text works without triggering MRAP, as long as stale documents are closed beforehand.

**Recovery (escalating steps):**

**Step 1 — Inline JS close:**
```applescript
tell application "Adobe Illustrator"
    do javascript "while(app.documents.length>0){app.documents[0].close(SaveOptions.DONOTSAVECHANGES);}"
end tell
```
Wait 2-3 seconds, then retry.

**Step 2 — Force-kill and restart:**
```applescript
do shell script "killall 'Adobe Illustrator'"
```
Wait 10-15 seconds, then relaunch:
```applescript
tell application "Adobe Illustrator"
    activate
end tell
```
Wait 5-10 seconds before running the JSX script.

### osascript Timeout (30 seconds)

Two causes:
1. **Illustrator not frontmost**: `do javascript file` stalls. **Fix:** Add `activate` + `delay 1`.
2. **Script too long for inline**: **Fix:** Use JSX file execution pattern.

### Unicode Arrows in Text Frames

`\u2192` (→) renders as a box in Illustrator. Font coverage issue with Helvetica Neue.

**Workaround:** Use text alternatives. Characters that DO work: `\u2018` `\u2019` (smart quotes), `\u2014` (em dash), `\u00B7` (middle dot), `\u201C` `\u201D` (double smart quotes).

### Unicode in AppleScript Strings

Characters like `\u2014` inside `do javascript "..."` cause syntax errors. **Fix:** Use JSX file execution.

### Stray Elements from Failed Scripts

Leftover elements corrupt artboard sizing. **Fix:** Close all documents, wait, create fresh document.
