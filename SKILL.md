---
name: deep-analysis-html
description: "Create deep, structured analysis documents as self-contained dark-themed HTML pages with SVG diagrams, tables, and stat cards. For keynote analyses, research deep-dives, competitive landscapes, and strategic reports."
version: 1.0.0
triggers:
  - "сделай глубокий анализ"
  - "подробный разбор выступления"
  - "deep dive анализ"
  - "анализ с таблицами и визуализацией"
  - "сделай HTML с анализом"
  - "исследовательский отчёт"
  - "стратегический разбор"
---

# Deep Analysis HTML

Create professional, self-contained HTML documents for deep analysis of speeches, keynotes, research findings, competitive landscapes, and strategic reports. Dark theme, rich typography, SVG diagrams, tables, stat cards — all in a single file.

## When to Use

- Keynote/speech deep analysis (like Jensen Huang GTC keynotes)
- Research deep-dives requiring structured sections
- Competitive landscape analysis with comparison tables
- Strategic reports with data, tables, and diagrams
- Any analysis that benefits from rich formatting beyond plain markdown

## Design System

### Color Palette
```
--bg: #0a0a0f          (deepest background)
--surface: #12121a     (cards)
--surface2: #1a1a25    (blockquotes, table headers)
--surface3: #222233    (inline code bg)
--border: #2a2a3a      (all borders)
--text: #d4d4dc        (body text)
--text-dim: #8a8a9a    (secondary text, captions)
--text-bright: #f0f0f5 (headings, emphasis)
--accent: #76b900      (NVIDIA/primary green)
--accent2: #1ed44e     (positive numbers, big values)
--cyan: #22d3ee        (links, code, interactive)
--amber: #fbbf24       (warnings, cloud/network)
--violet: #a78bfa      (database, AI/ML)
--rose: #fb7185        (security, risks, errors)
--emerald: #34d399     (success, backend)
--orange: #fb923c      (message bus, storage)
--slate: #94a3b8       (neutral, external)
--blue: #60a5fa        (hyperscalers, cloud providers)
```

### Typography
- **Headings:** Fraunces (Georgia fallback) — serif, elegant, strong
- **Body:** Inter (-apple-system fallback) — clean sans-serif
- **Code/Mono:** JetBrains Mono — for tables, labels, code, captions
- **Load from Google Fonts:** `Inter:wght@300;400;600;700;900`, `JetBrains Mono:wght@400;600;700`, `Fraunces:opsz,wght@9..144,400;700;900`

### Layout
- Max-width container: 960px, centered
- Sections separated by top-border + 60px margin
- Hero section with badge, title, subtitle, meta row
- Stat grid: `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))`

## Structural Pattern

### 1. Hero Section
```html
<div class="hero">
  <div class="badge">DEEP ANALYSIS</div>
  <h1>Title with <span class="green">key highlight</span></h1>
  <p class="subtitle">One-line summary of scope</p>
  <div class="meta">
    <span><span class="dot green"></span>Author/Source</span>
    <span><span class="dot cyan"></span>Date/Location</span>
    <span>~word count</span>
  </div>
</div>
```

### 2. Executive Summary (Section 0)
- Brief paragraph establishing the stakes
- Stat grid with 3-4 key numbers
- Numbered list of key layers/themes

### 3. Deep Dive Sections (1-N)
Each section follows this pattern:
```html
<h2 class="section-title">N. Section Title</h2>
<p class="section-subtitle">One-line description</p>
<!-- Content: paragraphs, tables, highlight boxes, stat grids -->
```

### 4. Content Components

#### Stat Grid
```html
<div class="stat-grid">
  <div class="stat-card">
    <span class="value">3×</span>
    <span class="label">Short description</span>
  </div>
  <!-- repeat 3-4 times -->
</div>
```

#### Highlight Box (4 variants)
```html
<div class="highlight-box green-border">   <!-- positive/finding -->
<div class="highlight-box amber-border">  <!-- warning/insight -->
<div class="highlight-box rose-border">   <!-- risk/danger -->
<div class="highlight-box cyan-border">   <!-- info/synthesis -->
  <h4>▸ LABEL</h4>
  <p>Content...</p>
</div>
```

#### Blockquote
```html
<blockquote>
  "Quote text"
  <div class="attribution">— Source</div>
</blockquote>
```

#### Big Number
```html
<span class="big-number">40×</span>
<span class="big-number-label">Short label</span>
```

#### Timeline
```html
<div class="timeline">
  <div class="timeline-item">
    <div class="year">2024 — Label</div>
    <div class="title">Event title</div>
    <div class="desc">Description</div>
  </div>
</div>
```

#### Tables
All tables wrapped in `.table-wrap` for overflow:
```html
<div class="table-wrap">
<table>
  <tr><th>Column</th><th>Column</th></tr>
  <tr><td>Data</td><td class="mono">monospace data</td></tr>
  <tr><td>Number</td><td class="num green">+200%</td></tr>
</table>
</div>
```
Table cell classes: `.mono` (monospace), `.num` (right-aligned number), `.green` / `.red` / `.amber` (color)

### 5. SVG Diagrams

Use the `architecture-diagram` skill for dark-themed SVG diagrams. Embed diagrams in:
```html
<div class="diagram">
  <svg viewBox="0 0 860 520" xmlns="http://www.w3.org/2000/svg">
    <!-- grid background, components, arrows, labels -->
  </svg>
  <div class="caption">Рис. N — Description</div>
</div>
```

SVG grid pattern:
```svg
<pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
  <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#1e293b" stroke-width="0.5"/>
</pattern>
<rect width="860" height="520" fill="url(#grid)"/>
```

Component boxes: dark fill `#0f172a` + semi-transparent color overlay + colored stroke.

### 6. Footer
```html
<div class="footer">
  <p>Deep Analysis — Event/Title</p>
  <p>Source description</p>
  <p style="font-size:0.78em;margin-top:12px;">Methodology notes</p>
</div>
```

## Analysis Methodology

### The 5-Layer Approach
1. **Surface — What was said:** Product announcements, numbers, features
2. **Economic — The money layer:** Unit economics, TCO, revenue models, market sizing
3. **Competitive — Who is being attacked:** Named and unnamed competitors, positioning
4. **Geopolitical/Contextual — The hidden stakes:** Supply chain, politics, unspoken risks
5. **Philosophical/Historical — The big picture:** Paradigm shifts, historical parallels, what this means in 10 years

### Data-Driven Arguments
- Always ground analysis in specific numbers from the source
- Build tables comparing data points (before/after, competitor A/B, era/era)
- Use stat grids to surface the 3-4 most impactful numbers
- Quote directly (blockquotes) for pivotal statements, then analyze

### Diagram Types
- **Competitive landscape:** X/Y axis scatter with ecosystem zone + competitors
- **Architecture/system:** Boxes and arrows showing component relationships
- **Timeline:** Evolution of products/eras/paradigms
- **Flow:** Agentic loop, data pipeline, decision tree

## Completeness: First-Pass Inventory (CRITICAL)

**The user expects EVERY topic from the source to be covered.** Missing sections is the #1 failure mode. Before writing:

1. **Inventory the source** — list every distinct topic, product, partner, number, and moment
2. **Group into candidate sections** — each cluster → one section
3. **Show inventory to user before writing** — "I count N topics. Plan: N sections. Go?"
4. **Write ALL sections** — never skip "minor" topics. They're major to the user.

If the user says "ты пропустил", "you missed", "а где X" — you failed step 1.

## Chinese Content Handling

For Chinese-language source material:
- Add `Noto Sans SC` to the font stack: `font-family: 'Inter', 'Noto Sans SC', -apple-system, sans-serif;`
- Load from Google Fonts: `Noto+Sans+SC:wght@300;400;500;700;900`
- For garbled auto-transcriptions (~30-40% unintelligible): filter boilerplate (`请不吝点赞`, `字幕志愿者`, `明镜与点点栏目`, `文语音的逐字转录`, `请使用简体中文`), extract coherent segments, reconstruct meaning from context

## Multi-File Conference Extraction

For conferences with 5+ transcription files: **extract before building.**

1. Use `delegate_task` subagent to read ALL files and produce a structured extraction document (Markdown)
2. Extraction document format: per file: (a) key insights, (b) frameworks/models, (c) speakers/companies, (d) quotes, (e) data points, plus cross-cutting synthesis
3. Build HTML from the extraction document — not from raw transcriptions
4. This saves hours of manual reading and catches cross-file patterns

See `references/multi-file-extraction-pattern.md`.

### Completeness Verification

After building the HTML, run a systematic check comparing the extraction doc against the HTML to find missing frameworks, quotes, and data points. Use the script pattern in `references/completeness-check-pattern.py`.

Even when all content from the extraction doc is present, individual items may use different formatting (e.g. "3,000" vs "3000", Chinese vs English). Verify manually for edge cases.

### Accent Colors

Each analysis project gets a distinct accent color. See `references/accent-colors.md` for the convention and known projects.

## English Translation

When the user requests an English version of a Russian analysis:

**DO NOT use string-replacement.** HTML with interleaved tags fails exact-match (<5% replacement rate).

**DO use `delegate_task`** — subagent reads source, translates all text between HTML tags, writes English file. Preserve HTML/CSS/SVG/tables. Context: "Translate ALL Russian text to English. Key terms: Vera Rubin, CUDA X, OpenShell, etc." ~7 minutes for ~85KB.

## Expansion: Adding Sections to Existing Analysis

**NEVER chain multiple `patch()` calls to insert sections.** Each call shifts line numbers; one silent fail corrupts the file. Use `execute_code`:

1. Read file, split on `<!-- ============ ... ============ -->` markers
2. Insert new section blocks at correct positions in the list
3. Deduplicate by marker text
4. Renumber all `section-title` headings via regex (one `re.sub` per section)
5. Verify: sections list = `['0','1',...,'N']`, zero duplicate markers
6. Write back

## Public Delivery (Telegram)

Two methods:
1. **MEDIA path** — `MEDIA:/absolute/path/file.html` sends as Telegram attachment
2. **Public URL** — `local-server-public-tunnel` skill + `execute_code` with `subprocess.Popen`

For tunnel reliability: use `execute_code` (not terminal background). Existing tunnel survives file edits — don't recreate unless curl check fails.

## Delivery

### Local File
Save to a `.html` file in the user's home or working directory:
```bash
write_file(path="~/analysis-title.html", content="...")
```

### Public Link (for sharing)
If the user needs a downloadable link, use the `local-server-public-tunnel` skill:
1. Start Python HTTP server: `python3 -m http.server 8888` in the file's directory
2. Tunnel: `cloudflared tunnel --url http://localhost:8888`
3. Share: `https://<name>.trycloudflare.com/filename.html`

Use `execute_code` with subprocess.Popen (not terminal background) for reliability.

## English Translation

When the user requests an English version of an analysis written in Russian:

**DO NOT use string-replacement.** The file is too large (~85KB, ~1,300 lines) and exact-match string replacement on HTML with interleaved tags is fragile (<5% of replacements actually match due to whitespace, encoding, and prior patch drift).

**DO use `delegate_task`** — a subagent reads the source file, translates all text between HTML tags, and writes the English file. Context: "Translate ALL Russian text to English. Preserve HTML, CSS, SVG, tables. Do not modify tags. Key terms to preserve: Vera Rubin, Grace Blackwell, CUDA X, OpenShell, etc."

This takes ~7 minutes for a ~85KB file. Subagent will auto-verify zero Cyrillic characters remain.

## Public Delivery (Telegram)

Two delivery methods:
1. **MEDIA path** — `MEDIA:/home/paperclip/filename.html` sends the file as a Telegram attachment
2. **Public URL** — use `local-server-public-tunnel` skill: `python3 -m http.server 8888` + `cloudflared tunnel --url http://localhost:8888` via `execute_code` with `subprocess.Popen`. Share: `https://<name>.trycloudflare.com/filename.html`

For tunnel reliability: use `execute_code` with `subprocess.Popen` (not terminal background). Tunnel survives file edits — don't recreate unless curl check fails.

## SVG Diagram Patterns

Four diagram types were used in the Jensen Huang analysis. Templates are in `references/svg-patterns.md`:

1. **Competitive Landscape** — X/Y scatter (tokens/watt × ecosystem lock-in), green ecosystem zone + competitor boxes with attack arrows
2. **System Architecture** — multi-component pod-scale system (GPU rack + CPU rack + storage rack + network), labeled boxes with interconnects
3. **Agentic Loop** — observe → reason → plan → act → use tools → feedback, with sub-agents and self-correction annotations
4. **Data Pipeline** — 4-stage bootstrap: teleoperation → simulation → reprojection → world foundation model, with annotation bar

- [ ] Self-contained (only Google Fonts external)
- [ ] Dark theme consistent throughout
- [ ] At least 1 SVG diagram for visual structure
- [ ] At least 3 tables with meaningful comparisons
- [ ] Stat grid in executive summary
- [ ] At least 1 blockquote from the source
- [ ] Highlight boxes for key insights
- [ ] Numbered sections with clear hierarchy
- [ ] Fraunces headings, Inter body, JetBrains Mono for data
- [ ] Mobile responsive (media query at 640px)
- [ ] Russian language if user requested Russian

## Completeness: First-Pass Inventory (CRITICAL)

**The user expects EVERY topic from the source to be covered.** Missing sections is the #1 failure mode. Before writing a single section:

1. **Inventory the source** — list every topic, product, partner, number, and moment mentioned
2. **Group into candidate sections** — each distinct cluster gets a section
3. **Show the inventory to the user before writing** — "I see 12 topics: A, B, C... Plan: 12 sections. Go?"
4. **Write ALL sections** — never skip "minor" topics. Minor to you may be major to the user.

If the user says "ты пропустил", "you missed", "а где X" — you failed the inventory step.

## Expansion Pattern: Adding Sections to Existing Analysis

**NEVER use multiple sequential `patch()` calls to insert sections into HTML.** This corrupts the file with duplicates and broken ordering. Use this pattern instead:

1. Read the file with `execute_code`
2. Split on comment markers (`<!-- ============ ... ============ -->`)
3. Insert new sections at correct positions in the list
4. Deduplicate by comment marker
5. Renumber all `section-title` headings using regex (one replacement per section)
6. Verify: `sections == ['0','1',...,'N']`, no duplicate markers
7. Write back

Full recipe in `references/expansion-recovery.py`.

### Why patch() Fails for Multi-Section Insertion
- Comment markers in the file may differ from what you search for (e.g. `THREE HORIZONS OF PHYSICAL AI` vs `Physical AI: Три горизонта`)
- Each patch shifts line numbers, making subsequent `old_string` matches unreliable
- If one patch silently fails (no match), the remaining patches insert into wrong positions
- Result: duplicate sections, broken numbering, manual recovery needed

## Pitfalls

1. **Comment marker mismatch** — the `<!-- ============ N. COMMENT ============ -->` markers in HTML files are in English (e.g. `TECHNICAL DEEP DIVE`) even when the heading text is Russian. Always search for the exact marker, not a translated version.

2. **Sequential patching** — do NOT chain 3+ patch() calls to modify the same file. Use execute_code for bulk edits.

3. **Section numbering drift** — after insertions, every subsequent section number must be bumped. Automate this with regex, don't renumber by hand.

4. **Tunnel reuse** — cloudflared tunnels from `local-server-public-tunnel` survive across edits to the same file. Don't create a new tunnel unless the old one died. Check: `curl -s https://<url> | head`.

5. **Tunnel port conflict** — if `curl localhost:PORT` returns nginx 404, the port is occupied. Kill all http.server processes (`pkill -f "http.server"`), pick a different port, restart. Common conflicts: 8889 (nginx), 80/443.

6. **Source completeness** — the user expects every topic, framework, quote, data point, and speaker from the source to appear in the analysis. Missing any is the #1 failure mode. After writing, run a completeness check: list all entities from the source and grep the HTML for each one.

7. **Chinese originals** — when translating Chinese source material to English, preserve the original Chinese alongside translations for authenticity. Format: "English translation (中文原文)."

## Reference Examples

Two canonical analyses exist:

1. **Single-keynote deep dive:** Jensen Huang GTC Taiwan 2026 — `/home/paperclip/jensen-huang-gtc-2026-analysis.html` (85KB, 18 sections, 4 SVGs, ~15 tables). Demonstrates 5-layer methodology applied to a 2.5-hour keynote.

2. **Multi-file conference extraction:** Shennan Avenue Conference 2026 — `/home/paperclip/shennan-avenue-conference-2026-analysis.html` (63KB, 12 sections, 5 SVGs, 9 tables). Demonstrates delegate_task → extraction.md → HTML pipeline for 7 transcription files, Chinese source handling, framework extraction, and speaker/company mapping.

Both files are self-contained (Google Fonts only), dark-themed, responsive, and include MEDIA delivery + public tunnel links.
