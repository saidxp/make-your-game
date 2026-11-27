# Make Your Game — Bomberman

A single-player browser game built with vanilla JavaScript, HTML, and CSS. Place a bomb, get clear of the blast, and use it to defeat enemies or break blocks that hide power-ups. Clear every enemy before time runs out to advance. The game has ten levels, each defined in a [JSON map](assets/maps/level1.json).

## Run locally

With Go 1.21 or newer and Bash installed, run this from the repository root:

```sh
bash run.sh
```

Open [http://localhost:8080](http://localhost:8080) and select **Start Game**. The Go server serves both the game and its scoreboard API, so there is no frontend build or second process to start. Press `Ctrl+C` in the terminal to stop the server.

| Control | Action |
| --- | --- |
| Arrow keys | Move around the maze |
| Space | Place a bomb |
| P | Pause or resume |

## How the game loop works

The [game loop](engine/core.js) uses `requestAnimationFrame`. Holding an arrow key does not move the player directly: the [input handler](engine/state.js) records which keys are down, and the next active frame reads that state.

1. The [player](components/player.js) reads the input, checks movement, and updates its HTML element with a CSS transform.
2. Bombs and enemies update using the same frame timestamp. The engine then removes spent bombs and defeated enemies from the active lists.
3. The engine checks whether the level is complete and requests the next frame. While paused, it keeps requesting frames but skips gameplay updates.

Movement and rendering happen in the browser. The [Go scoreboard](server/README.md) handles a separate job: saving submitted scores to a local JSON file and returning the rankings.
