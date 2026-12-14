# Star Drift

A fast arcade space shooter that runs in your browser. Dodge and shoot falling rocks and darts, fight a boss every third wave, grab power-ups, and beat your own top five scores. Built with HTML5 canvas and plain JavaScript, with no frameworks and no build step.

Play it now: https://start-drift.vercel.app

## How to play

Your ship fires automatically. Your job is to steer, dodge, and survive.

Controls:

- Move: Arrow keys or WASD
- Touch devices: drag your finger anywhere on the game
- Pause or resume: P or Esc, or the Pause button
- Mute or unmute: M, or the Sound button
- Start or restart: Start button or Enter

Goal: survive as long as you can and score as many points as possible.

## Game rules

- You start with 3 lives and can hold at most 5.
- Touching a rock, a dart, the boss, or a boss bullet costs 1 life.
- After a hit you are protected for about 1.5 seconds.
- When your lives reach 0, the game is over.
- A new wave starts about every 18 seconds, and enemies get faster and more frequent.
- From wave 3, your ship fires two bullets at a time.
- A boss appears on every third wave. Shoot it until its health bar is empty to earn bonus points and an extra life.
- The game pauses by itself when you switch to another browser tab.

Scoring:

- Rock: 10 points plus its size
- Dart: 15 points
- Boss: 200 points plus 20 times the wave number

## What is in the game

- Your ship: a small teal spaceship that auto-fires.
- Rocks: grey and slow, they take 2 to 4 hits.
- Darts: red and fast, they sway side to side and die in 1 hit.
- Boss: a large red ship with a health bar that fires 3 bullets in a spread.
- Boss bullets: small orange dots. You cannot shoot them, only dodge them.
- Power-ups, dropped by destroyed enemies. Fly into the letter to collect it:
  - R, rapid fire: double fire rate for about 8 seconds
  - S, shield: blocks one hit, lasts up to 10 seconds
  - Plus sign, extra life: adds one life up to the maximum of 5
- Sound effects for shooting, explosions, hits, and pickups.
- A top five leaderboard saved on your device.

## Run it on your computer

You need only a web browser.

Option 1, the quickest: double-click index.html. The game opens in your browser.

Option 2, a local server, which is needed if you add the PWA files:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

Option 3, VS Code: install the Live Server extension, right-click index.html, and choose Open with Live Server.

## Project structure

```
star-drift/
  index.html       the entire game: HTML, CSS, and JavaScript
  README.md        this guide
  manifest.json    optional, makes the game installable as an app
  sw.js            optional, service worker for offline play
  icon-192.png     optional, app icon
  icon-512.png     optional, app icon
```

The only required file is index.html. The browser loads it, and the JavaScript at the bottom starts the game.

## How it works

1. The browser downloads index.html and builds the page around one canvas.
2. The script sets up the game and starts a loop with requestAnimationFrame.
3. About 60 times a second the loop measures the time since the last frame and runs the update.
4. The update moves the ship, fires bullets, spawns enemies and the boss, checks collisions, and adjusts the score and lives.
5. The draw step paints everything onto the canvas.
6. Keyboard, touch, and button events change the input state or the game state.
7. When lives reach 0, the score goes into the top five, which is saved in the browser's local storage.

Game states: ready, play, paused, and over.

Collision detection uses circles. Two objects touch when the distance between their centers is smaller than the sum of their radii.

## Tech stack

- HTML5, CSS3, and JavaScript with no frameworks or libraries
- Canvas 2D for drawing
- Web Audio API for sound effects
- Pointer and keyboard events for controls
- localStorage for saved scores
- Git and GitHub for version control
- Vercel for hosting, with GitHub Pages as a backup

There is no backend, database, or external API.

## Deploy your own copy

1. Put index.html in a GitHub repository.
2. Go to vercel.com, sign in with GitHub, and import the repository.
3. Leave the build settings empty and click Deploy.

After this, every git push updates the live site automatically.

To update the game after making changes:

```bash
git add .
git commit -m "Describe your change"
git push
```

If git says there is nothing to commit, save the file first and check with git status.

## Make it installable (optional)

Add manifest.json, sw.js, and the two icons to the same folder as index.html, link the manifest in the head of index.html, and register the service worker. After deploying, open the live link on your phone and choose Add to Home Screen. The service worker needs HTTPS, which Vercel provides.

## Known limits

- High scores are stored per device and can be edited by the player.
- Everything is in one file, with many global variables.
- There are no automated tests.

## Future improvements

- A shared online leaderboard with a backend that validates scores
- Splitting the code into modules for input, entities, rendering, and audio
- A fixed timestep and object pooling
- Difficulty modes and new enemy types

## Author

Built by Sanjana C M. GitHub: https://github.com/sanjanacm
