# Frontlines: Three Nations

A top-down / 3D real-time tactics game in a single HTML file. Three nations (North, South, Rebels) each start with territory and an HQ. You buy forces with 1,000 points (Rebels 1,500), dig in, then fight two AI nations. Every 2 minutes land held pays out points for reinforcements. The last nation that still holds an HQ wins.

- **Play in your browser:** https://be-developmentlab.github.io/frontlines/
- **Play offline:** open `frontlines.html` in Chrome, Edge or Firefox. The page loads two things from the internet: three.js r128 from cdnjs for the 3D view, and Google Fonts. If three.js can't load, the game still runs in 2D.

## Files

| File | What it is |
|---|---|
| `frontlines.html` | The whole game: simulation, AI, 2D and 3D rendering, UI. |
| `index.html` | Sends GitHub Pages visitors to `frontlines.html`. |
| `DESIGN.md` | Every rule and number in the game, as built. Use this as the source of truth for balance changes. |
| `CHANGELOG.md` | What was added in each version. |
| `PROJECT_INSTRUCTIONS.md` | Paste into a claude.ai Project's instructions so new chats start with full context. |

## How a match runs

1. **Menu:** pick a map (Random, Gettysburg, Normandy bocage, Ardennes, Brandywine) and a nation.
2. **Requisition:** the AI nations choose their forces first (hidden by fog), then you spend 1,000 points (Rebels 1,500). Points you keep carry into the battle.
   - Squad of 9 soldiers: 25 points
   - AT gun: 40 points
   - Artillery: 100 points (not Rebels)
   - Tank: 150 points (Rebel light tank: 110)
   - Recon jeep: 40 points (Rebels only)
3. **Dig in:** place troops, dig up to 800 m of trench, build up to 3 forts and set squad stances, then press **READY**.
4. **Battle:** capture ground and HQs. Every 2 minutes 100 points are shared out by land held; call in reinforcements from the Command panel any time. Taking a nation's last HQ eliminates it and pays a 500-point bounty. **Quit** ends the match at any time.

## Controls

| Input | Action |
|---|---|
| Drag a box | Select whole squads |
| Click a soldier / click squad leader ◆ | Select one soldier / select the whole squad |
| Shift | Add to selection |
| Double-click | Select all of that type on screen |
| Right-click ground | Move by best route (roads, around woods, water) |
| Alt + right-click | Move in a straight line |
| Shift + click ground | Add a waypoint |
| Right-click and drag | Move and face the drag direction |
| Right-click enemy | Focus fire |
| Right-click trench / fort / building | Man it |
| G | Send selection to the nearest firing positions |
| F, then click | Artillery fire mission |
| H | Halt |
| K | Throw smoke |
| T | Cycle squad stance |
| 1 / 2 / 3 / 4, Ctrl+A | Select all infantry / artillery / tanks / jeeps, or everything |
| B / J | Rebels: plant a landmine / a timed IED |
| L | Sight preview |
| U | Supply map |
| V | Switch 2D / 3D |
| WASD or arrows, middle-drag | Pan |
| Mouse wheel | Zoom |
| Q / E | Rotate |
| Z / X | Tilt |
| Alt + drag | Orbit |
| Space | Pause |
| Esc | Clear selection / cancel |

## Testing approach used so far

The game was tested headless with Playwright and Chromium. three.js was served locally, and the simulation was fast-forwarded through `window.__step(0.05)`. The page also exposes these test hooks: `__G()` (game state), `__map()` (terrain grids and fords), `__cam3`, `__astar`, `__cmd`, `__queue`.
