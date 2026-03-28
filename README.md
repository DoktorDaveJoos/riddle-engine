# Puzzle Forge 🧩

CLI tool that algorithmically generates print-ready puzzle books for Amazon KDP.

**One command, one YAML file → one print-ready PDF.**

```bash
npx puzzle-forge build books/mazes-kids-4-6-dinos.yaml --output output/
```

## What It Does

Puzzle Forge takes a declarative YAML book configuration and generates a complete, print-ready PDF puzzle book — algorithmically generated puzzles, themed page layouts, and KDP-compliant formatting. No AI in the puzzle generation loop. Every puzzle is mathematically guaranteed to be solvable.

## Puzzle Engines

| Engine | Description | Ages |
|---|---|---|
| **Maze** | Recursive backtracking — perfect mazes with exactly one solution | 4+ |
| **Sudoku** | 4×4, 6×6, and 9×9 grids with unique solutions | 6+ |
| **Word Search** | Configurable grid with diagonal/reversed options | 6+ |
| **Dot-to-Dot** | Connect numbered dots to reveal shapes | 4+ |
| **Math Pyramid** | Zahlenmauern — addition/multiplication pyramids | 6+ |
| **Number Search** | Find number sequences in a grid | 8+ |
| **Pattern Recognition** | Complete the shape sequence (multiple choice) | 4+ |
| **Symmetry Drawing** | Mirror a pattern across an axis | 4+ |

## Theme System

Puzzles are wrapped in swappable SVG themes — borders, corner decorations, icons, and color schemes:

- `minimal` — Clean lines, no decorations (default)
- `dinos` — Dinosaur-themed for young kids
- `princess` — Castle & crown themed
- `vehicles` — Cars, trucks, planes
- `space` — Rockets, planets, stars
- `ocean` — Fish, waves, submarines

Themes are pure SVG asset folders with a `manifest.yaml`. Easy to create new ones.

## Book Configuration

Books are defined as YAML files:

```yaml
meta:
  title: "50 Labyrinthe für kleine Dino-Fans"
  subtitle: "Rätselspaß für Kinder ab 4 Jahren"
  language: de
  age_range: "4-6"

format:
  trim_size: "8.5x11"
  bleed: true
  ink_type: bw

theme: dinos
seed: 42

content:
  - type: title-page
  - type: puzzle-section
    engine: maze
    count: 50
    difficulty: easy
    options:
      width: 8
      height: 8
  - type: solutions
    layout: grid
```

## Tech Stack

- **TypeScript** (strict mode) — Node.js 20+
- **Puppeteer** — Headless Chrome for pixel-perfect PDF rendering
- **Commander.js** — CLI framework
- **Zod** — Config validation
- **Seeded PRNG** — Reproducible builds (same seed = same book)

## CLI

```bash
# Build a single book
puzzle-forge build <config.yaml> [--output <dir>] [--seed <number>]

# Build all books in a directory
puzzle-forge build-all <dir> [--output <dir>]

# Preview a single puzzle
puzzle-forge preview <engine> [--difficulty <level>] [--theme <name>]

# List engines & themes
puzzle-forge engines
puzzle-forge themes

# Validate config without building
puzzle-forge validate <config.yaml>
```

## Core Principles

1. **Every puzzle is validated as solvable** — unsolvable puzzles are rejected and regenerated
2. **All randomness is seeded** — same config + same seed = identical PDF
3. **KDP-compliant output** — correct trim sizes, bleed, margins, even page counts
4. **Themes never touch the puzzle** — decorations are layered around, never on top of puzzle content

## Getting Started

```bash
pnpm install
pnpm build
puzzle-forge build books/mazes-kids-4-6-dinos.yaml --output output/
```

## License

MIT
