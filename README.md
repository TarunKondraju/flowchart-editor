# Flowchart Editor

A single-file, browser-based editor for drawing research workflow charts. It needs no server, no account and no installation: open `index.html` in Chrome or Edge and start drawing. Your chart is kept in the browser, and nothing is uploaded.

I built it to draw the analysis workflow of a research paper, with a result picture inside every box and a method number on each one. It works for any flowchart in which boxes hold pictures or text.

![A small example chart with its legend](screenshot.jpg)

## What it does

- **Boxes, pictures and group frames.** Drop in pictures (drag files onto the canvas or load a whole folder), add text boxes and frames, and resize them from any side or corner.
- **Arrows.** Drag from a blue dot to another box. Straight, elbow, curved or free-path routing (drag every corner, add or delete corners), rounded corners, any colour, thickness and dash, and PowerPoint-style arrow heads at either end (arrow, open, stealth, diamond, oval). Arrows can also start or end at a whole group.
- **Many selections.** Box, free-hand loop, Shift-click, select all arrows, only the arrows leaving or entering a box, or all arrows of the same colour, dash, routing or thickness.
- **Group and ungroup** (Ctrl+G, Ctrl+Shift+G), bring to front and send to back, copy, cut, paste and duplicate.
- **Alignment.** Align edges and centres, equal gaps, exact gaps, rows, columns and grids, and alignment guides that snap while you move a box.
- **Shapes.** Rounded box, ellipse, diamond, hexagon, triangle, polygons you draw by clicking, transparent fill and no border.
- **Legend.** One click builds a legend from the colours of the frames, boxes and arrows in your chart.
- **Right-click menu** with all of the above, and a gridlines background that can be switched off.
- **Export** to PNG and SVG, and save or load the whole layout as a JSON file.

## Use it

1. Download `index.html` (or clone this repository).
2. Open it in Chrome or Edge.
3. Press **File > Load a small example** to see a working chart, or **New blank chart** to start.

The editor works offline. Press Ctrl+Z to undo.

## Licence

MIT. See `LICENSE`.
