# Changelog

## v37: Inferno shell, FPV blast, stronger FPVs, quicker tracers
Brad's request (6 Dec, 6:11 PM batch).
- **Fourth artillery look, D "inferno":** about 70% fire and 30% smoke. A big rolling fireball, flame that keeps licking out of the crater for several seconds, burning debris that flies out trailing flame and smoke, and small fires (8–14 s) where the debris lands. Shells now pick from four looks at random.
- **FPV drones explode:** every FPV that goes off (hit, miss or shot down) makes a flash and fireball about the size of a tank HE round, with burning fragments, sparks and only a little smoke, plus the tank-shell bang.
- **FPV damage up:** 18 per hit (was 14), so two hits destroy a full-health tank; each hit knocks the engine out 40% of the time (was 35%). The AI keeps launching FPVs at tanks as before.
- **Tracers fade much faster:** rifle and MG tracer lines last 0.07 s (was 0.15–0.18 s) and fade steeply, so fire fights don't fill with solid lines.

## v36.6: Textured random maps and trees that shellfire knocks down
Brad's request: more texture on random maps, and trees that artillery eventually destroys.
- **Random maps look like real ground:** patches of lush meadow, dry grass, heath with scrub, bare soil, mud and puddles by the water, gravel on steep slopes and leaf litter under the woods, with a fine grain and wildflowers. Six kinds of field, cart tracks from fields to the roads, and undergrowth along the wood edges. The map layout itself is unchanged.
- **Closer to the ground in 3D:** a fine grass-and-grit detail texture on every map that fades out with distance.
- **Trees take shell damage:** artillery and IEDs strip trees (smaller, browner, broken crowns) and then fell them (stump plus trunk on the ground), with flying leaves and splinters. Tank HE chips at them too.
- **Woods lose their value as they go:** stripped woods give half the screen; flattened woods give no cover, no sight block and no slowdown. Squads (AI and yours) sitting in woods that get flattened look for new cover, and the AI's cover and route choices use the live woods map.

## v36.5: AT4 smoke trail and hit flash
- **AT4 shots are easy to follow:** backblast dust behind the gunner, a grey smoke trail along the rocket's path that hangs for about 3 s, and a bright motor at its head.
- **A tank hit is obvious:** sharp flash that lights the tank, a small fireball, sparks and a puff of dark smoke, with a bang over the metal clang.

## v36.4: Three artillery explosion looks
Brad's request: each shell now picks one of three looks at random. Cosmetic only.
- **A, black column:** the v36.1 look (tall black column with flame inside).
- **B, earth geyser:** a curtain of earth or snow shoots 25–35 m up and falls back, flame rolls out low, then a shorter, wider, dust-brown cloud boils up.
- **C, fireball:** a ball of fire climbs 15–20 m and rolls into a black mushroom cap on a thin stem, with 2–3 secondary pops of flame and sparks round the impact.
- All three clear in 10–12 s. IEDs keep their own look.

## v36.3: Tank smoke reloads only at an HQ
- Tanks now carry **3 smoke salvos** (was 2) and **reload only back at an HQ their side holds**: one salvo every 20 s within 250 m. Being in supply elsewhere no longer refills them.
- AI tanks that have used all their smoke drive back to their nearest HQ to reload between assaults.

## v36.2: Artillery mid-range and Javelin blast
- **Artillery:** still 100% within 6 m, but now 75% to infantry and 55% to guns out to 15 m (was 60% / 45% to 12 m, then 30% / 20%).
- **Javelin misses hurt troops:** every Javelin impact, hit or miss, on a vehicle, a building or the ground, blasts the men around it (15 damage within 6 m, 7.5 out to 12 m, less in cover). Javelins still never aim at men.

## v36.1: Artillery fire mixed into the smoke, more debris, shorter smoke
Brad's feedback on v35. Cosmetic only.
- **Flame in the smoke:** for the first 2–3 s, tongues of flame climb inside the rising column, and its first puffs start fiery orange and darken as they rise, so it is no longer flash, then smoke.
- **More debris:** 48 clods and 10 big chunks (were 32 and 6), about 24 more clods thrown out of the smoke over the first 1.2 s, and 8 chunks that trail smoke as they fly.
- **Shorter smoke:** an artillery column now clears in 10–12 s (was 11–16 s). IEDs are unchanged.

## v36: Javelins and artillery reined in, veteran tanks and guns, HQ replacements, attack orders by stance, bigger units
- **Javelins hit vehicles and buildings only.** Missiles are never fired at men, and a missile that misses lands harmlessly. With no vehicle in sight, a team with 2 or more missiles left fires at a building the enemy holds (60 damage to the building, about 5 HP to men inside near the impact). Select Javelin teams and right-click an enemy-held building to order it (then they use the last missile too).
- **Javelin impacts explode:** a heavy blast sound on every impact, plus the clang on a tank.
- **Slower reloads:** Javelin 16 s to fit a new tube (was 8), artillery 24 s (was 12).
- **Artillery lays its guns:** 2 s of aiming at a new spot before the first round; follow-up rounds on the same spot need no new lay. **Artillery costs 200** (was 100); the AI army mixes now buy fewer guns.
- **Tanks, artillery, Javelin teams and jeeps gain experience** on the same kill scale as squads (artillery kills count half). Ranks give better accuracy and faster reloads (artillery also lays faster and scatters less; Javelins lock faster). Chevrons show beside the vehicle, and the Selected panel shows its rank.
- **HQ recovery:** within 100 m of an HQ you hold, out of contact, squads heal 3× faster and take on replacements for lost men, one every 6 s at **5 points each**, keeping their rank. The AI sends depleted squads home to refill.
- **Right-click an enemy to attack it:** selected units drop every earlier order. Squads attack by stance: Normal flanks (base of fire + flank), Move fast goes straight in to 150 m, Assault rushes it, Hold fire opens up from where it stands.
- **Smaller artillery kill radius:** men die outright only within 6 m of the impact (was 10 m); beyond that damage falls off fast and stops at 30 m (was 40). Men standing still take 25% less outside 6 m, and men in a pinned squad 45% less. IEDs use the same table.
- **Bigger units:** drawn 15% larger again in 3D (soldiers 2.3× life size, tanks 1.55×), and 2D shapes are larger with a bigger minimum size, so they are easier to find on the map.
- **Bigger village buildings:** houses, barns and HQ buildings are 1.25× longer and wider, with the same hit points; villages spread a little wider to fit them. Town-centre blocks keep their size so the streets stay open.

## v35: Artillery and IED explosions that look real
Modelled on Brad's reference shots of a shell landing in a snowy town. Cosmetic only; no rules change.
- **Flash and sparks:** a bigger white-hot flash in an orange glow, and about 30 spark streaks that fly out along their path. Tank HE and destroyed tanks get streaks too.
- **Tall black smoke column:** each shell now raises a column of dense black smoke 30–40 m high, fed from the ground for about 3.5 s, narrow at the foot and billowing at the top, with a low skirt round its base. It drifts on the wind and thins out over 11–16 s.
- **Sunlit cauliflower smoke:** a new smoke sprite of lumpy domes, lit by a shader from the sun's direction, so the sun side of each puff has bright edges and the far side is shaded. Used for the column, burning wrecks and other black smoke. In 2D the puffs are lit from the top left.
- **More debris:** more clods and some large dark chunks thrown further.
- **IEDs** have their own blast: 20% bigger, more earth, a browner and wider column, and burning debris left on the ground for 6–12 s.
- **Scorch splats:** craters of 2 m and up leave a dark, irregular scorch with blast rays out to 3.6× their radius, in 3D (draped over the ground) and 2D; crater lips are darker.
- **Burning wrecks:** tanks burn for 45–70 s (was 26–40) under a thicker, taller plume of lit black smoke. Destroyed recon jeeps burn for 20–30 s.

## v33: Recon and FPV drones
- **Recon drone (30 pts, O):** click a point; it flies there from your HQ and circles for 60 s, showing everything within 300 m through the fog (hidden Javelin teams and still veterans too). Enemy troops nearby may shoot it down.
- **FPV strike (35 pts, I):** click an enemy tank, jeep or gun you can see; a drone flies in from your nearest unit. 80% hit (30% into smoke), and tank MGs shoot down 25%. A tank takes 14 damage from above and loses its engine 35% of the time (repairable); a jeep is destroyed.
- Both are bought from a new **Drones** panel with your reinforcement points. Each side can have at most 2 recon and 3 FPV drones in the air.
- **AI** uses both: FPVs against tanks it can see, recon over threats to its HQ and over the HQ it is attacking.

## v32: Tank crew repair
- **P** (or the Repair button in the new Tanks panel) sends a crewman out of a damaged tank. He works for **60 s** and brings it back to **100%**: HP climbs over the minute, and a broken track, knocked-out engine or Javelin cripple is fixed at the end. Then he climbs back in.
- He kneels 6 m behind the tank in the open, an ordinary soldier who can't fire back, so choose a quiet moment. The tank can't move while he is out, but its guns still fire. A move order calls him back in early (HP gained so far is kept).
- If he is killed, the tank fights a man short (reloads 25% slower per man lost) and after two losses can't repair any more.
- AI tanks repair when badly hurt and no enemy is within 450 m, and call the crewman in if enemy troops come within 200 m.
- The Tanks panel shows each selected tank's strength, repair progress, damage and smoke salvos.

## v31: Machine-gun suppression, tank smoke against Javelins, side armour and reverse
- **Machine guns pin squads.** A burst from a squad's automatic rifles or a tank or jeep MG now adds +0.4 suppression to the man aimed at and up to +0.2 to everyone within 13 m (was +0.3 / +0.12 within 9 m). Squads holding a position can now be pinned too, not only moving ones. A pinned squad can't move until the fire eases, and its men shoot at half accuracy and 1.5× slower, so a machine gun fixing a squad lets another one move on it.
- **Tank smoke breaks Javelin locks.** Every tank has 2 smoke salvos (one more every 2 minutes in supply). A tank fires one by itself when a Javelin is launched at it, and a missile that arrives with the tank in smoke hits only 35% of the time. Smoke blocks sight, so it also breaks a lock in progress. **K** with tanks selected fires a salvo. AI tanks fire one when they spot an enemy Javelin team.
- **AT4 side armour matters more:** damage is now 15% front, 55% side, 75% rear (was 25 / 50 / 75), and a side hit breaks a track 30% of the time. Gunners hold front shots unless the tank is within 60 m (was 100 m).
- **Tanks reverse.** A tank sent less than 150 m behind itself backs up instead of turning round, keeping its front armour to the enemy, at 90% speed with quick acceleration. **R** backs selected tanks up 60 m. AI tanks back out of ambushes: when a Javelin is launched at them, when an AT4 hits their side or rear, or when they spot a Javelin team close in front.

## v30.2: Tank engines heard from the tank, out to 500 m
- Each moving tank now makes its own engine and track sound, coming from where it is (panned left or right by its place on screen). Before, every moving tank on the map was mixed into one voice whose loudness barely depended on distance, so tanks seemed to come from the middle of the map and you heard enemy armour from anywhere.
- You hear a tank only within **500 m** of where the camera is looking (the ground at the centre of the view): loud up close, faint at 400 to 450 m, silent at 500 m. Camera height doesn't count, so zooming out over your HQ doesn't make distant tanks audible.
- Fog of war doesn't hide the sound: an unseen enemy tank within 500 m can be heard. Up to 4 tanks (the loudest) play at once. Stopped tanks stay silent.

## v30.1: Javelin hits cripple tanks
- A tank that survives a Javelin hit now moves at **15% of its speed** (85% slower) for the rest of the battle. Its turret and guns still work. A repair mechanic will come in a later update.
- AI tanks that are crippled this way stop and fight from where they are.

## v30: Modern weapons: Javelin teams, AT4s, faster rifles
First step of the move to a modern setting. Tanks, models, maps and nation names stay as they are for now.
- **Javelin team replaces the PaK 40 AT gun** (same 40 points, same slot in every army mix, Rebels included). Two soldiers, 20 HP, 3.6 m/s, 2 s to set up. Fire-and-forget top attack out to **1 km** at tanks and jeeps your side can see; its own thermal sight sees 500 m. The gunner must **hold sight for a 3 s lock**, and smoke, a hill, a building or the target slipping out of view restarts it. The missile climbs and dives on the roof at 140 m/s and follows its target: 90% hit, 30 damage from any side (a medium tank is left on 5 HP, a light tank dies). **3 missiles, one back every 90 s in supply.** With no armour in reach, the assistant fires his rifle. Hard to spot beyond 220 m except for 10 s after a launch.
- **AT4 replaces AT grenades:** every squad carries one. 300 m, one shot, only harms tanks and jeeps. Damage is a share of the tank's full HP: **25% front, 50% side, 75% rear, and a rear hit knocks out the engine** (no more moving or turning the hull; the turret still fights). The gunner waits for a side or rear shot unless the tank is within 100 m. A squad gets a new AT4 after 60 s with its leader in supply.
- **Rifles fire once a second** (was every 6 s) and **2 hits put a man down** (5 damage a round against 10 HP). 210 rounds each.
- **Machine guns fire faster:** automatic rifles 6-round bursts every 2 s (was 5 every 5 s, 600 rounds); tank and jeep MGs 10-round bursts every 2 s (was 8 every 3 s, 1,000 rounds). Every small-arms round does the same 5 damage to a soldier.
- **AI:** every Javelin team and AT4 picks its own targets. Half of each AI's Javelin teams move up as overwatch, 250 m behind its assaults, and stop to fight when enemy armour is in reach.
- **3D:** the Javelin team is two soldiers: the gunner kneels with the launcher on his shoulder, the assistant kneels behind with a rifle and a spare tube; on the move the tube is slung. The missile shows a bright motor and smoke trail on its climb and dive.

## v29: Wrecks, craters and walls as cover; window fire, vaulting and dragging the wounded
- **Burnt-out tanks are hard cover.** A wreck now blocks movement (units and vehicles go round it), blocks sight and shots along the ground (a man on a hill or in a building sees over it) and stops 60% of rounds that pass through it. A man beside it takes hits × 0.4 when the wreck is between him and the shooter, and blasts × 0.6.
- **Shell craters are cover.** Artillery craters (4 m radius and up) take 3 men each: hits × 0.6, blasts × 0.5. In 3D they are now real hollows with a thrown-up earth rim instead of a mark on the ground. The oldest small holes are cleared first when the map passes 600 craters.
- **Stone walls and fences.** About 45% of field edges now have a low dry-stone wall or a split-rail fence (none on the bocage, stone on most of Gettysburg, rail fences on Brandywine). A stone wall halves hits from the far side (blasts × 0.6); a fence only hides (× 0.85). Infantry vault them, tanks knock them down, jeeps and guns flatten fences and bump over walls, and shells break them up.
- **Taking cover:** squads that halt now choose the lee side of wrecks and walls and shell craters; a squad pinned on the move sends each man to the best crater, wreck, wall or wood edge within 15 m; medics drag the wounded there too, and now pull them right into the spot. The AI uses all of this through the same code.
- **Window fire (3D):** soldiers holding a building stand at real windows on their floor, leaning out over the sill with the rifle out, turning toward their target and firing with a muzzle flash.
- **Vaulting (3D):** soldiers crossing a wall or fence go up and over with a hand on the wall.
- **Dragging the wounded (3D):** the medic walks backwards, bent double with his hands on the man's collar, and the casualty slides along behind him.
- **Tooltip** names wrecks, shell craters, walls and fences and what they do.

## v28: Shorelines
- **A clear bank along every river:** roads, houses, villages, town blocks and trees now keep back from the water instead of dipping into it.
- **Roads** stay 22 m from the water's edge, about where the bank levels out. They bend back to meet bridges and fords.
- **Houses** stand at least 22 m back, **villages** are founded at least 70 m from water, and **town blocks** keep 30 m.
- **Results:** on 25 random maps, 53 buildings used to stand within 10 m of water (22 of them in it). Now there are none. Every HQ is still reachable by vehicle on 40 random maps.

## v27.1: Better tank MG, artillery and mine blasts
- **Tank machine guns** use new, heavier recordings: three bursts of a military machine gun plus a heavy MG and a .50 cal (5 takes).
- **Artillery impacts** now play recorded explosions (5 takes) instead of the synthesised blast.
- **Landmines** have their own recorded ground blast (3 takes). All CC0 from freesound.org.

## v27: Team dots and tank wrecks
- **Team dots:** every unit you can see now has a small dot above it in its team colour (blue, red or yellow), in 2D and 3D, so you can find your units and tell sides apart. Squad leader pips are filled in the team colour.
- **Tank wrecks:** destroyed tanks stay on the map as burnt-out, blackened hulls with the turret knocked askew, for the rest of the battle. Visual only.

## v26: Bridges that span the water
- **Bank to bank:** every bridge is now one straight span from dry ground on one bank to dry ground on the other, instead of 10 m tiles over the water cells that stopped short of the banks and floated in the air in 3D.
- **Looks like a bridge:** in 3D a plank deck with kerbs, rail posts and piers down to the river bed, rising to clear the water; in 2D a crisp deck with parapets and a shadow on the water.
- **Roads line up:** a road that meets the river at a shallow angle or runs along it now keeps to its bank and crosses square to the stream, so there are no long causeways down the river. The drawn road, the deck and the route grid all match.
- **Units use the deck:** routes that cross water next to a bridge are pulled onto it end to end, units stay between the parapets, and vehicles can no longer slip off a bridge or a bank road into a deep river. In testing a tank drove across every bridge on every map both ways, and vehicles can reach every HQ on every map and 40 random maps.
- Fords are unchanged. The AI uses bridges automatically, since it is how every route is planned.

## v25: Smoother movement and animation
- **Vehicles steer:** tanks, jeeps and guns now turn at a realistic rate and drive the way they face. Tanks and guns stop and turn on the spot for sharp turns; jeeps swing round in an arc.
- **Acceleration and braking:** units pull away and slow into their stop instead of starting and stopping dead. Tanks take about 2.5 s to reach full speed.
- **Giving way:** vehicles fall in behind friendly vehicles going their way and steer round stopped or oncoming ones, so columns no longer lock up at fords, streets and head-on meetings.
- **Snags fixed:** a unit caught on a building plans a fresh route from where it stands, and a bug that fired chains of sidesteps after each waypoint is gone. In testing this freed a squad and a tank that used to stay stuck in town.
- **Formations wheel** round corners instead of snapping.
- **Animation:** soldiers and crews blend between poses (walk, kneel, prone, push, load) over 0.3 s; the wounded fall over instead of appearing on the ground; vehicles and guns tilt with the slope, squat when pulling away, dip when braking and rock when firing; jeeps roll out of turns and running soldiers lean into them.
- The AI uses all of this automatically, since it is how every unit moves.

## v24.2: 30-second IED option
- **IED timer** choices are now 7, 8, 9, 10 or 30 s. AI jeeps use the 30 s fuse on enemies further off and when attackers close on their HQ.

## v24.1: Short IED fuses
- **IED timers** are now 7 to 10 s (10 s to start). AI jeeps plant them only when the enemy is about that far off, and wait at a threatened HQ to set one off as the attackers arrive.

## v24: Territory income, call-ins and the Rebel rework
- **Territory income:** every 2 minutes 100 points are shared among the nations still alive by how much land each holds. Spend them at any time on reinforcements, which arrive at your HQ. Points left over from requisition carry over, and eliminating a nation still pays 500 (the battle no longer pauses for it). The top bar shows your points and the next payout.
- **AI commanders** play by the same rules: they spend their income toward their army mix, buy squads at once when their HQ is threatened and AT guns when they see more tanks than they can stop.
- **Rebels:** start with 1,500 points, have no artillery, light tanks 25% worse in every stat (110 points), and infantry 15% faster.
- **Recon jeeps** (Rebels, 40 points): fast, fragile, see 420 m, all-round MG, carry 3 landmines and 2 timed IEDs.
- **Landmines:** Rebel squads carry 2 each. A mine goes off under the first enemy to cross it; tanks lose their tracks. Enemies who spot one step round it.
- **Timed IEDs:** jeeps plant them with a timed fuse; the blast is as big as an artillery shell.
- **Rebel AI** lays mines in front of its trenches and on the roads toward its HQ, ambushes columns with timed IEDs, and mines a threatened HQ.
- **Fix:** your own tanks and jeeps can now drive across a trench line your infantry is manning instead of being pushed back by it.

## v23.1: Recorded hits on tanks
- **Hits on tanks** now play recorded heavy metal impacts on the side and rear, and **glancing blows** on the front armour play a ricochet. All CC0 from freesound.org.

## v23: Fog of War
- **New name:** the game is now *Frontlines: Fog of War*.
- **Realistic uniforms and camouflage:** no more red, blue and yellow troops. North wears field grey with splinter smocks and drives dark-yellow armour with olive and red-brown blotches; South wears plain olive drab with olive, black and brown banded vehicles; Rebels wear mismatched khaki with field caps and drive sand vehicles with green and grey patches. Friend and foe now take a second look to tell apart. Team colours stay on the map, flags and interface only.
- **Bigger units:** soldiers, tanks and guns are drawn about 18% larger, and grow sooner and further as you zoom out, so they are easier to find on the map. Rules are unchanged.

## v22: HQ sight zone
- **No fog round your HQ:** each nation always sees everything within 700 m of each HQ it holds, even with no troops there, and including hidden AT guns and still veterans. Only the holder sees it; take an enemy HQ and its zone becomes yours. AI nations get the same.

## v21: Towns and destructible buildings
- **Towns:** Gettysburg, St-Lô and Bastogne now have a built-up core on a street grid, with a town square and church; random maps get one town. Brandywine stays rural.
- **Taller, varied buildings:** terraced townhouses of 2–4 floors, 4–5 floor apartment blocks, factories with chimneys, a church with a tower and spire, and barns in the countryside. In 3D the walls show windows on every floor.
- **Upper floors:** men in a building see further the higher it is (+3.2 m of eye height per floor), and big buildings hold up to 12 men at the windows.
- **Destruction:** artillery, tank HE and AT gun rounds wear buildings and forts down. Below half strength a building is damaged (roof gone, walls broken, less protection); at zero it collapses on the men inside and leaves rubble that still gives cover.
- **Shelling buildings:** tanks shell buildings the enemy is firing from, artillery weighs held buildings against targets in the open, and you can right-click an enemy-held building with tanks or artillery to shell it until it falls. The AI does all of this too.
- **Movement in town:** short moves route round houses in the way, and units that snag on a corner sidestep.

## v20.3: Recorded machine guns
- **Automatic rifles and tank MGs** now play real burst recordings (3 takes each, one an MG42 for the tanks), all CC0 from freesound.org. Every gun sound in the game is now recorded; explosions, grenades, the armour clang and smoke are still synthesised.

## v20.2: Recorded rifle shots
- **Rifles** now use 5 real recordings (Mauser 98k, Lee-Enfield, two M1 Garands and one other rifle), picked at random each shot. All are CC0 from freesound.org. Automatic rifles and tank MGs keep the synthesised sound.

## v20.1: Recorded sounds
- **Real recordings** for the moving tank (a WWII T-26), tank cannon, AT gun (a 6-pounder), artillery firing and the incoming shell whistle, all CC0 from freesound.org and built into the file. The whistle now ends exactly on impact.
- **No idle sound:** tanks are silent unless they are moving.

## v20: Battle drills: flanking, clearing buildings, smarter squads
- **Squad attack:** right-click an enemy soldier or gun (or a building enemies hold) with squads selected. One squad splits: fire team A is the base of fire, the leader takes team B round the better-covered flank under smoke, then assaults. Several squads: the nearest fixes the enemy, the rest flank from alternating sides.
- **Enter and clear:** grenades in, then a close-quarters fight at the doors and windows; the squad then moves into the building.
- **React to contact:** squads moving in Normal stance attack light resistance in their way by themselves, then carry on to where you sent them; against a strong position they keep bounding and ask for support.
- **React to indirect fire:** halted squads not dug in move 100 m out of an artillery bracket.
- **Enfilade:** fire from along a trench's line (its flank) gets past most of its cover.
- **AI:** AI squads use all of it, and coordinate fix-and-flank attacks with up to 3 squads during assaults.
- New labels (BASE OF FIRE, FLANKING, ASSAULTING, CLEARING) and an orange route line for your flanking teams.

## v19: Real explosions
- **Explosions** replace the old yellow circles in 3D and 2D: a flash that lights up the ground, a fireball that cools from yellow to dark red, earth and dirt clods thrown up and falling back, a dust ring along the ground, sparks, and smoke that drifts with the wind. Each weapon has its own look: 105 mm artillery, tank and AT gun HE, grenades, and sparks when a round strikes armour.
- **Burning wrecks:** a destroyed tank blows up and then burns, with a column of black smoke for 26–40 s. Destroyed guns go up in black smoke.
- **Muzzle blasts:** tanks, AT guns and artillery throw flame and grey smoke when they fire; artillery kicks up dust.
- **Wind:** each battle has a random light wind that carries the smoke.
- Snow maps throw up white earth. AI and player fire use the same effects.

## v18: Sound and tank machine guns
- **Sound:** every unit now has its own sounds, synthesised in the browser (no sound files): rifles, automatic rifles, tank MGs, tank cannon, AT guns, artillery firing, incoming shell whistles, impacts and grenades, a clang when a round hits armour, tanks brewing up, smoke, and tank engines and tracks. You hear the fight from the centre of the view: zoom in to get closer, far sounds are duller, and sounds pan by screen position.
- **Sound controls:** speaker button or **N** to mute, slider for volume; both are remembered.
- **Tank machine guns** (not modelled): 8-round bursts every 3 s at infantry and gun crews within 300 m, at 30% of a rifleman's accuracy per round, firing on their own alongside the main gun. 600 rounds, refilled in supply. AI and player tanks use them automatically.
- **Fixes:** artillery no longer crashes when the only targets in range are AT guns; the Quit button no longer leaves the game speed broken.

## v17: Facing orders
- **Right-click and drag** with units selected: they move to where you pressed and face the way you dragged. An arrow, the frontage and each unit's spot show while dragging. A plain right-click works as before.
- **Line abreast:** the selection lines up across the facing (squads 40 m apart, tanks 20 m, guns 18 m).
- **Squads** take cover spread across the ordered front and face it.
- **Turning takes time:** tank hulls 46°/s, turrets 40°/s, AT guns 29°/s, soldiers 230°/s. AT guns fire within ±30° of where they point, idle soldiers within ±60°, and tanks once the turret is on target.
- **Tank armour by angle:** × 0.75 from the front, × 1.5 from the rear. AT gun shields halve small-arms damage from the front.
- **AI** units holding a position face the nearest enemy, or the HQ they are going for. Tanks with no orders turn their front to enemy armour.
- **2D view** shows tank turrets; the 3D turret follows the simulated traverse.

## v16.1: Move fast leaves casualties
- **Move fast** now counts as tactical movement: a squad moving fast leaves its wounded and goes back for them (within 300 m) once it halts. A halted squad in Move fast stance still treats them.

## v16: Casualty care reworked
- **Wounded stay down:** a wounded soldier can no longer move with his squad.
- **Covering fire and medics:** the squad halts and gives covering fire (30% faster reloads) while up to 2 squadmates run to the wounded. Under fire, a medic drags him to cover within 30 m first, then patches him up to 75% health in 30 s.
- **Leaving the wounded:** squads that are assaulting, bounding or falling back leave their wounded and go back for them (within 300 m) once they halt.
- **Full health only at HQ:** men heal from 75% to 100% only out of contact near an HQ their nation holds. The green supply zone no longer heals.
- **AI:** sends battered attack squads home to heal between attacks.

## v15: Detailed, animated AT guns and artillery
- **AT gun crew (3D):** three jointed soldiers serve the gun: the gunner crouches at the sight, the loader swings a shell into the breech during the reload and the ammo bearer kneels by the crates. They duck when it fires and push the gun when it moves. The wheels turn with distance.
- **Artillery (3D):** rebuilt as a detailed 105 mm howitzer with spoked wheels, double shield, recuperator and split trails with spades. The barrel elevates with range (15° to 60°), recoils and flashes.
- **Artillery crew:** four soldiers: gunner, loader, ammo bearer and a spotter with binoculars.
- **Crew losses:** gun crews thin out as the gun takes damage.
- Visual only: no rules or numbers changed.

## v14: Detailed, animated soldiers and tanks
- **Soldiers (3D):** rebuilt as jointed figures of about 45 parts, against 8 before: helmets (field caps for Rebels), webbing, pouches, packs, canteens and bolt-action rifles, with a heavier gun for automatic riflemen.
- **Soldier animation:** they walk, or run on Move fast and Assault. Pinned squads crawl and fire prone. Soldiers kneel to fire with recoil and a muzzle flash, and stand at ease when idle.
- **Tanks (3D):** a new detailed model with nation-tinted camouflage, skirts, cupola and commander, grille, exhausts, tools and spare track links.
- **Tank animation:** moving track cleats, turning road wheels, sprocket and idler, hull bob, a turret that turns to its target, and gun recoil with a muzzle flash.
- **Performance:** small details are skipped when the camera is further than 600 m.

## v13: Casualty care, morale and experience
- **Wounded:** 40% of infantrymen who go down are wounded, not killed. They lie down (red cross), are carried behind the squad, and bleed out after 2 minutes unless squadmates stabilise them once out of contact.
- **Healing:** out of contact in the green supply zone, the wounded return to duty after 45 s and light wounds heal.
- **Morale:** 5 of 9 out of action makes a squad shaken (less accurate, pinned sooner, may fall back 250 m at the next contact). 7 out makes it broken: it pulls back to its HQ and ignores orders until it arrives.
- **Merging:** squads of 2 or fewer can merge into another squad (M). Kills are averaged by head count.
- **Experience:** squads earn ranks from kills (Blooded 2, Veteran 5, Elite 9, Legendary 14). Each rank gives better accuracy, use of cover, suppression recovery, pin resistance and healing; Veterans and up stay hidden when still and silent. Rank shows as chevrons.
- **AI:** heals before attacking, pulls back broken squads and rebuilds or garrisons with them, merges remnants into squads of similar experience, and pulls shaken veteran squads out to save them.
## v12: Weapon rebalance
- **Rifles:** accuracy 90% point blank, 80% at 50 m, 55% at 100 m, 25% at 200 m, 10% at 300 m (was 100/80/60/25% at 50/100/250/300 m). Open firefights at 250 m now last about 40 s instead of 15.
- **Automatic rifle:** 5-round bursts every 5 s at 25% of rifle accuracy, 250 rounds (was 3 rounds at 45%, 150 rounds). More suppression, similar lethality.
- **Tanks:** range 400 m (was 300), reload 8 s (was 10), accuracy 90/80/60/40% at 0/200/300/400 m, firing on the move × 0.4 (was × 0.75). AP against tanks does 12 (3 hits kill, was 4). HE now falls off: 100% within 5 m, 50% to 10 m, 20% to 15 m.
- **AI tanks** halt for 3 s to fire instead of shooting on the move.
- **AT guns:** × 0.7 against a moving tank (was × 0.8); HE uses the new falloff.
- **AT grenades:** thrown up to 20 m (was 25).
- **Artillery:** range 150–1000 m (was 100–750). Against tanks only near-direct hits count: 60% of HP within 6 m, 25% to 12 m.

## v11: Brandywine replaces Kursk
- **Map:** Brandywine, 11 September 1777, replaces Kursk / Prokhorovka. Brandywine Creek runs south through its valley; its West and East Branches meet at the forks near the top of the board. East of the creek are Osborne's Hill, Birmingham Hill with the meeting house, and Dilworth; Chadds Ford hamlet sits where the Great Nottingham Road crosses. Units stay WWII-era.
- **Fords:** a new map feature. The creek is too deep for vehicles except at 7 fords: Trimble's (West Branch), Jefferis' (East Branch), Buffington's, Jones's, Brinton's, Chadds Ford and Pyle's. Fords are shallow and slow (infantry 35%, vehicles 25%), have no bridge, and are named in the hover readout.
- **HQs:** North in the forks (Howe's flank march), South on the Kennett road west of the creek (Knyphausen), Rebels between Birmingham Hill and Dilworth (Washington). Each pair of HQs is split by one arm of the creek. Land is about 33 / 31 / 35%.
- **AI river crossings (all maps):** the AI stages on the near bank of the ford or bridge its tanks will use and logs it ("North masses for the crossing at Trimble's Ford."). Its squads then cross there instead of swimming. Its setup trench line stays on its own bank.
- **Fix (all maps):** a vehicle pushed into deep water could get stuck there for the rest of the game. It can now drive out.

## v10: Detailed AT gun model
- **AT gun (3D):** rebuilt from about 3 times as many parts: tyred wheels with painted rims, spaced V-shield with a bevelled top and apron, recoil cylinders, tapered barrel and muzzle brake, sight.
- **Trails:** now splay correctly (spread toward the rear) with spades when emplaced, and close together with a towing eye while moving.
- **Recoil:** the barrel kicks back when the gun fires.

## v9: Maps and landscape
- **Quit:** a Quit button with an in-game confirmation returns you to the menu.
- **Maps:** Random, Gettysburg 1863, Normandy bocage 1944, Ardennes 1944 (snow) and Kursk / Prokhorovka 1943 (Kursk was replaced by Brandywine in v11).
- **Water:** rivers and streams carved into the terrain. Streams can be forded slowly; deep rivers stop vehicles except at bridges; frozen streams can be crossed.
- **Landscape detail:** crop fields, hedgerows, broadleaf trees and conifers, rocks, ground colour variation and wet riverbanks.

## v8: 3D models
- **Units:** low-poly models for infantry (riflemen, and automatic riflemen with a bipod), tanks, AT guns, and artillery whose barrel rises once it has set up.
- **Structures:** 3D trenches (dug floor with sandbagged banks) and hexagonal concrete forts.
- **Shells:** artillery rounds are drawn as a smaller olive shell body only.

## v7: Anti-tank
- **HQs:** they stay on the map once taken and work as supply sources. A nation is eliminated when it loses its last HQ, which pays the bounty.
- **AT gun:** PaK 40 style, 40 points, 500 m range, 6 s reload. The first hit wrecks a tank's tracks; the second kills. Hard to spot.
- **AT grenades:** grenadiers carry 3, thrown up to 25 m; 3 hits kill a tank.
- **Selection:** click selects one soldier; clicking the squad leader selects the whole squad.
- **Dispersion:** squads spread to about 12 m apart when they stop.
- **Visuals:** shell graphics and detailed craters.

## v6: Squad weapons
- Automatic riflemen, hand grenades, smoke.
- **Squad stances:** Normal, Move fast, Hold fire (ambush), Assault.

## v5: Squads
- **Squads:** 9 soldiers for 25 points.
- **Formations:** double column on roads, single file in woods, wedge in the open; soldiers spread to cover when the squad stops.
- **Tactics:** bounding overwatch, suppression and pinning, and a penalty for firing while moving.

## v4: Terrain and logistics
- **Map:** 3 km board at true 1× relief; contour lines removed.
- **Buildings:** infantry can occupy them.
- **Movement:** A* route finding; Shift+click waypoints.
- **Sight preview** tool.
- **Supply and ammunition.**

## v3: 3D
- 3D terrain view with pan, rotate, tilt and zoom.
- Labelled contours (later removed in v4).

## v2: Terrain that matters
- Hills block line of sight; fog of war.
- Forests, villages and roads.
- Units can man trenches and forts.
- The HQ bounty (500 points) and AI strategy around it.
- Faster infantry and tanks.

## v1: First playable
- Three nations with random rolling terrain and a 1,000-point buy.
- Infantry, artillery and tanks per the original spec.
- Trenches and forts, two AI opponents.
