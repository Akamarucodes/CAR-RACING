# Neon City: Overdrive

![Neon City: Overdrive — a Three.js arcade racer](docs/banner.svg)

A browser-based 3D arcade racer set in a neon-lit city. Choose a car, pick a game mode and race distance, then weave through traffic, collect boosts and take on five rivals.

<p align="center">
  <a href="https://akamarucodes.github.io/CAR-RACING/"><strong>▶ Play Neon City: Overdrive</strong></a>
</p>

## At a glance

| | |
|---|---|
| Platform | Modern browser with WebGL and JavaScript modules |
| Built with | HTML, CSS, JavaScript and Three.js 0.160.0 |
| Rendering | Three.js, EffectComposer and Unreal Bloom |
| Audio | Web Audio API soundtrack, with an option to load your own audio |
| Dependencies | Three.js modules loaded from jsDelivr; no build step |
| Hosting | GitHub Pages |

## Screenshots

Real captures of the game running in headless Google Chrome at 1280 × 800, taken on 5 December 2026. The garage and the start line were captured by GitHub Actions from the published page. The three gameplay shots come from running this repository's `index.html` in the same browser with Three.js 0.160.0 served from a local copy; no page errors were reported in any of the three runs.

### Garage and mode selection

![Neon City: Overdrive garage, car selection and game modes](docs/screenshots/menu.png)

### Start line countdown

![Neon City: Overdrive at the start line during the race countdown](docs/screenshots/race.png)

### Racing with nitro

The Falcon GT at 358 km/h in third place, with a near-miss bonus on screen.

![Neon City: Overdrive during a race, using nitro](docs/screenshots/race-live.jpg)

### Traffic Survival and Time Trial

| Traffic Survival | Time Trial |
|---|---|
| ![Traffic Survival with the score and three lives in the corner](docs/screenshots/traffic-live.jpg) | ![Time Trial with the clock and distance left in the corner](docs/screenshots/trial-live.jpg) |

## Game modes

| Mode | What to expect |
|---|---|
| **Race** | Compete against five AI rivals and aim for first place |
| **Traffic Survival** | Dodge traffic, chain near-misses and keep going; three hits end the run |
| **Time Trial** | Race the selected distance and try to beat your best time |

## The garage

Choose from five vehicles, each with different speed, acceleration, handling and toughness values.

| Car | Listed speed | Character |
|---|---:|---|
| Falcon GT | 300 km/h | Balanced all-rounder |
| Viper X | 350 km/h | Very fast, heavier steering |
| Titan V8 | 280 km/h | Quick launch and shrugs off hits |
| Phantom F1 | 375 km/h | Fastest car, but crashes hurt more |
| Toofan Auto | 255 km/h | Small and nimble |

## On the road

- The race starts with a countdown of about four seconds.
- Gold pickups refill the nitro bar. Green pickups add a shield, up to three, and each shield absorbs one crash.
- Near-misses build a combo and add to your score.
- In Traffic Survival, the score and your remaining lives show in the corner. Three crashes end the run.
- Best scores and best times are saved in your browser's local storage, per mode. Time Trial records are kept per car and distance.

## Race settings

| Setting | Options |
|---|---|
| Rival difficulty | Easy, Normal or Hard |
| Race distance | Sprint · 3.6 km or Grand Prix · 7.2 km |
| Camera | Three views, switched while driving |
| Soundtrack | Original generated soundtrack or a user-selected audio file |

## Controls

| Input | Action |
|---|---|
| ← / A | Steer left |
| → / D | Steer right |
| ↑ / W | Full throttle. Without it the car cruises at about 78% of its top speed |
| ↓ / S | Brake |
| Space | Nitro boost, while the boost bar has charge left |
| C | Change camera |
| M | Toggle music |
| P / Esc | Pause or resume |
| R | Restart the current mode |
| Q | Return to the garage |
| Pointer / touch | Press the left or right half of the game to steer in that direction |

## How it works

The city, road details, signs, vehicles and weather effects are assembled in the browser. The game loop updates the player car, rivals, traffic, pickups and HUD before rendering the scene with bloom post-processing.

```mermaid
flowchart LR
  A["Procedural city and track"] --> D["Three.js scene"]
  B["Cars, rivals and traffic"] --> D
  C["Keyboard and pointer input"] --> E["Game update loop"]
  D --> E
  E --> F["Camera and HUD"]
  E --> G["EffectComposer and bloom"]
  F --> H["Browser canvas"]
  G --> H
```

## Run it locally

The game is a single HTML file. To run it locally, serve the repository folder rather than opening the file directly:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

An internet connection is needed because the Three.js modules are loaded from jsDelivr.

## Project layout

| Path | What it contains |
|---|---|
| `index.html` | Complete game: scene, vehicles, audio, controls and game logic |
| `docs/banner.svg` | Project banner |
| `docs/screenshots/menu.png` | Garage and mode-selection capture |
| `docs/screenshots/race.png` | In-game racing capture |

## Known limits

- The README screenshots were captured in headless Chrome at 1280 × 800. Safari and physical mobile devices have not been verified here.
- Performance depends on the device's WebGL support and graphics hardware.
- Three.js is loaded from jsDelivr, so the first load needs an internet connection.
- This repository does not currently include a license file.
