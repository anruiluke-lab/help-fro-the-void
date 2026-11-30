help fro the void
=================

V5 RELEASE
----------
V5 adds a larger, progressively unlocked set of original attack patterns while
keeping the campaign, three boss phases, elite fights, mobile controls, and
turn-based command flow.

An original, self-contained, void-themed boss-fight campaign. No game engine,
external assets, install, network connection, or server is required.

PLAY
----
Open index.html in a modern desktop browser (Edge, Chrome, or Firefox), then
press Enter or click the title screen. The campaign has 11 separate fights,
each with its own name, arena palette, story scene, enemy formation, and shop.
Each fight keeps the Hollow Listener's original three escalating boss phases
inside that encounter; only defeating Phase 3 opens the next level's story and
shop. Enemy waves and boss patterns grow harder across the campaign.
Before the title screen appears, the game detects touch-first devices from
browser touch-point and primary-pointer capabilities and selects matching
control guidance. Use Settings to choose a virtual joystick or the larger
arrow pad for touch movement; that choice is saved in the browser. Use the
visible control-mode button at the top of the game to switch between touch and
keyboard controls, including on hybrid devices; this choice is also remembered.
The layout responds to narrow screens, and touch controls appear whenever touch
mode is selected.

STORY AND SHOP
--------------
Travel through Echo Shallows, Fracture Garden, Heart of the Void, Glass Current,
Mourning Reach, the Drowned Archive, Wound Choir, Starless Market, Blue Ember,
Last Shore, and Quiet Meridian. The story follows the Hollow Listener's changing
relationship with the star it carries. After each full three-phase fight, the
next story interlude and shop open before another battle begins. The Listener
can be defeated by fighting or spared with Mercy.

Start with 40 Echoes and a Warm Stone. The 12 purchasable items are: Warm Stone
(18 Echoes, +1 healing charge), Nightglass Edge (32, +6 damage per shot),
Heart Stitch (28, +20 maximum HP and immediate healing), Quickstep Thread (24,
shorter dash cooldown), Quiet Guard (30, -3 damage per hit), Star Cleaver (58,
+12 damage per shot; requires Nightglass Edge), Echo Pearl (18, +24 resonance),
Veil Lining (27, -2 damage per hit), Orbit Casing (32, +4 damage per shot),
Rift Talisman (25, +12 maximum HP and immediate healing), Dusk Cape (48, +0.25
seconds of post-hit invulnerability), and Mending Draught (22, restore up to 30
HP now). Permanent upgrades, Echoes, health, and unused healing charges carry
between levels. Rewards increase as the campaign progresses.

Buy with the mouse/touch, or use 1–9 for items 1–9, 0 for item 10, Q for item
11, and E for item 12. Press Enter/Space or click BEGIN BATTLE to continue.
Purchases are optional and limited by your Echo balance.

WASD / arrow keys   Move during either turn
X / Shift           Dash through danger (brief invulnerability)
Z / J or 1          Attack (three-shot strike; spends 8 resonance)
Tab                 Cycle attack target (boss by default; minions optional)
2                   Act (choose Listen, Ground, or Boundary)
3                   Use one warm-stone charge (restore up to 38 HP)
4                   Mercy (requires 100 resonance, Level 2, and boss Phase 2+)
P / Escape          Pause / resume; Escape backs out of Act choices first
Mouse/touch         Start, select a command/shop item, or attack in the arena
Enter / Space       Continue story, start the next battle, or confirm an ending
M                   Mute / unmute synthesized music and sound cues

In touch mode, drag the virtual joystick to move or pick the larger arrow pad
in Settings. Hold DASH while moving to dodge, and tap the Attack, Act, Item, or
Mercy buttons. Act buttons switch to Listen, Ground, Boundary, and Back while
choosing an Act.

Each committed non-Mercy command begins the Hollow Listener's attack turn;
Mercy ends the campaign when available. Dodge with movement and dash during the
warning and attack windows. The regular enemy kinds—Motes, Shards, Wisps,
Wardens, Needles, Gliders, Prisms, and Coils—have distinct silhouettes and
firing patterns. Three named elites join Levels 3, 6, and 9: the Vault Keeper
launches blue movement-punishing volleys, the Tide Cantor alternates blue and
orange rings, and the Dusk Serpent sends homing blue trackers alongside delayed
rift mines. Each elite has its own animated 2D design and can be targeted with
Tab or a click. The Hollow Listener remains the three-phase boss in every
fight. Each fight spawns one finite enemy wave; it never respawns after being
defeated or cleared by a boss phase transition.

The three boss phases retain distinct attack sets. Phase 2 includes one falling
rain wave and basic vertical/horizontal lasers; Phase 3 includes a two-wave rain
and denser laser variants. Lasers pulse more frequently as phases and levels
advance, with rotating beams and multi-angle fans; the next pulse waits for
active beams and combined sequences to clear. Across the 11 fights, the existing
arsenal includes leading volleys, fans, radial rings, homing and bouncing shots,
delayed rift mines, safe-gap lane walls, sweeping/cross lasers, and sequential
full-arena blue/orange laser grids. V5 adds orbit slings that release after
circling, blue prism seeds that split into three, curved crescent weaves,
three-pulse gates with shifting safe gaps, echo-mark mines with cross or bloom
bursts, and blue-to-orange polarity rings. These patterns unlock and combine
progressively in later levels and boss phases.

Arena reshapes are announced before they temporarily become narrow, wide/low,
tall/thin, or shift left/right; the movement bounds match the visible shape.
Blue attacks damage movement, so hold still to evade them. Orange attacks damage
stillness, so keep moving. Multi-rule sequences label both rules and leave time
to switch. New attacks have visible trajectories, countdown rings, or safe-gap
warnings before their dangerous follow-up; shapes and art are original. After
each turn, incoming shots clear and commands unlock again.

Attack targets the Hollow Listener by default; use Tab or click a minion to
select it. Focus the boss at any time to finish the encounter.

Listen clears hostile shots and adds 35 resonance. Ground restores up to 24 HP
and adds 22 resonance. Boundary grants brief invulnerability and adds 16
resonance. Mercy is unavailable until your choices build full resonance and
the boss reaches its second phase.

Each fight has a three-phase boss and its own escalating attack patterns;
player health, equipment, Echoes and unused healing charges carry between
battles. Your best score is
saved in the browser's local storage. All visuals are drawn at runtime; the
music and sound effects are synthesized with the browser's Web Audio API.

ADAPTIVE AUDIO
--------------
Original synthesized music shifts between story, shop, battle levels, low
health, victory and defeat, with the music and combat cues mixed louder.
Distinct combat cues mark player strikes and hits,
boss volleys, minion fire, laser charge/fire, dashes, taking damage, and potion
use; healing and shop purchases also have their own cues. Low health changes
the music layer and gives a warning cue. Repeated impact sounds are throttled
to keep combat readable. Audio starts only after a key, mouse, or touch
gesture; press M or tap MUTE at any time to mute or unmute it. No audio files
are loaded.

FILES
-----
index.html           Complete game source and playable build
README.txt           This guide
help-fro-the-void.zip Offline source bundle with the HTML game and this guide

On defeat, the game shows a clear game-over screen with a replay option.

WINDOWS EXECUTABLE
------------------
This deliverable is an offline-ready browser game rather than a bundled .exe;
no Windows executable is included and no public hosting link is included.
Open index.html directly to play, without installation or internet access.
