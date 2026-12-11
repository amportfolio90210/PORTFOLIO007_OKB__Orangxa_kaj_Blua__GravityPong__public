# PORTFOLIO007_OKB__Orangxa_kaj_Blua__GravityPong__public

# Gravity Pong

A browser game in the style of Pong, with one twist: the ball falls under gravity, so it travels in arcs instead of straight lines. You have to aim and lob your shots, almost like volleyball. Gravity can also flip direction every time someone scores.

[+]
. Download the files in this directory to play the game.

. Get the password from the code owner. [#devNote : see ISKCON 2025 -> September entries]

## How to run it

The whole game is one file, `gravity-pong.html`, so there is nothing to install or build.

1. Double-click `gravity-pong.html`, or open it in any modern browser (Chrome, Edge, Firefox or Safari). In Chrome you can press Ctrl+O and pick the file.
2. Click **Start game** or press Space.

The game works offline. With an internet connection it loads the Rubik font from Google Fonts. Without one, it uses your system font.

## How to play

Each player has a paddle on one side of the court. Hit the ball back past your opponent's paddle to score. **The first player to 7 points wins.**

- **Gravity:** the ball is pulled toward the floor the whole time it moves, and it bounces off the floor and the ceiling.
- **Aiming:** where the ball meets your paddle sets its launch angle. Hit it near the edge for a steep lob, or near the middle for a flatter drive. Each hit also gives the ball some lift against gravity.
- **Speed:** the ball gets a little faster with every hit, up to a maximum.
- **Gravity flip:** when **Flip gravity on each point** is ticked, gravity reverses after every point, so the ceiling becomes the floor. The arrow in the middle of the court and the label under it show which way gravity is pulling.
- **Serve:** after each point the ball blinks briefly at the centre, then flies toward the player who lost the point.

## Controls

| Action | Keyboard | Touchscreen |
| --- | --- | --- |
| Move left paddle | W / S | Drag on the left half of the court |
| Move right paddle (2 players) | Up / Down arrows | Drag on the right half of the court |
| Start, serve, pause or resume | Space (P also pauses) | Start / Pause buttons |

## Game modes

- **1 player:** you play the left paddle against the computer. The computer works out where the ball's arc will arrive and moves to meet it.
- **2 players:** two people share one keyboard or touchscreen.

Switching modes ends the current game, and a new one starts at 0–0.

## Files

| File | What it is |
| --- | --- |
| `gravity-pong.html` | The game: page, styles and script in one file |
| `README.md` | This guide |

## Tweaking the game

The main settings are constants near the top of the `<script>` in `gravity-pong.html`:

- `G`: strength of gravity (default `520`)
- `WIN`: points needed to win (default `7`)
- `PH`: paddle height (default `96`)
- `BR`: ball radius (default `10`)
