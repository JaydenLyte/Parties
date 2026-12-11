## 2026-12-11 — Multi-Loader Support, Clearer FTB Teams Support & Faster Party Syncing

The multi-version update! This update also makes FTB Teams servers less confusing, makes your teammates' stats update faster, and fixes several other HUD and sync issues.

## Parties Version 2.4.0 -> 2.4.1

### New Loaders & Versions
- Parties will be available on Fabric 1.20.1, and followed up on NeoForge 1.21.1 and Fabric 1.21.1, with the same party HUD, HUD editor, templates, overlay manager, trackers, XP sharing and friendly fire, etc...just like on Forge!
- Mod support (FTB Teams, Iron's Spells, Ars Nouveau and Xaero's Minimap) is Forge 1.20.1 only for now, and is coming to the other versions in later updates.
- On Fabric, a notice explaining that the mod is required on both sides was made to prevent breaking things.

### Mod Support (Forge 1.20.1)
- When a server uses FTB Teams for parties, the `/party` commands now tell you parties are managed by FTB Teams instead of failing without a reason and admins are told how to change this/turn it off.
- The server log notes at startup when FTB Teams is synced with parties, and the tutorial's Commands tab is shown again with a note about this as well.
- `/party friendlyfire` still works with FTB Teams syncing, though! (Not new, just wan't to reiterate!)
- Servers and clients with different compatibility modules turned on (for example, Iron's Spells support enabled on only one side) now work together instead of breaking party data (packet order, display, etc). HUD elements the server can't provide are hidden, and the HUD editor lists them as "Not provided by this server". Still not recommended though! modules.properties should be the same between client and server.
- Fixed teammates' Ars Nouveau mana showing more than their max (like 252/250).

### Party HUD
- Teammates' stats now update twice as fast and big changes (like losing 8 hearts) is updated instantly.

### Fixes
- Fixed saturation on your own frame no longer updating correctly.
- Fixed heart, hunger and mana icons filling differently while animating than when still.
- Fixed teammates' stats pausing for a while after they respawn or leave the End.
- Fixed clicking an element in the HUD editor's element list sometimes opening the wrong settings.
- Fixed the HUD editor's undo and redo tooltips missing some translated text.
- Fixed teammates' heads sometimes showing a default skin while their real skin was still loading.
- Fixed screen edge trackers drawing behind the party HUD.
- Fixed hovering a teammate's tracker in the world not lining up with their name bubble.
- Fixed the dimension icon drawing over things it shouldn't.

Editor Template Version: **1** _(No Changes)_

---

## 2026-11-26 — FTB Teams Support, Party Toasts & Movable HUD Overlays

This update brings FTB Teams support, party toasts, Xaero's Minimap support, and the ability to move almost any part of your HUD, including other mods' overlays. Friendly fire has been fully integrated, and a lot of the mod was rebuilt behind the scenes so it can come to more loaders and Minecraft versions later on. It also fixes several issues.

## Parties Version 2.3.0 -> 2.4.0

### Mod Support

*   Added FTB Teams support! If you already use FTB teams, Parties will pick them up for the party HUD, friendly fire and XP sharing. Two FTB teams that list each other as allies can't hurt each other either, unless both teams turn friendly fire on. Both features can be switched off in the modules config.
*   FTB team owners can use `/party friendlyfire` on their team even when nobody else has joined it yet, and the leader crown on your frame now follows FTB team changes right away.
*   Iron's Spells and Ars Nouveau HUD elements can now be moved around just like the vanilla ones.
*   Iron's Spells protection has been flipped around: instead of a list of hostile spells, there's now a **Support Spells** tag (heals and buffs like Blessing of Life, Haste and Healing Circle). Every other spell aims past your teammates and can't lock onto them while friendly fire is off. Modpack makers can add spells to `parties:irons_spellbooks/spells/support_spells`. The old `hostile_spells` tag has been removed.
*   Iron's Spells projectiles, area spells and spell damage now respect party friendly fire, not just scoreboard teams.
*   Added Xaero's Minimap support, and the minimap now shows up in the HUD editor so you can place things around it.
*   Fixed the Ars Nouveau mana text ignoring its horizontal position setting.
*   Fixed Ars Nouveau mana and max mana not syncing to party members properly.

### Party Mechanics

*   Party events now show up as toasts in the corner of your screen: invites, players joining or leaving, kicks, promotions, disbands and friendly fire changes. No more messages covering your hotbar.
*   When a party disbands, every member now gets told, not just the leader.
*   Friendly fire has been reworked. Party leaders can now turn it on or off for their own party with `/party friendlyfire`, and server owners can disable it entirely or force it on for everyone.
*   Friendly-fire protection now also covers direct hits and sweeping attacks between party members, and works properly alongside vanilla scoreboard teams.
*   Removed the little particle and sound effect that played when a hit on a teammate was blocked, so protection feels the same everywhere.
*   XP sharing can be limited to nearby party members again.
*   Your player frame now updates right away when the party leader changes, no relog needed.
*   You can no longer invite yourself to a party. I'm sorry…

### HUD & UI

*   You can now move vanilla and mod HUD overlays from the HUD editor (opened through Left Alt or Home default keybinds). Currently supports Ars Nouveau, Iron's Spells, and Xaero's Minimap.
*   Party toasts now line up exactly with vanilla toasts and stack neatly underneath them. They also show while a menu is open.
*   Hovering a party member's tracker head now shows their name in a little tooltip.
*   Name tags and trackers now draw in front of mobs and behind your crosshair, and they hide when you press F1.
*   If one part of the HUD runs into an error, only that part turns off now and a toast tells you which one. The rest of your HUD keeps working.
*   If another mod breaks the 3D player model, or if I break an interaction with another mod, the flat avatar is shown instead.
*   Player names on the HUD are now a bit cheaper to draw.
*   Tutorial and menu music no longer stops the music that was already playing. It fades it down and brings it back when you leave.

### Help & Tutorials

*   Added an **Overlay Manager** page to the features tab of `/party help`.
*   `/party friendlyfire` is now listed in the commands tab, and the HUD editor tutorial explains that you can move, anchor and disable vanilla and modded overlays.
*   The roadmap has been updated: Xaero's Minimap and FTB Teams team syncing are marked as done.
*   Added a FAQ entry explaining everything friendly-fire protection covers.

### Settings & Keybinds

*   New keybind: **Position HUD** (Home by default) jumps straight into positioning mode in the HUD editor.
*   New keybinds for paging through the tutorial (left and right arrow keys by default).
*   Party toasts can be turned off in the client config if preferring the old party notification toasts.
*   The Display Menu button can now be moved properly again, and the off-screen tracker icons can be resized, both from the client config.
*   The Display Menu button now remembers where you dragged it, and the tutorial music mute is remembered between sessions.
*   `/pclient reload` now properly reloads the client config, dimension configs and HUD layouts from disk, and tells you which one failed if something goes wrong. There's also a new `/pclient reload layouts`.
*   There are some new ping settings in the client config but that's for an upcoming feature and don't do anything yet.
*   Friendly-fire settings have changed and are no longer game rule based.

### Fixes

*   Fixed a crash when you held an enchanted item while invisible, or right after switching out of spectator mode, with the 3D player model showing on your HUD.
*   Fixed every mob briefly turning see-through after another mod interrupted the rendering of an invisible party member. If it keeps failing, see-through allies are turned off for the session instead of breaking your game.
*   Fixed invisible players and spectators not being centered in the 3D player model.
*   Fixed the screen breaking when the 3D player model on your HUD failed to draw.
*   Fixed HUD icons, status effect icons and mana icons showing the wrong texture after reloading resource packs.
*   Fixed some HUD icons showing the wrong part of their texture.
*   Fixed see-through trackers and name tags sometimes drawing wrong next to other translucent things.
*   Fixed the colored background option not doing anything.
*   Fixed some attribute changes (like max mana from other mods) not updating on the party HUD.
*   Fixed HUD elements from disabled mods still showing up.
*   Fixed the friendly fire commands going missing, and the cooldown for passing leadership being calculated wrong.
*   Fixed party data carrying over between worlds and servers.
*   Fixed player skins sometimes not loading.
*   Fixed the colors of the `[Parties]` chat prefix bleeding into the rest of the message.
*   Fixed the music mute button playing its click sound twice.
*   Fixed the tutorial arrow buttons leaving extra tooltips behind after clicking them.
*   Fixed the In-Game Tutorial feature page showing the wrong preview image.
*   Fixed a few smaller text glitches and some missing language entry names.

### Behind the Scenes

*   Rebuilt a large part of the mod so it can come to Fabric, NeoForge and newer Minecraft versions in the future.
*   Fixed a few things that only worked in a dev environment and could crash in the real game.
*   Errors in your log are now one clear line instead of a giant wall of text, and debug logging is truly disabled when debug mode is off.
*   Updated the mod description.

Editor Template Version: **1** (No Changes)

---

## 2026-10-16 — Ars Nouveau Support, Help & Template Architecture

Introduces Ars Nouveau mana and summon integrations, an interactive tutorial system, template linking options, and several UI rendering stability fixes. **(Re-upload to quickly fix config comments and player frame render states)**

## Parties Version 2.2.0 -> 2.3.0

*   Added native Ars Nouveau integration with a new mana element and summon/familiar owner resolvers.
*   Implemented an interactive tutorial screen system with localized guide entries and screen music API support.
*   Renamed layouts to templates and added a template link system to the Editor Screen with automatic frame preset syncing.
*   Added a client command registration system and template import commands.
*   Added vanilla icon effect rendering mode with progress bars, coordinate settings, and border pixel calculations.
*   Changed the Effect Element to use vanilla icon rendering mode by default.
*   Added several new `ui-client.toml` settings to control how the progress bar for effects renders in vanilla texture mode.
*   Added a new `ui-client.toml` setting to control player frame visibility (party-dependent or completely disabled).
*   Added `DamageClosableScreen` utility to automatically close editor and tutorial interfaces when taking damage.
*   Added a stage button in the `EditorScreen` to change the number of frames displayed for visualization.
*   Added undo/redo history to the text color and bar picker editors.
*   Fixed a dedicated server crash caused by `ClientActionPacket`.
*   Fixed party player trackers persisting after a party is disbanded or changed.
*   Fixed party tracker tooltips accidentally rendering while a screen is open.
*   Fixed leader updates failing to sync properly on party mutation.
*   Fixed client chat click actions and eliminated party chat prefix hover state leaks.
*   Fixed grid bar ordering and schema registration race conditions during setup.
*   Fixed player frames failing to render properly across config screens.
*   Fixed center stage zoom and positioning calculations based on render count in the editor.
*   Fixed expand button behavior, alliance API entity references, and moved ticking entity checks to server-side only.
*   Added missing localization entries for frame size settings, commands, widgets, and mana elements.
*   Removed `mixins.properties` to centralize configuration into a revamped `modules.properties` file.
*   Removed obsolete owner resolver config settings in `core-common.toml` for Iron's Spells summons (now handled directly via `modules.properties`).

Editor Template Version: **1** (No Changes)

---

## 2026-09-25 — Spells & Positions

### Parties Version 2.1.0 -> 2.2.0

Adds cast bar tracking for Iron's Spells and resolves a dedicated server crash.

- Added party cast bar support for Iron's Spells 'n Spellbooks.
- Fixed a dedicated server crash when loading the Mana module.
- Corrected default menu button position offsets.


Editor Layout Version: **1** _(No Changes)_

---

## 2026-09-23 — Colors, Bar Editor & Foundational Overhaul

### Parties Version 2.0.0 -> 2.1.0

Refactored internal libraries and removed other mod dependencies. Introduced a modular color picker and bar editor, and fixed several crashes and sided desyncs. Due to internal changes (like not needing two external addon/library mods to be bundled anymore), version 2.0.0 is archived. The Parties mod will now be self-contained.

*   Added a full color picker for text and custom bar styling, utilizing less bits in the layout export overall.
*   Made player head rendering and distance tracking update more responsively in party frames and the screen.
*   Fixed startup and attribute calculation crashes occurring during player initialization.
*   Fixed incorrect over-heal display values on party member health bars.
*   Optimized tracking arrow rendering and updated the arrow icon.
*   Disabled unused info stack element.
*   Added new party tracker configurations for arrow display & head/distance rendering types.
*   Added tooltip to player heads on screen map on hover.
*   Added a `updateJSONURL` entry to the `mods.toml` to notify of future updates and recommended versions.

### **Editor Layout Version 0 -> 1:**

Deprecated v0 layout serialization in favor of v1 traits, breaking v0 data formats. Starting with v1 (this version), layouts will automatically update to the latest layout version. (backwards compatibility support).  
Updated Text Color & Bar trait representations with a new editor, which affected the following:

*   Avatar
*   Experience
*   Health
*   Hunger
*   Armor
*   Toughness
*   Effects
*   Mana _(Iron's Spells)_
