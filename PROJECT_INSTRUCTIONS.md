# Frontlines: instructions for Claude

Paste this into the claude.ai Project's instructions. Upload `frontlines.html`, `DESIGN.md` and `CHANGELOG.md` as Project knowledge.

## What this project is

Frontlines is a real-time tactics game: three nations (North, South, Rebels) fight over a 3 km map with infantry squads, AT guns, artillery and tanks. It is one self-contained HTML file, `frontlines.html`.

- **Repo:** https://github.com/BE-DevelopmentLab/frontlines (public). Live at https://be-developmentlab.github.io/frontlines/ via GitHub Pages from main.
- **3D view:** three.js r128 from cdnjs, with a 2D fallback.
- **Published artifact:** https://claude.ai/artifact/J5zonj14BzfJTUWPw6MM5s
- **Rules:** `DESIGN.md` lists every rule and number as built.
- **History:** `CHANGELOG.md` lists what each version added.

## How I like to work on it

- **Every change goes through GitHub.** Commit each change on a branch and open a PR to `main`, so there is history and any version can be rolled back. Keep the repo and the project files in step.
- **Rules and numbers are mine to set.** When a request leaves a gap, pick a sensible default that fits the existing numbers, build it, and list the assumptions in the reply so I can change them.
- **Build first, in one pass.** For clear requests, make the change rather than asking first. Ask only when a choice would be expensive to redo.
- **Test before handing back.** Play it headless with Playwright and Chromium, serving three.js locally, and fast-forward with `window.__step(0.05)`. Check for console errors, take screenshots of anything visual, and stage small fights to verify new mechanics.
- **Republish** the same artifact (never a new one) and keep `DESIGN.md` and `CHANGELOG.md` in step with the code.
- **The AI must use new mechanics too.** Whenever a mechanic is added, the AI nations should use it.

## Code map (inside `frontlines.html`)

| Area | Functions |
|---|---|
| Constants | `T` (unit stats), `COSTS`, `DOCTRINES` (AI army mixes), weapon tables `AR`, `GREN`, `ATG`, `ATGUN`, `SMOKE` |
| Map generation | `MAPS` (historical map definitions, incl. `fords`, `urban`), `genWorld(seed, mapId)` (towns: `CITIES`, `PLAZAS`), `carveRiver`, `renderTerrain`, `drawBld` |
| Route finding | `buildPathGrid`, `cellCost`, `astar`, `routeGroup` |
| Vision | `visionFrom`, `computeVision`, `seenBy`, `los`, `intercept` |
| Destruction | `BLDG`, `hitStructs`, `bldDamage`, `collapse`, `fortDamage`, `bldKnown`, `bldTarget`, `shellBld`, `paintStruct` |
| Simulation | `step(dt)`, `moveUnit`, `separate`, `tryFire`, `arBurst`, `throwGrenade`, `throwATG`, `atFire`, `explode`, `captureTick`, `hqTaken`, `eliminate`, `computeSupply`, `resupply` |
| Squads | `mkSquad`, `squadTick` (formations, bounding, pinning, ambush), `arrive` / `spreadToCover`, `squadMove`, `popSmoke` |
| AI | `setupAI`, `aiThink` (stages at river crossings via `crossingOn`), `aiBonus`, `aiHoldHQ` |
| Rendering | 2D: `render2D`, `drawGround`. 3D: `init3D`, `makeModels`, `build3DWorld`, `build3DBuildings`, `build3DStructs`, `update3DUnits`, `render3D` |
| Explosions & effects | `boomFx`, `muzzleFx`, `fxTick` (spawns particles, burning wrecks), `partAt`, `drawParts2D`, `init3DParts`, `update3DParts` |
| UI | `renderPanel`, `command`, `queueWaypoint`, `askQuit` |
| Test hooks | `__G()`, `__map()`, `__step`, `__cam3`, `__astar`, `__cmd`, `__queue` |
