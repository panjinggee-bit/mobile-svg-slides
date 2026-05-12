---
name: mobile-svg-slides
description: Generate mobile-friendly HTML slides with Virgil handwritten font and SVG diagrams. Supports Excalidraw (hand-drawn) and Playful Geometric (colorful bold-border) styles. Use when creating 小红书/自媒体 carousel slides, mobile presentation decks, or any slide content for phone-sized screens.
---

# Mobile SVG Slides

Generate self-contained mobile HTML slides with Virgil handwritten font and clean SVG diagrams.

## Core Principles

1. **Mobile-First Phone Frame** — max-width 430px, margin 0 auto, body background `--sl-f` outside phone area. Desktop viewers see a phone-shaped frame
2. **Horizontal Carousel** — `translateX`-based track with bottom dot indicators. Left/right keyboard, horizontal swipe
3. **Virgil + cursive fallback** — `font-family: 'Virgil', cursive` handles both English (Virgil) and Chinese (system cursive = 行楷)
4. **SVG Diagrams** — Rounded cards (rx=12-14), dashed connection lines, emoji markers. No grid backgrounds. White mask rects for z-ordering
5. **Light Header** — Each content slide has a pastel-colored header band with bordered tag + dark title text
6. **SVG Fits Viewport** — All SVG content must fit within `100dvh`. Use `max-height` on `.dgm` container. Compress viewBox heights
7. **Excalidraw Palette** — Consistent stroke/fill pairs. Max 3 stroke colors per page
8. **Simplicity First** — SVG diagrams should be simple and readable. No text below 11px in SVG. If info doesn't fit, remove it or split the slide

## Style System

生成前让用户选择风格（未指定则默认 Excalidraw）。两种风格共享核心结构（轮播、JS、布局规则），只在视觉层不同。

| 风格 | 特点 | 适合场景 |
|------|------|----------|
| **Excalidraw** [EG] | 手绘感，柔和配色，虚线连接 | 技术/商业/专业主题 |
| **Playful Geometric** [PG] | 亮色撞色，粗黑边框，几何装饰 | 教育/轻松/儿童/趣味主题 |

选定风格后，使用对应章节的调色板、CSS 模板、SVG 图案。下文 Excalidraw 专属内容标注 `[EG]`，Playful Geometric 专属内容标注 `[PG]`，无标注则通用。

## Font Setup

```css
@font-face {
  font-family: 'Virgil';
  src: url('https://raw.githubusercontent.com/excalidraw/excalidraw/master/public/Virgil.woff2') format('woff2');
  font-display: swap;
}
@font-face {
  font-family: 'Assistant';
  src: url('https://raw.githubusercontent.com/excalidraw/excalidraw/master/public/Assistant-Regular.woff2') format('woff2');
  font-display: swap;
}
```

- **All text**: `--fh: 'Virgil', cursive` — Virgil renders English, `cursive` fallback renders Chinese as 行楷/手写体
- **Code only**: `--fm: 'Assistant', monospace`

**Why cursive?** Virgil.woff2 is only 61KB (Latin only). Chinese characters fall through to the `cursive` generic family, which macOS resolves to 华文行楷 — matching the hand-drawn feel. Using `sans-serif` or `PingFang SC` would make Chinese look like 黑体, breaking the aesthetic.

## Color System [EG]

### Excalidraw Palette

```css
:root {
  --bl: #1971c2; --bl-f: #d0ebff;   /* blue */
  --gr: #2f9e44; --gr-f: #c3fae8;   /* green */
  --or: #f08c00; --or-f: #fff3bf;   /* orange */
  --rd: #e03131; --rd-f: #ffe3e3;   /* red */
  --pu: #9c36b5; --pu-f: #f3d9fa;   /* purple */
  --sl: #868e96; --sl-f: #f1f3f5;   /* slate */
  --dk: #1b1b1f;                     /* ink */

  --bg: #ffffff; --text: #1b1b1f; --sub: #5c5f66;
  --fh: 'Virgil', cursive;
  --fm: 'Assistant', monospace;
  --ease: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**Rules:**
- Every stroke color has a matching `-f` fill variant — always used together: `fill="var(--bl-f)" stroke="var(--bl)"`
- Max 3 stroke colors per page
- Insight/callout boxes use `--or` (orange)
- Header background uses the fill variant (e.g., `--bl-f` for blue pages)

## Slide Structure

### Standard 5 Page Layout

| Page | Content | Color Class | Header Tag |
|------|---------|-------------|------------|
| 1 (Cover) | Title + subtitle + flow diagram + insight | cover (no header) | — |
| 2 | Problem statement | `bl` (blue) | "问题引出" |
| 3 | Bridge / Concept | `pu` (purple) | "市场格局" / "核心概念" |
| 4 | Core mechanism / Process | `gr` (green) | "技术拆解" / "核心机制" |
| 5 | Summary | `dk` (dark) | "总结" |

**Header 规则：**
- Tag 必须 2-4 字，不换行（CSS 已设 `white-space: nowrap`）
- Title 简洁专业，不用口语化类比（如"卖砖/卖房子/拎包入住"放在 insight 或 SVG 内容里，不放标题）
- Tag 和 Title 在同一行，避免 title 被挤到第二行

### HTML Architecture

```html
<div class="carousel">
  <div class="track" id="track">
    <section class="s [color-class]">
      <div class="hd">
        <span class="hd-tag">Tag</span>
        <span class="hd-title">Title</span>
      </div>
      <div class="bd">
        <div class="dgm">
          <svg viewBox="0 0 360 [HEIGHT]" style="font-family:var(--fh)">
            <!-- SVG content -->
          </svg>
        </div>
        <div class="i">
          <div class="il">Label</div>
          <div class="it">Insight text</div>
        </div>
      </div>
    </section>
    <!-- more sections... -->
  </div>
</div>
<div class="dots" id="dots"></div>
```

### Cover Slide

封面标题区按主题类型选择背景色 + 装饰圆 + 左对齐标题，整体嵌入 SVG 内（不使用 CSS `.ct`/`.cs` 类）。

```html
<section class="s cover">
  <div class="hd"></div>
  <div class="bd">
    <div class="dgm r">
      <svg viewBox="0 0 360 470" style="font-family:var(--fh)">
        <defs>
          <marker id="ac" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
            <polygon points="0 0,10 3.5,0 7" fill="var(--sl)"/>
          </marker>
        </defs>
        <rect width="100%" height="100%" fill="white"/>
        <!-- Cover title area: background + decorative circle -->
        <rect x="12" y="8" width="336" height="120" rx="18" fill="COVER_BG" stroke="transparent"/>
        <circle cx="48" cy="38" r="20" fill="CIRCLE_BG" opacity="0.7"/>
        <text x="80" y="62" fill="#1e1e1e" font-size="40" font-weight="600">Title</text>
        <text x="80" y="108" fill="#64748b" font-size="20">Subtitle 副标题</text>
        <!-- Below: flow diagram / content cards -->
        <!-- ... -->
        <!-- Bottom insight box -->
        <rect x="30" y="360" width="300" height="80" rx="10" fill="var(--or-f)" stroke="var(--or)" stroke-width="2"/>
        <text x="50" y="386" fill="var(--or)" font-size="14" font-weight="600">💡 核心洞察</text>
        <text x="50" y="410" fill="var(--text)" font-size="13">One-line insight</text>
      </svg>
    </div>
  </div>
</section>
```

**Cover 规则：**
- 背景色和装饰圆按主题类型选择（见下表）
- 背景矩形 rx=18，尺寸 x=12, y=8, w=336, h=120
- 装饰圆 r=20，opacity=0.7，位置左上角 (cx=48, cy=38)，只放一个正圆
- 标题左对齐（x=80），深色 `#1e1e1e`，font-size=40
- 副标题左对齐（x=80），灰色 `#64748b`，font-size=20

| 主题类型 | 背景色 | 装饰圆色 | 示例 |
|----------|--------|----------|------|
| 机制/技术 | `#fee2e2`（粉色） | `#fcc2d7` | Agent记忆系统、Compact机制 |
| 商业/市场 | `#fff3bf`（黄色） | `#ffd43b` | Memory商业化、行业分析 |
| 工具/实践 | `#c3fae8`（绿色） | `#63e6be` | Skill教程、工作流 |

## CSS Template [EG]

```css
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
html, body { height: 100%; overflow: hidden; }
body {
  font-family: var(--fh);
  background: var(--sl-f);
  max-width: 430px;
  margin: 0 auto;
  color: var(--text);
}

/* Carousel */
.carousel {
  width: 100%; height: 100vh; height: 100dvh;
  overflow: hidden; position: relative;
  background: var(--bg);
}
.track { display: flex; height: 100%; transition: transform 0.4s var(--ease); }

/* Slide */
.s {
  min-width: 100%; height: 100%;
  display: flex; flex-direction: column;
  background: var(--bg);
}

/* Bottom dots */
.dots {
  position: fixed; bottom: 16px; left: 0; right: 0;
  display: flex; justify-content: center; gap: 6px; z-index: 50;
}
.dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: #d0d5da; border: none; cursor: pointer; padding: 0;
  transition: all 0.3s;
}
.dot.on { background: var(--bl); transform: scale(1.3); }

/* Header — light fill background, bordered tag */
.hd {
  padding: clamp(8px, 2vh, 14px) clamp(14px, 4vw, 20px);
  display: flex; align-items: center; gap: 8px;
}
.hd-tag {
  font-size: clamp(0.65rem, 2.2vw, 0.75rem);
  padding: 3px 10px; border-radius: 16px;
  border: 1.5px solid; white-space: nowrap;
}
.hd-title {
  font-size: clamp(1.15rem, 5vw, 1.45rem);
  color: var(--text); line-height: 1.3; font-weight: 600;
}
.s.bl .hd { background: var(--bl-f); } .s.bl .hd-tag { border-color: var(--bl); color: var(--bl); }
.s.gr .hd { background: var(--gr-f); } .s.gr .hd-tag { border-color: var(--gr); color: var(--gr); }
.s.pu .hd { background: var(--pu-f); } .s.pu .hd-tag { border-color: var(--pu); color: var(--pu); }
.s.dk .hd { background: var(--sl-f); } .s.dk .hd-tag { border-color: var(--sl); color: var(--sl); }

/* Body */
.bd {
  flex: 1; display: flex; flex-direction: column; justify-content: center;
  padding: clamp(6px, 1.5vh, 12px) clamp(14px, 4vw, 20px);
  gap: clamp(8px, 1.5vh, 14px); background: #fff;
}

/* SVG container — constrained to viewport */
.dgm {
  width: 100%; border-radius: 10px; overflow: hidden;
  max-height: calc(100dvh - 140px);
}
.dgm svg {
  width: 100%; display: block;
  max-height: calc(100dvh - 140px);
  object-fit: contain;
}

/* Insight box */
.i { background: var(--or-f); border-radius: 10px; padding: 10px 14px; text-align: center; }
.i .il { font-size: clamp(0.7rem, 2.2vw, 0.8rem); color: var(--or); font-weight: 600; }
.i .it { font-size: clamp(0.9rem, 3.2vw, 1.05rem); color: var(--text); margin-top: 2px; line-height: 1.4; }

/* Cover — title area rendered inside SVG, not via CSS classes */
.s.cover .hd { display: none; }
.s.cover .bd { align-items: center; text-align: center; }

/* Reveal animation */
.r {
  opacity: 0; transform: translateY(12px);
  transition: opacity 0.5s var(--ease), transform 0.5s var(--ease);
}
.s.visible .r { opacity: 1; transform: translateY(0); }
.r:nth-child(1) { transition-delay: 0.04s; }
.r:nth-child(2) { transition-delay: 0.1s; }
.r:nth-child(3) { transition-delay: 0.18s; }
.r:nth-child(4) { transition-delay: 0.26s; }

@media (prefers-reduced-motion: reduce) { .r { transition-duration: 0.2s !important; } }
@media (max-height: 600px) { .bd { padding: 6px 10px; gap: 6px; } }
```

**Key CSS decisions:**
- Body background is `--sl-f` (light gray) — carousel sits inside as white phone frame
- `.carousel` has `background: var(--bg)` (white) — creates the phone area
- SVG container constrained with `max-height: calc(100dvh - 140px)` — prevents overflow
- Header uses fill-variant background (light) with dark text, not solid color with white text
- Bottom dots for carousel navigation — no progress bar

## JavaScript Template

```javascript
class C {
  constructor() {
    this.track = document.getElementById('track');
    this.slides = [...this.track.querySelectorAll('.s')];
    this.n = this.slides.length;
    this.c = 0;
    this.dots = document.getElementById('dots');
    this.initDots();
    this.show(0);
    this.ky(); // Keyboard navigation
    this.tc(); // Touch swipe navigation
  }
  initDots() {
    for (let i = 0; i < this.n; i++) {
      const d = document.createElement('button');
      d.className = 'dot' + (i === 0 ? ' on' : '');
      d.onclick = () => this.go(i);
      this.dots.appendChild(d);
    }
  }
  go(i) {
    if (i < 0 || i >= this.n) return;
    this.c = i;
    this.track.style.transform = `translateX(-${i * 100}%)`;
    this.slides.forEach((s, idx) => {
      s.classList.toggle('visible', idx === i);
    });
    [...this.dots.children].forEach((d, idx) => {
      d.classList.toggle('on', idx === i);
    });
  }
  show(i) {
    this.slides[i].classList.add('visible');
  }
  ky() {
    document.addEventListener('keydown', e => {
      if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') {
        e.preventDefault(); this.go(this.c + 1);
      } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
        e.preventDefault(); this.go(this.c - 1);
      }
    });
  }
  tc() {
    let x = 0;
    this.track.addEventListener('touchstart', e => { x = e.touches[0].clientX; }, { passive: true });
    this.track.addEventListener('touchend', e => {
      const d = x - e.changedTouches[0].clientX;
      if (Math.abs(d) > 50) this.go(this.c + (d > 0 ? 1 : -1));
    }, { passive: true });
  }
}
new C();
```

**Horizontal carousel with bottom dots** — JS handles: `translateX`-based slide transitions, dot indicator sync, left/right keyboard arrows, and horizontal touch swipe.

## SVG Diagram Patterns [EG]

### Cover Title Area (SVG内绘制)

封面标题区固定使用粉色背景卡片 + 装饰圆 + 左对齐标题，全部在 SVG 内绘制，不依赖 CSS 类。

```svg
<!-- Pink background card for title area -->
<rect x="12" y="8" width="336" height="120" rx="18" fill="#fee2e2" stroke="transparent"/>
<!-- Decorative circle (top-left only, 正圆 not 椭圆) -->
<circle cx="48" cy="38" r="20" fill="#fcc2d7" opacity="0.7"/>
<!-- Title: left-aligned, dark ink -->
<text x="80" y="62" fill="#1e1e1e" font-size="40" font-weight="600">Title</text>
<!-- Subtitle: left-aligned, gray -->
<text x="80" y="108" fill="#64748b" font-size="20">Subtitle 副标题</text>
```

**不要：** 椭圆装饰、多个装饰圆、紫色副标题、居中标题

### SVG Boilerplate

```svg
<svg viewBox="0 0 360 [HEIGHT]" style="font-family:var(--fh)">
  <defs>
    <marker id="a[N]" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0,10 3.5,0 7" fill="var(--sl)"/>
    </marker>
  </defs>
  <rect width="100%" height="100%" fill="white"/>
  <!-- ... diagram content ... -->
</svg>
```

- Each SVG needs unique `id` for markers (e.g., `a1`, `a2`, `a3` per slide)
- **No grid pattern** — too noisy on mobile, pure white background
- ViewBox width is always 360
- ViewBox height typically 280-340px (keep compact to fit viewport)

### Component Card (Hand-drawn feel)

```svg
<!-- White mask (hides arrows behind) -->
<rect x="X" y="Y" width="W" height="H" rx="14" fill="white"/>
<!-- Styled card -->
<rect x="X" y="Y" width="W" height="H" rx="14"
      fill="var(--bl-f)" stroke="var(--bl)" stroke-width="2"/>
<text x="CENTER_X" y="Y+22" fill="var(--bl)" font-size="14" text-anchor="middle">Label</text>
```

**Use rx=12-14 for rounded cards** — matches Excalidraw hand-drawn feel. Use `stroke-width="2"` for visibility on mobile.

### Dashed Connection Arrow

```svg
<line x1="X1" y1="Y" x2="X2" y2="Y"
      stroke="var(--sl)" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#a[N])"/>
```

**Prefer dashed arrows** — solid arrows look too rigid for the hand-drawn style.

### Step Number Badge

```svg
<circle cx="X" cy="Y" r="12" fill="var(--or)"/>
<text x="X" y="Y+4" fill="white" font-size="13" text-anchor="middle" font-weight="600">1</text>
```

### Divider Line

```svg
<line x1="16" y1="Y" x2="344" y2="Y" stroke="var(--sl)" stroke-width="1" stroke-dasharray="6,4"/>
```

### Message Bars (visualizing growing content)

```svg
<rect x="X" y="Y" width="W" height="7" rx="3" fill="var(--bl-f)"/>
<rect x="X" y="Y+12" width="W-20" height="7" rx="3" fill="var(--bl-f)"/>
<rect x="X" y="Y+24" width="W" height="7" rx="3" fill="var(--bl-f)"/>
```

### Emoji Markers

Use emoji for visual impact in problem/explosion cards:

```svg
<text x="X" y="Y" fill="var(--rd)" font-size="14" text-anchor="middle" font-weight="600">💥</text>
```

Common emojis: 💥 (crash), 💸 (expensive), 🐌 (slow), ∞ (infinite)

### Problem Card (dashed border)

```svg
<rect x="X" y="Y" width="W" height="H" rx="12"
      fill="var(--rd-f)" stroke="var(--rd)" stroke-width="1.5" stroke-dasharray="5,3"/>
```

Dashed border on problem/negative cards — visually distinct from solution cards.

### Transition Badge (between layers)

```svg
<line x1="180" y1="Y1" x2="180" y2="Y2" stroke="var(--or)" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#a[N])"/>
<rect x="X" y="Y" width="W" height="16" rx="8" fill="var(--or-f)" stroke="var(--or)" stroke-width="1"/>
<text x="CENTER" y="Y+12" fill="var(--or)" font-size="10" text-anchor="middle">触发条件</text>
```

### Brand Pill (公司/产品品牌标识)

用品牌色圆标 + 首字母标识公司，不依赖外部图片，保持文件自包含。

```svg
<!-- Inline brand pill in a card -->
<circle cx="X" cy="Y" r="8" fill="BRAND_COLOR"/>
<text x="X" y="Y+4" fill="white" font-size="9" text-anchor="middle" font-weight="600">INITIAL</text>
<text x="X+12" y="Y+4" fill="var(--text)" font-size="11">公司名</text>

<!-- Brand card with logo circle -->
<rect x="X" y="Y" width="W" height="48" rx="12" fill="BRAND_FILL" stroke="BRAND_COLOR" stroke-width="1.5"/>
<circle cx="X+18" cy="Y+20" r="10" fill="BRAND_COLOR"/>
<text x="X+18" y="Y+24" fill="white" font-size="10" text-anchor="middle" font-weight="700">INITIAL</text>
<text x="X+32" y="Y+22" fill="BRAND_COLOR" font-size="12" font-weight="600">公司名</text>
<text x="CENTER" y="Y+44" fill="var(--sub)" font-size="10" text-anchor="middle">描述</text>
```

**常用品牌色：**

| 公司 | 品牌色 | 圆标填充色 | 浅色填充 | 首字母 |
|------|--------|-----------|---------|--------|
| Mem0 | `#8B5CF6` | `#8B5CF6` | `#EDE9FE` | M |
| Zep | `#3B82F6` | `#3B82F6` | `#DBEAFE` | Z |
| Letta | `#06B6D4` | `#06B6D4` | `#CFFAFE` | L |
| ChatGPT / OpenAI | `#10A37F` | `#10A37F` | — | G |
| Claude / Anthropic | `#D97706` | `#D97706` | — | C |
| Pinecone | `#00C65E` | `#00C65E` | — | P |
| Weaviate | `#FFCC00` | `#FFCC00` | — | W |
| Neo4j | `#018BFF` | `#018BFF` | — | N |
| 扣子/Coze | `#4F46E5` | `#4F46E5` | — | 扣 |

**规则：**
- 圆标 r=8 用于行内标识，r=10 用于卡片内标识
- 品牌卡片用品牌浅色填充 + 品牌色描边，区别于通用 `var(--bl-f)` 卡片
- 不在列表中的公司，查官网取主色调，首字母取英文首字母

## Playful Geometric Style [PG]

亮色撞色、粗黑边框、几何装饰风格。选中此风格时，以下规则替代 [EG] 的调色板/CSS/SVG 图案。核心结构（轮播、JS、布局规则）不变。

### PG 调色板

```css
:root {
  --bl: #FF6B6B; --bl-f: #FFE3E3;   /* red — primary accent */
  --gr: #388E3C; --gr-f: #E8F5E9;   /* green — labels, mechanism */
  --or: #FFE66D; --or-f: #FFF8E1;   /* yellow — insight, buttons */
  --rd: #FF6B6B; --rd-f: #FFE3E3;   /* red — problems */
  --pu: #7E57C2; --pu-f: #EDE7F6;   /* purple — bridge/concept */
  --sl: #1A1A1A; --sl-f: #FFF5F5;   /* ink stroke, pink bg */
  --dk: #1A1A1A;                     /* ink */

  --bg: #FFF5F5; --text: #1A1A1A; --sub: #666;
  --fh: 'Virgil', cursive;
  --fm: 'Assistant', monospace;
  --ease: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**PG 规则：**
- 所有边框统一 `2px solid #1A1A1A`，圆角 `20px`
- 卡片: 白色填充 + 黑色边框 + rx=20
- 背景: `#FFF5F5` (light pink)，不用白色
- Insight: 黄色 (#FFE66D) 背景 + 黑色边框
- 标签: 彩色背景 + 白色文字 + 黑色边框 + 药丸形
- 装饰: 几何形状色块（彩色圆+方），每页至少2个
- 连接线: 实线黑色 (非虚线)
- 不用渐变、不用暗色主题、不用缺失装饰

### PG 页面颜色映射

| Page | Color Class | Header 底边色 | Tag 背景 |
|------|-------------|--------------|----------|
| 1 (Cover) | cover | — | — |
| 2 (Problem) | `bl` | #FF6B6B (red) | #FF6B6B |
| 3 (Bridge) | `pu` | #7E57C2 (purple) | #7E57C2 |
| 4 (Mechanism) | `gr` | #388E3C (green) | #388E3C |
| 5 (Summary) | `dk` | #1A1A1A (black) | #1A1A1A |

### PG CSS 关键差异

在基础 CSS 上修改以下规则（其余 Carousel/JS/Layout 规则不变）：

```css
/* 整体背景为粉色 */
body { background: #FFF5F5; }
.s { background: #FFF5F5; }
.bd { background: #FFF5F5; }

/* 容器: 2px 黑边框 + 20px 圆角 */
.dgm { border-radius: 20px; border: 2px solid #1A1A1A; }

/* 底部指示点: 激活态红色 */
.dot.on { background: #FF6B6B; }

/* Header: 彩色底部边框 + 透明背景（替代 EG 的浅色填充背景） */
.hd {
  background: transparent;
  border-bottom: 3px solid;
  padding-bottom: 8px;
}
.hd-tag {
  background: #388E3C; color: white;
  border: 2px solid #1A1A1A; border-radius: 20px;
  padding: 3px 12px;
}
.s.bl .hd { border-bottom-color: #FF6B6B; }
.s.bl .hd-tag { background: #FF6B6B; }
.s.gr .hd { border-bottom-color: #388E3C; }
.s.pu .hd { border-bottom-color: #7E57C2; }
.s.pu .hd-tag { background: #7E57C2; }
.s.dk .hd { border-bottom-color: #1A1A1A; }
.s.dk .hd-tag { background: #1A1A1A; }

/* Insight: 黄色背景 + 黑色边框 + 20px 圆角 */
.i {
  background: #FFE66D; border: 2px solid #1A1A1A;
  border-radius: 20px;
}
.i .il { color: #1A1A1A; }

/* Cover body bg */
.s.cover .bd { background: #FFF5F5; }
```

### PG SVG 图案

#### PG 卡片 (白色 + 黑边框 + 几何装饰)

```svg
<!-- White card + 2px black border + rx=20 -->
<rect x="X" y="Y" width="W" height="H" rx="20"
      fill="white" stroke="#1A1A1A" stroke-width="2"/>
<!-- Geometric decoration: colored circle accent -->
<circle cx="X+16" cy="Y+16" r="8" fill="#FF6B6B"/>
```

**每张卡片至少带 1 个几何装饰色块**（圆或方），颜色从红/黄/绿中选。

#### PG 彩色卡片 (强调色填充)

```svg
<rect x="X" y="Y" width="W" height="H" rx="20"
      fill="#FFE3E3" stroke="#1A1A1A" stroke-width="2"/>
<!-- Geometric accent: square outline -->
<rect x="X+W-28" y="Y+8" width="16" height="16" rx="3"
      fill="none" stroke="#FF6B6B" stroke-width="2"/>
```

#### PG 连接箭头 (实线黑色，非虚线)

```svg
<defs>
  <marker id="a[N]" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
    <polygon points="0 0,10 3.5,0 7" fill="#1A1A1A"/>
  </marker>
</defs>
<line x1="X1" y1="Y" x2="X2" y2="Y"
      stroke="#1A1A1A" stroke-width="2" marker-end="url(#a[N])"/>
```

#### PG 步骤徽章

```svg
<circle cx="X" cy="Y" r="14" fill="#FF6B6B" stroke="#1A1A1A" stroke-width="2"/>
<text x="X" y="Y+5" fill="white" font-size="14" text-anchor="middle" font-weight="600">1</text>
```

#### PG 问题卡片 (红色填充，实线边框)

```svg
<rect x="X" y="Y" width="W" height="H" rx="20"
      fill="#FFE3E3" stroke="#1A1A1A" stroke-width="2"/>
<circle cx="X+16" cy="Y+16" r="8" fill="#FF6B6B"/>
<text x="X+16" y="Y+20" fill="white" font-size="11" text-anchor="middle" font-weight="600">!</text>
```

#### PG 几何装饰散布

每个 SVG 页面至少 2 个几何装饰元素，散布在空白处：

```svg
<!-- Decorative: yellow circle (corner) -->
<circle cx="340" cy="20" r="12" fill="#FFE66D" stroke="#1A1A1A" stroke-width="1.5"/>
<!-- Decorative: green square (edge) -->
<rect x="10" y="280" width="18" height="18" rx="3" fill="#388E3C" opacity="0.6"/>
<!-- Decorative: red circle outline (gap area) -->
<circle cx="330" cy="160" r="10" fill="none" stroke="#FF6B6B" stroke-width="2"/>
```

**装饰规则：** 2-4 个/页，不遮挡内容，混合实心色块和空心轮廓，颜色从红/黄/绿中选。

#### PG 封面模板

```svg
<!-- Cover: white title card + 2px black border -->
<rect x="12" y="8" width="336" height="120" rx="20"
      fill="white" stroke="#1A1A1A" stroke-width="2"/>
<!-- Decorative: red circle -->
<circle cx="36" cy="34" r="14" fill="#FF6B6B"/>
<!-- Decorative: yellow square -->
<rect x="316" y="16" width="18" height="18" rx="4" fill="#FFE66D" stroke="#1A1A1A" stroke-width="1.5"/>
<!-- Decorative: green circle outline -->
<circle cx="330" cy="108" r="8" fill="none" stroke="#388E3C" stroke-width="2"/>
<!-- Title & subtitle -->
<text x="58" y="60" fill="#1A1A1A" font-size="40" font-weight="600">Title</text>
<text x="58" y="108" fill="#666" font-size="20">Subtitle 副标题</text>
```

**PG 封面规则：** 白色卡片 + 2px 黑色边框 + rx=20（替代 EG 的彩色背景卡片）。3 个几何装饰（红圆+黄方+绿圆轮廓）。标题左对齐 x=58，深色 #1A1A1A，副标题灰色 #666。

PG 封面装饰色按主题选择：

| 主题类型 | 主装饰色 | 副装饰色 | 示例 |
|----------|----------|----------|------|
| 机制/技术 | #FF6B6B (red) | #FFE66D (yellow) | Agent记忆系统 |
| 商业/市场 | #FFE66D (yellow) | #388E3C (green) | 行业分析 |
| 工具/实践 | #388E3C (green) | #FF6B6B (red) | Skill教程 |

#### PG Insight 框 (SVG 内)

```svg
<rect x="30" y="Y" width="300" height="80" rx="20"
      fill="#FFE66D" stroke="#1A1A1A" stroke-width="2"/>
<text x="50" y="Y+26" fill="#1A1A1A" font-size="14" font-weight="600">💡 核心洞察</text>
<text x="50" y="Y+50" fill="#1A1A1A" font-size="13">One-line insight</text>
```

#### PG 品牌药丸

与 EG 相同结构，但边框统一为黑色：

```svg
<rect x="X" y="Y" width="W" height="48" rx="20"
      fill="white" stroke="#1A1A1A" stroke-width="2"/>
<circle cx="X+18" cy="Y+20" r="10" fill="BRAND_COLOR" stroke="#1A1A1A" stroke-width="1.5"/>
<text x="X+18" y="Y+24" fill="white" font-size="10" text-anchor="middle" font-weight="700">INITIAL</text>
<text x="X+32" y="Y+22" fill="BRAND_COLOR" font-size="12" font-weight="600">公司名</text>
<text x="CENTER" y="Y+44" fill="#666" font-size="10" text-anchor="middle">描述</text>
```

## Layout Guidelines

### SVG Coordinate System

- **Width**: 360 (8px padding each side of 375px screen)
- **Height**: 280-340px (keep compact, must fit viewport with header + insight)
- **Horizontal padding**: 16px (boxes: x=16 to x=344)
- **Vertical gap between elements**: 8-12px (compact for mobile)
- **Text alignment**: `text-anchor="middle"` for centered labels

### Font Sizes in SVG

| Element | Font Size |
|---------|-----------|
| Card title / layer title | 13-14px |
| Card sublabel | 11-12px |
| Banner/callout text | 10-12px |
| Effect badge | 13-15px |
| Arrow label | 10-11px |

**Minimum font size: 11px. Anything smaller is unreadable on mobile — remove it instead.**

### Content Density Per Page

| Page Type | Max Content |
|-----------|-------------|
| Cover | Title + subtitle + small SVG (90px) + 1 insight |
| Problem | 1 diagram (290px) + 1 callout |
| Bridge/Concept | 1 diagram (340px) + 1 summary |
| Mechanism | 1 diagram (320px) with step cards + comparison |
| Summary | 1 timeline diagram (310px) + 1 closing insight |

**Critical: SVG viewBox height + header (~50px) + insight (~50px) + padding must total ≤ 100dvh. Test on small screens.**

## Common Diagram Types

### Flow Diagram (A → B → C)
- Horizontal rounded cards connected by dashed arrows
- Use `--rd` with dashed border for problems, `--gr` with solid border for solutions

### Comparison Diagram (Before vs After)
- Two side-by-side boxes
- Left: `--rd` accent with dashed border, Right: `--gr` accent with solid border
- Dashed arrow between them

### Layered Cards (Hierarchical)
- Vertical stack of full-width cards (rx=14) with different colors
- Number badges on each card
- Orange transition badges between layers

### Timeline (Sequential)
- Dashed vertical line on left with circle nodes
- Each node → card on right with different color
- 4 items max for mobile readability

## Output Specification

- Single self-contained `.html` file
- All CSS and JS inline
- Only external dependency: Virgil/Assistant woff2 from GitHub CDN
- Output path: `/Users/pan/Desktop/自媒体/{YYMMDD}-{主题}/{主题}-slides.html`
- Aim for under 25KB per file

## Workflow

1. **选择风格** — 让用户选择 Excalidraw [EG] 或 Playful Geometric [PG]（未指定则默认 Excalidraw）
2. **Receive topic** — User provides a topic or source document
3. **Extract key concepts** — Identify 4-5 key points that map to slides
4. **Design slide outline** — Map each point to a page with color assignment
5. **Git checkpoint** — `cd /Users/pan/Desktop/自媒体 && git add -A && git commit -m "checkpoint: {主题} 生成前"` — 保存当前状态，方便后续用 `git checkout` 回退
6. **Generate SVG diagrams** — Keep them simple, focus on clarity over complexity. Use [EG] or [PG] patterns based on chosen style
7. **Write HTML** — Combine CSS, SVG diagrams, and JS into one file. Use [EG] or [PG] palette and CSS based on chosen style
8. **Open preview** — Run `open` command to launch in browser

**Git 用法：** 输出目录 `/Users/pan/Desktop/自媒体` 已初始化 git 仓库。每次生成/大幅修改 HTML 前 commit，需要回退时用 `git diff` 查看改动或 `git checkout -- <file>` 恢复。

## Quality Checklist

Before delivering, verify:

- [ ] Font family is `'Virgil', cursive` (not sans-serif)
- [ ] `max-width: 430px` on body with `margin: 0 auto`
- [ ] Each SVG has `defs` with arrow marker (unique IDs per SVG)
- [ ] SVG container has `max-height` constraint to prevent overflow
- [ ] SVG viewBox heights are compact (280-340px)
- [ ] SVG viewBox width is 360
- [ ] Header tag is 2-4 chars, no line wrap (`white-space: nowrap`)
- [ ] Header title is professional and concise (no casual analogies like "卖砖/卖房子")
- [ ] No text below 11px in SVG
- [ ] Keyboard arrows (left/right) and horizontal touch swipe work
- [ ] Bottom dots sync with current slide
- [ ] File is self-contained
- [ ] [EG] Color scheme matches Excalidraw palette (stroke/fill pairs)
- [ ] [EG] Body background is `--sl-f`, carousel background is white (phone frame effect)
- [ ] [EG] Rounded cards use rx=12-14, stroke-width=2 with colored strokes
- [ ] [EG] Dashed arrows for connections (not solid)
- [ ] [EG] White mask rects drawn before semi-transparent styled rects
- [ ] [EG] Max 3 stroke colors per page
- [ ] [EG] Header uses fill-variant background with bordered tag
- [ ] [EG] Cover background color matches topic type (机制=粉色, 商业=黄色, 工具=绿色)
- [ ] [EG] Company names use brand-color pill circles
- [ ] [EG] Slide body background is pure white
- [ ] [PG] All borders are `2px solid #1A1A1A`, `border-radius: 20px`
- [ ] [PG] Background is `#FFF5F5` (light pink), not white
- [ ] [PG] Each SVG page has 2-4 geometric decorations (circles/squares)
- [ ] [PG] Cards: white fill + black border + rx=20
- [ ] [PG] Connections are solid black lines (not dashed)
- [ ] [PG] Insight box is yellow (#FFE66D) with black border + rx=20
- [ ] [PG] Header has colored bottom border, tags have colored bg + black border
- [ ] [PG] No gradients, no dark themes
