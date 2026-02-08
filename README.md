# Diagram Pipeline

A four-skill pipeline for creating information design diagrams in Adobe Illustrator via ExtendScript automation.

## How it works

The pipeline decomposes diagram creation into four specialized skills, each handling a distinct layer:

1. **Content Analysis** — What to show. Extracts the story, dimensions, and priorities from source material.
2. **Visual Encoding** — How to encode it. Maps dimensions to perceptual channels using Cleveland & McGill effectiveness research.
3. **Graphic Design** — How it looks. Designs the grid, type scale, color palette, and element styling using Gestalt, Lupton, and Müller-Brockmann principles.
4. **Illustrator Render** — Make it real. Translates the design spec into ExtendScript, executes in Illustrator, evaluates, and iterates.

An **orchestrator** skill routes requests through the pipeline and manages handoffs.

## Usage

Use the `/create-diagram` command or ask to create a diagram. The orchestrator will route your request through the pipeline automatically.

## Requirements

- Adobe Illustrator (macOS)
- Cowork desktop app
