# Color Comparison Tool

A single-file browser utility for visually matching a set of hex color values against the colors in an image. No build step, no server, no dependencies — open `index.html` directly in any modern browser.

---

## Use Case

You have an image and a specific palette of hex colors. You want to visually determine which parts of the image best correspond to which palette colors — without guessing.

---

## Getting Started

1. Open `index.html` in Chrome, Firefox, or Safari.
2. Paste your hex colors into the input and click **Apply**.
3. Load an image (drag-and-drop, file browser, or URL).
4. Drag swatches over the image to compare colors in real time.
5. Press **Space** to pin a match.

---

## Features

### Hex Color Input
- Paste colors one per line, comma-separated, or space-separated.
- Accepts formats: `#FFFFFF`, `FFFFFF`, `#FFF`, `FFF`.
- Click **Apply** to generate the swatch grid. **Clear** removes all swatches.

### Swatch Grid
- Displays a draggable grid of your palette colors.
- Hover a swatch to see its hex value.
- Use the **Swatch Size** slider to resize swatches between 4px and 50px.

### Image Viewer
- **Drag and drop** an image file onto the canvas.
- **Browse** for a local file using the file picker.
- **Paste a URL** into the input field and click Load.
- **Zoom:** scroll wheel zooms in and out, centered on the cursor.
- **Pan:** click and drag to move the image.
- **Fit:** double-click the canvas or click the **Fit** button to reset the view.

### Swatch Dragging & Color Comparison
While dragging a swatch over the image, a crosshair ghost appears centered on the cursor showing two concentric borders:

| Border | Color |
|--------|-------|
| Inner  | Your swatch (palette) color |
| Outer  | The exact image pixel color under the cursor |

Use the **Cursor Borders** sliders (1–20px each) to adjust the thickness of each ring independently.

The ghost also displays both hex values as labels below the cursor for easy reading.

### Pinning a Match
While dragging a swatch over the image, press **Space** to place a pin:

- A numbered, colored dot is placed on the image at the cursor position.
- The dot color matches your swatch color.
- Hover the pin to see a tooltip showing both the swatch hex and the image pixel hex.
- Pins reposition correctly as you zoom and pan.

### Pinned Pairs List
Every pinned match is recorded in the **Pinned Pairs** list in the sidebar:

- Shows the pin number, swatch color swatch + hex, and image pixel color swatch + hex.
- Click **✕** on any row to remove that pin and its marker from the image.
- Click **Clear** to remove all pins at once.

### Save Palette
Click **Save Palette** in the bottom bar to export your hex colors as a PNG swatch sheet (`palette.png`). Each swatch is labeled with its hex value.

### Reset
Click **Reset** to clear the image, all swatches, and all pins, returning to the initial state.

---

## Keyboard Shortcuts

| Key       | Action                              |
|-----------|-------------------------------------|
| `Space`   | Place a pin while dragging a swatch |

---

## Browser Notes

- **Local files** (drag-and-drop or file picker) always work.
- **URL loading** requires the image server to send CORS headers (`Access-Control-Allow-Origin`). If a URL fails to load, save the image locally and use the file picker instead.
- Tested in Chrome, Firefox, and Safari (latest two major versions), desktop only.

---

## File Structure

```
color-comparison-tool/
├── index.html       # The entire application — open this in a browser
├── PRD_TEMPLATE.md  # Product requirements document
└── README.md        # This file
```
