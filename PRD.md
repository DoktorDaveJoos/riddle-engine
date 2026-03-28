# Puzzle Forge — PRD

> CLI tool that algorithmically generates print-ready puzzle books for Amazon KDP.

## 1. Project Overview

Puzzle Forge is a TypeScript/Node.js CLI that generates complete, print-ready PDF puzzle books from YAML configuration files. Each puzzle is algorithmically generated (no AI in the loop), guaranteeing correctness and infinite uniqueness. Theming is handled via a layer system: puzzle SVGs are composed with pre-made decorative SVG assets.

**Core Principle:** One command, one YAML file → one print-ready KDP PDF.

```bash
npx puzzle-forge build books/mazes-kids-4-6-dinos.yaml --output output/
```

### Goals

- Generate 10–15 unique puzzle books from a single codebase
- Support multiple puzzle types via pluggable engine architecture
- Support multiple themes via swappable SVG asset folders
- Output KDP-compliant PDFs (exact trim sizes, bleed, margins)
- Every generated puzzle must be algorithmically verified as solvable
- Batch generation: 500+ puzzles in a single run without manual intervention

### Non-Goals

- No web app (CLI only, web comes later as a separate project)
- No AI image generation in the pipeline (theme assets are pre-made)
- No ebook/Kindle format — paperback print PDFs only
- No cover generation (covers are designed separately in Canva/Figma)

## 2. Tech Stack

| Layer | Tool | Rationale |
|---|---|---|
| Runtime | Node.js 20+ | LTS, native ESM |
| Language | TypeScript (strict mode) | Type safety for puzzle data structures |
| PDF | Puppeteer | Headless Chrome `page.pdf()` — perfect SVG rendering, CSS `@page` for trim/bleed |
| SVG | Raw string templates | No DOM library needed — puzzles are generated as SVG strings |
| CLI | Commander.js | Lightweight CLI framework |
| Config | YAML (yaml package) | Human-readable book definitions |
| Validation | Zod | Schema validation for book configs |
| Package Manager | pnpm | Consistent with existing workflow |
| Build | tsup | Fast TS bundling |

## 3. Project Structure

```
puzzle-forge/
├── src/
│   ├── cli.ts                    # CLI entry point (Commander.js)
│   ├── builder.ts                # Orchestrator: reads YAML → calls engines → assembles PDF
│   ├── pdf/
│   │   ├── renderer.ts           # Puppeteer PDF renderer
│   │   ├── page-template.ts      # HTML/CSS page template with @page rules
│   │   └── kdp-specs.ts          # KDP trim sizes, margins, bleed constants
│   ├── engines/                   # Puzzle generation engines
│   │   ├── engine.interface.ts   # Shared interface all engines implement
│   │   ├── maze.ts               # Maze generator (Recursive Backtracking)
│   │   ├── sudoku.ts             # Sudoku generator (Constraint Propagation + Backtracking)
│   │   ├── word-search.ts        # Word Search generator
│   │   ├── dot-to-dot.ts         # Dot-to-Dot generator
│   │   ├── number-search.ts      # Number Search generator
│   │   ├── math-pyramid.ts       # Zahlenmauern / Math Pyramids
│   │   ├── pattern.ts            # Pattern Recognition (shape sequences)
│   │   └── symmetry.ts           # Mirror/Symmetry drawing grids
│   ├── composer/
│   │   ├── svg-composer.ts       # Layer compositing: puzzle + theme → final SVG
│   │   └── layout.ts             # Page layout logic (margins, content area calculation)
│   ├── themes/
│   │   ├── theme.interface.ts    # Theme asset manifest interface
│   │   └── loader.ts             # Loads theme assets from disk
│   ├── solutions/
│   │   └── solution-page.ts      # Generates solution pages (mini-grids, highlighted paths)
│   ├── utils/
│   │   ├── random.ts             # Seeded PRNG (reproducible builds)
│   │   └── svg-helpers.ts        # Common SVG primitives (lines, circles, text)
│   └── schemas/
│       └── book-config.ts        # Zod schema for YAML validation
├── themes/                        # Theme asset directories
│   ├── minimal/                   # Default no-theme (clean lines only)
│   │   └── manifest.yaml
│   ├── dinos/
│   │   ├── manifest.yaml
│   │   ├── border.svg
│   │   ├── corner-tl.svg
│   │   ├── corner-tr.svg
│   │   ├── corner-bl.svg
│   │   ├── corner-br.svg
│   │   ├── icon-start.svg
│   │   ├── icon-finish.svg
│   │   ├── decorations/          # Small inline illustrations (randomly placed)
│   │   │   ├── deco-01.svg
│   │   │   ├── deco-02.svg
│   │   │   └── deco-03.svg
│   │   └── title-page-bg.svg
│   ├── princess/
│   ├── vehicles/
│   ├── space/
│   └── ocean/
├── books/                         # Book definition YAML files
│   ├── mazes-kids-4-6-dinos.yaml
│   ├── mazes-kids-4-6-princess.yaml
│   ├── activity-mix-6-8-space.yaml
│   ├── activity-mix-6-8-ocean.yaml
│   ├── mazes-kids-8-12-adventure.yaml
│   ├── sudoku-easy-adults.yaml
│   └── nonogram-adults.yaml
├── output/                        # Generated PDFs land here
├── package.json
├── tsconfig.json
└── AGENTS.md                      # Claude Code instructions (copy relevant sections from this PRD)
```

## 4. Engine Interface

Every puzzle engine implements this interface:

```typescript
interface PuzzleEngine {
  type: string; // e.g., "maze", "sudoku", "word-search"

  generate(config: PuzzleConfig): GeneratedPuzzle;

  /**
   * Validates that the puzzle is solvable.
   * MUST return true before a puzzle is accepted.
   */
  validate(puzzle: GeneratedPuzzle): boolean;
}

interface PuzzleConfig {
  difficulty: "easy" | "medium" | "hard";
  seed?: number; // For reproducible generation
  // Engine-specific options are passed via `options` map
  options?: Record<string, unknown>;
}

interface GeneratedPuzzle {
  type: string;
  puzzleSvg: string;         // The puzzle SVG (what the user sees)
  solutionSvg: string;       // The solution SVG (for the back of the book)
  metadata: {
    difficulty: string;
    seed: number;
    // Engine-specific metadata
    [key: string]: unknown;
  };
}
```

**Critical rule:** Every engine MUST call `validate()` on its own output before returning. If validation fails, regenerate with a new seed. Never output an unsolvable puzzle.

## 5. Puzzle Engines — Specifications

### 5.1 Maze Engine

**Algorithm:** Recursive Backtracking (generates perfect mazes — exactly one solution path).

**Parameters:**
- `width`: Grid cells horizontal (easy: 8–10, medium: 12–16, hard: 18–25)
- `height`: Grid cells vertical (same ranges)
- `shape`: `rectangular` | `circular` | `hexagonal` (start with rectangular only)
- `start`: Position of maze entry (default: top-left)
- `end`: Position of maze exit (default: bottom-right)

**SVG Output:**
- Cell walls as `<line>` elements
- Configurable wall thickness (default: 2px)
- Start marker: green circle or theme icon
- End marker: red star or theme icon
- Solution SVG: same maze with solution path drawn in red/highlighted

**Validation:** BFS/DFS from start to end — must find exactly one solution.

**Difficulty scaling:**
- Easy (ages 4–6): 8×8 grid, wide corridors, no dead-end traps
- Medium (ages 6–8): 14×14 grid, standard
- Hard (ages 8–12): 22×22 grid, longer solution path, more dead ends

### 5.2 Sudoku Engine

**Algorithm:** 
1. Generate solved grid using constraint propagation + backtracking
2. Remove cells symmetrically to create puzzle
3. Verify unique solution via solver

**Parameters:**
- `gridSize`: `4` (kids) | `6` (kids) | `9` (standard)
- `difficulty`: Controls number of given cells
  - Easy (4×4): 8–10 givens / Easy (9×9): 36–45 givens
  - Medium (9×9): 27–35 givens
  - Hard (9×9): 22–26 givens

**SVG Output:**
- Grid lines with thick borders on box boundaries
- Given numbers in bold, empty cells blank
- For kids 4×4: option to use colored symbols (★●▲■) instead of numbers
- Solution SVG: filled grid with solved numbers in different color

**Validation:** Solver must find exactly one solution.

### 5.3 Word Search Engine

**Algorithm:**
1. Accept word list (from theme or config)
2. Place words in grid (horizontal, vertical, diagonal, optionally reversed)
3. Fill remaining cells with random letters

**Parameters:**
- `gridSize`: 10×10 (kids) to 20×20 (adults)
- `words`: string[] — the words to hide
- `language`: `de` | `en` (affects filler letter distribution)
- `allowDiagonal`: boolean (false for easy, true for medium+)
- `allowReversed`: boolean (false for easy/medium, true for hard)

**SVG Output:**
- Letter grid with clear monospace font
- Word list below or beside the grid
- Solution SVG: grid with found words highlighted (colored overlays)

**Validation:** All words must be verifiably present in the grid.

### 5.4 Dot-to-Dot Engine

**Algorithm:**
1. Load base shape from SVG path library (simple outlines: star, house, animal silhouettes)
2. Sample N points along the path at equal arc-length intervals
3. Number them sequentially
4. Output numbered dots only (no connecting lines)

**Parameters:**
- `shape`: Shape identifier from the shape library
- `pointCount`: 20–30 (easy) | 40–60 (medium) | 80–120 (hard)
- `numberStyle`: `numeric` | `alphabetic` (A–Z for kids learning letters)

**SVG Output:**
- Numbered dots positioned on the page
- Numbers placed near dots without overlapping (collision avoidance)
- Solution SVG: completed connected outline

**Validation:** Points must be ordered such that connecting them sequentially produces the target shape.

**Shape Library:** Pre-defined SVG paths stored in `src/engines/dot-to-dot-shapes/`. Start with 20–30 simple shapes (star, heart, house, cat, dog, car, tree, fish, rocket, dinosaur outline, etc.). These are NOT AI-generated — they are simple hand-drawn or traced SVG paths.

### 5.5 Math Pyramid Engine (Zahlenmauern)

**Algorithm:**
1. Generate bottom row with random numbers within age-appropriate range
2. Each cell above = sum of two cells below
3. Remove cells to create puzzle (keep bottom row partially filled + some middle cells)

**Parameters:**
- `rows`: 3 (easy) | 4 (medium) | 5 (hard)
- `maxNumber`: 20 (kids 6–8) | 100 (kids 8–12) | 1000 (adults)
- `operation`: `addition` (default) | `multiplication` (hard)

**SVG Output:**
- Pyramid of brick-shaped cells
- Given numbers filled in, empty cells blank
- Solution SVG: all cells filled

**Validation:** Forward-compute from bottom row must match all given numbers.

### 5.6 Number Search Engine

**Algorithm:** Same as Word Search but with number sequences instead of words. Popular with seniors/adults.

**Parameters:**
- `gridSize`: 15×15 to 20×20
- `numbers`: string[] — number sequences to hide (e.g., "31415", "27182")
- `sequenceLength`: range for auto-generated sequences

### 5.7 Pattern Recognition Engine

**Algorithm:**
1. Define a sequence rule (e.g., rotate shape, alternate colors, increase size)
2. Generate 4–5 visible elements following the rule
3. Leave the 6th blank as the answer
4. Generate 3–4 wrong options

**SVG Output:**
- Row of shapes with one blank slot marked "?"
- Multiple choice options below (A, B, C, D)
- Solution SVG: correct answer highlighted

### 5.8 Symmetry/Mirror Drawing Engine

**Algorithm:**
1. Generate random pattern on left half of a grid
2. Right half is empty
3. Child draws the mirror image

**Parameters:**
- `gridSize`: 8×8 (easy) to 16×16 (hard)
- `complexity`: Number of filled cells on the source side
- `axis`: `vertical` (default) | `horizontal`

**SVG Output:**
- Grid with dotted center line (mirror axis)
- Left side: filled cells forming a pattern
- Right side: empty grid
- Solution SVG: both sides filled

## 6. Theme System

### Theme Manifest (manifest.yaml)

```yaml
name: "Dinosaurier"
slug: dinos
target_age: "4-8"
assets:
  border: border.svg              # Page border frame
  corners:                         # Corner decorations
    - corner-tl.svg
    - corner-tr.svg
    - corner-bl.svg
    - corner-br.svg
  start_icon: icon-start.svg      # Maze start marker (optional)
  finish_icon: icon-finish.svg    # Maze finish marker (optional)
  decorations:                     # Random inline decorations
    - decorations/deco-01.svg
    - decorations/deco-02.svg
    - decorations/deco-03.svg
  title_page_bg: title-page-bg.svg
colors:
  primary: "#2D5F2D"
  secondary: "#8B4513"
  accent: "#FF6B35"
  grid_line: "#333333"
  grid_line_light: "#CCCCCC"
fonts:
  heading: "Fredoka One"          # Fun, rounded — good for kids
  body: "Nunito"
  puzzle: "JetBrains Mono"        # Monospace for grids
word_lists:                        # For Word Search engine
  easy:
    - "DINO"
    - "REX"
    - "FOSSIL"
    - "BONES"
  medium:
    - "TRICERATOPS"
    - "VELOCIRAPTOR"
    - "STEGOSAURUS"
```

### Compositing Rules

The `svg-composer.ts` assembles the final page SVG:

1. Start with a blank page at trim size + bleed
2. Place `border.svg` as the outermost layer
3. Place corner decorations at the four corners
4. Calculate the safe content area (inside margins)
5. Place the puzzle SVG centered in the content area
6. Optionally place 1–2 random decorations from the `decorations/` folder in empty spaces (margins, corners) — avoid overlapping the puzzle area
7. Add page number at bottom center
8. Add puzzle number/title at top center

**The puzzle SVG is never modified.** Only the decorative layers are theme-dependent.

### Minimal Theme

The `minimal` theme is the fallback — no decorations, clean black lines, white background. Used for adult puzzle books where aesthetics are clean/professional.

## 7. Book Configuration Schema

```yaml
# books/mazes-kids-4-6-dinos.yaml

meta:
  title: "50 Labyrinthe für kleine Dino-Fans"
  subtitle: "Rätselspaß für Kinder ab 4 Jahren"
  author: "Puzzle Forge"           # Or pen name
  language: de
  isbn: ""                         # Leave empty — KDP assigns one
  age_range: "4-6"

format:
  trim_size: "8.5x11"             # Inches — see kdp-specs.ts for valid sizes
  bleed: true                      # 0.125in bleed on all sides
  paper_color: white               # white | cream
  ink_type: bw                     # bw | color

theme: dinos                       # Must match a folder in themes/

seed: 42                           # Master seed for reproducibility — same seed = same book

content:
  - type: title-page

  - type: instructions
    text: |
      Finde den Weg vom Start (🟢) zum Ziel (⭐)!
      Viel Spaß beim Rätseln!

  - type: puzzle-section
    engine: maze
    count: 20
    difficulty: easy
    options:
      width: 8
      height: 8
    heading: "Leichte Labyrinthe"

  - type: puzzle-section
    engine: maze
    count: 20
    difficulty: medium
    options:
      width: 12
      height: 12
    heading: "Mittelschwere Labyrinthe"

  - type: puzzle-section
    engine: maze
    count: 10
    difficulty: hard
    options:
      width: 18
      height: 18
    heading: "Knifflige Labyrinthe"

  - type: solutions                # Auto-generated from all puzzle sections
    layout: grid                   # mini-solutions in a 2x3 grid per page
    heading: "Lösungen"
```

### Activity Mix Book Example

```yaml
# books/activity-mix-6-8-space.yaml

meta:
  title: "Weltraum Rätsel-Abenteuer"
  subtitle: "Labyrinthe, Wörterrätsel und mehr für Kinder 6-8"
  author: "Puzzle Forge"
  language: de
  age_range: "6-8"

format:
  trim_size: "8.5x11"
  bleed: true
  ink_type: bw

theme: space

seed: 123

content:
  - type: title-page

  - type: instructions
    text: |
      Dieses Buch steckt voller Rätsel aus dem Weltraum!
      Labyrinthe, Wörtersuche, Zahlenrätsel und mehr warten auf dich.

  # Interleaved puzzle types for variety
  - type: puzzle-section
    engine: maze
    count: 15
    difficulty: [easy, easy, medium, medium, hard]  # Distribution
    options:
      width: [10, 10, 14, 14, 18]
      height: [10, 10, 14, 14, 18]

  - type: puzzle-section
    engine: word-search
    count: 10
    difficulty: [easy, medium]
    options:
      gridSize: 12
      allowDiagonal: true
      allowReversed: false
      # Words loaded from theme word_lists

  - type: puzzle-section
    engine: math-pyramid
    count: 10
    difficulty: [easy, medium]
    options:
      rows: [3, 4]
      maxNumber: 50

  - type: puzzle-section
    engine: symmetry
    count: 8
    difficulty: easy
    options:
      gridSize: 10

  - type: solutions
    layout: grid
```

### Zod Validation Schema

Define in `src/schemas/book-config.ts`. Validate every YAML file on load. Fail fast with clear error messages. Required fields: `meta.title`, `format.trim_size`, `theme`, at least one `puzzle-section` in `content`.

## 8. KDP Specifications

### Trim Sizes (inches)

```typescript
const KDP_TRIM_SIZES = {
  "5x8":      { width: 5,    height: 8 },
  "5.25x8":   { width: 5.25, height: 8 },
  "5.5x8.5":  { width: 5.5,  height: 8.5 },
  "6x9":      { width: 6,    height: 9 },
  "7x10":     { width: 7,    height: 10 },
  "8x10":     { width: 8,    height: 10 },
  "8.5x11":   { width: 8.5,  height: 11 },
} as const;
```

### Bleed & Margins

- **Bleed:** 0.125 inches on all sides (top, bottom, left, right)
- **Safe margin (no text/important content):**
  - Inside (spine): 0.375 in (for books <101 pages) to 0.875 in (for 600+ pages)
  - Outside: 0.25 in
  - Top: 0.25 in
  - Bottom: 0.25 in
- **Minimum inside margin by page count:**
  - 24–150 pages: 0.375 in
  - 151–300 pages: 0.5 in
  - 301–500 pages: 0.625 in
  - 501–600 pages: 0.75 in
  - 601–828 pages: 0.875 in

### PDF Requirements

- Color space: Grayscale for B&W, RGB for color
- Resolution: 300 DPI minimum for images
- Fonts: Embedded or converted to paths
- No transparency (flatten before export)
- No annotations, form fields, or bookmarks
- PDF version: 1.3–1.7
- Single interior PDF file (all pages in one file)
- Page count must be even (if odd, add a blank page at the end)

### Page Numbering

- Title page: page 1, no visible number
- Content starts on page 3 (page 2 can be copyright/blank)
- Solutions section at the end
- Total page count should be reasonable: 80–120 pages is the sweet spot

## 9. CLI Interface

```bash
# Build a single book
puzzle-forge build <config.yaml> [--output <dir>] [--seed <number>]

# Build all books in a directory
puzzle-forge build-all <dir> [--output <dir>]

# Preview a single puzzle (opens SVG in browser)
puzzle-forge preview <engine> [--difficulty <level>] [--theme <name>]

# List available engines
puzzle-forge engines

# List available themes
puzzle-forge themes

# Validate a book config without building
puzzle-forge validate <config.yaml>
```

### Exit Codes

- `0`: Success
- `1`: Config validation error
- `2`: Engine generation error
- `3`: PDF rendering error

## 10. PDF Builder Pipeline

```
YAML Config
  → Zod Validation
  → For each content section:
      → Engine.generate(config) for each puzzle
      → Engine.validate(puzzle) — retry on failure
      → Composer.compose(puzzle.svg, theme) → themed page SVG
  → Collect all page SVGs + solution SVGs
  → Build HTML document (one <div class="page"> per page)
  → Inject CSS with @page rules (trim size, bleed, margins)
  → Puppeteer: page.pdf({ format, margin, printBackground: true })
  → Write PDF to output directory
  → Log: "✅ Built: {title} — {pageCount} pages — {outputPath}"
```

### Puppeteer PDF Settings

```typescript
await page.pdf({
  path: outputPath,
  width: `${trimWidth + 2 * bleed}in`,
  height: `${trimHeight + 2 * bleed}in`,
  margin: { top: 0, right: 0, bottom: 0, left: 0 },
  printBackground: true,
  preferCSSPageSize: true,
});
```

Margins are handled inside the HTML/CSS, not via Puppeteer margins — this gives us full bleed control.

## 11. Seeded Randomness

**All randomness must be seeded and reproducible.**

Use a seeded PRNG (e.g., `seedrandom` package or custom implementation). The master seed from the book config initializes the PRNG. Each puzzle gets a derived seed: `masterSeed + puzzleIndex`.

This means: same config + same seed = identical PDF output. This is critical for:
- Reproducible builds (regenerate exact same book after code changes)
- Debugging (reproduce a specific broken puzzle)
- Versioning (change seed = new edition of the same book)

## 12. Implementation Order

Build in this order. Each phase should be a working, testable increment.

### Phase 1: Foundation
1. Project setup (pnpm, TypeScript, tsup)
2. CLI scaffolding with Commander.js
3. YAML config loading + Zod validation
4. Seeded PRNG utility
5. SVG helper utilities (line, rect, circle, text, group)

### Phase 2: First Engine + PDF
6. Maze engine (Recursive Backtracking, rectangular only)
7. Maze solver + validation (BFS)
8. Solution page generation (mini maze with highlighted path)
9. Minimal theme (no decorations, clean lines)
10. SVG composer (puzzle + page frame + page number)
11. Puppeteer PDF renderer with KDP-compliant page settings
12. End-to-end: YAML → PDF of 50 mazes

### Phase 3: More Engines
13. Word Search engine
14. Sudoku engine (9×9 + 4×4 kids variant)
15. Math Pyramid engine
16. Symmetry/Mirror engine
17. Dot-to-Dot engine (with basic shape library)
18. Pattern Recognition engine
19. Number Search engine

### Phase 4: Theme System
20. Theme manifest loader
21. SVG composer extended: border, corners, decorations
22. Implement `dinos` theme as first full theme
23. Implement 2–3 more themes (princess, vehicles, space)

### Phase 5: Book Assembly Polish
24. Title page generation
25. Instructions page
26. Section headings between puzzle types
27. Solution section with grid layout (multiple mini-solutions per page)
28. Copyright page
29. Blank page insertion for even page count
30. `build-all` command for batch generation

## 13. Quality Checks

Before any PDF is written to output:
- [ ] Every puzzle has been validated as solvable
- [ ] Page count is even
- [ ] No text/content is within the unsafe margin zone
- [ ] PDF file size is under 650MB (KDP limit, but aim for <50MB)
- [ ] Trim size matches a valid KDP size
- [ ] All fonts are embedded or converted to paths
- [ ] Solutions match their puzzles (solution index === puzzle index)

## 14. Future Extensions (Not in Scope Now)

- Circular/hexagonal maze shapes
- Web app for custom puzzle generation
- Cover generator integration
- Crossword engine (requires clue database)
- Kakuro, Futoshiki, KenKen, Nonogram engines
- Multi-language word lists
- A/B testing different covers via KDP experiments
- Automatic KDP upload via scraping/API (if available)
