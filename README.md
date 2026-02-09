# Diagram Pipeline

A pipeline for creating information design diagrams, with two rendering backends: Adobe Illustrator (ExtendScript) and SVG (no dependencies).

## How it works

The pipeline decomposes diagram creation into specialized skills, each handling a distinct layer:

1. **Content Analysis** — What to show. Extracts the story, dimensions, and priorities from source material.
2. **Visual Encoding** — How to encode it. Maps dimensions to perceptual channels using Cleveland & McGill effectiveness research.
3. **Graphic Design** — How it looks. Designs the grid, type scale, color palette, and element styling using Gestalt, Lupton, and Muller-Brockmann principles.
4. **Render** — Make it real. Two options:
   - **Illustrator Render** — Translates the design spec into ExtendScript, executes in Illustrator, evaluates, and iterates. Requires Adobe Illustrator on macOS.
   - **SVG Render** — Generates SVG markup directly. No app dependencies. Optionally converts to PNG via cairosvg.

An **orchestrator** skill routes requests through the pipeline, selects the appropriate renderer, and manages handoffs.

## Usage

Use the `/create-diagram` command or ask to create a diagram. The orchestrator will route your request through the pipeline automatically and choose the appropriate renderer.

## Requirements

- **Illustrator path:** Adobe Illustrator (macOS) + Cowork desktop app
- **SVG path:** Cowork desktop app only (optionally `cairosvg` for PNG export)
