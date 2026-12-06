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

### Compatibility
- The multiplayer protocol moves to **version 3**. Every player needs this version to play together.

---

## Part 2 – Full changelog compared to the original Minecraft Alpha 1.1.2_01

### World
- **World height doubled: 256 blocks** instead of 128 (generation, lighting, rendering, saving, trees, doors...).
- Chunks are loaded around **every player** and unloaded when they are far from everyone, which makes multiplayer possible.
- Fixed a lighting crash (*StackOverflowError*) when filling a very large area.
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
- **F2**: screenshot.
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
- **H**: fill tool. Press H where you stand (first corner), move, then press H again (second corner): the area is filled with the block in your hand (up to 1,000,000 blocks). Shift + H cancels.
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
- Only players with **exactly the same version** of the mod can play together (checked automatically).
- The old "Direct connect" screen is still available.

### Language
- Full game in **French or English** (see part 1).

### Included tools
- Patch installer and uninstaller (FR/EN). Installing turns an original version decompiled with RetroMCP into the modded version; uninstalling puts it back exactly like the original.
- Modded-to-original world converter (FR/EN).
- RetroMCP launcher (FR/EN).
