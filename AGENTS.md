# AGENTS.md

pele is a Rust port of Pele: Mermaid text to static SVG.

## Context

- `PORT_STATUS.json` tracks what is ported. Read `UPSTREAM.md` before changing ported code or
  pulling an upstream fix.
- zebrilus carries pele as the git subtree `libs/pele`.

## Scope

- pele renders the diagram families `UPSTREAM.md` lists, with no JavaScript engine, DOM or
  browser. Any other family returns an `unsupported-diagram` error.
- It builds on its own: no dependency on a crate of a program that uses it, and no path outside
  this repo.
