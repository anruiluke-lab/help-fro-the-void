help fro the void
=================

An original, self-contained, void-themed boss-fight campaign. No game engine,
external assets, install, network connection, or server is required.

PLAY
----
Open index.html in a modern desktop browser (Edge, Chrome, or Firefox), then
press Enter or click the title screen. The campaign now has three visibly
distinct stages, each with its own arena palette, enemy wave, story scene, and
shop. Earned Echoes fund another visit between stages.

STORY AND SHOP
--------------
Travel through Echo Shallows, Fracture Garden, and the Heart of the Void. The
story is drawn in-game and follows the Hollow Listener's changing relationship
with the star it carries. The Listener can still be defeated by fighting or
spared with Mercy.

Start with 40 Echoes and a Warm Stone. Buy more Warm Stones (18 Echoes, +1
healing charge), a Nightglass Edge (32, +6 damage per shot), a Heart Stitch
(28, +20 maximum HP and immediate healing), Quickstep Thread (24, shorter
dash cooldown), or a Quiet Guard (30, -3 damage per hit). New choices include
the Echo Pearl (18, +24 resonance), Veil Lining (27, -2 damage per hit), and
Orbit Casing (32, +4 damage per shot). After the first and second battles, earn
35 and 50 Echoes respectively. The Star Cleaver (58, +12 damage per shot)
unlocks after buying the Nightglass Edge. Permanent upgrades and unused
healing charges carry into later encounters.

Press 1–9 in the shop to buy an item; press Enter/Space or click BEGIN BATTLE
to continue. Purchases are optional and limited by your Echo balance.

WASD / arrow keys   Move during either turn
X / Shift           Dash through danger (brief invulnerability)
Z / J or 1          Attack (three-shot strike; spends 8 resonance)
Tab                 Cycle attack target (boss by default; minions optional)
2                   Act (choose Listen, Ground, or Boundary)
3                   Use one warm-stone charge (restore up to 38 HP)
4                   Mercy (requires 100 resonance and Stage 2 or later)
P / Escape          Pause / resume; Escape backs out of Act choices first
Mouse click         Start, select a command, or attack in the arena
Enter / Space       Continue story, start the next battle, or confirm an ending
M                   Mute / unmute synthesized music and sound cues

Each committed non-Mercy command begins the Hollow Listener's attack turn;
Mercy ends the fight when available. Dodge with movement and dash during the
warning and attack windows. Boss attacks include aimed volleys, bullet rain,
orbiting bursts, homing shots, and telegraphed laser lanes. Stage 2 has a
single-wave rain and basic vertical/horizontal lasers; Stage 3 uses a two-wave
rain and more frequent laser variants. Blue attacks hurt
if you move during the attack window, so hold still to evade them. Orange
attacks hurt if you stay still, so keep moving to evade them. Color and warning
labels state the rule before the strike; the shapes and art are original. After
each turn, incoming shots clear and commands unlock again.

Each stage has one finite enemy wave; defeated enemies never respawn. Meet a
Mote in Echo Shallows; a Mote and Shard in Fracture Garden; then a Wisp, Warden,
and Needle in the Heart of the Void. Each enemy has its own silhouette and
attack pattern.
Attack targets the Hollow Listener by default; use Tab or click a minion to
select it. Focus the boss at any time to finish the encounter.

Listen clears hostile shots and adds 35 resonance. Ground restores up to 24 HP
and adds 22 resonance. Boundary grants brief invulnerability and adds 16
resonance. Mercy is unavailable until your choices build full resonance and
the boss reaches its second phase.

Each stage has its own escalating attack patterns; player health, equipment,
Echoes and unused healing charges carry between battles. Your best score is
saved in the browser's local storage. All visuals are drawn at runtime; the
music and sound effects are synthesized with the browser's Web Audio API.

ADAPTIVE AUDIO
--------------
Original synthesized music shifts between story, shop, each battle phase, low
health, victory and defeat, with the music and combat cues mixed louder.
Distinct combat cues mark player strikes and hits,
boss volleys, minion fire, laser charge/fire, dashes, taking damage, and potion
use; healing and shop purchases also have their own cues. Low health changes
the music layer and gives a warning cue. Repeated impact sounds are throttled
to keep combat readable. Audio starts only after the first key or mouse
gesture; press M at any time to mute or unmute it. No audio files are loaded.

FILES
-----
index.html           Complete game source and playable build
README.txt           This guide

On defeat, the game shows a clear game-over screen with a replay option.

WINDOWS EXECUTABLE
------------------
This deliverable is an offline-ready browser game rather than a bundled .exe.
No Windows executable packager/runtime is installed in the current environment.
Open index.html directly to play; no installation or internet access is needed.
