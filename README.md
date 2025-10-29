# Gridfinity Label Maker

A simple browser-based web app to generate SVG label files for laser cutting Gridfinity bins.

## Features

- Generate three types of labels: single, dual, and triple width
- Adjustable text content for each section
- Optional divider lines (for dual width labels)
- Live SVG preview
- Export ready-to-cut SVG files for LightBurn

## Label Specifications

- **Height**: 9 mm (fixed for all types)
- **Widths**:
  - Single: 39.67 mm (119 ÷ 3)
  - Dual: 79.33 mm (119 ÷ 3 × 2)
  - Triple: 119 mm
- **Divider thickness**: 1.2 mm

## Usage

1. Open `index.html` in any modern web browser
2. Select your desired label type (single/dual/triple)
3. For dual width labels, optionally toggle the divider line
4. Enter text content for each section
5. Adjust font size if needed (1-8mm)
6. Preview the label in real-time
7. Click "Export SVG" to download the file

## SVG Layer Organization

The exported SVG files use color-coded layers for laser cutting:

- **Red (#FF0000)** - Cut layer: outline/perimeter
- **Blue (#0000FF)** - Engrave layer: divider lines and text

These colors are standard conventions recognized by LightBurn and most laser cutting software.

## Opening in LightBurn

1. Launch LightBurn
2. Import the exported SVG file
3. The layers should automatically be assigned based on colors:
   - Red lines → Cut layer
   - Blue elements → Engrave layer
4. Adjust power/speed settings for your specific laser
5. Send to your laser cutter

## Technical Details

- Pure HTML/CSS/JavaScript - no dependencies or build process required
- SVG dimensions are in millimeters for precision
- Responsive design works on desktop and mobile browsers
- All calculations are done client-side in the browser

## Browser Compatibility

Works with any modern browser supporting:
- HTML5
- CSS Grid
- SVG 1.1
- ES6 JavaScript

Tested on Chrome, Firefox, Safari, and Edge.