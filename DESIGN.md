# Frontlines: Fog of War — design reference (v37)

This document records every rule and number currently in `frontlines.html`.

**Setting (v30):** the game is moving to modern times (for example Russia v Poland). v30 swaps the weapons: Javelin teams replace the PaK 40 AT gun, every squad carries an AT4 instead of AT grenades, rifles fire once a second and take 2 hits to put a man down, and machine guns fire faster. Tanks, models, maps and nation names are unchanged for now; the historic maps will be replaced with modern battlefields later. Distances are in metres, times in seconds and damage in hit points (HP).

The original specification came from the designer. Everything marked *(default)* was chosen during the build to fill a gap, and can be changed freely.

---

## 1. Battlefield

- **Board:** 3,000 × 2,100 m, north at the top.
- **Elevation:** 0–140 m. Relief is true scale (1×) in 3D.
- **Territory:** 100 m cells. Each nation starts with the region closest to its HQ.
- **Capturing ground:**
  - A cell flips after 6 s with only one nation's units inside it.
  - An HQ cell takes 20 s.
  - Progress decays when the cell is contested or empty.
- **HQs stay on the map.** Whoever holds an HQ draws supply from it and must defend it.
- **Elimination:** a nation is eliminated when it holds no HQs. Its remaining units surrender. The captor gets all its land, trenches and forts, plus a **500-point bounty** added to its points (§1a). The game no longer pauses for it *(v24)*.
- **Defeat:** you lose immediately if your last unit dies (units you could still call in don't count).
- **Win:** be the last nation standing.

### Terrain effects

| Terrain | Movement | Sight / fire |
|---|---|---|
| Road | +15% speed; route-finding prefers roads | Open |
| Woods | Infantry 85%, tanks 65%, artillery 60%, Javelin teams as vehicles | Sight passes about 40 m into woods (4 tree samples). Each 5 m of woods along a shot has a 25% chance to stop a rifle round or set off a tank round. |
| Building | Impassable; infantry can occupy | Blocks sight and rounds. Tanks and artillery can wreck it (§4a) |
| Rubble *(v21)* | Infantry 80%, vehicles 50% | Open; cover like a trench |
| Stream (fordable) | Infantry 35%, vehicles 25% | Open |
| River, 20 m or wider | Infantry 35% (wading); **vehicles blocked except at bridges and fords** | Open |
| Bridge *(v26)* | Road speed (+15%) for everyone; units keep between the parapets | Open |
| Ford (on a river) | Infantry 35%, vehicles 25%; no bridge, the river bed is raised to about 0.7 m under the surface | Open |
| Frozen stream | 80% | Open |
| Slope | Speed × clamp(1 − 2.5 × gradient, 0.55, 1.15) | Hills block line of sight |
| Trench (tanks only) | Tanks crossing slow to 60% | — |
| Stone wall *(v29)* | Infantry vault it (0.7 s at half pace); tanks knock the piece down; jeeps and guns bump over at 40% | Open (about 1.3 m high); cover from the far side (§4) |
| Fence *(v29)* | Infantry climb it like a wall; any vehicle flattens it | Open; hides men behind it (§4) |
| Tank wreck *(v29)* | Blocks everyone; vehicles plan routes round it (3× route cost) and step round its corners | Blocks sight and fire at ground level (§4b) |

**Height advantage:** hit chance × (1 + Δheight / 100), capped at ±15%.

---

### 1a. Points, territory income and reinforcements *(v24; the 100 / 2 min / 500 / 1,500 figures are the designer's, the rest default)*

- **Starting points:** North and South 1,000, **Rebels 1,500**. Points not spent at requisition carry into the battle.
- **Income:** every **2 minutes** of battle (first payout at 2:00) a pool of **100 points** is shared among the nations still alive, in proportion to the land (100 m cells) each holds. Holding 40% of the land pays 40 points. Eliminated nations' land belongs to whoever took it, so it counts for them.
- **HQ bounty:** eliminating a nation still pays **500 points** on top.
- **Call-ins:** any commander, human or AI, can spend points at any time during the battle on the units its nation can buy at the normal prices. They appear at once near its HQ (its own HQ if it still holds it, else another it holds). Nobody can go below 0 points.
- **Player:** the Command panel has a Reinforcements section with your points, your share of the land and the next payout, and a call-in list. The top bar shows your points and a countdown to the next income.
- **AI:** see §8.

## 2. Line of sight and fog of war

- **Vision cast:** each unit casts rays every ~14 m of arc, out to its sight range, sampling every 10 m.
- **What blocks sight:** terrain (horizon test), buildings, 4 or more tree samples, or smoke.
  - A unit inside a building ignores its own walls (for sight and for its own shots) and sees from 4 m higher, plus 3.2 m for each floor above the first up to the 4th floor *(v21)*. A damaged building gives half the extra floor height.
- **Fog of war:** shown on a 20 m grid. Fog returns as soon as no unit sees an area.
- **HQ zone** *(v22)*: every HQ reveals everything within 700 m of it to the nation that holds it, troops or not. Nothing in the zone is hidden from the holder: hills, woods and buildings don't block it, and hidden Javelin teams and still veterans are seen too. Other nations get nothing from it. A captured HQ's zone passes to the captor. The AI's sight uses the same rule.
- **Spotted enemy works:** enemy trenches and forts stay drawn once spotted.
- **Firing:** needs the shooter's nation to see the target, plus a clear terrain and building line from the shooter.
- **Artillery:** fires only at targets some friendly unit can see, unless given a fire mission on a ground point.
- **Javelin team concealment** *(v30)*: enemies spot a Javelin team only within 220 m, or for 10 s after it fires (the backblast gives it away).

### Sight ranges (default)

| Unit | Sight | Eye height |
|---|---|---|
| Infantry | 300 m | 1.8 m (+4 m in a building, +3.2 m per upper floor) |
| Tank | 300 m | 3 m |
| Artillery | 250 m | 2.5 m |
| Javelin team *(v30)* | 500 m (thermal sight on the command launch unit) | 1.6 m |

---

## 3. Units

| | Infantry squad | Javelin team *(v30)* | Artillery | Tank | Rebel light tank *(v24)* | Recon jeep *(v24, Rebels only)* |
|---|---|---|---|---|---|---|
| Cost | **25 per 9-soldier squad** | **40** | **200** *(v36, was 100)* (not Rebels) | **150** | 110 | 40 |
| HP | 10 each (2 rifle hits) | 20 (2 soldiers) | 25 | 35 | 26 | 15 |
| Speed | 4 m/s (Rebels 4.6) | 3.6 m/s | 2 m/s | 10 m/s (2.5× infantry) | 7.5 m/s | 16 m/s |
| Range | 300 m (AT4: 300 m) | 1000 m (rifle 300 m) | 150–1000 m | 400 m | 300 m | 300 m (MG) |
| Sight | 300 m | 500 m | 250 m | 300 m | 225 m | 420 m |
| Reload | 1 s (rifle) | 3 s lock + 16 s to fit a new tube *(v36, was 8)* | 24 s *(v36, was 12)*, plus 2 s to lay on a new aim point | 8 s | 10.7 s | MG: 10-round burst / 2 s |
| Set-up after moving | — | 2 s | 5 s | — | — | — |
| Ammunition | 210 rounds (AR: 600), 1 AT4 per squad | 3 missiles | 16 | 24 | 18 | 600 MG rounds |
| 2D symbol | circle (AR: dark centre) | diamond | square | triangle | triangle | short bar |

### Infantry rifle (original spec; v30 rate and damage from the designer)

- **Rate of fire** *(v30)*: 1 shot a second (was 1 every 6 s), slowed by suppression as before (× 1 + 0.8 × suppression).
- **Accuracy:** 90% point blank, 80% at 50 m, 55% at 100 m, 25% at 200 m, 10% at 300 m. Interpolated linearly between those points.
- **Damage** *(v30)*: 5 to a soldier, so **2 hits put a man down** (body armour); 5 to a Javelin team (4 hits); 3.125 to artillery crews and jeeps (*default*); 0 to tanks. The same per-round damage applies to automatic rifles and tank and jeep machine guns. A wounded man still dies from any further hit.
- **Ammunition** *(v30, default)*: 210 rounds (seven 30-round magazines), refilled at 1.5 rounds/s in full supply.
- **Firing while moving:** hit chance × 0.5.

### Automatic rifleman (2 per squad)

- Fires a 6-round burst every 2 s *(v30, default; was 5 every 5 s)*.
- Each round has 25% of a rifle's accuracy and the same damage (5).
- Suppresses the target (+0.3) and everyone within 9 m of it (+0.12).
- Carries 600 rounds *(v30)* and resupplies 3× faster.

### Hand grenades (2 per soldier)

- **Throw range:** 8–30 m (35 m in Assault stance). Lands 2.5 s after the throw.
- **Scatter:** 1.5 m + 8% of the throw distance.
- **Damage to infantry:** 100% within 3 m, 60% to 6 m, 25% to 10 m.
- **Other targets:** artillery and AT crews take half; tanks take nothing.
- **Cover:** trench and fort cover does not reduce grenade damage. A soldier inside a building takes 30% unless the grenade lands inside the same building.
- **When used:**
  - Thrown at targets in cover or in groups.
  - Against targets in the open, the rifle is used instead about half the time.
  - Never thrown when a friendly soldier is within 8 m of the target.

### AT4 (one per squad) *(v30; range, one shot and damage from the designer, rest default)*

AT grenades are gone. Every infantry squad (Rebels too) carries one AT4.
- **Range:** 300 m, one shot. The rocket flies at 290 m/s.
- **Targets:** tanks and jeeps only; it does nothing to infantry or guns (a miss bursts on the ground: up to +0.4 suppression within 12 m, 5 damage within 3 m).
- **Hit chance** *(default)*: 95% up close, 85% at 100 m, 65% at 200 m, 40% at 300 m; × 0.7 against a moving tank.
- **Damage**, as a share of the tank's full HP, by the side it strikes (front = within 45° of the hull's facing, rear = within 45° of its back, side = the rest): **front 15%, side 55%, rear 75%** *(v31, designer asked for side armour to matter more; was 25 / 50 / 75)*. A medium tank (35 HP) takes 5.25, 19.25 or 26.25; a Rebel light tank (26 HP) 3.9, 14.3 or 19.5. A jeep hit is destroyed.
- **Side hit** *(v31, default)*: also **breaks a track 30% of the time** (half speed and half turn rate for the rest of the battle, as a mine does).
- **Rear hit:** also **knocks out the engine**: the tank can no longer move or turn its hull, but its turret and guns still fire.
- **Effects** *(v36.5, cosmetic)*: a dust cloud of backblast behind the gunner; grey smoke puffs every 2.5 m along the rocket's path that hang for 2.5–3.5 s, with a bright motor at the head; on a tank hit a sharp flash, a small fireball, a shower of sparks and a puff of dark smoke, a grenade-sized bang over the metal clang (a ricochet on front armour).
- **When fired** *(default)*: any soldier of the squad who can see the tank fires it. Beyond 60 m *(v31; was 100 m)* he holds his shot while the tank shows him its front, and won't take a shot under 50% hit chance; closer than that he fires whatever the angle. He prefers rear, then side shots.
- **Restock** *(default)*: a squad gets a new AT4 after 60 s with its leader in full supply.

### Smoke

- **Carried:** the squad leader has 2, each team leader has 1.
- **Cloud:** 16 m radius, lasts 45 s, thrown 25 m toward the nearest known enemy.
- **Effect:** blocks sight and aimed fire.
- **Use:** manual with K. Automatic when a squad is pinned (20 s cooldown) and when the AI starts an assault.

### Tank smoke launchers *(v31, designer asked for smoke to break Javelin locks; numbers default)*

- **Carried:** **3 salvos per tank** *(v36.3, designer)*. They **reload only at an HQ your side holds**: one salvo every 20 s within 250 m of it *(designer; 20 s and 250 m default)*. Supply lines elsewhere don't refill them. (v31: 2 salvos, one back every 120 s anywhere in supply.)
- **AI:** an attacking tank that has used all its smoke drives back to its nearest HQ to reload while its side regroups between assaults.
- **Salvo:** 3 clouds 14 m out toward the threat, about 35° apart, each 18 m radius, lasting 30 s. At least 6 s between salvos.
- **Breaks Javelin locks:** smoke blocks sight, so a Javelin team locking on through it loses the lock.
- **Missile warning:** a tank fires a salvo by itself the moment a Javelin is launched at it (player tanks too). A missile that arrives with its target inside smoke, or with a cloud on its last 40 m, hits only **35%** of the time instead of 90%. In a staged test (12 runs, 500 m, tank parked) Javelins hit 12/12 tanks without smoke and 6/12 with 2 salvos.
- **Manual:** K with tanks selected fires a salvo toward the nearest known enemy.
- **AI:** an AI tank that spots an enemy Javelin team in reach with a line to it fires a salvo toward it.

### Artillery (original spec plus defaults)

- **Blast damage** (share of the target's max HP):

  | Distance from impact | Infantry | Artillery, Javelin teams | Tanks |
  |---|---|---|---|
  | 0–6 m | 100% | 75% | 60% |
  | 7–12 m | 75% | 55% | 25% |
  | 13–15 m | 75% | 55% | 0% |
  | 16–20 m | 30% | 20% | 0% |
  | 21–30 m | 10% | 0% | 0% |

  *v36 (designer asked for a smaller kill radius; numbers default). v36.2 (designer): a little more at 7–15 m: infantry 75% and guns 55% out to 15 m (v36 had 60% / 45% to 12 m, then 30% / 20%).* Before v36 infantry took 100% out to 10 m, 75% to 20 m, 50% to 35 m and 20% to 40 m, and guns 75/50/25% to 10/20/35 m. Only a near-direct hit hurts a tank. IEDs use the same table.
  **Men who are down take less:** outside the 6 m kill zone, an infantryman standing still takes ×0.75, and one in a pinned squad ×0.55, on top of any cover (crater ×0.5, trench ×0.5, building and so on). Men on the move take it all. In a 10-minute AI test battle on Normandy the busiest gun went from about 137 kills to about 50.

- **Scatter:** σ = 5 m + 3% of range *(default)*.
- **Flight time:** 1.5 s + distance / 250.
- **Targeting:** automatically aims at the densest visible enemy cluster (tanks weigh 3, artillery 2.5, infantry 1), or at a fire-mission point.
- **Laying the gun** *(v36, designer's 2 s and 24 s; the 40 m re-lay distance is default)*: a gun must aim at a new point for **2 s** before its first round. It keeps firing at the same spot (anything within 40 m of the last aim point, so a slow-moving cluster) without laying again. Moving, or losing every target, means laying again next time. **Reload 24 s** (was 12). **Cost 200** (was 100), and the AI army mixes were re-cut to fit 1,000 points with fewer guns (see §8).

### Rebels *(v24, designer's spec; exact numbers default)*

- **No artillery.** The Rebels can't buy it, and their AI mixes have none.
- **Light tanks:** every stat 25% worse than a normal tank: HP 26, speed 7.5 m/s, range 300 m, sight 225 m, one round per 10.7 s (25% slower fire), 18 rounds, hit chance × 0.75, AP and HE damage × 0.75, MG hit chance × 0.75. Cost also 25% lower (110, rounded). In a staged test (30 runs) a light tank never beat a normal tank one-on-one at 220 m.
- **Infantry:** 15% faster (4.6 m/s).
- **Start with 1,500 points.**
- **Landmines** for every Rebel squad (2 each) and **recon jeeps** that carry landmines and timed IEDs (§3a).

### 3a. Recon jeeps, landmines and IEDs *(v24, all numbers default)*

- **Recon jeep:** fast, open-topped, 15 HP (two or three rifle hits). Its pintle MG works like a tank MG (8-round bursts every 3 s to 300 m, 30% of rifle accuracy) but fires all round; it can't hurt tanks. Sees 420 m and is good at spotting mines. Slow in woods (× 0.5), needs bridges or fords for rivers like other vehicles. Carries **3 landmines and 2 IEDs**.
- **Planting:** select Rebel squads or jeeps and press **B** (mine) or **J** (IED), or use the panel buttons. The squad or jeep halts and plants in **4 s**: a squad's leader plants 3 m in front of himself, a jeep drops it 5 m behind. A new move order cancels it. Before the battle squads can lay mines instantly, inside your own land; IEDs only once the battle starts.
- **Landmine:** arms 3 s after planting, then goes off under the first enemy to **move** within 2.5 m (men) or 4 m (vehicles). A tank loses its tracks (half speed) and takes 12 damage; a jeep or gun takes 20 (a jeep dies); men take 10 within 2.5 m and 5 out to 6 m; suppression out to 15 m. At most **40 mines** per nation in the ground at once.
- **IED:** goes off when its timer runs out, **7, 8, 9, 10 or 30 s** *(v24.2, designer's spec)* (set with − / + in the panel, 10 s to start). The blast is the same as an artillery shell (40 m, damages buildings), and a tank within 8 m also takes 20 damage and loses its tracks.
- **Spotting:** once a second each enemy close to a mine or IED may spot it: men within 8 m 6% a second, recon jeeps within 25 m 15%, other vehicles within 6 m 3%. A nation that has spotted a mine marks it and steps round it from then on (it no longer goes off for them). Spotting an IED shows it but doesn't stop it.
- **Restocking:** near (within 350 m of) an HQ the Rebels hold, each squad regains a mine every 45 s (up to 2) and each jeep a mine every 45 s (up to 3) and an IED every 90 s (up to 2).
- **Seen by:** your own mines and IEDs show to you (an IED with its countdown); enemy ones only once spotted, with a red cross.
- **Staged tests (30 runs each):** a tank driving over a mine: always tracked, 35 → 23 HP. A squad marching through 3 mines 10 m apart: 1.6 go off, 1.2 men down, 0.7 spotted. A jeep driving over one: destroyed 73% of the time (otherwise it spotted it). An AI jeep facing a squad and a tank marching at it from 350 m (v24.1 fuses): see CHANGELOG v24.1.

### Tank (original spec)

- **Range:** 400 m, beyond its own 300 m sight, so it needs another unit to spot for the last 100 m.
- **Accuracy:** 90% up close, 80% at 200 m, 60% at 300 m, 40% at 400 m. Firing while moving × 0.4 (no stabilisers).
- **Halting to fire:** AI tanks stop for 3 s to take each shot instead of firing on the move.
- **Against tanks:** armour-piercing, 12 damage on a hit (within 5 m), so **3 hits kill a tank** from the side; the target's facing changes this (see 5b: 4 hits from the front, 2 from the rear).
- **Turret:** traverses at 40°/s *(v17, default)* and fires only once it is on target; the hull no longer swings to the target when firing.
- **High explosive** (everything else): 10 damage × 100% within 5 m, 50% to 10 m, 20% to 15 m, reduced by cover.
- **Obstacles:** rounds detonate on trees and buildings they strike.
- **Reverse** *(v31, designer asked for a reverse speed boost; numbers default)*: a tank whose next stop lies more than 120° off its nose and less than 150 m away backs up instead of turning round, keeping its front armour toward the enemy, at 90% of forward speed with 2.5× the acceleration. **R** backs selected tanks straight up 60 m. AI tanks back up 60 m (away from the threat) when a Javelin is launched at them, when an AT4 hits their side or rear, or when they spot an enemy Javelin team within 400 m in front of them; 25 s later attacking tanks rejoin the assault.
- **Machine guns** *(v18, all numbers default; not modelled)*: a coaxial and a bow MG fire on their own, alongside the main gun, at infantry and gun crews only (never at tanks). One 8-round burst every 3 s out to 300 m; each round has 30% of a rifleman's accuracy at that range (× 0.5 on the move) and does 5 damage to a soldier *(v30)*, 3.125 to a gun crew. They cover 46° either side of the turret or the hull front, so they keep firing while the main gun is busy or reloading. *(v30, default)*: one 10-round burst every 2 s (was 8 every 3 s), 1,000 rounds carried, refilled at 6 rounds/s in full supply. 600 rounds carried before v30. A focus-fire order on a soldier or gun is followed by the MGs too. In a staged test (20 runs each) a squad assaulting a parked tank from 150 m destroyed it 55% of the time without MGs and 15% with them, and lost 8.8 of 9 men instead of 6.3.

### Drones *(v33; recon drone that sees through fog for about 60 s and FPV attack drones against tanks from the designer; all numbers default)*

Bought with reinforcement points during the battle from the Drones panel (or **O** / **I**, then click). Every nation has them, Rebels included.
- **Recon drone (30 pts):** flies from your HQ at 40 m/s to the point you click, then circles it for **60 s**, showing everything within **300 m** through fog, including Javelin teams and veterans lying still. Each enemy squad, tank or jeep within 250 m has a 0.6% chance a second to shoot it down. At most 2 in the air per side.
- **FPV strike (35 pts):** click an enemy tank, jeep or artillery piece your side can see. A drone flies from your unit nearest the target (within 2 km) at 30 m/s and follows it. A tank with MG ammo shoots it down 25% of the time; otherwise it hits 80% of the time (30% if the target is in smoke). A hit on a tank does **18 damage from above whatever way it faces** *(v37; was 14)*, so **two hits destroy a full-health tank** (35 HP; a Rebel light tank has 26), and knocks out the engine **40%** of the time *(v37; was 35%)*; it destroys a jeep and does 15 to a gun. If the target dies first it goes for another vehicle within 300 m. At most 3 in the air per side. In a staged test (20 strikes on a parked tank at 600 m) 8 did nothing, the rest did 14 damage, and 4 knocked out the engine. v37 staged test: 200 full-health tanks each took sure hits; all 200 died on the second hit, and 38–42% lost the engine to the first. Every FPV that goes off (hit, miss or shot down) makes its own explosion (see Effects).
- **Display:** a small quadcopter cross with a ground shadow, in both views; your recon drone's 300 m circle is dashed. You see enemy drones in your sight or within 400 m of your units. AI tanks hit by an FPV back up.
- **AI:** keeps 40 points in hand. It sends an FPV at an enemy tank (then guns, then jeeps) it can see within 1.5 km of its units, one every 15 s, and keeps a recon drone over a threat near its HQ or over the HQ it is attacking (one every 45 s at most).

### Tank crew repair *(v32; crewman climbs out, 60 s to 100% including tracks, engine and Javelin cripple, player chooses when: designer's spec; rest default)*

- **Start:** select a damaged tank and press **P** (or the Repair button in the Tanks panel). A crewman climbs out (3 s) and kneels 6 m behind the hull.
- **Work:** 60 s. HP comes back evenly over the minute; a broken track, knocked-out engine and the Javelin cripple are all fixed at the end. Then he climbs back in.
- **Exposed:** the crewman is an ordinary 10-HP soldier in the open (2 rifle hits) and can't fire back; Javelins can't target him. The tank can't move while he is out, but its main gun and MGs keep firing.
- **Stopping:** any move order calls him back in at once. HP restored so far is kept; broken parts stay broken.
- **Crewman killed:** the repair ends, and the tank fights a man short: reload × 1.25 for each crewman lost. After 2 are lost it can make no more repairs.
- **AI:** repairs a tank below 70% HP (or tracked, engine out or crippled) when it sees no enemy within 450 m, and calls the crewman back if enemy troops come within 200 m before the work is 75% done.

### Javelin team *(v30; 1 km range, 3 s lock, 3 missiles and slow resupply from the designer, rest default)*

Replaces the PaK 40 AT gun in the shop and in every AI army mix, at the same 40 points.
- **Team:** two soldiers, a gunner with the launcher and command launch unit and an assistant with a rifle. 20 HP; the assistant is down below 10 HP.
- **Lock-on:** the gunner must keep the target in sight for **3 s**: your side must see it and the team needs a clear line to it. If it loses sight (smoke, a hill, a building, the target going out of view or out of range) the lock starts again. It turns to face the target first, and can't lock while moving or in the 2 s it takes to set up after moving.
- **Range:** 1000 m at anything your side can see; the team's own thermal sight sees 500 m.
- **Missile:** fire and forget. It climbs and dives onto the roof at 140 m/s (7 s to 1 km) and follows its target. **90% hit; a hit does 30 damage whatever way the tank faces** (top attack), leaving a medium tank on 5 HP and destroying a light tank. **A tank that survives a hit is crippled: it moves at 15% of its speed (−85%) for the rest of the battle** *(v30.1, designer's spec; repaired by the crew since v32)*. Its turret and guns still work. A jeep hit is destroyed. Targets tanks first, then jeeps; several teams spread their locks over different targets.
- **Ammunition:** 3 missiles. **16 s** to fit a new tube after a launch *(v36, was 8)*. **Resupply: one missile every 90 s in full supply.**
- **Targets: vehicles and buildings only** *(v36, designer's rule; numbers default)*. Missiles are never aimed at men. **Every impact blasts the men around it** *(v36.2, designer's rule; numbers default)*, whether the missile hits a vehicle, a building or misses into the ground: 15 damage within 6 m (an infantryman in the open goes down), 7.5 out to 12 m, times the man's cover against blasts; guns and Javelin crews take half; tanks are not hurt by it. Suppression out to 20 m. With no vehicle in sight, a team holding **2 or more missiles** (so the last one is kept for armour) fires at a building the enemy is known to hold, at least 40 m away, with a clear line to it. It locks on for 3 s as usual, and keeps the lock for 10 s if the men inside duck out of sight. The building takes **60** damage (tank HE 35, artillery 100). Men within 6 m of the impact take the missile's blast (above); inside the building that is ×0.35 intact or ×0.5 damaged, so about 5 HP. You can also order it: select Javelin teams and right-click an enemy-held building; then the team fires even its last missile.
- **Impact sound** *(v36)*: every Javelin impact (on a vehicle, a building or the ground) now plays a heavy explosion (recorded artillery-blast clips, a little lighter), on top of the metal clang of a hit on a tank.
- **Self-defence:** with no target for a missile (or no missiles left), the assistant fires his rifle at infantry and gun crews within 300 m (infantry rifle rules). That is a rifle, not the launcher.
- **Concealment:** enemies spot it only within 220 m, or for 10 s after it fires.
- **3D model:** the AT gun model is gone. The two soldiers use the rifleman skeleton at 1.2× (same size as riflemen). Set up, the gunner kneels with the launch tube and command launch unit on his right shoulder; the assistant kneels a pace behind and to his left with his rifle and a spare tube on his back (shown while 2 or more missiles are left). On the move both walk, the gunner with the tube slung on his back. A launch shows a flash at the front and back of the tube.
- **Missile in flight (2D and 3D):** a bright motor with a pale smoke trail, climbing, then diving on the target.

### 3D models and animation (infantry, tanks, Javelin teams and artillery)

- **Rifleman:** about 45 parts on a 12-bone skeleton (hips, torso, head, two arms with elbows, two legs with knees, rifle). Uniform in the nation's own colours and pattern (see *Uniforms and camouflage* below), trousers a shade darker. Rebels wear field caps instead of helmets. Kit: belt and ammo pouches, Y-straps, pack with rolled blanket, bread bag, canteen. Riflemen carry a bolt-action rifle; automatic riflemen carry a heavier gun with a top magazine and bipod.
- **Soldier poses:** walking (rifle at port arms) or running when the squad stance is Move fast or Assault (longer stride, leaning forward). Pinned squads go prone: they crawl when moving and fire lying down. Stationary soldiers kneel when they fired in the last 4 s or sit in a trench or cover, and shoulder the rifle to fire (kick and muzzle flash). Otherwise they stand at ease. The wounded lie on their side. The stride follows distance actually covered, so it stays in step at any game speed.
- **Tank:** camouflage-painted hull and turret in the nation's paint scheme, side skirts, sloped glacis with spare track links, vision ports and hull MG, engine grille, exhausts, tools and tow cable, a turret with stowage bin, cupola with the commander showing, hatches and smoke dischargers, and a long gun with a muzzle brake.
- **Tank animation:** track cleats move and road wheels, sprocket and idler turn with distance driven. The hull bobs and rocks slightly on the move. The turret turns toward the tank's current target at about 50° a second. The gun recoils about 0.45 m with a muzzle flash when it fires.
- **Javelin team** *(v30)*: see *Javelin team* above.
- **Artillery:** a 105 mm field howitzer: spoked wheels (eight spokes, tyre, hub) that turn as it moves, axle and saddle, a double shield with bevelled top and apron, cradle with recuperator, a long barrel with breech and muzzle. Emplaced, the split trails spread with spades and ammo crates and shells lie behind; moving, the trails close with a towing eye. The barrel elevates with the range of the last target, from 15° up to 60° (18° + 42° per km), turning at 15° a second (4° while moving), recoils 0.7 m and shows a muzzle flash.
- **Artillery crew:** four soldiers: gunner at the sight, loader with a shell, ammo bearer kneeling by the crates and a spotter standing off to the side with binoculars. They duck when the gun fires and push it when it moves.
- **Crew losses:** crews thin out as the gun takes damage. With n crew, crewman i (counting from 0) stays while HP is above i/(n+0.5) of maximum: artillery loses its spotter first; the gunner stays until the gun is destroyed.
- **At a window** *(v29)*: a soldier holding a building position stands at the nearest window of his wall, on his own floor (positions are shared round the floors, up to the 4th), leaning out over the sill with head, shoulders and rifle outside the wall. He faces out, or turns toward his target up to 65° either side, and shoulders and fires with the usual kick and muzzle flash. Drawn 1.7× life size (soldiers outside are 2×) so he fits the window. His team dot sits by his window.
- **Vaulting** *(v29)*: crossing a wall or fence takes 0.7 s: the body rises about 0.55 m, the torso pitches forward, one hand goes down on the wall and the knees tuck up and over.
- **Dragging a casualty** *(v29)*: see §5a.
- **Smooth transitions** *(v25)*: when a soldier or gun crew changes stance (walking to kneeling, running to prone, a crew limbering up or emplacing), the limbs move into the new pose over 0.3 s instead of snapping. A man who is wounded falls over in 0.55 s instead of appearing on his side.
- **Vehicles on the ground** *(v25)*: tanks, jeeps and guns pitch and roll with the slope under them (at most 26° pitch and 20° roll). Tanks and jeeps squat back as they pull away and dip their nose when they brake; a tank's hull rocks back when its gun fires; jeeps roll out of a turn and running soldiers lean into one. All of it eases in over a fraction of a second. Cosmetic only.
- **Detail at a distance:** small parts (pouches, straps, hands, wheel bolts, track cleats and similar) are drawn only when the camera is closer than 600 m.

### Uniforms, camouflage and unit size *(v23, all colours default)*

Troops and vehicles no longer wear bright team colours, so at a glance it is hard to tell friend from foe; spotting is part of the fight. Red, blue and yellow stay only on the map and in the interface: territory tint, HQ rings and flags, fort pennants, the nation chips and the battle log.

| Nation | Uniform | Headgear | Vehicles and guns |
|---|---|---|---|
| North | Field grey smocks with olive and brown splinter patches | Grey steel helmet | Dark-yellow base with olive green and red-brown blotches |
| South | Plain olive drab, faintly mottled | Olive steel helmet | Olive drab with black and earth-brown disruptive bands |
| Rebels | Mismatched khaki with green and brown patches | Brown field cap | Sand base with faded green and grey patches |

- **How it is drawn (3D):** each uniform and vehicle pattern is three layers of blotches laid over a base colour, in that nation's four colours. Uniform blotches are about hand-sized; vehicle blotches are about a metre across. A hit flashes the unit white as before; selected units are drawn slightly lighter.
- **2D view:** soldiers are discs in the uniform's base colour with a dark outline; tanks, Javelin teams and artillery are filled with the nation's camouflage pattern at an 8 m repeat.
- **Team dots** *(v27, Brad's request)*: every unit you can see has a small dot above it in its nation's map colour (blue North, red South, yellow Rebels), so units are easy to find and tell apart. Squad leaders show their pip filled in the team colour instead. Building-occupant badges stay neutral. Your selection rings, orders and low-ammo dots still show only on your own units.
- **Wrecks** *(v27)*: a destroyed tank stays on the map for the rest of the battle as a charred, blackened hull with its turret knocked askew (dark triangle in 2D). It burns and smokes for 45–70 s (26–40 s before v35). Since v29 it is hard cover that blocks sight, fire and movement (§4b). Wrecks show no team dot. Javelin teams and artillery still vanish when destroyed.
- **Unit size:** 3D models are drawn about 18% larger than before (soldiers 2.0× life size, tanks 1.35×, Javelin teams and artillery 1.65×). **v36:** 15% larger again (soldiers 2.3×, tanks 1.55×, Javelin teams and artillery 1.9×, jeeps 1.78×), and 2D shapes 36% larger than the true size, never smaller than 3.8 px (soldiers) or 6.4 px (vehicles and guns). When you zoom out they grow further, starting at 650 m camera distance (was 800 m) up to 5× (was 4×). In 2D, shapes are 18% larger and never smaller than 3.3 px (soldiers) or 5.6 px (vehicles and guns) on screen.
- **Rules unchanged:** sizes are visual only; hit chances, cover and spotting still use the real unit sizes.

### Explosions and battle effects *(v19, cosmetic only)*

Effects are particles that move on game time, so pausing freezes them and every game speed looks the same. They show in both 3D and 2D, are not hidden by fog of war (you see smoke rising over the hill), and play the same for AI and player fire because they come from the shell impacts themselves.

| Effect | What you see |
|---|---|
| **Artillery (105 mm)** *(v35)* | A white-hot flash (about 22–36 m across, 0.17 s) inside a wider orange glow that lights the ground and nearby units for 0.4 s; about 30 **spark streaks** flying out at 22–55 m/s, drawn along their flight; a rolling fireball that cools from yellow to dark red in under a second; earth (snow on winter maps) thrown 15–25 m up in lumpy clouds; about 48 clods and 10 large dark chunks flung out and landing *(v36.1, was 32 and 6)*; a ring of dust racing out along the ground. Then a **tall column of black smoke**: 44 lit puffs fed from the ground over about 3.5 s, fast ones rising highest and growing biggest, so the column is narrow at the foot and billows out at the top, 30–40 m high after 6 s. The puffs are lumpy *cauliflower* clusters whose edges facing the sun are lit off-white and whose far sides are shaded, like the reference shots. A low skirt of smoke rolls out round the foot. *(v36.1)* For the first 2–3 s, tongues of flame climb inside the column and its first puffs start fiery orange and darken as they rise, so fire and smoke mix; about 24 more clods are thrown out of the rising smoke over the first 1.2 s, and 8 big chunks trail smoke as they fly. The column leans and drifts with the wind and clears in 10–12 s (was 11–16 s). Leaves a crater and a **scorch splat** (§ *Shell craters*). |
| **Artillery looks** *(v36.4)* | Each shell picks one of **four** looks at random *(v37 added D)*, so a barrage isn't the same blast over and over. All share the flash, spark streaks, clods, chunks, scorch and crater above, and all clear in 10–12 s. **A, black column:** the tall column described above. **B, earth geyser:** a curtain of earth (snow on winter maps) shoots 25–35 m up and falls back, with about 22 more clods thrown high; flame rolls out low along the ground; then a shorter, wider, dust-brown cloud (38 puffs, spread out up to 4 m a second) boils up with fire inside it. **C, fireball:** a ball of fire climbs 15–20 m and rolls over into a black mushroom cap on a thin stem of smoke, with 2–3 secondary pops of flame and sparks within 9 m of the impact in the first second. **D, inferno** *(v37)*: about 70% fire, 30% smoke. A roiling ball of orange flame (30 puffs, 12–19 m) burns for about 2 s, then flame keeps licking up from the crater for another 4–5 s as it dies down; about 14 chunks of debris fly 6–17 m/s out **on fire**, each trailing flame then smoke; about 70% of them start a **small fire where they land** that burns for 8–14 s; rising embers; and only a thin, low cloud of hot soot (9 puffs) instead of a column. IEDs always use their own look. |
| **IED** *(v35)* | As artillery, but 20% bigger, with more earth and clods, a browner, wider column (50 puffs), and 4 patches of burning debris on the ground around it for 6–12 s. Its damage is unchanged (an artillery shell plus the tank-track hit). |
| **FPV drone** *(v37)* | A white flash (10–15 m, 0.13 s) and an orange glow, a fireball about the size of a tank HE round (10 puffs, 3.5–8 m), 6 burning fragments thrown 5–12 m out, 14 spark streaks, a little dust and only a thin puff of dark smoke (3 puffs, 2.5–4 s). Used for hits, misses and drones shot down by a tank's MG, with the tank-shell bang. |
| **Tank HE** | Flash, a 7 m fireball, a smaller earth spray, about 10 clods, 8 spark streaks *(v35)* and lit grey smoke for 4–7 s. |
| **Hand grenade / AT4 or Javelin miss** | Short flash, small burst of flame, a puff of dirt and a few clods, light smoke for 3–4 s. |
| **Rifle and MG tracers** *(v37)* | Each round's tracer line lasts 0.07 s (was 0.15–0.18 s) and fades as (1 − age/life)^2.5, so a fire fight shows short flicks instead of solid lines. Constants `TRACER.life`, `TRACER.pow`. |
| **Round striking armour** | A shower of about 20 sparks, a small flash and a puff of black smoke. |
| **Tank destroyed** | Secondary explosion with a fireball, flying black debris, sparks and spark streaks, then the wreck **burns** *(v35: longer and thicker)*: flames for the first 45% of 45–70 s and a plume of lit black smoke the whole time, one puff every 0.25 s, rising 30 m and more and leaning downwind, thinning as it dies down. |
| **Gun destroyed** | Larger HE burst with black smoke. |
| **Recon jeep destroyed** *(v35)* | The same burst, then the spot burns with a smaller plume for 20–30 s. |
| **Big guns firing** | Tank and artillery shots throw a tongue of flame and a puff of grey propellant smoke; artillery also kicks up a ring of dust. Shown only where you can see the gun. |

- **Wind:** each battle picks a random wind of 0.8–2.2 m/s; smoke drifts with it.
- **Snow maps** (Ardennes): the earth thrown up is pale grey-white instead of brown, so the black column and scorch stand out against the snow.
- **Lit smoke** *(v35)*: in 3D the shader lights each smoke puff from the sun's direction as seen from the camera, so the bright edges stay on the sun side as you rotate the view. In 2D the puffs are lit from the top left.
- **Load:** up to 6,000 particles; above 3,000 new bursts use 60% of the particles, above 4,500 35%. A 40-shell barrage is about 2,300 particles. Since v35 a shell makes about twice as many (a 12-shell barrage peaks around 1,600), and the smoke lasts longer; the same caps apply.
- **Far zoom:** in 3D, particles grow with the square root of the unit scale-up, so blasts stay readable when units are drawn larger.

---

## 4. Cover and fortifications

| Position | Rifle / AR hit chance | Blast damage | Who can use it |
|---|---|---|---|
| Building | × 0.25 (damaged × 0.35) | × 0.35 (damaged × 0.50) | Infantry only; 2–12 positions at the windows (§4a) |
| Rubble *(v21)* | × 0.50 | × 0.50 | Infantry, artillery, Javelin teams; 2–6 positions per wrecked building, 4 per wrecked fort |
| Fort | × 0.30 | × 0.30 | Infantry, artillery, Javelin teams; 7 positions |
| Trench | × 0.50 (× 0.9 from its flank, §5d) | × 0.50 | Infantry, artillery, Javelin teams; a position every 8 m |
| Tank wreck *(v29)* | × 0.40 when the wreck is between him and the shooter (within about 69°), else × 1 | × 0.60 | Infantry, artillery, Javelin teams within 5.5 m of the hull; 6 positions round it (infantry) |
| Shell crater *(v29)* | × 0.60 | × 0.50 | Anyone in a crater with a radius of 4 m or more (artillery shells), within 84% of its radius; 3 positions each (infantry) |
| Stone wall *(v29)* | × 0.50 when the shooter is on the other side | × 0.60 | Infantry standing still within 2.5 m |
| Fence *(v29)* | × 0.85 when the shooter is on the other side (it hides, it doesn't stop rounds) | × 1 | Infantry standing still within 2.5 m |

Tanks and jeeps never get cover.

**Building limits:** 800 m of trench and 3 forts per player, inside your own territory, off water and buildings.

**Size:** trenches are 12 m wide; forts have a 14 m radius.

**3D models:**
- Trench: a dug floor with sandbagged inner faces and earth outer banks.
- Fort: a hexagonal concrete wall with a sandbag course, an opening toward the owner's HQ, and a pennant.

### 4b. Wrecks, craters, walls and fences *(v29, all numbers default)*

**Tank wrecks.** A wreck is a 8.4 × 4.2 m block (the hull), lying the way the tank faced.
- **Movement:** nobody passes through it. A unit whose next leg runs into it steps round the nearer corner; vehicle routes avoid the 20 m route cells with a wreck (3× cost).
- **Sight:** a line of sight that passes within 2.7 m of the hull, more than 6 m from both ends, is blocked unless it clears the hull by more than 3.5 m (a man on a hill or in a building sees over it). On the fog map a wreck casts a narrow shadow from ground-level observers.
- **Fire:** a rifle, MG, tank or AT round whose path crosses a wreck (more than 10 m from the shooter and outside the last few metres before the target) is stopped 60% of the time.
- **Cover:** see the table above. Squads pick the 6 positions round a wreck only on the side away from the enemy.

**Shell craters.** Every impact still leaves a crater (artillery 5.5 m, tank HE 2, AT4 and Javelin 2, mines 2.2, grenades 1.6 m radius). Craters of 4 m or more (artillery and building hits) are cover with 3 firing positions each, and are drawn as real hollows with a raised rim in 3D (2 m and up). Up to 600 craters stay on the map; when there are more, the oldest small hole goes first.

**Stone walls and fences.** On every map but the bocage (where the hedgerows do that job), about 45% of field edges get a low wall or fence in 5 m pieces, with a gate gap or two. Stone walls stand near villages and towns and on most of Gettysburg; split-rail fences elsewhere and on all of Brandywine. They keep off roads, water, woods, buildings and 130 m round each HQ. A random map has roughly 2,000 pieces (about 10 km).
- **Infantry** vault a wall or fence: 0.7 s at half pace, with a vault animation.
- **Vehicles:** tanks knock down any piece they cross; jeeps and guns flatten fences and bump over stone walls at 40% speed.
- **Shelling:** an artillery shell knocks down pieces within 5 m, a tank HE round within 2.2 m. Knocked-down stone walls leave a line of scattered stones (no cover).
- **Cover** is one-sided: see the table above.

**Who uses this cover (player and AI alike):**
- **Stopping:** a squad that halts now also weighs the lee side of walls facing the threat (stone 4.5, fence 1.2, × how squarely it faces the enemy), crater positions (4.5) and the lee positions of wrecks (5.5), next to trench, fort and building positions (7).
- **Pinned on the move:** each man not already in cover crawls to the best crater, wreck lee, wall lee or wood edge within 15 m.
- **Casualties:** a wounded man is dragged to craters, the lee of wrecks and stone walls too (§5a).
- AI squads move, halt and get pinned through the same code, so they use all of it.

**Tooltip:** hovering shows *Burnt-out tank*, *Shell crater*, *Stone wall* or *Fence* with what it does.

### 4c. Shelled woods *(v36.6, designer asked for trees that artillery eventually destroys; all numbers default)*
- **Tree strength:** conifers and broadleaf trees 4 points, hedgerow bushes 2.
- **Damage:** an artillery shell or IED takes 2 points from every tree whose crown edge is within 7 m of the burst and 1 point out to 16 m. A tank HE round takes 0.5 within 5 m. Small arms, grenades, AT4s and Javelins do not hurt trees.
- **Stripped (half points or less):** the crown shrinks to about 60%, turns brown-olive and looks broken (2D: a ragged outline; 3D: a shorter cone or smaller crown). Leaves and splinters fly when it happens.
- **Felled (0 points):** a splintered stump, its trunk lying on the ground in a random direction (broadleaf and conifer; bushes just vanish), and churned earth with splinters on the map.
- **Thinned woods:** a 10 m woods cell whose trees are all stripped blocks sight and stops shots half as well (each such cell counts 0.5 of the 4 woods cells that block sight; 12.5% instead of 25% chance to stop a round). Tooltip: *Shelled woods*.
- **Flattened woods:** once every tree of a cell is felled, the cell is open ground: no sight block, no cover, no slowdown, and the route grid is updated. Tooltip: *Shattered trees (no cover left)*. Shell craters left by the barrage still give their usual cover (§4b).
- **AI and squads:** every cover, route and flanking choice (spreading to cover, flank routes, crawling to cover when pinned, AI positions) reads the live woods map, so flattened woods stop counting as cover at once. A squad of any nation sitting idle in woods that are flattened under it looks again for cover around where it is (other woods, craters, walls, higher ground). Sight lines of every unit within 420 m are recomputed.
- About 14 shells landing inside 30 m felled roughly 40% of the trees in that patch in testing.

### 4a. Towns, buildings and destruction *(v21, all numbers default)*

**Towns.** Gettysburg, St-Lô (Normandy) and Bastogne (Ardennes) have a built-up core, and each random map gets one town at a road junction away from the HQs. Brandywine (1777) stays rural.
- **Street grid:** 36 m blocks between 24 m streets, laid on the 20 m route grid so every street stays open. Core radius: Gettysburg 150 m, St-Lô 160 m, Bastogne 170 m, random 120–170 m. Blocks thin out past 70% of the radius.
- **Country roads** stop at 80% of the radius and the streets take over. Where one still crosses a block, the lots within 10.5 m of it stay empty.
- **Town square:** the block nearest the centre is a paved square with the church on one of the next blocks.
- **Blocks:** mostly two terraces of townhouses facing the streets (3–4 lots each side, 2–3 floors, 3–4 in the core), with a yard open on at least one side. In the core, 45% are pairs of 4–5 floor apartment blocks (34 × 15 m); at the edge, 30% are a 2-floor factory (34 × 28 m, chimney).
- **Around towns and in villages:** houses of 1–2 floors (2–3 near a town) and barns (16–25 × 9–13 m, 1 tall floor, 22% of village lots). No farm fields within 50 m of a town.

**Building types**

| Type | Floors | Wall height | Roof | Material × |
|---|---|---|---|---|
| House | 1–3 | 3.2 m per floor | Gable, 3 m | 1.0 |
| Barn | 1 | 6.5 m | Gable, 4 m | 0.7 |
| Townhouse | 2–4 | 3.2 m per floor | Low gable, 2.2 m | 1.1 |
| Apartment block | 4–5 | 3.2 m per floor | Flat | 1.2 |
| Factory | 2 | 7.9 m | Flat, 12 m chimney | 1.0 |
| Church | 2 | 9 m nave | Gable, 5 m; 7 m square tower to 22 m with an 8 m spire | 1.3 |
| HQ | 2 | 6.4 m | Gable, 2.5 m | 1.4 |

**Firing positions:** round(footprint m² / 28 × (1 + 0.5 per floor above the first, up to the 4th)), 2–12, spaced round the walls 2.2 m inside them (soldiers at the windows).

**Bigger village buildings** *(v36, designer asked for bigger buildings; 1.25 is default)*: houses, barns and HQ buildings are 1.25× longer and wider than before (houses about 11–20 × 9–15 m, barns 20–31 × 11–16 m, HQ 20 × 14 m), and villages spread 14% wider so they keep about the same number of houses. They keep their old hit points (the formula below uses the old footprint), and get more firing positions because they are bigger. Town-centre blocks (townhouses, apartment blocks, churches, factories) keep their size, because widening them would close the streets.

**Hit points:** 30 + footprint m² × (0.45 + 0.2 × floors) × material. Examples: 12 × 9 m one-floor house 100; 3-floor townhouse about 200; 5-floor apartment block about 900; fort 400.

**Damage** (building points):
- Artillery shell: 100 within 4 m of a wall; 50 fading to 0 out to 15 m.
- Tank HE round: 35 where it bursts (a round aimed at a building bursts on the first wall it meets).
- Rifles, automatic rifles, grenades, AT4s and Javelins: none.

**Damaged** (below half HP): walls are scorched and broken, the roof is gone, men inside take hits × 0.35 and blasts × 0.5, and upper-floor sight drops by half.

**Collapse** (0 HP): each man inside is put out of action half the time (the usual wound-or-kill roll), the rest lose 40% of their health and are fully suppressed. Survivors drop into the rubble positions. The ground becomes rubble: open to sight and movement, cover × 0.5, slow going. A wrecked fort leaves rubble the same way and half its garrison is caught by the collapse.

**Who shells buildings:**
- **Tanks** fire HE into a building the enemy is known to hold when no target in the open is in sight. Known means an occupant is seen, or fired in the last 6 s from a building in view. A building is a big target: hit chance × 1.3. A tank needs a clear line to some part of the building (no hill, other house or smoke in the way). AI tanks halt to fire.
- **Artillery** with no fire mission weighs a held building as 1.5 per man inside against its usual cluster score, and shells the building when it scores higher.
- **Your orders:** right-click a building the enemy holds with tanks or artillery selected. Tanks keep shelling it until it is rubble or you give them another order; artillery gets a fire mission on it. Squads in the same selection still attack it (§5d). The log says when a tank has no clear shot from where it stands.

**Reading a building:** the tooltip shows its type, floors and how intact it is. In 3D the walls show windows on every floor; a damaged building loses its roof and its walls are broken off; rubble is a heap with stubs of wall.

**Data for other systems:** each building has `id`, `kind`, `floors`, `hp`, `maxHp`, `state` (`intact`, `damaged`, `rubble`), `dead`, `doors` (points 2 m outside each wall, the street side first) and `top` (3D roof height).

---

## 5. Squads

- **Make-up:** squad leader (◆), then fire team A and fire team B. Each fire team has a team leader, automatic rifleman, grenadier and rifleman. If the leader dies, the next soldier leads.
- **Formations:**
  - **Double column on roads:** rows 7 m apart, files 6 m apart.
  - **Single file in woods:** 6 m apart.
  - **Wedge in the open:** two fire-team wedges either side of the leader, about 7 m spacing.
  - The formation changes only after 1.5 s on the new ground.
- **Pace:** the leader walks at 90% speed; followers catch up at up to 1.3×.
- **Spreading out on arrival:** each soldier picks a spot within about 66 m, at least 12 m from his squadmates, in a line facing the threat.
  - Preferred: free trench, fort or building positions, then the far side of wrecks, shell craters and stone walls facing the threat *(v29)*, then forest edges facing the enemy, then high ground.
  - Roads count against a spot, and spots next to other squads are left free.
- **Individual control:** a soldier ordered on his own goes exactly where sent and doesn't spread. A squad-level order puts him back in formation.
- **Contact:** an enemy seen within 320 m of the leader.
- **Bounding overwatch** (Normal stance, in contact): on an 11 s cycle, one fire team holds and fires while the other moves for 6 s, then the whole squad halts for 5 s. The teams alternate.

### Suppression

Each soldier has suppression from 0 to 1. It decays 0.1 per second (faster with squad experience, see §5a).

**Sources:**

| Source | Suppression added |
|---|---|
| Rifle shot at the soldier | +0.2 on a hit, +0.12 on a miss (halved in cover) |
| Automatic rifle burst *(v31)* | +0.4 to the target, up to +0.2 within 13 m (halved in cover) |
| Tank or jeep MG burst *(v31)* | +0.4 to the target, up to +0.2 within 13 m (halved in cover) |
| Artillery | up to +0.6 within 60 m |
| Tank round | up to +0.35 within 20 m |
| Hand grenade | up to +0.45 within 15 m |
| AT4 or Javelin miss | up to +0.4 within 12 m |

**Effects:**
- Accuracy × (1 − 0.5 × suppression)
- Reload time × (1 + 0.8 × suppression)
- Speed × (1 − 0.35 × suppression)

**Pinned** *(v31 machine-gun suppression, designer's request; numbers default)*:
- A squad is pinned when its average suppression goes above 0.55 (0.85 in Fast or Assault stance), plus the rank's pin bonus, minus 0.15 when shaken or broken. Since v31 this applies to squads holding a position too, not only moving ones (not during a battle drill or a fall-back).
- A pinned squad **can't move**: move orders wait until its average suppression drops below 0.3. Moving squads stop, throw smoke and crawl to cover.
- Pinned men **fire at 50% of their accuracy and 1.5× slower** (on top of the suppression penalties above), so a machine gun fixing a squad lets another one move on it.
- Before v31 MG bursts added +0.3 / +0.12 within 9 m and only moving squads could be pinned.

### 5a. Casualty care, morale and experience *(v13, all numbers default)*

**Wounded** *(reworked in v16)*. When an infantryman in a squad drops to 0 HP, he is wounded instead of killed 40% of the time.
- A wounded man lies where he fell (red cross). He can't move, can't shoot, doesn't count for capturing ground, and isn't picked as a rifle or grenade target (blasts still hit him). Any further hit kills him.
- **Bleeding out:** untreated, he dies after 120 s. Once a medic reaches him he stops bleeding.
- **The squad responds:** it halts (shown as COVERING) and gives covering fire: everyone except the medics reloads 30% faster. No bounding while it covers.
- **Medics:** the nearest squadmates run to the wounded, up to 2 at a time. The squad leader only goes if he's the last man.
- **Drag to cover:** if the squad is in contact or was hit in the last 3 s and the wounded man isn't in cover (woods, trench, fort, building, crater, next to a wreck or behind a stone wall), the medic drags him to the best cover within 30 m, away from the enemy, at 35% of walking pace. Since v29 he walks on until the wounded man himself is in the spot. In 3D the medic walks backwards, bent double with both hands on the man's collar, and the casualty slides along on his back, head first *(v29)*.
- **Treatment:** 30 s (shortened by the rank's healing speed). He returns to duty at **75%** HP. Treatment works anywhere, under fire too.
- **Leaving the wounded:** a squad that is assaulting, moving in Move fast stance, bounding (moving in contact in Normal stance) or falling back leaves its wounded for now and carries on. Once it halts, it goes back for any of its wounded within 300 m. Wounded left further away bleed out.
- **Back to 100%:** only out of contact (10 s) with the squad leader within 250 m of an HQ the nation holds. Men there regain 0.2 HP/s, or **0.6 HP/s within 100 m** *(v36)*.
- **Replacements at the HQ** *(v36, designer's 100 m and 5 points; the 6 s pace is default)*: a squad out of contact (10 s) with its leader within **100 m** of an HQ its nation holds takes on a replacement for each man it has lost (dead, or so many wounded that it is short of 9), **one every 6 s at 5 points each**, while the nation has the points. The squad keeps its kills and rank. Each new man takes the first missing role (team leader, automatic rifleman, grenadier, rifleman), with full ammunition and 2 grenades. Morale recovers as the squad fills up. The log reports the total when the squad is full or the points run out. Not while falling back or merging.
- **Orders:** a squad covering a casualty holds until he's treated, even if ordered to move (it moves off afterwards). Switch it to Assault or Move fast to leave him.
- **Squad wiped:** if no one in a squad is left standing, the nearest friendly squad within 300 m takes in its wounded. If there is none, they are left behind and bleed out.
- Kills credit goes to the shooter when the man goes down, wounded or dead. The nation's kill tally counts deaths only.

**Morale.** Counts men out of action (dead or wounded) against a full squad of 9. Healed men and merges restore it.

| State | Men out | Effects |
|---|---|---|
| Steady | 0–4 | none |
| Shaken | 5–6 | accuracy ×0.85, pinned 0.15 sooner, and on each new contact may fall back 250 m (away from the enemy, toward its HQ). Chance by rank below |
| Broken | 7+ | pulls back to its HQ on its own in Move fast stance (if more than 250 m away), and ignores move orders until it arrives. Also has the shaken penalties |

**Merging.** A squad with 2 or fewer men standing can merge into another squad of its nation, if the result has no more than 9 men standing.
- Player: select it and press **M** (or the Merge button). It joins another selected squad if one has room, else the nearest squad with room within 600 m. It walks over and merges within 35 m. A broken squad can merge while retreating.
- Experience combines as a head-count-weighted average of kills (wounded included). Example: 2 men from a 20-kill squad join 5 men of a 2-kill squad → 7.1 kills (Veteran).

**Experience.** Squads gain kills: an enemy soldier put out of action = 1, a Javelin team or artillery piece = 2, a tank = 3. Since v36 tanks, artillery pieces, Javelin teams and recon jeeps gain experience too (see below). The rank shows as gold chevrons next to the squad leader's ◆. Thresholds are set for the v12 rebalance, where most kills come from artillery and tanks: in 25-minute AI test games the best squad reached 4 to 8 kills.

| Rank | Kills | Accuracy | Hits that land when still | Concealment (still and silent) | Suppression recovery | Pin threshold | Healing speed | Shaken fall-back chance |
|---|---|---|---|---|---|---|---|---|
| Green | 0 | ×1.00 | 100% | none | ×1.00 | +0 | ×1.00 | 50% |
| Blooded | 2 | ×1.08 | 95% | none | ×1.15 | +0.05 | ×1.15 | 45% |
| Veteran | 5 | ×1.16 | 90% | seen only within 250 m | ×1.3 | +0.10 | ×1.3 | 35% |
| Elite | 9 | ×1.25 | 85% | within 210 m | ×1.5 | +0.15 | ×1.5 | 25% |
| Legendary | 14 | ×1.35 | 80% | within 170 m | ×1.7 | +0.20 | ×1.75 | 15% |

- **Accuracy** multiplies the hit chance of rifles and automatic rifles.
- **Hits that land when still:** while a soldier is not moving, this share of hits on him still land. The rest are near misses (they still suppress).
- **Concealment:** Veteran and up can't be seen beyond this range while not moving and not having fired in the last 5 s.
- **Better cover:** when a squad stops, it searches 8 m wider per rank for cover and weights woods, forest edges and high ground 15% more per rank.

**Vehicle and gun experience** *(v36, designer asked for tanks and artillery; Javelin teams and jeeps included, numbers default).* Each tank, artillery piece, Javelin team and recon jeep keeps its own kill count on the same scale and thresholds as squads (main gun, MG, missile and shell kills all count). Artillery kills count half, because a gun far behind the line kills a lot. A ranked vehicle or gun gets:
- **Accuracy** ×rank accuracy (tank gun, tank MG, AT4-style hit rolls; Javelin hit chance ×rank, up to 98%).
- **Reload** divided by rank accuracy: Legendary reloads 26% faster.
- **Artillery:** scatter and the 2 s laying time are also divided by rank accuracy. **Javelin:** the 3 s lock too.
- Gold chevrons beside the vehicle (2D and 3D), and the Selected panel shows its rank, kills and bonus. Promotions are logged ("Tank 58 is now Veteran").

**AI use.**
- Heals: the AI waits up to 30 s longer before launching an assault while any of its attack squads is covering a casualty. Between attacks, an attack squad missing 2 or more men's worth of health goes back to its HQ to heal to full, then rejoins.
- Retreats: broken squads pull back as for the player and are set aside. Once healed with 5 or more men they rejoin the attack; with 3–4 men they garrison the HQ.
- Merges: every squad with 2 or fewer men merges. It prefers the nearby squad with the closest kill count, so veterans stay together.
- Values veterans: a Veteran or better attack squad that becomes shaken is pulled back to the HQ to recover instead of being thrown back in.

### 5b. Facing *(v17, all numbers default)*

- **Order:** with units selected, hold the right mouse button on the destination and drag the way they should face, then release. An arrow, the frontage line and a tick for each unit's spot show while dragging. A drag shorter than 14 screen pixels is an ordinary right-click (move, or focus fire on an enemy). Works in the build phase too, where units are placed at once already facing.
- **Layout:** the selection forms a line across the facing, centred on the click, in the left-to-right order the units stand now: squads 40 m apart, tanks 20 m, Javelin teams and artillery 18 m, single soldiers 8 m.
- **Squads:** on arrival each soldier takes cover spread across the ordered front (the facing replaces the nearest-threat direction that is used otherwise) and turns to face it.
- **Turning speed (standing):** soldiers 230°/s, tank hull 46°/s (half with wrecked tracks), tank turret 40°/s, Javelin team 230°/s like soldiers *(v30)*, artillery 20°/s.
- **Firing arcs:** an idle soldier fires within 60° of where he faces; outside it he turns first (about half a second at worst). Moving soldiers fire in any direction. Javelin team ±60°, and it must face the target before the lock starts *(v30)*. A tank's turret must be within 3° of the target. Artillery fires in any direction.
- **Tank armour:** hits from within 45° of the hull's front × 0.75, from the side × 1, from within 45° of the rear × 1.5. AP: 4 hits kill from the front, 3 from the side, 2 from the rear. AT4 *(v30)*: its own shares instead, 25% / 50% / 75% of full HP (4, 2, 2 hits). Javelin: top attack, 30 damage from any side.
- **Holding a facing:** a unit returns to its ordered facing when it has no target. An ordinary move order clears the facing. Tanks with no ordered facing turn their front to the nearest seen enemy tank or Javelin team within 600 m.
- **Not changed:** sight is still all round (no vision arcs), and the hold-fire ambush still springs at 100 m or when fired on.

### Stances

| Stance | Behaviour |
|---|---|
| Normal | Bounds in contact, returns fire, smoke when pinned; attacks and flanks resistance in its way that it can take on (§5d) |
| Move fast | No bounding, +5% speed, pinned only above 0.85 |
| Hold fire (ambush) | Silent until an enemy is within 100 m or the squad takes fire, then everyone fires at once |
| Assault | +12% speed, grenades out to 35 m, pinned only above 0.85 |

---

### 5c. Sound *(v18, all numbers default)*

- **Recorded clips** *(v20.1)*: the moving tank, tank cannon, AT gun (since v30 used for the Javelin and AT4 launch), artillery firing, incoming shell whistle, rifle shots *(v20.2)*, automatic rifle and tank MG bursts *(v20.3)*, hits on tanks *(v23.1)* artillery impacts and landmines *(v27.1)* use real recordings, embedded in the HTML as small mono MP3s (about 520 KB), so the game is still one file. A random take is picked each time with ±6% pitch, and the whistle is timed to end on impact. All are CC0 (public domain) from freesound.org:
  - Moving tank: "t26_moving_01" by greatmganga (T-26, 329800), looped.
  - Tank cannon: "Tank Shots" by qubodup (239135, US Government footage) and "Tank fire Mixed" by GaryQ (127845).
  - AT gun: "6 Pdr gun" by AdamHarvester (702455).
  - Artillery firing: "Artillery Gunfire" by qubodup (239137) and "69th Field Artillery Gun" by InMotionAudio (702245).
  - Incoming shell: "Incoming mortar 1–3" by Zagge28 (241840, 241839, 241838).
  - Rifle *(v20.2)*: "Mauser 98k Shooting" by Walking.With.Microphones (802675), "lee enfield 303 rifle fire shot" by kyles (450852), "M1 Garand being shot once in the woods" by serøutōnin--deprivəd (883066), "M1 Garand Rifle" by nioczkus (386842), "Rifle gunshot, one shot" by felix.blume (710084).
  - Automatic rifle *(v20.3)*: "automatic rifle ... 4-round burst" by serøutōnin--deprivəd (855653), "Machine Gun Burst" (482121) and "Automatic Rifle Burst 5" (854507) by qubodup.
  - Tank MG *(v27.1)*: three bursts from "R12-16-Military Machine Gun" by craigsmith (486047), "Heavy Machine Gun" by ShawnyBoy (165394) and ".50cal Avenger training" by qubodup (160355, US Government footage).
  - Artillery impact *(v27.1)*: "Explosion" by qubodup (182429), "Explosion, Medium Blast" by Kinoton (516914), "Explosion" by FlashTrauma (398283), "explosion_big_01" by derplayer (587194), "Huge Explosion" by unfa (259300).
  - Landmine *(v27.1)*: "M406 HE shell explosion on gravel" by vabadus (151076), "Explosive 1 v1 [DOD 130303]" by qubodup (182432, US Government footage), "explosion_big_02" by derplayer (587193).
  - Hits on tanks *(v23.1)*: "Anvil Hit 1" and "Anvil Hit 2" by michorvath (270589, 270588), "Metallic Slam (Anvil)" by OOF9 (841804), "2lb sledge on anvil" by itinerantmonk108 (554012).
  - Glancing hits *(v23.1)*: "bullet ricochet" by aust_paul (30932), "Ricochet 2" by morganpurkis (392975), "Bullet_Ricochet_01" by Artmasterrich (345413), "HeavyBulletPing" by wilhellboy (351371).
- **Procedural:** every other sound is synthesised with Web Audio from noise and oscillators, and the synthesised versions stand in for the clips if they can't be decoded. Audio starts with the first click or key press (browsers block it before that).
- **Sounds:** rifle crack; automatic rifle bursts (6 rounds since v30, ~9 a second); tank MG bursts (10 rounds since v30, ~13 a second); tank cannon (crack, boom and rumble); AT gun (sharper crack); artillery firing (deep boom); an incoming shell whistle ending on impact; artillery impact (big blast with falling debris); tank and AT HE impacts; hand and AT grenades; a heavy metal clang when AP, AT-gun or AT-grenade hits strike a tank's side or rear, and a ricochet when they strike the front armour (where they do × 0.75, a glancing blow) *(v23.1)*; a tank brewing up when destroyed (blast with secondary cook-off bangs); the pop and hiss of smoke; and an engine and track sound for tanks that only plays while they move (no idle sound).
- **Where you hear from:** the ground at the centre of the view, raised by the camera's height, so zooming in brings the fight closer. Loudness is ref / (ref + distance), where ref is how far the sound carries: rifle 220 m, automatic rifle 260 m, tank MG 280 m, smoke 200 m, grenade 350 m, AP clang 400 m, shell whistle 420 m, HE impact 450 m, AT gun 550 m, tank cannon 600 m, tank brewing up 800 m, artillery firing and impact 900 m. Far sounds lose their treble, and sounds pan left or right by where they are on screen.
- **Tank engines** *(v30.2)*: each moving tank is its own sound source, heard only within **500 m** of the ground point at the centre of the view (ground distance; camera height and zoom don't count). Loudness 1 alongside, 0.66 at 100 m, 0.29 at 250 m, about 0.06 (faint) from 400 to 450 m, then fading to silence at 500 m. Each tank pans by its own screen position and its sound gets duller with distance. Fog of war doesn't matter: an unseen enemy tank within 500 m can be heard. The 4 loudest moving tanks play at once. Stopped tanks are silent.
- **Limits:** at most 2 to 4 starts of each sound per 0.12 s and 48 playing at once, so big fights stay readable.
- **Controls:** a speaker button (or **N**) mutes, and a slider sets the volume. Both are remembered between visits.

### 5d. Battle drills *(v20, all numbers default)*

Taken from the US Army Ranger Handbook's battle drills: react to contact, squad attack, enter and clear a building, and react to indirect fire. You give the order; the squad works out how.

**Squad attack (base of fire and flank).**
- **Ordering it:** with squads selected, right-click an enemy soldier, Javelin team or artillery piece, or a building enemy soldiers hold. Individually selected soldiers and vehicles focus fire.
- **Right-click attack by stance** *(v36, designer's spec; distances default)*: right-clicking an enemy unit makes every selected unit **drop all earlier orders** (route, queued waypoints, fire mission, building target, merge, mine planting, ambush) and attack it. Each squad picks its way by its current stance:
  - **Normal:** the base of fire and flank drill below.
  - **Move fast:** straight at it with no bounding, every man focusing on it and closing to 150 m (half rifle range) before stopping to fire.
  - **Assault:** rushes the objective at once (the drill's assault phase, grenades out to 35 m).
  - **Hold fire:** the ambush is sprung and the squad fires at it from where it stands. It doesn't close the range; a man moves only if he has no line of sight to the target, until he does.
  - **Against a tank or jeep:** squads close to AT4 range (Normal and Hold: about 255 m; Fast and Assault: 150 m) and the AT4 gunner prefers that vehicle. Javelin teams only take vehicles, so they ignore an order to attack men.
- **One squad:** the squad goes to ground for 3 s and returns fire. Fire team A stays as the **base of fire** (reloads ×0.75 while doing it); the squad leader takes fire team B round the flank. With fewer than 5 able men the whole squad flanks.
- **Several squads:** the squad nearest the objective is the base of fire; the others flank, alternating sides (the first takes the better side, the second the other). The base of fire holds until the flankers finish, or the objective has been quiet for 15 s.
- **Closing in:** a squad more than ~210 m away first moves up: the base of fire to 140 m from the objective, the flankers to 180 m.
- **Flank point:** 110 m to the side of the objective and 30 m back toward the attacker. The side is chosen for the better covered and concealed route (woods count 1, buildings 0.7, deep water −2), fewer enemies near the flank point, and higher ground.
- **Covered route:** the maneuver element detours through a waypoint in woods or behind buildings when one makes the route better covered. It throws smoke between itself and the enemy as it sets off, and moves 12% faster (rushes).
- **Pinned:** if the maneuver element's average suppression goes above 0.6 it goes to ground (and throws smoke if it can), and carries on once it drops below 0.3.
- **Assault:** at the flank point (or after 70 s) the maneuver element switches to Assault stance (grenades out to 35 m) and closes on the objective; on a building it goes for the door nearest to it. In the open it keeps closing on the nearest enemy left within 60 m.
- **Done:** when no able enemy is left within 40 m of the objective, the squad consolidates there: into the building if there is one, otherwise into cover. The attack is broken off after 160 s, or if the whole maneuver element is down.
- **Enfilade:** rifle and automatic-rifle fire from within 35° of a trench's own line sweeps along it: the trench only gives × 0.9 instead of × 0.5. This is what flanking a trench buys you.

**Enter and clear a building.** Grenades go in first (the existing grenade rules). Then the assault element fights at the doors and windows: every second, each attacker within 7 m of the walls takes on a random defender. He hits with 35% × (1 + defender's suppression); if he misses, the defender hits back with 30% × (1 − half his suppression). Each exchange adds 0.25 suppression to the defender. A hit is the usual 10 damage (so wounding rules apply). When no able defender is left inside, the squad moves in and takes the firing positions. If the building is destroyed meanwhile, the squad takes the rubble instead.

**React to contact (automatic).** A squad moving in Normal stance attacks by itself, as a one-squad attack, when:
- it sees an enemy soldier or gun within 220 m (320 m if it is already under fire) that is ahead of it, between it and where it was sent;
- the enemy's strength within 60 m of that soldier is no more than its able men (soldier 1, soldier dug in or in a building 2, gun 2, any tank rules it out; roughly the doctrine of not attacking a prepared position without odds);
- it is steady (not shaken or broken), has 4 or more able men, and hasn't started a drill in the last 45 s.
After the position is taken it carries on to where it was sent. If the enemy is too strong it keeps bounding and the log asks for another squad to flank. Move fast, Hold fire and Assault stances never stop for this.

**React to indirect fire.** Two artillery shells landing within 40 m of a squad's men in 15 s make a halted squad move 100 m out of the impact area at Move fast, sideways or back (never toward the enemy), then return to its stance. Squads with half or more of their men in trenches or forts stay down instead. At most once per 40 s. AI defenders wait 45 s before going back to their positions.

**Labels:** CONTACT, BASE OF FIRE, FLANKING, ASSAULTING, CLEARING, ATTACKING (closing in). Your maneuver element's route shows as an orange dashed line to its flank point and the objective.

**AI use:** AI attack squads run the same automatic react-to-contact drill. In addition, every 25 s during an assault, when its attack squads meet an enemy soldier or gun within 260 m, the AI groups up to 3 nearby steady attack squads: the nearest is the base of fire and the rest flank, and afterwards they carry on to their target HQ.

## 6. Supply

- **Sources:** supply starts at every HQ you hold and spreads through your territory cells.
- **Reach:**
  - Moving into a cell costs 1, or 0.5 if the cell has a road.
  - Full supply up to a cost of 7. It then fades to 15% at a cost of 14.
- **Front edge:** cells one step outside your land get 50% of the neighbouring supply.
- **Resupply rates** per second at full supply (scaled by the supply level):

  | Item | Rate |
  |---|---|
  | Rifle rounds | 0.4 |
  | Automatic rifle rounds | 1.2 |
  | Tank rounds | 0.15 |
  | Tank MG rounds | 4 |
  | Artillery shells | 0.08 |
  | AT rounds | 0.1 |
  | Grenades, smoke | 1 per ~50 s |
  | AT4 *(v30)* | 1 per squad after 60 s with the leader in supply |
  | Javelin missiles *(v30)* | 1 per 90 s |

- **Cut off:** units outside supply can't reload.

---

## 7. Route finding

- **Method:** A* on a 20 m grid, with costs from roads, woods (by unit type), slope, rubble and water. A cell with buildings on half of it is blocked unless a road runs through it; deep water is blocked for vehicles.
- **Short moves** *(v21)*: a move under 140 m goes straight unless a house is in the way, in which case it is routed too.
- **Snags** *(v21)*: a unit that makes no progress toward its next point for 2 s steps 8–15 m to one side (alternating sides) and carries on.
- **Snags, re-planned** *(v25)*: a unit that is snagged with more than one point still to go first plans a fresh route from where it stands (at most once every 8 s), and only sidesteps if that does not help. Before v25 a stale distance could also fire a chain of sidesteps right after each waypoint; that is fixed.
- **Smoothing:** a straight leg is accepted whenever it costs no more than 4% over the grid route.
- **Steering, acceleration and braking** *(v25, all numbers default)*:
  - Tanks, jeeps and guns move the way they face and turn at a limited rate while moving: tank 43°/s (half with wrecked tracks), jeep 92°/s, artillery 57°/s. Javelin teams walk and turn like soldiers *(v30)*. They slow with the cosine of the turn still to make. A tank or gun facing more than about 57° (tank) or 69° (guns) off its route stops and turns on the spot; a jeep cannot, so it keeps rolling at 35% speed through the turn.
  - Soldiers turn their body at 460°/s but walk straight to their point, so infantry timing is unchanged.
  - Everyone accelerates and brakes: tanks reach full speed in 2.5 s and lose it in under 1 s, jeeps 1.7 s, guns 1 s, soldiers 0.2 s. Units ease off over the last 22 m (tank), 26 m (jeep), 3 m (gun) or 2 m (soldier) into their final stop.
  - In a staged test a lone tank took 104 s to cross a town that took 95 s before (turning and braking); a column of six tanks all got through in 117 s, where before one stayed stuck.
- **Giving way** *(v25, default)*: a unit with a friendly vehicle or gun in the lane ahead (within 14 m plus its own size) falls in behind it at its pace if it is going the same way, and otherwise steers round it, passing oncoming traffic on its own right. Soldiers are simply shouldered aside, as before. In a staged test two five-tank columns driving head-on along the same line all passed each other; before, two tanks stayed jammed.
- **Formations wheel** *(v25)*: a squad's formation turns at up to 69°/s behind its leader instead of snapping round at each corner.
- **Orders:**
  - Right-click uses the best route.
  - Alt + right-click moves in a straight line.
  - Shift + click waypoints are joined by straight legs.

---

## 8. AI

- **Facing** *(v17)*: every 2 s, AI units holding a position (idle squads, Javelin teams, tanks) face the nearest enemy they can see within 700 m, else the HQ they are attacking or the nearest enemy HQ. Tanks face enemy armour first.

- **Spending points** *(v24)*: every 2 s the AI buys toward its army mix, picking the unit type it is furthest below its mix on (by points). It saves up for an expensive unit, except that with enemies near one of its HQs it buys squads at once, and with more enemy tanks in sight than its own Javelin teams and tanks it buys Javelin teams. New squads and tanks join the attack group (they head for its staging point or target); Javelin teams dig in at its HQ (half of them later move up as overwatch, below); artillery sits behind its HQ; jeeps go on recon.
- **Javelins and AT4s** *(v30, default)*: every Javelin team and every squad's AT4 picks its own targets as above, so AI and player units fight the same way. Half of each AI's Javelin teams (rounded down) leave the HQ line for **overwatch**: with enemy armour in reach they stop and hold; during an assault they follow 250 m behind the attacking infantry (only onto dry, supplied ground), spread 60 m apart; between assaults they go back to their posts. The rest stay at the HQ. An AI tank crippled by a Javelin *(v30.1)* stops and fights from where it is instead of crawling on with the attack. Rebels get Javelin teams too, at the same stats (their army mixes keep the AT-gun slots).
- **Rebel mixes** *(v24, about 1,500 points, no artillery)*: Guerrilla (2 light tanks, 4 Javelin teams, 6 jeeps, 35 squads), Raiders (4, 3, 10, 21), Hold the Line (3, 7, 4, 29).
- **Mines** *(v24)*: before the battle each Rebel trench squad lays one mine 50–140 m in front of the trench line (roads preferred). In battle, squads holding a position lay their other mine where they stand, one per squad per minute, until the nation has 36 down.
- **Recon jeeps** *(v24)*: each AI jeep
  - lays its mines on the roads an enemy would take to reach the Rebel HQ (half to four-fifths of the way from an enemy HQ), away from enemies it can see;
  - plants an IED in the path of enemies coming at it (men in a group first, then tanks), waiting until they are 7–10 s (or about 30 s) away at the speed they have closed over the last 4–6 s, then drives off; with IEDs left it only backs off from enemies within 30 m (160 m without);
  - when 3 or more enemies are within 350 m of an HQ it holds, waits 40 m out from it toward them and plants a 30 s IED once 3 of them are within 220 m of the HQ, or a 10 s one once 2 are within 110 m;
  - drives away from enemies within 160 m, goes home to restock when empty or below half health, and otherwise scouts 250 m ahead of the attack's staging point.
- **v36 rules the AI uses:** artillery laying time and reloads, Javelin building shots and vehicle experience work the same for AI units (they live in the shared firing code). **HQ replacements:** between attacks an AI attack squad down to 6 or fewer men goes home to refill if its nation can pay for every missing man; squads resting at the HQ now wait until they are back to 9 (or the points run out) before rejoining the attack. Broken and resting squads stop 40 m behind the HQ (was 70 m), inside the 100 m ring.
- **Army mixes** (about 1,000 points each; re-cut in v36 for 200-point artillery):

  | Mix | Artillery | Tanks | Javelin teams | Squads |
  |---|---|---|---|---|
  | Balanced | 1 | 2 | 3 | 15 |
  | Armored Fist | 1 | 4 | 1 | 6 |
  | Big Guns | 3 | 1 | 2 | 6 |
  | Infantry Heavy | 1 | 1 | 3 | 21 |
  | Siege | 3 | 2 | 1 | 2 |
  | Anti-Armor | 1 | 1 | 6 | 16 |

  The pick is weighted by terrain: hilly ground favours artillery; wooded ground favours infantry and disfavours armour.
- **Setup:**
  - A trench line 260 m out from its HQ toward the enemy, with 2 forts plus a fort at the HQ. Trench and fort points across a river from its HQ are left out, so the line stays on its own bank.
  - 40% of its squads man the trench, and its Javelin teams are placed behind it.
- **Choosing a target:** the score favours HQs with weak defenders, nearby HQs, and an enemy's last HQ (to win the bounty).
- **Attack cycle:**
  - It gathers at a staging point and attacks 25–70 s into the battle, once its attack group has 60% or more of its ammo.
  - **Water crossings:** if its tanks' route to the target crosses water (a ford, bridge or stream), the staging point is 140 m short of that crossing on the near bank, and the log names the ford. When the assault starts, squads still on the near side route through the crossing (35 m past the far bank) instead of swimming the river elsewhere.
  - It pulls back to resupply when ammo falls below 25%.
  - It commits its reserves when its attack group is at least 1.3× the defenders' strength near the target HQ.
  - It regroups and promotes reserves when its attack group falls below 30%.
- **Tanks:** wait for the infantry and respond to intruders near its HQs. They shell buildings the enemy holds (§4a).
- **Artillery:** shells held buildings when they outweigh the best cluster in the open (§4a).
- **Defence:** defenders rally to whichever HQ is threatened. After capturing an HQ, it leaves 2 squads to hold it.
- **Stances:** Move fast while gathering, Normal while advancing, Assault with smoke within 240 m of the target HQ.

---
- **Battlefield cover** *(v29)*: AI squads halt, get pinned and treat casualties through the same code as yours, so they take cover behind wrecks and walls and in shell craters, drag their wounded there, and fire from windows. AI tanks steer round wrecks like any vehicle.

## 9. Maps

The historical maps were laid out by hand from the real geography and compressed onto the 3 km board. They are not surveyed elevation data.

| Map | Key features | HQs (North / South / Rebels) |
|---|---|---|
| Random | Procedural hills, woods, villages, one town *(v21)*, usually a river | Fixed default positions |
| Gettysburg 1863 | Town (150 m street grid, v21) at the hub of 10 roads, Seminary Ridge, Cemetery Hill / Ridge, Culp's Hill, Round Tops, Rock Creek | Cemetery Hill / Seminary Ridge / Oak Hill |
| Normandy bocage 1944 | Hedgerow field grid, St-Lô (160 m street grid, v21), Vire river with bridges, Hill 192 | Hill 192 / St-Lô / west of the Vire |
| Ardennes 1944 (snow) | Bastogne (170 m street grid, v21) with spoke roads, pine forests, frozen streams, satellite villages | Bastogne / southwest / northeast |
| Brandywine 1777 | Brandywine Creek (28–30 m, too deep for vehicles) with its West and East Branches meeting at the forks; 7 fords: Trimble's, Jefferis', Buffington's, Jones's, Brinton's, Chadds Ford, Pyle's; Osborne's Hill, Birmingham Hill and Meeting House, Dilworth, Chadds Ford hamlet; Great Nottingham Road, Street Road, Birmingham Road, Creek Road; rolling wooded farmland | The forks (Howe's flank march) / Kennett road, west bank (Knyphausen) / between Birmingham Hill and Dilworth, east bank (Washington) |

**Landscape detail:**
- Crop fields with furrows.
- Conifers, broadleaf trees and hedges.
- Rocks on steep slopes.
- Ground colour noise.
- Wet banks along water.
- Bridges where roads cross water, except at fords: shallow, paler water with a gravel bar, and no bridge.
- **Bridges (v26):** each road crossing of open water (streams and rivers, not ice, not fords) is one straight span that lands on dry bank at both ends:
  - **Abutments:** at least 6 m past the water, on ground at least 1 m above the water line, or 15 m past the water on low banks; the search stops 45 m out. With no dry bank in reach, or where the road leaves the map in the water, there is no bridge.
  - **Line:** a road that meets the water within 45° of square and is in the water for 70 m or less keeps its own line. A road that meets it at a shallow angle or wanders along it keeps to its bank (9 m outside the water) and crosses square to the stream where it meets the centre line. A road that only grazes the water keeps to its bank with no bridge.
  - **Deck:** 9 m wide, planks, kerbs, rail posts every ~4 m and piers every ~12 m down to the bed. It runs from the ground height at one abutment to the other and is lifted (up to 5 m) to keep 1.4 m above the water, easing up over the bank stretch.
  - **Map and routes:** the road is redrawn straight over the span, so the 2D road, the deck and the route grid agree. Every 10 m cell within 6 m of the span is road; road left over open water off the span is not. Routes that cross water within 30 m of a bridge are pulled onto the deck, abutment to abutment. A unit on the deck is held between the parapets, and vehicles can't drive off a bridge or a bank road into a deep river.
  - Buildings are not placed over a bridge. Tooltip: *Bridge*.
- **Shoreline (v28):** a band of open bank is kept along every stream and river (ice included), measured from the water's edge:
  - **Roads** keep their centre line 22 m back, which is about where the carved bank levels out. A road that comes closer is moved back onto its own bank and smoothed so it bends gently. It eases back to its own line over the last 12–42 m before a bridge end or within ~70 m of a ford, and roads over ice and at the map edge are left alone.
  - **Buildings:** walls at least 22 m from the water (lot centre ≥ half-diagonal + 22 m). **Village centres** (random maps) at least 70 m. **Town blocks and streets:** at least 30 m and 22 m.
  - **Trees** stay out of the cell next to the water (10 m).
  - All five maps and 40 random seeds were checked: no building within 10 m of water, and all HQs reachable by vehicle.
- Craters from impacts: scorch ring, rim, pit and debris; in 3D, craters 2 m and up are also modelled as a hollow with a raised earth rim *(v29)*. Since v35 craters of 2 m and up leave a **scorch splat** out to 3.6× their radius (about 20 m for a shell): a dark, irregular blot with blast rays and flung earth, laid on the ground in both views, and the crater lip is darker. Explosion effects: see section 3, *Explosions and battle effects*.
- **Stone walls and fences** *(v29)*: grey dry-stone walls with cap stones and brown two-rail fences with posts, in 2D and 3D (§4b).
- **Random-map ground texture** *(v36.6, all colours and thresholds default; random maps only, the map layout is unchanged)*: seven kinds of ground are blended over the height colour by their own noise fields on the 10 m grid: lush meadow, dry grass, heath with scrub tufts, bare soil, mud on low ground within 60 m of water (with puddles), gravel on slopes steeper than about 15%, and leaf litter on the woods floor. A fine 2 m grain and a few wildflower flecks in the meadows. Fields come in six crops (stubble, ploughed earth, green rows, hay, dark ploughland, pale stubble) with their own furrow spacing. About 45% of fields get a cart track (worn strip with two wheel ruts) to the nearest road within 500 m. Undergrowth clumps line the edges of the woods.
- **3D ground detail** *(v36.6, all maps)*: a tiling grey detail texture (grass blades, grit, small stones) is multiplied over the ground at two scales (9 m and 31 m repeats) and fades out between 250 m and 1,400 m from the camera, so the ground reads as ground up close. Cosmetic only.

---

## 10. Known gaps and ideas not built yet

- **Rough edges:**
  - Woods on the historical maps look blob-shaped.
  - Water edges are blocky.
- **Not done:** no save / load, no multiplayer.
- **Suggested next steps:**
  - Machine-gun teams.
  - Difficulty levels.
  - An after-action replay.
