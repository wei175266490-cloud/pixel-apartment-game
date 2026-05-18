# AGENTS.md

Instructions for AI agents working on PixelApartmentGame.

## Project Overview

PixelApartmentGame is a pixel-art apartment management simulation game built with Unity.

## Agent Workflow

1. Read `project/` docs to understand the game vision, GDD, and art direction.
2. Check `specs/` for system-level specifications before implementing any feature.
3. Tasks are defined in `tasks/` as individual YAML files and tracked in `task_manifest.yaml`.
4. Each agent persona is defined in `agents/` — use the appropriate persona for the task.

## Rules

- Follow the architecture defined in specs. If a spec doesn't exist for a system, write one first.
- Update task status in `task_manifest.yaml` when starting and completing work.
- Keep GDD and specs updated as design decisions change.
- All code should follow Unity C# conventions.
