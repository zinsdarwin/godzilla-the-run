# Godzilla: The Run (7 Days to Die mod)

**A fan's love letter to Toho's King of the Monsters.**

*A free, unofficial, non-commercial fan mod. Godzilla, King Ghidorah, Mechagodzilla and Jet Jaguar are trademarks of Toho Co., Ltd.; this mod is not affiliated with or endorsed by Toho.*

I've loved Godzilla since I was a kid in the 70s, and the ruined towns and long nights of 7 Days to Die felt like the perfect world to spread his horror. For more than seventy years he has walked out of the sea and reminded us how small we are. This mod tries to bring that feeling into 7 Days to Die: the **wonder** of seeing him rise over the treeline for the first time, fifty metres tall, his dorsal plates lighting up blue, and the **horror** of knowing the town you looted yesterday won't be there tomorrow. He isn't a boss to farm or a zombie with more health. He's a force of nature, the way the films always showed him, and all you can do is get out of his way and watch.

Godzilla has come ashore. You can't fight him. You run.

- **Kaiju on any map** (Navezgane, a pregen or a random world): after every blood moon King Ghidorah comes for the town you're in or nearest to. Godzilla doesn't attack towns any more (unless you switch that on): he's summoned, by Jet Jaguar or the Bureau's amplifier, and he and Ghidorah fight. The Sandbox Options' **Godzilla** tab sets how often, or switches them off.
- **Godzilla research**: the Bureau's notes, scattered in the loot, teach you to work with his cells, from a ray that fires his breath to the Bureau's own Mechagodzilla.
- **The Run**, an optional mode on the Godzilla world that comes with the mod: a survival run, alone or together, across a custom world of five biome strips stacked north to south (pine forest, burnt forest, desert, snow, wasteland), joined by one road and one mountain pass between each strip. Radiation spreads behind you between blood moons, the dead it touches get back up, and every blood moon you need to be somewhere high and safe.
- **Scarier Screamers**, in every world: the game's own Screamers walk bent double with long hair hanging over their faces, until the head snaps up, the eyes light and they spit an atomic bolt at you. They still spawn, hunt and call hordes the way they always did.

**Watch it played:** [Godzilla: The Run Playthrough](https://www.youtube.com/playlist?list=PLemUCRsiRwSw) on YouTube. **Jet Jaguar in action:** [his schematic, deployment and a zombie fight](https://www.youtube.com/watch?v=XYKNpOcrlVE), and [Jet Jaguar and Godzilla vs King Ghidorah](https://www.youtube.com/watch?v=EXrqbuznt34).

## Requirements

- 7 Days to Die **V3.5** (built and tested on V3.5.0 b16), PC.
- **Single player, co-op or a dedicated server.** In multiplayer everyone needs the mod, the same version, and EAC off (see Multiplayer below).
- **Launch without EasyAntiCheat.** The mod runs code (a DLL), so EAC has to be off: in the game launcher untick "Use EAC", or start `7DaysToDie.exe` directly.

## Install

1. Unzip. You get a `KaijuMod` folder plus this README, CREDITS.txt and LICENSE.
2. Copy the `KaijuMod` folder into `<7 Days to Die install>\Mods\`, e.g. `C:\Program Files (x86)\Steam\steamapps\common\7 Days To Die\Mods\KaijuMod`. (Create the `Mods` folder if it isn't there.)
3. Start the game without EAC.

The Godzilla world is inside the mod (`KaijuMod\Worlds\Godzilla`); the game finds it there, so there's nothing to copy into GeneratedWorlds.

## Kaiju on any map (Godzilla Anywhere)

1. New Game on any world other than Godzilla. King Ghidorah is on by default: he comes the morning after each blood moon horde.
2. To change that, open the Sandbox Options and the **Godzilla** tab:
   - **King Ghidorah**: After Blood Moon (the default), Every Few Days, or Off, with his own **Frequency**, **Range** and **Warning** (how long before he comes the thunder starts).
   - **Godzilla Attacks Towns**: Off (the default), After Blood Moon or Every Few Days, with his own frequency, range and warning. On, Godzilla comes for towns himself, as he did before 0.48.0.
3. Start. When thunder rolls out of a clear sky, get out of town. Only one kaiju comes at a time.

**Summoning Godzilla:** while a kaiju attacks, your **Jet Jaguar** (a schematic you have to find; built at the Godzilla Research Bench) has **Summon Godzilla** on his E menu, once per attack. He flies off toward the nearest sea, and about a minute later Godzilla comes from there with Jet Jaguar flying alongside. In town Jet Jaguar grows to their size and the three of them fight it out, Jet Jaguar at Godzilla's side; afterwards Godzilla walks back to the sea and Jet Jaguar shrinks and comes home. For the rest of the time he walks with you, shocks zombies that come for you to hold them in place, and carries 30 slots of storage. Jet Jaguar isn't on The Run. Godzilla's footsteps still flatten whatever he walks through, so stay well clear.

When Godzilla attacks a town himself he comes from the nearest sea or lake if there is one, else overland, levels the town and leaves. The towns he levels or fights in stay irradiated, and the dead there get back up as G-cell zombies at night. Elsewhere G-cell zombies are a rare variant, more common in the wasteland and the burnt forest. Traders offer jobs by the biome they stand in: the army's gear (burnt forest, desert and snow traders), the G-scale armor mods that turn his radiation aside (pine forest, burnt forest, desert and snow), and in the wasteland the pieces of the Bureau's Resonance Wave Amplifier, which draws him to it, given a sample from one of the glowing dead. Think about where you use it.

**Army posts on random worlds:** a random world generated with the mod installed gets the mod's army posts in its wilderness, each in its own biome, and the G-scale jobs send you to them. Worlds generated before you installed the mod (and Navezgane and the pregens) don't have posts; their G-scale jobs use the game's own military sites instead.

Already in a save? Change the Godzilla tab for it under Continue, Settings, Sandbox Options, or use `kaiju ghidorah <off|bloodmoon|weekly|every N [range]|warning M|status>` and `kaiju anywhere <...>` (Godzilla attacks towns) in the console.

Saves started before 0.48.0: Godzilla stops attacking towns there (switch Godzilla Attacks Towns on to have him back). King Ghidorah keeps what the save had; if he was off and Godzilla on, he takes over Godzilla's old schedule.

## Godzilla research

In Godzilla Anywhere, the Bureau's scientists left their work behind (not on The Run since 0.48.2: saves there keep the notes and anything already built from them). **Godzilla Research Notes** turn up in book loot; read them like magazines and they fill a new **Godzilla Research** line in the skill book:

- **10 notes**: the **Godzilla Research Bench** (built at a workbench) and, at it, the **Atomic Breath Ray**, a weapon that fires his breath, and its **Atomic Charges**.
- **30 notes**: the **Atomic Breath Ray Mk II** and **Burning Charges**, a wider beam with a bigger blast.
- **50, 70 and 100 notes**: the Bureau's machines, a **Mechagodzilla** in three sizes (small, medium and full size). The medium and full-size ones are new and lightly tested so far.

Charges are made at the bench from **G-Cell Samples**, which the glowing dead leave behind (they stack to 50). Everything the ray hits blows apart and nothing alive close to the hit survives, so keep your distance.

Mechagodzilla is placed like a vehicle and runs on G-Cell Samples from your pack instead of gas. W/A/S/D to drive, left mouse button to breathe (charges from your pack), hold the right mouse button to aim, Q for a tail whip. The bigger ones crush what's underfoot; the full-size one walks, and you ride in its head (V switches the view). Place them on open ground.

## The Run (optional mode)

The Run is its own world and its own rules: Godzilla Anywhere doesn't run there.


1. New Game, mode Survival (or host it for friends, or run it on a dedicated server).
2. World: **Godzilla**.
3. Any game name and difficulty you like. Any blood moon frequency works; the run is paced on it, one biome per blood moon.
4. Start, and read your note.

Follow the order from the Disaster Response Bureau in your starting note. It tells you everything you need to know to begin.

Tips: keep moving east at first, and keep an eye on the western sky. The army posts on the mountain shelves above the big cities make good places to sit out a blood moon, and their towers are built to be fortified. The further you go, the bigger they get, and the later ones go a long way underground. Ask the trader in each big city about the post above it: the army left something at the top of its tower that helps against his radiation.

## Multiplayer

The host (or the dedicated server) runs Godzilla and the run; everyone else sees him, the breath, the clouds and the fallout on their own screen.

- Everyone needs the mod installed, the same version, and EAC off. The game won't let a player without it join.
- Radiation is per player: each of you takes your own dose, cut by the G-scales you wear, with your own warnings.
- Trader jobs, parts, G-scales and weapons are per player, like the game's own items and quests. Anyone can fire a weapon; everyone sees it.
- Godzilla Anywhere: each warning picks one of you at random, and he comes for the town nearest them. Everyone gets the warning.
- The `kaiju` console commands are for admins. Those about your own game (`scales`, `parts`, `perf`, `gcell skins`...) run on your own game.
- Dedicated server: set the kaiju with `kaiju ghidorah ...` and `kaiju anywhere ...` (Godzilla attacks towns) in the server console or telnet, or with `KaijuMod/anywhere.xml` for new saves (`ghidorah="bloodmoon"`, the default, `"every"` or `"off"`; `default="off"`, the default, is Godzilla attacking towns). The Run needs the server's world set to Godzilla.
- Known gap: you won't see a G-cell zombie's or a Screamer's spit aimed at another player.

## Console commands

Open the console with F1. `kaiju help` lists everything.

Everyday:
- `kaiju version`: the mod's version.
- `kaiju run`: day, strip and how far the radiation has come.
- `kaiju ghidorah status`, `kaiju anywhere status`: King Ghidorah's and Godzilla's settings for this save and when they come next.
- `kaiju ghidorah status`: the same for King Ghidorah.
- `kaiju parts`: the army gear you've found and still need.
- `kaiju scales`: the G-scales you're wearing and how much of his radiation they turn aside.
- `kaiju perf`: what the mod costs per frame, by subsystem; `kaiju perf off <name>` to switch a part off and compare.
- `kaiju zbreath off` / `kaiju zblast off`: turn off the irradiated zombies' (and the Screamers') ranged spit or the death blasts if you'd rather not have them.
- `kaiju gcell skins off`: plain zombie skins for zombies that spawn from now on.
- `kaiju hatches`: if you updated mid-game, turns the vault hatches of an army post you're standing in to open against the wall.
- `kaiju style classic`: an alternative look for his attacks.

Testing and cheats (spoilers): `kaiju notes`, `kaiju mecha`, `kaiju attack`, `kaiju anywhere now`, `kaiju ghidorah now`, `kaiju ghidorah bolt`, `kaiju ghidorah lift`, `kaiju ghidorah roar`, `kaiju fight`, `kaiju summon`, `kaiju give`, `kaiju gcell`, `kaiju screamer`, `kaiju test`, `kaiju breath`, `kaiju roar`, `kaiju radiation off`, `kaiju run reset`. See `kaiju help` for what they do.

## Known limits

- Multiplayer needs the mod on every player's game (same version, EAC off).
- Needs EAC off.
- Overhaul mods that replace the starting note, quests, traders or the world list may conflict.
- He is very big and the effects are heavy; on slower PCs `kaiju perf` shows what to switch off.
- Saves made on one version of the world should be finished on that version: a world update only reaches areas you haven't explored yet.

## Meet them on screen

Every monster in this mod comes from Toho's films, and every one of them is better on the big screen than in a zombie game. If the mod gives you even a little of that feeling, go to the source:

- **Godzilla** (1954): where it all began. Ishirō Honda and Eiji Tsuburaya's original is still the most haunting monster film ever made, and the reason a town he walks through stays poisoned here.
- **Ghidorah, the Three-Headed Monster** (1964): King Ghidorah's first attack, lightning from three mouths.
- **Godzilla vs. Megalon** (1973): Jet Jaguar's debut, and the robot who grew to fight beside Godzilla.
- **Godzilla vs. Mechagodzilla** (1974): Godzilla meets his machine double.
- **Shin Godzilla** (2016): the disaster told from the government rooms, as frightening as he's ever been.
- **Godzilla Minus One** (2023) and **Godzilla Minus Zero** (2026): Takashi Yamazaki's films. Minus One won the Academy Award for Best Visual Effects, and this mod's Godzilla is a fan-made model of its design.

Toho's official Godzilla site has the whole filmography: [godzilla.com](https://godzilla.com/filmography). Watch the films, buy the official merchandise, and support the people who made him.

## Credits and licence

Inspired by Glock9's Ramblin Man (https://www.youtube.com/playlist?list=PLc594J9-WhOzu-wr3p_PN9qW_5mVovAzo) and Guns, Nerds, and Steel's The Road (https://www.youtube.com/playlist?list=PLWh-qD3Q6cxk) series.

King Ghidorah model: "JJJ's 1972 King Ghidorah" by JJJ (sculpt and textures) and MMDCharizard (rigging), CC BY 4.0, https://sketchfab.com/3d-models/ff55e5dbc0af4f128d20b42ab4a432a2 (posed, re-bound, animated and converted for the game).

Mechagodzilla model: "MechaGodzilla 2021" by Pumpkin (sketchfab.com/savounited), CC BY 4.0, https://sketchfab.com/3d-models/9180a3cff6b04cf4ac91040ea4d35fa3 (rigged by MMDCharizard; posed, animated and converted for the game; its item icons are renders of it).
Jet Jaguar model: "Jet Jaguar" by The Yakult man on Sketchfab, CC BY 4.0, https://sketchfab.com/3d-models/6871250e5d7d4376ba9f0884aa68062d (from the PS3/PS4 Godzilla game; posed, animated and converted for the game; its item icons are renders of it).

Godzilla model: "Godzilla minus one Rigged" by The Yakult man, CC BY 4.0, https://sketchfab.com/3d-models/godzilla-minus-one-rigged-a033cff17082479a921d84aa6e5e9d9c (animated and converted for the game; the Research Notes icon is a render of its head).

Made by a fan, for fans, with nothing but respect for Toho and for everyone who has brought Godzilla to life since 1954.

See CREDITS.txt. This is a free, unofficial, non-commercial fan mod. Godzilla, King Ghidorah, Mechagodzilla and Jet Jaguar are trademarks of Toho Co., Ltd.; this mod is not affiliated with or endorsed by Toho. The mod's code is MIT licensed (LICENSE).
