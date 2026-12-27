# whitebord-repo
An OpenBoard-inspired, infinite-scrolling interactive whiteboard built with HTML, CSS, JavaScript, and Tailwind CSS. Features multi-page support, canvas rotation with accurate drawing mapping, highlighter, shapes, text overlay, undo/redo, and PNG export

# 🎨 OpenBoard-Style Infinite Whiteboard

A lightweight, browser-based interactive teaching whiteboard inspired by OpenBoard, built using pure **HTML5 Canvas**, **Tailwind CSS**, and **Vanilla JavaScript**. No backend or complex setup required—just open `index.html` in any modern browser and start drawing!

## ✨ Features

- **OpenBoard-Inspired UI:** Clean top toolbar for colors, thickness presets, grid toggle, undo/redo, and page navigation, paired with a floating bottom dock for drawing tools.
- **Infinite Vertical Canvas:** The board automatically expands downward (`+600px`) whenever you draw near the bottom edge, plus a manual **`+ Space`** button.
- **Multi-Page Support:** Create, switch between, and manage multiple whiteboard pages effortlessly (`Prev`, `Next`, `+ Page`).
- **Smart Canvas Rotation:** Rotate the board in `15°` steps (`↺` / `↻` or reset to `0°`) with accurate pointer-coordinate mapping so drawing stays aligned even while rotated.
- **Independent Drawing Tools:**
  - **Pen (`P`)** – Smooth freehand drawing
  - **Highlighter (`H`)** – Translucent highlighting with multiply blend mode
  - **Eraser (`E`)** – Precision erasing
  - **Shapes** – Straight Line and Circle with live preview
  - **Text (`T`)** – Inline text overlay anywhere on the canvas
  - *Each tool remembers its own brush size.*
- **Grid Background:** Toggle a clean graph/grid overlay for diagrams and math work.
- **Undo / Redo:** Per-page history stack (`Ctrl+Z` / `Ctrl+Y`).
- **Export as PNG:** Download the current page with a solid white background in one click.
- **Mobile & Touch Friendly:** Supports both mouse and touch input.

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `P` | Select Pen |
| `H` | Select Highlighter |
| `E` | Select Eraser |
| `T` | Select Text Tool |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |

## 🚀 How to Run

1. Download or clone this repository:
   ```bash
   git clone [https://github.com/your-username/openboard-whiteboard.git](https://github.com/your-username/openboard-whiteboard.git)
