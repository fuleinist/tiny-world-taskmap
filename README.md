# tiny-world-taskmap

> Task dependencies visualized as terrain.

## Concept

Sprint backlog and task dependencies become a navigable 3D landscape. Each task is a tile. Dependency edges are paths and bridges between them. Status is encoded as terrain:

| Status    | Terrain     |
|-----------|-------------|
| Done      | Smooth road with grass |
| In flight | Raised terrain with scaffolding |
| Blocked   | Water or lava |
| Backlog   | Default grass |
| Failed    | Lava tile |

## How it works

- Tasks auto-import from Linear, Jira, GitHub Issues, or plain JSON
- Agents mark tasks done by "paving" the tile (placing a road on top)
- Blocked tasks show as water â€” agents can bridge across when resolved
- Panning the world = navigating the sprint; zooming = seeing scope

## Integrations

- GitHub Issues â†’ JSON â†’ world import
- Linear API â†’ world sync
- Webhook: push event â†’ update affected tiles

## Tech stack

- [tiny-world-builder](https://github.com/jasonkneen/tiny-world-builder) as the renderer
- Agent tool SDK: [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit)
- Node.js sync worker for API imports

## Status

Early ideation â€” see [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit) for the underlying SDK.