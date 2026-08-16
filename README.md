# operator-site-workflow

Build, iteratively enhance, package, and share polished responsive frontend websites from a reference repository or setup description.

## What this skill does

Turns a GitHub repository, README, or setup description into a finished operator-facing website through short, auditable phases: inspect → design direction → scaffold → asset generation → layout → implementation → interaction → verification → checkpoint.

## When to use it

- Building a landing page or operator console from a repo
- Iteratively refining an existing site through small feature requests
- Packaging a workflow as a reusable skill for the community
- Creating a design system or asset library
- Publishing a checkpoint delivery with verified screenshots

## Example request

> "Build an operator site from the road4ai repo. It should show the stack, the setup commands, and the workflow in a terminal-inspired dark theme."

## Key principles

- Source repository is ground truth — do not invent capabilities
- Terminal-inspired dark design (graphite + signal emerald) when it reinforces the source
- Short phases with explicit verification before moving on
- Real commands, real links, no fabricated social proof

## Skill validation

```bash
python scripts/quick_validate.py operator-site-workflow
```

## License

MIT
