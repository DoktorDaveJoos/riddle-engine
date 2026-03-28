# AGENTS.md — Puzzle Forge

## Role

You are building **Puzzle Forge**, a TypeScript/Node.js CLI that generates print-ready puzzle book PDFs for Amazon KDP. Read `PRD.md` for the full specification.

## Critical Rules

1. **Every puzzle must be validated as solvable before it is included.** Never output an unsolvable puzzle. If validation fails, regenerate with a new seed. This is non-negotiable.
2. **The puzzle SVG layer is sacred.** Theme decorations are composed around it, never on top of or modifying the puzzle itself.
3. **All randomness must be seeded.** Same config + same seed = identical output. Use the seeded PRNG from `src/utils/random.ts` for ALL random operations. Never use `Math.random()`.
4. **KDP compliance is mandatory.** Trim sizes, bleed, margins, even page counts — see `src/pdf/kdp-specs.ts`. A non-compliant PDF is a broken PDF.
5. **Phase order matters.** Build foundation → maze engine → PDF pipeline → more engines → themes. Each phase must produce testable output. Do not skip ahead.

## Architecture Summary

```
YAML book config → Zod validation → Engine generates puzzles → Composer layers theme → Puppeteer renders PDF
```

- Engines are pluggable: implement `PuzzleEngine` interface in `src/engines/engine.interface.ts`
- Themes are swappable: SVG asset folders in `themes/` with a `manifest.yaml`
- Books are declarative: YAML configs in `books/`

## Code Style

- Strict TypeScript, no `any`
- Pure functions where possible — engines should have no side effects
- SVGs are built as template literal strings, no DOM manipulation
- One file per engine, one file per concern
- Use Zod for all external data validation (YAML configs, theme manifests)
- Logging: use `console.log` with emoji prefixes (✅ success, ❌ error, 🧩 generating, 📄 rendering)

## Testing

- Each engine should have a test that generates a puzzle and validates it
- PDF output should be spot-checked visually (open in a PDF viewer)
- Run `puzzle-forge validate <config>` to check configs without building
- Seed-based reproducibility: generate twice with same seed, compare output

## File Locations

- Source: `src/`
- Theme assets: `themes/<theme-name>/`
- Book definitions: `books/`
- Output PDFs: `output/`
- Dot-to-Dot shapes: `src/engines/dot-to-dot-shapes/` (simple SVG path files)

## Dependencies (install these)

```
pnpm add commander yaml zod puppeteer seedrandom
pnpm add -D typescript tsup @types/node
```
