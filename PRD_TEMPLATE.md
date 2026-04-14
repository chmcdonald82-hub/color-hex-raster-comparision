# Product Requirements Document — [Tool Name]

**Version:** 1.0  
**Date:** YYYY-MM-DD  
**Status:** Draft | Review | Approved

---

## 1. Overview

### Purpose
Use a list of hex color values to create moveable color swatches which can be compared to a image asset.

### Problem Statement
I have a image with various colors.  I also have a specific set of hex colors available, I want to be able to visually determine what parts of the image best match with these available hex color values.

### Success Criteria
- [ ] Hex color swatches are draggable
- [ ] When dragging color swatches over the image, the closest hex value of the image pixel under the cursor is displayed next to the color swatch as it is dragged across the image.
- [ ] TBD - allow for saving the images hex color value in relation to the swatch being dragged

---

## 2. Users

**Primary user:** [designer, artists, digital graphics]  
**Technical level:** [comfortable with browsers]  
**Context of use:** [repeated daily workflow]

---

## 3. Core Features

### Must Have (MVP)
| # | Feature | Description |
|---|---------|-------------|
| 1 | hex value text input
| 2 | image asset viewer
| 3 | draggable hex value swatches
| 4 | images closest hex color will display as a outline/border around the swatch, 2 px wide.

### Nice to Have (Post-MVP)
| # | Feature | Description |
|---|---------|-------------|
| 1 | hex value swatches can be resized, ie 10px square or 30 px square, with a slider, 4px - 50px

### Out of Scope
- [Explicitly list things that will NOT be built]
- [This prevents scope creep]

---

## 4. Functional Requirements

### Input
- a list of hex color values, ie, #FFFFFF, or FFFFFF
- an image asset, via url or file browser

### Processing / Logic
- will need to determine the image assets closest hex color value for a specific pixel

### Output
- A list of the provided hex values, optionally hex values from the image asset that most closely compare, as determined by the user.
- export of a swatch pallet of the Hex colors.


---

## 5. UI / UX Requirements

### Layout
- Single page
- Hex color value input, Image asset view box, rid of hex color swatches.
- command buttons, Reset, Save swatch pallete

### Interactions
- 

### Constraints
- Must work in: Chrome, Firefox, Safari (latest 2 versions)
- Must work on: desktop only | desktop + mobile
- Accessibility: [e.g., keyboard navigable, color contrast AA]

---

## 6. Technical Requirements

| Requirement | Detail |
|-------------|--------|
| Delivery | Single `.html` file / folder of static files |
| Dependencies | None (vanilla) / [list libs + CDN links] |
| Data storage | None / `localStorage` / `sessionStorage` |
| Browser APIs used | [e.g., Clipboard API, File API, Canvas] |

---
