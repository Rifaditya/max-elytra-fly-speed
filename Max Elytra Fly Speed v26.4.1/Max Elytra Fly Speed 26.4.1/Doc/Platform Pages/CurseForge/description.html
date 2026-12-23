<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&amp;_Client-success?style=for-the-badge" alt="Server &amp; Client">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1.2_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1.2 to 26.3">
</p>
<h2>Max Elytra Fly Speed</h2>
<blockquote><p><strong>"Tune Elytra drag, maximum flight speed ceiling, and firework rocket boost curves via GameRules."</strong></p></blockquote>
<p>Vanilla Minecraft enforces fixed Elytra aerodynamic drag and clamps firework rocket speed regardless of how many rockets are fired.</p>
<p><strong>Max Elytra Fly Speed</strong> exposes three GameRules (<code>max_elytra_fly_speed</code>, <code>elytra_initial_boost_speed</code>, and <code>elytra_high_speed_acceleration</code>) backed by two Mixins (<code>LivingEntityMixin</code> and <code>FireworkRocketEntityMixin</code>) so worlds and servers can customize flight ceilings cleanly.</p>
<p>Part of the <strong>Instant Gratification Collection</strong> — mods that respect the player's time.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Dependencies:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR per Minecraft version</strong> (published on <code>26.1.2</code>, <code>26.2</code>, and <code>26.3</code>; legacy ports are maintained in source). Download the build matching your Minecraft installation. - <strong>Required Dependencies:</strong> Requires <strong><a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api">Fabric API</a></strong> and <strong><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a></strong> (<code>&gt;=1.8.38</code> on <code>26.2</code>, <code>&gt;=1.9.0</code> on <code>26.3</code>, <code>&gt;=1.11.2</code> on <code>26.1.2</code> source). - <strong>Install on Server &amp; Client:</strong> Install on both server and clients so server GameRules and client prediction/drag physics stay consistent.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Configurable Flight Speed Ceiling &amp; Drag</h3>
<ul>
  <li><strong>Proportional Drag Scaling (<code>ElytraDragHelper</code>):</strong> At the default <code>max_elytra_fly_speed = 50</code> blocks/sec, drag behavior stays close to vanilla. Raising the limit relaxes drag proportionally while <code>LivingEntity#travelFallFlying</code> enforces the hard ceiling before <code>move()</code>.</li>
  <li><strong>GameRule Ceiling:</strong> <code>max_elytra_fly_speed</code> accepts any integer <code>&gt;= 1</code> in <code>/gamerule</code> (<code>1–500</code> in the optional YACL slider GUI).</li>
</ul>
<h3>Two-Phase Rocket Boost (<code>RocketBoostHelper</code>)</h3>
<p>Each firework tick (<code>FireworkRocketEntity#tick</code>), rocket thrust is calculated across two velocity zones:</p>
<ol>
  <li><strong>Initial Launch Zone (<code>&lt; elytra_initial_boost_speed</code>, default <code>30</code> BPS):</strong> Applies <code>50%</code> launch convergence toward the initial boost threshold.</li>
  <li><strong>High-Speed Zone (<code>&gt;= elytra_initial_boost_speed</code>):</strong> Applies <code>max(0.05, elytra_high_speed_acceleration / 100.0)</code> per firework tick (<code>15</code> = <code>15%</code> default) pulling velocity smoothly toward <code>max_elytra_fly_speed</code>.</li>
</ol>
<h3>Optional Client Configuration Screen</h3>
<p>Install <strong><a href="https://www.curseforge.com/minecraft/mc-mods/modmenu">ModMenu</a></strong> and <strong><a href="https://www.curseforge.com/minecraft/mc-mods/yacl">YetAnotherConfigLib (YACL v3)</a></strong> for in-game sliders (<code>max_elytra_fly_speed</code> <code>1–500</code>, <code>elytra_initial_boost_speed</code> <code>1–300</code>, <code>elytra_high_speed_acceleration</code> <code>1–1000</code>) synced to active singleplayer GameRules <em>(sliders apply directly to world GameRules without writing a separate JSON config file)</em>.</p>
<hr>
<h2>Native GameRules (<code>max-elytra-fly-speed</code>)</h2>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Type</th>
      <th>Default</th>
      <th>GameRule Bounds (YACL Slider)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>max-elytra-fly-speed:max_elytra_fly_speed</code></td>
      <td><code>Integer</code></td>
      <td><code>50</code></td>
      <td><code>&gt;= 1</code> (<code>1–500</code> YACL)</td>
      <td>Maximum Elytra flight speed ceiling in Blocks/Second.</td>
    </tr>
    <tr>
      <td><code>max-elytra-fly-speed:elytra_initial_boost_speed</code></td>
      <td><code>Integer</code></td>
      <td><code>30</code></td>
      <td><code>&gt;= 1</code> (<code>1–300</code> YACL)</td>
      <td>Speed threshold (BPS) for initial launch convergence.</td>
    </tr>
    <tr>
      <td><code>max-elytra-fly-speed:elytra_high_speed_acceleration</code></td>
      <td><code>Integer</code></td>
      <td><code>15</code></td>
      <td><code>1–1000</code></td>
      <td>High-speed acceleration percentage applied per firework tick above threshold (<code>15</code> = <code>15%</code>).</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Technical Mixin Summary</h2>
<table>
  <thead>
    <tr>
      <th>Mixin Class</th>
      <th>Target Hook</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>LivingEntityMixin</code></td>
      <td><code>LivingEntity#updateFallFlyingMovement</code></td>
      <td>Redirects drag scaling through <code>ElytraDragHelper</code>.</td>
    </tr>
    <tr>
      <td><code>LivingEntityMixin</code></td>
      <td><code>LivingEntity#travelFallFlying</code></td>
      <td>Hard-clamps velocity to <code>max_elytra_fly_speed</code> before <code>move()</code>.</td>
    </tr>
    <tr>
      <td><code>FireworkRocketEntityMixin</code></td>
      <td><code>FireworkRocketEntity#tick</code></td>
      <td>Applies two-phase velocity calculation in <code>RocketBoostHelper</code>.</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Instant Gratification Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/ig-max-elytra-fly-speed/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Instant Gratification Collection</em><br><em>Last updated: December 9, 2026</em><br><em>Description last updated: December 9, 2026</em></p>