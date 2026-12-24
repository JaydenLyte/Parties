<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/main_logo.png" alt="Project Banner" />
</p>

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/parties"><img src="https://img.shields.io/curseforge/dt/358243?logo=curseforge&logoColor=white&color=f16436" alt="Downloads" /></a>
  <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FJaydenLyte%2FParties%2Fmain%2Fimg%2Fbadges%2Fforge.json" alt="Forge 1.20.1" />
  <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FJaydenLyte%2FParties%2Fmain%2Fimg%2Fbadges%2Fneoforge.json" alt="NeoForge 1.21.1" />
  <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FJaydenLyte%2FParties%2Fmain%2Fimg%2Fbadges%2Ffabric.json" alt="Fabric 1.20.1, 1.21.1" />
  <img src="https://img.shields.io/badge/Required-Client_%26_Server-blue?style=flat" alt="Required on client and server" />
  <a href="https://github.com/JaydenLyte/Parties/issues"><img src="https://img.shields.io/badge/GitHub-Issues-238636?logo=github&logoColor=white" alt="GitHub Issues" /></a>
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-red" alt="License" />
</p>

<br>

Gather your party and conquer your world together! Parties puts your teammates on screen so you always know how they're doing, and adds the party features a group adventure needs. Make the frames look however you like, then share your design with friends or include it in a modpack.

- Move, resize and restyle the player and party frames, or hide what you don't use, including other overlays, too!
- Save a frame design as a file or a short code that anyone can import.
- Shared XP, no more hitting your friends by accident, and markers that show where everyone is.
- Works with several mods in various ways so check out the mod support section for more information!

---

![Features](https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/title_features.png)

<div class="spoiler">

<p align="center"><img src="https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/features.png" alt="In-Game Tutorial, HUD Editor, Overlay Manager, Template Creator, Modded Elements, Player Tracking, XP Sharing, Friendly Fire Protection, Special Spell Tagging" /></p>

</div>

---

![Roadmap & Support](https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/title_support.png)

<div class="spoiler">

<p align="center"><img src="https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/mod-support.png" alt="AppleSkin (Implemented), Ars Nouveau (Implemented), Iron's Spells (Implemented), Epic Fight (In Progress), FTB Teams (In Progress), Xaero's Minimap (In Progress), Cold Sweat (Planned), Game Stages (Planned), Homeostatic (Planned), JEED (Planned), Open PAC (Planned), Thirst Was Taken (Planned), Tough as Nails (Planned), Voice Chat (Planned), Yet Another Thirst (Planned)" /></p>

</div>

---

![Commands](https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/title_setup.png)

<div class="spoiler">

<p align="center"><img src="https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/commands.png" alt="/parties invite 'player', /parties accept, /parties decline, /parties disband, /parties kick 'player', /parties leave, /parties promote 'player', /parties friendlyfire, /parties help, /parties tutorial 'type', /pclient reload, /pclient import 'frame' 'template_code'" /></p>

</div>

---

![Configuration](https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/title_config.png)

<div class="spoiler">

<p align="center"><img src="https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/config.png" alt="core-common.toml, dynamics-common.toml, ui-client.toml, /dimensions/active.json & known_cache.json, /templates/, active_layouts.json, modules.properties" /></p>

</div>

---

![FAQ](https://cdn.jsdelivr.net/gh/JaydenLyte/Parties@main/img/title_faq.png)

<h3>Getting Started</h3>

<div class="spoiler">
  <h4>Can I use this mod in a modpack or playthrough?</h4>
  <blockquote>
    <p>Of course! Feel free to include this mod in any public or private modpack, server, video or stream.</p>
  </blockquote>
  <h4>Does the mod need to be on both the server and the client?</h4>
  <blockquote>
    <p>Yes. Parties needs to be on the server and on every player's game with the same version. If one side is missing it you'll get a message telling you which one when you try to join. In singleplayer only your own game needs it.</p>
  </blockquote>
  <h4>Is there a Fabric version or others?</h4>
  <blockquote>
    <p>Yes! Parties is on Forge and Fabric for 1.20.1 and on NeoForge for 1.21.1, with more coming soon. Some mod support is only on certain loaders, so check the Mod Support section to see which.</p>
  </blockquote>
  <h4>Can you backport to older Minecraft versions?</h4>
  <blockquote>
    <p>No backports below 1.20.1 for now. The focus is on keeping up with newer Minecraft versions first.</p>
  </blockquote>
</div>

<h3>Parties</h3>

<div class="spoiler">
  <h4>How do I start a party?</h4>
  <blockquote>
    <p>Run <code>/parties invite 'player'</code> to invite someone. <code>/party</code> and <code>/p</code> work too. They have 60 seconds to accept with <code>/parties accept</code> or by clicking the message in chat. A party holds up to 5 players by default and admins can change that with <code>maxPartySize</code> in <code>dynamics-common.toml</code>. The Commands section lists everything else you can do.</p>
  </blockquote>
  <h4>What happens if the party leader goes offline?</h4>
  <blockquote>
    <p>After one real hour the leader role goes to a member who is online, or to the next member who logs in. Admins can change the wait with <code>leaderTransferCooldown</code> in <code>dynamics-common.toml</code>. Set it to -1 to never pass it on, 0 to pass it on right away, or 1 to 24 to wait that many hours. The leader can also hand it over any time with <code>/parties promote 'player'</code>.</p>
  </blockquote>
  <h4>Can I use FTB Teams instead of Parties' own parties?</h4>
  <blockquote>
    <p>Yes! When FTB Teams is installed its parties are used for the party frames, friendly fire and XP sharing. Parties' own party commands are turned off but <code>/parties friendlyfire</code> still works. To use Parties' own parties instead, set <code>compat.ftbteams.teams=false</code> in <code>modules.properties</code> and restart the server.</p>
    <p>Players on the same vanilla scoreboard team also count as allies. Admins can turn this off with <code>enableVanillaProvider</code> in <code>core-common.toml</code>.</p>
  </blockquote>
  <h4>How does XP sharing work?</h4>
  <blockquote>
    <p>When a party member picks up XP it gets split evenly between them and every party member nearby. Leftover points take turns going to each member so nobody gets ahead over time.</p>
    <p>By default, "nearby" means within 64 blocks. Admins can change this with <code>xpShareRange</code> in <code>dynamics-common.toml</code>. <code>GLOBAL</code> shares with everyone online. <code>WORLD</code> shares within the same dimension. <code>TRACKED_AREA</code> shares within render distance. <code>VICINITY</code> uses the <code>vicinityRange</code> set in <code>core-common.toml</code>. XP sharing can be turned off completely in <code>modules.properties</code>.</p>
  </blockquote>
  <h4>What does friendly fire protection cover?</h4>
  <blockquote>
    <p>When friendly fire is off your party members can't hurt each other in lots of ways besides regular hits. Vanilla scoreboard teammates and FTB Teams allies count too, with more mods supported, all detailed in the Mod Support section.</p>
    <ul>
      <li>Melee attacks and sweeping edge hits.</li>
      <li>Arrows, tridents, fireballs and other projectiles.</li>
      <li>Tamed pets like wolves and cats won't attack allies and allies can't hurt your pets.</li>
      <li>Mounts and leashed mobs are protected along with their rider or owner.</li>
      <li>Evoker Fangs, Vexes and similar magic.</li>
      <li>Lightning from a Channeling trident.</li>
      <li>Explosions and other indirect damage like TNT or Respawn Anchors.</li>
      <li>Bad effects from splash potions, lingering clouds and other sources. Good effects still work on allies.</li>
      <li>Iron's Spells attack spells can't hit or lock onto allies and summons count as their caster. Support spells can still target teammates.</li>
      <li>Ars Nouveau familiars count as their owner.</li>
    </ul>
    <p>Admins can turn friendly fire on or off in <code>dynamics-common.toml</code>, party leaders can change friendly fire protection for the party, and each of the special cases above can be turned off in <code>core-common.toml</code> and <code>modules.properties</code>.</p>
  </blockquote>
  <h4>How do I find my teammates?</h4>
  <blockquote>
    <p>Press F7 to turn on the party tracker. It marks each teammate in the world with their name and distance. When a teammate is off-screen a marker at the edge of your screen points the way. If they're in another dimension the party UI shows which one.</p>
  </blockquote>
  <h4>Why does my invisible teammate look see-through?</h4>
  <blockquote>
    <p>When you or a teammate is invisible Parties shows you as a faded ghost so your party can still see you. Other players still can't. The ghost also shows in your inventory's player preview and can be changed back by setting <code>ui.inventory_ghost=false</code> in <code>modules.properties</code>.</p>
  </blockquote>
</div>

<h3>HUD & Templates</h3>

<div class="spoiler">
  <h4>How do I customize or hide the UI?</h4>
  <blockquote>
    <p>Hold Left Alt to show your cursor and click the menu button. From there you can open one of two editors.</p>
    <ul>
      <li>The HUD Layout Editor lets you move and resize each frame and pick which template it uses. You can also move or hide vanilla and other mods' overlays here.</li>
      <li>The Template Editor lets you change how every part of a frame looks and save it as a template.</li>
    </ul>
    <p>Run <code>/parties help</code> for guided tutorials of both editors.</p>
  </blockquote>
  <h4>What are the default keybinds?</h4>
  <blockquote>
    <p>Left Alt shows your cursor and the menu button. Home opens the HUD Layout Editor right away and F7 turns the party tracker on or off. The Template Editor has no key by default. You can change all of them in Options → Controls under Parties.</p>
  </blockquote>
  <h4>Holding Left Alt doesn't do anything!</h4>
  <blockquote>
    <p>Another mod is probably using Left Alt too. This happens a lot in big modpacks. Go to Options → Controls and give "Show Cursor & Menu" under Parties a different key. Remember that a shortcut to the Hud Editor (instead of the left alt main menu) has a keybind as well, default Home.</p>
  </blockquote>
  <h4>How do I share a template with someone?</h4>
  <blockquote>
    <p>Templates are saved as files in <code>config/parties/templates</code> so you can just send the file. You can also copy a template as a short code. Whoever gets it runs <code>/pclient import 'frame' 'template_code'</code> to put it on one of their frames.</p>
  </blockquote>
  <h4>I changed a config file. Do I need to restart?</h4>
  <blockquote>
    <p>Not for your own HUD settings and layouts, at least. Run <code>/pclient reload</code> and they'll load right away.</p>
  </blockquote>
</div>

<h3>Help</h3>

<div class="spoiler">
  <h4>The mod is conflicting with another mod or causing a crash!</h4>
  <blockquote>
    <p>Please open an issue on the Issue Tracker and attach your crash log. You'll find it in the <code>crash-reports</code> folder or in <code>logs/latest.log</code>.</p>
    <p>Problems with other mods or how things look are usually quick to fix once there's a log and steps to make it happen again.</p>
  </blockquote>
  <h4>Can you add support for another mod?</h4>
  <blockquote>
    <p>Drop a suggestion on the Issue Tracker! Tell me which mod you have in mind and how you'd like them to work together and I'll see what I can do.</p>
  </blockquote>
</div>

Questions? Send me a message! I am reachable on CurseForge :)
