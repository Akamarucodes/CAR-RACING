# Neon City: Overdrive

![Neon City: Overdrive — a Three.js arcade racer](docs/banner.webp)

A browser-based 3D arcade racer set across six neon districts, including Old Lucknow Nights and Frost Pass. The upgraded build expands the garage to ten vehicles, adds new career events and rivals, and keeps the race, traffic, time-trial, police and stunt challenges alongside a richer career and daily challenge.

<p align="center">
  <a href="https://akamarucodes.github.io/CAR-RACING/"><strong>▶ Play Neon City: Overdrive</strong></a>
</p>

## At a glance

| | |
|---|---|
| Platform | Modern browser with WebGL and JavaScript modules; keyboard, gamepad or touch |
| Built with | HTML, CSS, JavaScript and Three.js 0.160.0 |
| Rendering | Three.js, EffectComposer, Unreal Bloom, FXAA or 4× MSAA, and four graphics levels up to Ultra |
| Audio | Web Audio API: a synthesized soundtrack, a physical engine model with a different voice per vehicle, and an option to play your own audio file |
| Dependencies | Three.js and fonts loaded from jsDelivr; no build step |
| Hosting | GitHub Pages |
| Career | Six districts, three events per district, boss duels and daily challenge |
| Garage | 10 selectable vehicles, from superbikes and rickshaws to hypercars and endurance racers |

## Screenshots

Captured in headless Google Chrome at 1280 × 800 on 7 December 2026, from this repository's `index.html` with Three.js 0.160.0 and the fonts served from local copies. Each run reported no page errors; the only console output was a GPU driver performance warning.

### Main menu and garage

| Main menu | Garage |
|---|---|
| ![Neon City: Overdrive main menu with Career, Quick play, Daily challenge, Garage and Settings](docs/screenshots/menu.png) | ![Neon City: Overdrive garage showing Falcon GT stats, upgrades, paint and underglow](docs/screenshots/garage.png) |

### Start line countdown

![Neon City: Overdrive at the start line during the race countdown](docs/screenshots/race.png)

### Racing against rivals

Five AI rivals on the road. The race HUD shows position, elapsed time, distance, speed, the drift indicator and the slipstream callout.

![Neon City: Overdrive race with rivals, slipstream callout and draft indicator](docs/screenshots/race-live.jpg)

### Traffic, time trial and police

| Traffic Survival | Time Trial |
|---|---|
| ![Traffic Survival with the score, three lives and distance in the corner](docs/screenshots/traffic-live.jpg) | ![Time Trial with the clock and distance left in the corner](docs/screenshots/trial-live.jpg) |

![Police chase with the escape timer and takedown count in the corner](docs/screenshots/police-live.jpg)

## Game modes

**Career** has six districts of three events each, and each district ends with a boss duel. Events unlock in order once the previous one has at least one star. Each event awards up to three stars, so the full career is 54 stars. The bosses are King Blaze, Rex, Bablu Bhai, Nova Zero, Frostbite and finally The Phantom.

**Quick play** lets you run any single mode, in any district or across all of them:

| Mode | What to expect |
|---|---|
| **Race** | Beat five AI rivals to the finish line. Choose Easy, Normal or Hard rivals and a Sprint 3 km, Classic 5.4 km or Grand Prix 9 km distance |
| **Traffic** | Endless traffic with three lives. Near-misses multiply your score; three hits end the run |
| **Time trial** | Open road with boost pads and ramps. Race your own ghost over the selected distance |
| **Police** | Survive a 90-second chase. Ram cops while boosting to take them out |
| **Stunt run** | 60 seconds of ramps. Roll, drift and fly for points |

**Daily challenge** is one mode with a new goal every day. Meeting a goal for the first time that day awards 1,500 coins.

## The garage

The upgraded garage holds ten vehicles. Each has its own top speed, acceleration, grip and toughness, its own model and its own engine sound.

| Car | Top speed | Character |
|---|---:|---|
| Falcon GT | 300 km/h | Balanced all-rounder; turbo six with a mid-range growl and turbo whistle |
| Viper X | 350 km/h | Very fast, heavier steering; high, shrieking V10 |
| Titan V8 | 285 km/h | Strong launch, shrugs off hits; deep, lumpy V8 burble |
| Phantom F1 | 375 km/h | Fastest car, but fragile; high-revving racing engine |
| Toofan Auto | 260 km/h | The legendary turbo rickshaw; quick acceleration and grip; single-cylinder put-put |
| Bijli 1000 | 345 km/h | Superbike that slips through gaps; supercharged inline-four with an H2R-style whine |
| Garuda EV | 385 km/h | Dual-motor electric hypercar |
| Agni GT-R | 335 km/h | AWD twin-turbo launch beast |
| Shikari LMP | 395 km/h | Endurance prototype racer |
| Yodha 4x4 | 295 km/h | Armored cyber-enforcer |

### Vehicle models

Vehicles are built in code with beveled bodies, clearcoat paint, glass with interiors, detailed wheels and per-vehicle extras, then merged into a handful of draw calls each. The bike has a tucked rider in leathers, and the rickshaw has its own body, hood, bench and arched wheels.

| Bijli 1000 | Toofan Auto |
|---|---|
| ![Bijli 1000 superbike from four angles](docs/screenshots/bike.png) | ![Toofan Auto rickshaw from four angles](docs/screenshots/rickshaw.png) |

### Engine sound

Each engine is synthesized from a physical model of firing pulses ringing through exhaust pipes, recorded as four loops at different revs and crossfaded and pitched to the live rpm. The game models gears, clutch slip off the line, a rev limiter, turbo blow-off and exhaust crackle, and each vehicle has its own character:

| Vehicle | Sound |
|---|---|
| Falcon GT | Turbo straight-six: mid-range growl, turbo whistle, blow-off and crackle |
| Viper X | Naturally aspirated V10: thin, high, shrieking |
| Titan V8 | Two exhaust banks for a lumpy burble, rough idle, supercharger whine |
| Phantom F1 | High-revving racing engine |
| Toofan Auto | Single cylinder: separate thumps, tinny mid-range, valve tick |
| Bijli 1000 | Supercharged inline-four: rising supercharger whine, flutter on lift, rasp, idle rattle |

Coins won in races buy four upgrades for the selected car: **Engine** (top speed), **Nitro** (boost lasts longer), **Handling** (sharper steering) and **Armour** (tougher). Paint and underglow colours can be changed in the garage.

## On the road

- The game opens on a TAP TO START screen. Browsers block sound until you interact, so the first tap or key press starts the music.
- A race starts with a three-light countdown before the car is released.
- Drifting builds a boost; releasing a drift gives a short burst. Press the drift key in the air to barrel roll.
- Nitro is held with Space and drains a boost bar.
- In Stunt run, rolling in the air scores bonus points on landing.
- Green pickups add a shield, up to three. Each shield absorbs one crash.
- Near-misses and drifts build a combo and add to your score.
- Best scores, best times and career progress are saved in your browser's local storage. Settings → Reset progress clears them.

## Settings

| Setting | Options |
|---|---|
| Music volume and sound effects | Sliders |
| Soundtrack | Match the district, Overdrive, Midnight Drive, Nawab Nights, or your own audio file |
| Graphics | Auto, Ultra (advanced), High, Medium or Low. See [Graphics levels](#graphics-levels) |
| Resolution scale | Slider from 0.5× to 1.5× |
| Anti-aliasing | Auto, Off, FXAA or MSAA 4× |
| Motion blur and bloom glow | Toggles |
| Camera | Chase, High, Bumper or Cinematic |
| Steering sensitivity | Slider |
| Auto accelerate | On or off |
| Tilt steering and vibration | Touch devices only (experimental) |
| Fullscreen | Toggle |

### Graphics levels

Auto picks Medium on touch devices and High on desktops and never picks Ultra. Choose Ultra yourself if your device can handle it.

| | Low | Medium | High | Ultra |
|---|---|---|---|---|
| Resolution | 0.85× | 1.3× | 2× | 2× (at least 1.4×) |
| Edge smoothing | none | none | FXAA | 4× MSAA |
| Bloom glow and colour grading | off | on | on | on |
| Wet-road reflections | off | on | on | on, plus mirrored cars |
| Rain and particles | 350 | 800 | 1,500 | 2,600 |
| Texture filtering | 1× | 4× | 8× | 16× |
| Motion-blur samples | 3 | 5 | 5 | 9 |
| Headlight beams, chromatic aberration and film grain | no | no | no | yes |

## Controls

| Input | Action |
|---|---|
| ← / A and → / D | Steer |
| ↑ / W | Accelerate |
| ↓ / S | Brake |
| Space | Nitro |
| Shift or X | Drift; release for a boost |
| H | Horn |
| C | Change camera |
| M | Toggle music |
| N | Toggle sound effects |
| P or Esc | Pause or resume |
| R | Restart the current event |
| Q | Return to the menu |

Gamepad: left stick steers, RT accelerates, LT brakes, A nitro, X drift and Start pauses. On touch screens, the on-screen pad provides steering, DRIFT, NITRO and BRAKE buttons.

## How it works

The city, road details, signs, vehicles and weather effects are built in the browser. Each frame the game loop updates the player car, rivals, traffic, pickups, police and the HUD, then renders the scene with post-processing (bloom, colour grading, motion blur and anti-aliasing, depending on the graphics level).

```mermaid
flowchart LR
  A["Procedural city and districts"] --> D["Three.js scene"]
  B["Cars, rivals, traffic and police"] --> D
  C["Keyboard, gamepad and touch input"] --> E["Game update loop"]
  D --> E
  E --> F["Camera and HUD"]
  E --> G["EffectComposer and bloom"]
  F --> H["Browser canvas"]
  G --> H
```

## Run it locally

The game is a single HTML file. Serve the repository folder rather than opening the file directly:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

An internet connection is needed because Three.js and the fonts are loaded from jsDelivr.

## Project layout

| Path | What it contains |
|---|---|
| `index.html` | Complete game: scene, vehicles, audio, controls, career and game logic |
| `docs/banner.webp` | Project banner |
| `docs/screenshots/` | Gameplay, menu and vehicle captures used in this README |

## Known limits

- Performance depends on the device's WebGL support and graphics hardware. Ultra is the most demanding level.
- Engine sounds are synthesized, not recordings, so they approximate each engine rather than reproduce it.
- Existing screenshots are retained from the earlier build and may not show the new garage vehicles or expanded districts.
- Three.js and the fonts are loaded from jsDelivr, so the first load needs an internet connection.
- Tilt steering and vibration are experimental and only apply on touch devices.
- This repository does not include a license file yet.
