# 🎈 Balloon Game

A small browser arcade game: pop the balloons before they float off the top of the screen.
The game runs on [p5.js](https://p5js.org/) in the browser and comes with a tiny **Node.js / Express** backend that records gameplay statistics.

![Gameplay screenshot](gameScreenshot.png)

## How to play

- Click a balloon to pop it.
- If a blue, green or yellow balloon reaches the top of the screen, the game is over.
- Click anywhere on the "You Lose" screen to start again. Your best score is kept as the **Record**.
- Once your score passes 1000, the balloons rise twice as fast.

| Balloon | Points | Notes |
|---|---|---|
| 🔵 Blue (common) | +1 | Appears most often |
| 🟢 Green (rare) | +10 | Smaller |
| 🟡 Yellow (super rare) | +50 | Smallest, hardest to hit |
| 🟣 Purple (random) | −50 to +100 | A gamble |
| ⚫ Black (bad) | −30 | Leave it alone |

Purple and black balloons do not end the game when they fly away.

## Tech stack

- **JavaScript (ES6 classes)**: every balloon type extends a common `CommonBalloon` class and overrides `burst()` with its own scoring rule
- **p5.js**: drawing and the game loop (`setup()` / `draw()`)
- **Node.js + Express**: serves the game and exposes a REST endpoint
- **Fetch API**: the client sends statistics to the server every 5 seconds

## Statistics API

`POST /statistics` takes a JSON body and appends it as one line to `statistics.txt`:

```json
{"commonBurst":15,"rareBurst":4,"superRareBurst":2,"randomBurst":2,"badBurst":0,"score":196,"record":196}
```

## Run locally

Requires [Node.js](https://nodejs.org/) (version 18 or newer).

```bash
git clone https://github.com/TKartoshka/BalloonGame.git
cd BalloonGame
npm install
npm start
```

Then open <http://localhost:3000> in your browser.

## Project structure

```
├── index.html       # Loads p5.js and the game
├── balloonGame.js   # Game logic: Game class and balloon classes
├── index.js         # Express server and the /statistics endpoint
├── statistics.txt   # Collected gameplay statistics
└── package.json
```

## Possible improvements

- Store statistics in a database (e.g. SQLite) instead of a text file
- Show a leaderboard with the best scores from the statistics
- Rewrite the client in TypeScript

## Author

Tymur Krietov, HTL St. Pölten (Informatik)
