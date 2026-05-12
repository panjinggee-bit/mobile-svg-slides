# Mobile SVG Slides

Generate self-contained mobile HTML slides with Virgil handwritten font and clean SVG diagrams. A [Claude Code](https://claude.ai/code) skill for creating 小红书/自媒体 carousel slides.

## Features

- **Mobile-First Phone Frame** — 430px max-width with phone-shaped preview on desktop
- **Horizontal Carousel** — Swipe and keyboard navigation with dot indicators
- **Two Visual Styles** — Excalidraw (hand-drawn) and Playful Geometric (bold & colorful)
- **SVG Diagrams** — Rounded cards, dashed connections, emoji markers, brand pills
- **Virgil Font** — Hand-drawn English + cursive Chinese fallback (行楷)
- **Self-Contained** — Single HTML file, no build tools required

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/mobile-svg-slides
cp SKILL.md ~/.claude/skills/mobile-svg-slides/
```

## Usage

In Claude Code, invoke the skill:

```
/mobile-svg-slides <your topic>
```

Claude will:
1. Ask you to choose a visual style (Excalidraw or Playful Geometric)
2. Extract key concepts from your topic
3. Design a 5-page slide outline
4. Generate a single HTML file with all CSS, JS, and SVG inline
5. Open the preview in your browser

## Slide Structure

| Page | Content | Purpose |
|------|---------|---------|
| 1 (Cover) | Title + subtitle + insight | Hook the viewer |
| 2 | Problem statement | Create tension |
| 3 | Bridge / Concept | Connect problem to solution |
| 4 | Core mechanism | Deliver the value |
| 5 | Summary | Wrap up with key takeaway |

## Style Comparison

| | Excalidraw | Playful Geometric |
|--|--|--|
| Look | Hand-drawn, soft pastels | Bold borders, bright colors |
| Borders | Colored strokes, rx=12-14 | Black 2px borders, rx=20 |
| Arrows | Dashed, slate gray | Solid black |
| Background | White | Light pink (#FFF5F5) |
| Best for | Tech, business, professional | Education, fun, casual |

## Output

- Single `.html` file (under 25KB)
- All CSS and JS inline
- Only external dependency: Virgil/Assistant fonts from CDN

## License

MIT
