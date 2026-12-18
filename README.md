# Rock Paper Scissors

A lightweight browser game where a player competes against a computer opponent. Each round uses the classic Rock–Paper–Scissors rules, with randomized bot moves, immediate results and cumulative score tracking.

[Report an issue](https://github.com/Phinix-Morgan/rock-paper-scissor/issues)

## Features

- Single-player gameplay against a randomized computer opponent.
- Rock, paper and scissors selections with image-based controls.
- Immediate win, loss or draw feedback.
- Independent player and bot score counters.
- One-click game reset.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Game controls, result message and scoreboard |
| CSS3 | Game layout and visual styling |
| JavaScript | Random move generation, round evaluation and state updates |
| Bootstrap 5.3.3 | Locally bundled layout, table and button styling |

## Getting started

### Prerequisites

- A modern web browser with JavaScript enabled.
- Git, if cloning the repository; alternatively, download and extract the GitHub ZIP.
- Python 3, only for the optional local HTTP server.

All game assets and Bootstrap dependencies are included in the repository. No npm installation, build step, API keys, environment variables, external service or backend is required.

### 1. Get the source

```bash
git clone https://github.com/Phinix-Morgan/rock-paper-scissor.git
cd rock-paper-scissor
```

### 2. Run locally

**Option A — open directly**

Open `index.html` in your browser. On Linux, you can use `xdg-open index.html` from the repository root.

**Option B — serve over HTTP**

```bash
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000` if Python is installed via the Python launcher.

Visit [http://localhost:8000](http://localhost:8000). Press `Ctrl+C` to stop the server.

## How to play

1. Select the image representing rock, paper or scissors.
2. The bot randomly chooses one of the same three moves.
3. Read the result displayed beneath the scoreboard: **You Win**, **Bot Win**, or **game draw**.
4. Play additional rounds to accumulate points.
5. Select **Reset Game** to reset both scores to zero and begin again.

The game has no fixed round limit. Reloading the page also resets the scores.

## Game rules

The table describes the result from the player's perspective.

| Player / Bot | Rock | Paper | Scissors |
| --- | --- | --- | --- |
| **Rock** | Draw | Lose | Win |
| **Paper** | Win | Draw | Lose |
| **Scissors** | Lose | Win | Draw |

A win awards one point to the winning side. A draw awards no points.

## How it works

```mermaid
flowchart TD
    A[Player selects a move] --> B[Bot selects a random move]
    B --> C{Compare moves}
    C -->|Same| D[Display draw]
    C -->|Player wins| E[Increment player score]
    C -->|Bot wins| F[Increment bot score]
    E --> G[Update scoreboard and result]
    F --> G
    D --> H[Wait for next move]
    G --> H
```

`p3.js` selects the bot's move using `Math.random()`, compares it with the player's choice, updates the winning score, and renders the result. Scores are held in JavaScript variables for the current page session; no persistent storage is used.

## Project structure

```text
rock-paper-scissor/
├── index.html    # Game interface and scoreboard
├── p3.js         # Round logic, score updates and reset
├── p3.css        # Custom game styling
├── images/      # Rock, paper and scissors images
├── css/         # Bundled Bootstrap CSS assets
├── js/          # Bundled Bootstrap JavaScript assets
└── README.md
```

## Manual verification

| Check | Expected behavior |
| --- | --- |
| Open the game | Both scores start at zero. |
| Select any move | One result is displayed for the round. |
| Win or lose a round | Only the winning side's score increases by one. |
| Draw a round | Neither score changes. |
| Select Reset Game | Scores return to zero and the prompt resets. |
| Refresh the page | A new session begins with zero scores. |

Bot outcomes are randomized; repeat rounds to observe all three result types.

## Deployment

Publish the repository root as a static site with `index.html` as its entry point. For GitHub Pages, select the branch containing the site and the root (`/`) folder under **Settings → Pages**. Keep the image and Bootstrap directories intact.

## Limitations

- The opponent uses random moves rather than adaptive AI.
- The bot's exact move is logged to the browser developer console, not shown in the game interface.
- Scores are not saved between page sessions.
- The current image-based move controls are click-driven and do not implement dedicated keyboard interaction.

If the layout or images are missing, verify that `images/`, `css/`, `js/` and `p3.css` are available at their original relative paths.

## License

The original project documentation identifies the MIT License. A standalone project license file has not yet been included. Bundled Bootstrap assets retain their upstream license notices.
