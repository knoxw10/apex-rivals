# Apex Rivals

**Play it in your browser: https://knoxw10.github.io/apex-rivals/**

No download or sign-in needed. Works on computers, phones and tablets, with keyboard, gamepad or touch.

A 3D racing game that runs in any modern browser. It's one self-contained `index.html` with no libraries, images or downloads.

- **Eight classes of car.** Grand Prix (open-wheel, downforce, DRS and ERS), Stock Car (heavy, big slipstream), GT Sports (winged coupes), Street Cars, Superkart, Race Truck (5 tonnes, limited to 160 km/h), Drift Coupe and Pro Drag.
- **Street Cars.** Ten original road-car designs from invented makes race each other with balanced performance: the Ostra Vela Sport hot hatch, Kessler Arden S sports sedan, Varenna Fulmine supercar, Hadley Bravado V8 muscle car, Aoki Kite roadster, Talvor Brisca SUV, Bakker Haulmax pickup, Ostra Vela Rally rally hatch, Lumen Aurel electric sedan and Vantor Novaire hypercar. They have realistic proportions and smooth bodies with round wheel arches, flared fenders, raked glass, pillars, mirrors, door lines and wraparound lights, and each has its own engine sound (the electric sedan whines instead of revving). They are original designs, not copies of real brands.
- **Clean track surfaces.** The terrain is shaped around every circuit so grass never shows through the asphalt, run-off or banking.
- **Five circuits and a drag strip.** Harbor Grand Prix (seaside road course), Thunder Speedway (banked tri-oval), Alpine Ring (28 m of climb), Bullring Short Track (night), Neon City Street Circuit (night) and the Mojave Drag Strip (quarter mile).
- **Rivals that fight back.** Five difficulty levels from Rookie to Alien. When you pass a rival it gets a few seconds of extra power and grip and attacks harder to win the place back (stronger on higher difficulties, and you can switch it off in Settings). On Pro and above, rivals also defend the inside line into corners and push harder when they fall behind you.
- **Live racing line.** Turn it on in Settings or press L. The line is green where you can keep accelerating, yellow where you should ease off and red where you need to brake, based on your current speed. A BRAKE call and the next corner's target speed appear at the bottom of the screen. You can show the full line or just the braking zones.
- **Game modes.** Quick race, a three-round championship for each race class, time trial against your ghost, and five events:
  - *Elimination*: the last car is knocked out on a timer until one is left.
  - *Overtake challenge*: start last and score for every pass, clean passes and places gained.
  - *Rival duel*: one on one against a boosted rival.
  - *Drag race*: rev into the green, launch on green, shift on the SHIFT light and win a three-round ladder. Pro or Sportsman tree, manual or automatic shifting, and a timing slip with reaction time, 60 ft, 330 ft, 1/8 mile, ET and trap speed.
  - *Drift challenge*: slide a drift coupe for points against the clock. Linked slides build a multiplier up to ×5.
- **Driving model.** Slip-angle tyre physics with downforce, weight transfer, banking, drafting and dirty air. Tyres wear, cars take damage, and you can make pit stops.
- **Race weekend features.** Start lights with a launch mini-game, live timing tower, minimap, live lap delta, rain and night races, five camera views and a TV-style replay camera after the flag.
- **Controls.** Keyboard, gamepad and touch (virtual stick and pedals, optional auto-throttle and braking assist).
- **Synthesized audio.** V6, V8, V12, flat-six, four-cylinder, electric, two-stroke kart and turbo-diesel engine sounds with Doppler, plus tyres, wind, rumble strips and crowd, all generated in code.

All teams, drivers, car makes and sponsors are fictional.

## Controls

| Action | Keyboard | Gamepad | Touch |
|---|---|---|---|
| Throttle / brake | W, S or arrow keys | RT / LT | GAS / BRAKE |
| Steer | A, D or arrow keys | Left stick | Drag the left pad |
| DRS (Grand Prix) | Space | A | DRS button |
| Handbrake (other cars) | Space | B | E-BRAKE button |
| Drag race: launch and shift | Space or E | A or RB | GO / SHIFT button |
| ERS boost (Grand Prix) | Shift | X | Hold DRS button |
| Racing line: off / full / braking zones | L | D-pad up | Settings |
| Camera | C | Y | CAM |
| Pit stop this lap | B | View | Drive into the pit lane |
| Reset car | R | | |
| Gears (manual mode) | Q / E | LB / RB | |
| Pause | P or Esc | Menu | II |

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `apex-rivals`.
2. Click **Add file → Upload files**, drag in `index.html` (and this README if you like), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two the game is live at `https://YOUR-USERNAME.github.io/apex-rivals/`.

This web build loads the Titillium Web font from Google Fonts. Everything else is inside the file. Progress (settings, best laps, ghosts, championship, event records) is saved in the browser.

## Put it on YouTube Playables

`apex-rivals-youtube-playables.zip` contains the Playables build. It is the same game with the YouTube Playables SDK script tag first in `<head>`, and it makes no other network requests. The integration follows the Playables certification rules:

- `firstFrameReady()` is called while the loading screen shows. `gameReady()` is called only once the main menu is interactive.
- Saves go through `ytgame.game.loadData()` and `saveData()` (it waits for `loadData` before ever saving). localStorage is not used inside Playables.
- `ytgame.system.onPause` / `onResume` stop and restart the whole game loop, physics and audio. The Page Visibility API is not used inside Playables.
- Audio follows `isAudioEnabled()` and `onAudioEnabledChange()`. There is no master mute button, only engine and effects volume sliders.
- `engagement.sendScore()` reports career points earned in races and events, a single number that only goes up and always matches the save.
- It works with touch, mouse, keyboard and gamepad, in any aspect ratio and orientation, and the game state survives window resizes.

Publishing to Playables is not open to everyone yet. Developer access is in early access: you apply through the Playables interest form on developers.google.com/youtube/gaming/playables. Once your YouTube channel is onboarded, a channel manager uploads the ZIP in the Playables Developer Portal, tests it with the Playables Test Suite and submits it for certification.

## Customising

Everything is in `index.html`, readable and unminified:

- **Name and logo.** Search for `APEX` and `Apex Rivals`.
- **Teams and drivers.** `const TEAMS` and `const DRIVERS`.
- **Car classes and handling.** `const SERIES` (power, grip, downforce, drag, brakes, gears, camera) and `const RACE_CLASSES`. Street-car bodies, makes and engine sounds are in `const STREET_BODIES`.
- **Circuits.** `const TRACKS`. Road courses are lists of `[x, z, height]` control points and ovals are generated from radius, straight length and banking.
- **Difficulty and rival boost.** `const DIFFS` and `passWatch()`. **Events.** `const MODE_INFO`. **Points tables.** `const PTS`. **Championship calendars.** `const CHAMPS`.
