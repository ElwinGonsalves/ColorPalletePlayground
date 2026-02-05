# Color Palette Playground

A beginner-friendly web app for creating, exploring, and testing color palettes. Built with pure HTML, CSS, and JavaScript—no frameworks or build tools.

![Color Palette Playground](https://img.shields.io/badge/HTML-CSS-JavaScript-orange)

## Features

- **5 Color Swatches** — Display palette colors in a responsive flexbox row
- **Randomize Palette** — Generate new random HEX colors for unlocked swatches
- **Lock/Unlock** — Lock individual colors so they stay fixed when randomizing
- **Copy to Clipboard** — Click any swatch to copy its HEX code (shows "Copied!" toast)
- **Export Palette** — Export all HEX codes to a textarea, one per line
- **Light/Dark Theme** — Toggle between light and dark backgrounds
- **Sketch & Test** — Draw on a canvas using your palette colors to see how they work together

## Quick Start

1. Clone this repo or download `index.html`
2. Open `index.html` in any modern web browser
3. No server, build step, or installation required

## Tech Stack

- **HTML5** — Semantic structure, canvas element
- **CSS3** — Flexbox, animations, transitions, responsive design
- **Vanilla JavaScript** — No libraries or dependencies

## Project Structure

```
Cursor_GenAI_Lab2/
├── index.html    # Single-file app (HTML + CSS + JS)
└── README.md
```

## Usage

| Action | How |
|--------|-----|
| Copy HEX code | Click a color swatch |
| Lock a color | Click the 🔒/🔓 icon on a swatch |
| Randomize | Click "Randomize Palette" (unlocked swatches only) |
| Export codes | Click "Export Palette" |
| Switch theme | Click "Dark Theme" or "Light Theme" |
| Draw on canvas | Pick a color, then click and drag on the canvas |
| Clear canvas | Click "Clear Canvas" |

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge) with JavaScript enabled.

## License

MIT
