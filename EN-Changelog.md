# Easy MP – Changelog (modded Minecraft Alpha 1.1.2_01)

---

## Part 1 – What's new since voice chat was added

### Proximity voice chat
- New **Options > Voice chat...** menu, can be turned on and off.
- You hear players up to **48 blocks** away. The volume drops with distance, and the sound comes from the left or the right depending on where the player is.
- Two modes:
  - **push to talk** (**V** key);
  - **voice activation**, with an adjustable dB threshold and a microphone level meter.
- Keys:
  - **M** mutes the microphone;
  - **N** **deafens** you: you hear nobody and nobody hears you.
- Settings:
  - microphone volume and voice volume (0 to 200 %);
  - **microphone test**, to hear yourself.
- The three keys (talk, mute, deafen) can be changed in **Controls**.
- In-game display:
  - the name of whoever is talking turns **green** above their head;
  - the list of players talking is shown at the top right;
  - your microphone icon is shown at the bottom left: green while you talk, crossed out when muted or deafened.
- Works for the host and for players who joined. The host only relays a voice to players close enough to hear it.
- Voice is compressed (about 8 KB/s per person talking) and goes through the same connection as the rest of the game. No extra port to open.

### Language: French / English
- New **Options > Language** button that switches between Français and English.
- Everything is translated:
  - the original game menus (main menu, options, video, controls, world creation and deletion, death, pause, chests, furnace, crafting table...);
  - the modded menus (multiplayer, friends, hosting, shaders, voice chat, F7 menu);
  - the messages (flight, fill, cheats, screenshots...) and block and item names.
- In multiplayer, messages sent by the host (joins, deaths, kicks, admin...) are shown in **each** player's own language.
- On first launch, the language follows the Windows language.

### Public server
- In the hosting panel:
  - **Public: YES/NO** button;
  - **Public code** button, which copies the public invite code.
- With public mode on, **anyone who has the public code can join**, even if they are not in your friends list.
- These players show up as **(guest)** in the list. You can kick them or make them admin.
- The public code holds a secret specific to the session: someone who only knows your IP cannot get in.
- When public mode is turned off, nobody can join with the code anymore. Players already connected stay.

### New F7 menu (in the style of the first creative inventory)
- The F7 menu is no longer a list of names. It is now:
  - a **grid of icons** of every block and item;
  - a **scroll bar** (drag it or use the mouse wheel);
  - your **hotbar** underneath.
- **Every id is included**, even the ones you can't normally get: water and lava (flowing and still), fire, redstone wire, planted wheat, farmland, lit furnace, placed signs and doors, glowing redstone ore, unlit redstone torch, sugar cane block...
- Controls:
  - **left click**: full stack;
  - **right click**: one item;
  - **Shift + click**: full stack straight into the inventory;
  - **1 to 9**: puts the item into that hotbar slot.
- Putting an item back into the grid **deletes** it.
- A **Search** field (click on it, or press T) filters by name, in French or English.
- Still limited to cheats and admins.

### .bat files
- Every .bat now comes in **French (FR-)** and **English (EN-)**:
  - `FR-Installer-Alpha-1.1.2_01-moddee.bat` / `EN-Install-Alpha-1.1.2_01-modded.bat`
  - `FR-Desinstaller-Alpha-1.1.2_01-moddee.bat` / `EN-Uninstall-Alpha-1.1.2_01-modded.bat`
  - `FR-Convertir-monde-modde-vers-original.bat` / `EN-Convert-modded-world-to-original.bat`
  - `FR-RetroMPC.bat` / `EN-RetroMPC.bat`
  - (project) `FR-creer-installateur.bat` / `EN-create-installer.bat`
- The FR and EN installation guides point to the new names.

### Compiled version
- New `Easy_mp-compiled` folder in the distribution:
  - `Easy_mp-classes` holds the 128 mod classes, compiled and reobfuscated with RetroMCP, to drag into the original `minecraft.jar` (renamed to `.zip`, after deleting `META-INF`);
  - `shaderpacks` holds the included shader packs;
  - an FR and EN installation guide.
- The mod can be played without RetroMCP or a JDK.

### RetroMCP launchers
- `FR-RetroMPC.bat` and `EN-RetroMPC.bat` now start RetroMCP with a **JDK 8** found automatically. Before, Windows started it with a JRE, which has no compiler, so recompiling failed. If no JDK is installed, the .bat says so.

### Skins
- New **Options > Skin...** menu:
  - list of the skins in the `skins` folder (in the game folder), plus the **default skin (Steve)**;
  - **front / back** preview of the chosen skin;
  - **Import a skin...** button, which opens the Windows file picker (several files at once) and copies the skin into the `skins` folder;
  - **Open Folder** button.
- Accepted formats: **64x32** or **64x64** PNG (the top half is used), 64 KB max. Invalid files are refused with a message.
- The skin shows on your character (third-person view, first-person hand, inventory).
- In multiplayer, **other players see your skin**: it is sent to the host, which forwards it to nearby players. Changing skin during a game shows up right away.

### New cheats
- **U**: **invincibility** (no damage at all: mobs, falls, lava, fire, drowning...). Press U again to turn it off.
- **Y**: **Teleport** menu listing the connected players:
  - **Go to**: you teleport to that player;
  - **Bring here**: that player is teleported to you.
  - Both players get a message. Works for the host and for admin players.
- Like the other cheats, U and Y need the Cheats setting (and being admin in multiplayer). Invincibility turns off if cheats are taken away.

### Winter mode when creating a world
- Before, a new world had a 1 in 4 chance to be in winter. A **Winter** button in "Create New World" now lets you choose:
  - **Not winter mode**;
  - **Winter mode**;
  - **Random 1/4** (as before, the default);
  - **Seasons**: the world switches **every 7 in-game days** between summer and winter (7 days without winter, then 7 days of winter...). In winter snow falls and water freezes; in spring snow and ice slowly melt. A message announces each change;
  - **Seasons (safe mode)**: the same, but water that keeps **sugar cane** alive **never freezes**, so sugar cane doesn't break.
- The mode is saved in the world. In multiplayer, the host's season is sent to the players.

### Peaceful button
- New **Options > Peaceful: ON/OFF** button. When on, **no monster spawns**: neither natural spawns nor dungeon monster spawners. Difficulty (damage...) doesn't change. Monsters already there stay.
- In multiplayer, the host's setting is the one that counts.

### Teleport to coordinates (cheat)
- The **Y** menu now has **X Y Z** fields and a **Teleport** button. Leave Y empty to land on the surface. The fields start with your position.
- Works in singleplayer, for the host and for admin players.

### Isometric screenshot
- **Shift + F2** takes an **isometric screenshot** of the area around you (about 190 x 190 blocks, from the surface down to the bottom of the world, like a diorama). It is saved in the `screenshots` folder as `iso_<date>.png`.
- **Choice of density**: Options > **Iso screenshot: 8 px/block** (2, 4, 8, 16 or 32 pixels per block). The same setting is used by the world editor's iso render ("Iso: 8 px/block" button in the World tab). The picture is written in bands, so even 32 px/block fits in memory.
- Blocks have their real shape: **stairs** as steps (wood and stone, all 4 directions), **fences** with their post and bars joined to the neighbours, **wall torches** leaning against the wall, **ladders** flat against the wall, doors, pressure plates, snow... at their real size, **signs** on their stick or hanging on the wall, **levers** with their base, **fire** as flames, **water and lava** at the right height for their level, see-through **ice**, **cactus** slightly thinner than the block (like in game).

### Furnaces and chests
- **Furnaces** (lit or not) and **chests** now **face the player** when placed. A double chest keeps the same front for both halves. Old chests keep their previous orientation.
- The fill tool (H) also turns furnaces and chests toward you.

### Music
- New **Options > Music...** menu:
  - list of every track: Minecraft's and **your own**;
  - **ON/OFF** button to choose which ones the game can play;
  - **Play** button to listen to a track right away, and **Stop the music**;
  - **Open Folder** button.
- Add your music to the game's `music` folder, as **.ogg** (recommended) or **.wav**.

### World editor (chunks and settings)
- In **Singleplayer**, new **World editor...** button, with two tabs.
- **Chunks** tab:
  - pick the **target** world and the **source** world (they can be the same world, to move chunks around);
  - a **top-down map** is shown (your position in red): **click or drag** to select chunks, **Shift + drag** to unselect, **right drag** to move the map, **wheel** to zoom;
  - **Copy**: select chunks on the **source** map, click Copy, then **click on the target map where you want them** (green preview), or **Same place**, then **Paste here**. Chunks can go anywhere: e.g. chunk -47, 25 can become chunk 10, -3. The entities and chests/furnaces inside them move with them;
  - **Delete**: erases the selected chunks of the shown world. They are generated again when you go back there.
  - **Generate**: creates right away the selected chunks **that are empty**, with the seed and settings of the shown world (Alpha or Infdev terrain, winter...). Trees and ores are added where the neighbouring chunks already exist; on the edges, they will be when the game generates the neighbours.
- Before every copy or delete, the old chunks are **backed up** in a `chunk-backup-<date>` folder of the world. Chunks that are empty in the source are skipped.
- The map shows the whole world, up to 2048 x 2048 chunks around the place you look at (big worlds are drawn smaller). When you go far away, the map reloads around the new place.
- **Mouse wheel**: zoom in and out (now works from the menu).
- **Go to...**: type X and Z coordinates (in blocks) to jump straight anywhere, even to the Far Lands (x = 12,550,820). Handy with **Generate** to create chunks there and copy them elsewhere, for example to a Superflat world at 0, 0.
- When you click Copy, the target map moves to the position of that world's player.
- **World** tab:
  - **rename** the world;
  - change its **winter mode**: not winter, winter, seasons, seasons (safe mode);
  - see its terrain (Alpha or Infdev), current day and seed;
  - **Top-down map (PNG)**: picture of the whole world seen from above, at 1 pixel per block;
  - **Isometric render (PNG)**: isometric picture of the **whole world**, with the same pixel density as Shift + F2 (8 pixels per block), whatever its size. The picture is written piece by piece, so even a very big world fits in memory (the picture can be tens of thousands of pixels wide);
  - **Monoliths...**: finds the **monolith** closest to X Z coordinates (or the **spawn**) in a world with Alpha terrain, from its seed, with a chosen **number of tries** (one try = a 4x4-block column; 1,000,000 tries ≈ 2,000 blocks around, a few seconds). Same math as the game and as kahomayo's monolith-renderer site ("hill" noise < -512 and |"depth" noise| ≥ 8000). The search stops by itself once no closer monolith is possible. Then: **Show on the map** (opens the Chunks tab there, to Generate the chunks) or **Copy coordinates**. The top button switches to **"seeds" mode**: instead of searching one world, it tries a **number of random seeds** (20,000 by default) and keeps the **5 seeds** with a monolith closest to X Z, or to **each seed's spawn** (**Spawn** button, yellow when on: the spawn of every tried seed is computed, then the monolith is searched around it), within a chosen **max distance** (300 blocks by default). About 6,000 seeds per second around X Z, about 1,300 around the spawn (all CPU cores), same exact result as the full computation. Click a line to select it, then **Copy seed** or **Create a world with it** (opens "Create world" with the seed already filled in);
  - both pictures go to the `screenshots` folder (`World1_map_<date>.png`, `World1_iso_<date>.png`), with progress shown while rendering;
  - **Save** updates `level.dat` (the old one is kept as `level.dat_old`).
- **Spawn set by the seed** (Alpha terrain): in the original game, a new world's spawn is searched randomly from 0 0 until sand is found, so two worlds with the same seed could get different spawns. New **Spawn: set by the seed / vanilla (random)** button in "Create New World" (Alpha terrain): *set by the seed* (default) takes that randomness from the seed, so **a seed always gives the same spawn** (that's how the monolith finder knows it in advance; the finder's "Create a world with it" always picks it); *vanilla* keeps the original algorithm. Note: in seeded mode, the same seed in the unmodded game can give another spawn (unless 0 0 is already on sand). The "Create" and "Cancel" buttons are now side by side.

### Infdev 20100415 generation
- New **Terrain: Alpha / Infdev 20100415 / Superflat** button in "Create New World".
- **Superflat**: a completely flat world (bedrock, 2 layers of dirt, grass; the ground is at y = 4), without trees or ores. You spawn right on the ground. Snow on the ground in winter worlds.
- Infdev terrain is the original generator of the April 15, 2010 Infdev version, ported from the decompiled game: huge cliffs, overhangs and floating islands, sea at level 64, no caves, only ores and big trees. Chunks are 128 blocks high, like back then.
- The choice is saved in the world: new chunks keep being generated as Infdev.
- Works with winter mode (snow on the ground in winter) and seasons.

### Safe mode
- **Shift + click** on a world in the list starts it in **safe mode**: no new chunk is generated. Places never visited stay empty (void), and nothing that happens there is saved. Existing chunks are not completed (no trees or ores added).
- "Safe mode" is shown in red next to the version text at the top left.
- Handy to visit a world (or copied chunks, e.g. the Far Lands on a Superflat) without changing what is around.

### Fixes
- Death screen: the score showed "&e0" (bug of the original game); it now shows in yellow.

### Compatibility
- The multiplayer protocol moves to **version 6**. Every player needs this version to play together.

---

## Part 2 – Full changelog compared to the original Minecraft Alpha 1.1.2_01

### World
- **World height doubled: 256 blocks** instead of 128 (generation, lighting, rendering, saving, trees, doors...).
- Chunks are loaded around **every player** and unloaded when they are far from everyone, which makes multiplayer possible.
- Fixed a lighting crash (*StackOverflowError*) when filling a very large area.
- **Terrain of your choice** when creating a world: Alpha, Infdev 20100415 or Superflat (see part 1).
- **Winter mode of your choice** when creating a world: not winter, winter, random 1/4, seasons, seasons (safe mode) (see part 1).
- A **world converter** (.bat) turns a copy of a modded world into a world the original game can read. Everything above y=127 is removed, and the source world is never changed.

### Gameplay and blocks
- **Stairs**: they face the direction the player is looking when placed.
- **Fences**: they can be stacked on top of each other.
- **Sugar cane**: can be placed on **sand** (next to water).
- **Farmland** placed on a fence: no longer trampled.
- **Signs**: right click to edit the text (Shift + right click to place a block on them).
- **Pressure plates**: the wooden one is made of wood (right tool, right sound), the stone one of stone.
- **Tools**:
  - the axe is effective on everything made of wood;
  - the pickaxe on all stone and metal;
  - the shovel on farmland.
- **Middle click**: selects the targeted block in the hotbar, if it is in your inventory.

### Controls and shortcuts
- **F5**: third-person view (from behind, then from the front).
- **F2**: screenshot. **Shift + F2**: isometric screenshot.
- **F11**: fullscreen.
- **F1**: hide the interface.
- **F3 + H**: advanced info (id, durability) in tooltips.
- **F3 + G**: chunk borders.
- **F3 + B**: hitboxes.
- **F3 + S**: reload sounds and resources.
- **O**: shaders menu; **K**: shaders on/off.
- **Tooltips** with item names in inventories.

### Cheats ("Cheats" setting in the options)
- **F7**: creative menu with every block and item (see part 1).
- **G**: flight. **Up/Down arrows**: flight speed.
- **U**: invincibility. **Y**: teleport to a player, bring a player to you, or go to coordinates (see part 1).
- **H**: fill tool. Press H where you stand (first corner), move, then press H again (second corner): the area is filled with the block in your hand (up to 1,000,000 blocks). Shift + H cancels.
  - Instead of the second H: **J** only replaces **air blocks**; **B** fills **without updating** the placed blocks or their neighbours (sand doesn't fall, water doesn't flow, nothing breaks around).
  - With an **empty hand**, the second press (H or B) **clears the area** instead of filling it (J works like H).
- Cheats can be turned off in the options. In multiplayer, they are limited to players in the host's **admin list**.

### Inventories (Mouse Tweaks style)
- Drag with an item in hand: **left click** spreads the stack, **right click** puts one item per slot.
- Drag after picking up a stack: gathers identical items.
- **Double click**: gathers every identical item into the cursor.
- **Shift + click**: quick transfer. **Shift + double click**: transfers every item of the same type.
- **Mouse wheel** over a slot: moves items one by one.
- **Keys 1 to 9**: swap with the hotbar.
- **Drop key** over a slot: drops one item (with Ctrl: the whole stack).
- Fixed: you had to spam-click for an action to work.

### Graphics and video options
- New **Video** menu:
  - field of view (FOV);
  - V-Sync;
  - fullscreen;
  - GUI scale;
  - fancy or fast leaves;
  - clouds (off / fast / fancy);
  - subtle snow;
  - version overlay;
  - aspect ratio (auto, 4:3, 3:4);
  - **render resolution**.
- Adjustable FPS limit.
- **Shaders**: support for shader packs (.zip or folders) in `shaderpacks`, with a selection menu and per-pack options. Three packs are included (VHS / tape style).
- Interface adapted to low resolutions and large screens.

### Multiplayer with friends (Essential style)
- **Host**: from the pause menu, "Open to friends", or from Multiplayer > Host a world. The host keeps playing normally, with no server to install.
- **Automatic port opening (UPnP)**, showing the public IP. Otherwise, open TCP port 25565 or use a VPN like Radmin / ZeroTier.
- **Accounts and friends**:
  - each player has a secure account (key pair) and a **friend code** (`Name#XXXX-XXXX-XXXX-XXXX`);
  - you can add, remove and rename friends, and change your name;
  - nobody can pretend to be you without your account file.
- **Invites**:
  - an **invite code** (`MCA-...`) is copied to the clipboard for the invited friend;
  - "All friends" option to let all your friends in;
  - **public server** with a public code (see part 1).
- **Host management**: list of connected players, kick, **admin list** (allowed to use cheats).
- **Everything is synced**:
  - blocks, physics, mobs, dropped items, minecarts and boats;
  - chests, furnaces, crafting table, signs;
  - inventory, armor, health, damage and deaths, respawn;
  - chat, animations, sounds and particles;
  - time, snow, fill (H).
- **Saving** of each player's inventory and position in the host's world.
- **Proximity voice chat** (see part 1).
- **Custom skins** that everyone can see (see part 1).
- Only players with **exactly the same version** of the mod can play together (checked automatically).
- The old "Direct connect" screen is still available.

### Language
- Full game in **French or English** (see part 1).

### Included tools
- Patch installer and uninstaller (FR/EN). Installing turns an original version decompiled with RetroMCP into the modded version; uninstalling puts it back exactly like the original.
- Modded-to-original world converter (FR/EN).
- RetroMCP launcher (FR/EN), which automatically uses a JDK 8.
- **Compiled version** to drag into `minecraft.jar`, without RetroMCP (FR/EN).
