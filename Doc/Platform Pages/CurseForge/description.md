<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-9B59B6?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_%26_Client-success?style=for-the-badge" alt="Server &amp; Client">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <img src="https://img.shields.io/badge/License-GPLv3-green?style=for-the-badge" alt="License GPLv3">
  <img src="https://img.shields.io/badge/Minecraft-26.1.2_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft Versions">
</p>
<h2>🪽 Max Elytra Fly Speed</h2>
<blockquote><p><strong>"Lift the vanilla flight ceiling — tune Elytra speed and rocket boost to exactly how you want to fly."</strong></p></blockquote>
<hr>
<h2>📖 Introduction</h2>
<p>Vanilla Minecraft's Elytra flight engine caps your speed aggressively. No matter how many Firework Rockets you fire or how steep your dive angle, the engine clamps momentum and imposes fixed drag curves that prevent you from ever going truly fast. This is vanilla's intentional design — but it is a design I built a configurable override for.</p>
<p><strong>Max Elytra Fly Speed</strong> exposes three native GameRules that let you push the flight ceiling to wherever you want it. Set a higher maximum speed in Blocks/Second, tune the rocket launch threshold, and dial in the high-speed acceleration factor. The mod uses two targeted Mixins that replace the vanilla drag calculation and rocket boost vector with fully configurable equivalents — nothing else is touched.</p>
<blockquote><p><strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR per Minecraft version</strong> (e.g. MC 26.2, MC 26.3). Download the build that matches your exact Minecraft installation.</p></blockquote>
<blockquote><p><strong>Server + Client Installation Required:</strong> Install the mod on both the server and the client for multiplayer. GameRules are server-authoritative — the configured speed ceiling applies to all players on the server.</p></blockquote>
<p>Part of the <strong>Instant Gratification Collection</strong> — mods that respect the player's time.</p>
<hr>
<h2>✨ Features</h2>
<h3>🚀 Configurable Maximum Flight Speed</h3>
<p>The mod replaces the vanilla elytra drag multiplier with a dynamic calculation in <code>ElytraDragHelper</code>. At the default of 50 BPS the drag is identical to vanilla. Raise the limit and drag relaxes proportionally — allowing sustained higher-speed glide and diving momentum.</p>
<ul>
  <li>Set your personal speed ceiling anywhere from <strong>1 to 500 Blocks/Second</strong> via GameRule.</li>
  <li>Velocity is hard-clamped each tick to ensure the configured ceiling is never exceeded.</li>
</ul>
<h3>🎆 Configurable Rocket Boost Engine</h3>
<p>The mod redirects vanilla's firework <code>setDeltaMovement</code> call through <code>RocketBoostHelper</code>, which implements a two-phase boost model:</p>
<ol>
  <li><strong>Snappy Launch Phase</strong> — below the <code>elytra_initial_boost_speed</code> threshold, rocket ignition applies fast 50% convergence acceleration toward that threshold.</li>
  <li><strong>Proportional Convergence Phase</strong> — above the threshold, each rocket fires a proportional pull toward the max speed ceiling controlled by the <code>elytra_high_speed_acceleration</code> factor.</li>
</ol>
<p>This means chaining rockets provides meaningful acceleration all the way up to your configured ceiling, rather than plateauing at the vanilla rocket cap.</p>
<h3>🎛️ Optional In-Game Configuration GUI</h3>
<p>Install <strong>ModMenu</strong> + <strong>YACL (YetAnotherConfigLib v3)</strong> to access a client-side configuration screen. All three parameters are exposed as sliders with live-sync to the corresponding in-game GameRules when playing in singleplayer.</p>
<hr>
<h2>⚙️ Native GameRules &amp; Server Configuration</h2>
<p>All three GameRules are registered under the <code>max-elytra-fly-speed</code> namespace and appear in the in-game GameRule screen under their own category.</p>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Type</th>
      <th>Default</th>
      <th>Valid Range</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>max-elytra-fly-speed:max_elytra_fly_speed</code></td>
      <td><code>Integer</code></td>
      <td><code>50</code></td>
      <td><code>1 – 500</code></td>
      <td>Maximum Elytra flight speed ceiling in Blocks/Second.</td>
    </tr>
    <tr>
      <td><code>max-elytra-fly-speed:elytra_initial_boost_speed</code></td>
      <td><code>Integer</code></td>
      <td><code>30</code></td>
      <td><code>1 – 300</code></td>
      <td>Speed threshold (BPS) below which rocket ignition applies snappy launch acceleration.</td>
    </tr>
    <tr>
      <td><code>max-elytra-fly-speed:elytra_high_speed_acceleration</code></td>
      <td><code>Integer</code></td>
      <td><code>15</code></td>
      <td><code>1 – 1000</code></td>
      <td>High-speed convergence rate (permille, i.e. 15 = 15%) toward max speed per rocket above threshold.</td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Vanilla behaviour at defaults:</strong> At <code>max_elytra_fly_speed = 50</code> and <code>elytra_initial_boost_speed = 30</code> and <code>elytra_high_speed_acceleration = 15</code>, flight physics are near-identical to unmodded Minecraft. Increase values gradually to find your preferred feel.</p></blockquote>
<hr>
<h2>🏗️ How It Works (Technical)</h2>
<p>Two Mixins are injected into vanilla classes:</p>
<table>
  <thead>
    <tr>
      <th>Mixin</th>
      <th>Target</th>
      <th>What It Does</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>LivingEntityMixin</code></td>
      <td><code>LivingEntity#updateFallFlyingMovement</code></td>
      <td>Redirects the drag <code>Vec3.multiply()</code> call through <code>ElytraDragHelper</code>, which relaxes horizontal and vertical drag proportionally as the configured max speed rises above 50 BPS. Also injects before <code>move()</code> to hard-clamp velocity to the configured ceiling.</td>
    </tr>
    <tr>
      <td><code>FireworkRocketEntityMixin</code></td>
      <td><code>FireworkRocketEntity#tick</code></td>
      <td>Redirects <code>setDeltaMovement()</code> through <code>RocketBoostHelper</code> to implement two-phase snappy launch + proportional high-speed convergence.</td>
    </tr>
  </tbody>
</table>
<p>No packet manipulation. No command system. No damage modification. Strictly flight physics only.</p>
<hr>
<h2>📦 Installation &amp; Requirements</h2>
<h3>Required</h3>
<ul>
  <li><strong>Fabric Loader</strong> <code>>= 0.19.5</code></li>
  <li><strong>Fabric API</strong> (any version matching your MC anchor)</li>
  <li><strong><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a></strong> <code>>= 1.9.0</code></li>
  <li><strong>Java 25</strong></li>
</ul>
<h3>Optional</h3>
<ul>
  <li><strong><a href="https://modrinth.com/mod/modmenu">ModMenu</a></strong> — adds config screen entry</li>
  <li><strong><a href="https://modrinth.com/mod/yacl">YetAnotherConfigLib (YACL) v3</a></strong> — enables in-game configuration sliders</li>
</ul>
<h3>Supported Minecraft Versions</h3>
<p><code>1.20.1</code> · <code>1.21.1</code> · <code>1.21.11</code> · <code>26.1.2</code> · <code>26.2</code> · <code>26.3+</code></p>
<hr>
<h2>☕ Support &amp; Community</h2>
<p>I'm an independent solo developer building lightweight, vanilla-enhancing mods. If Max Elytra Fly Speed made your flights more satisfying, consider supporting my work:</p>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin"><img src="https://img.shields.io/badge/Ko--fi-Support_on_Ko--fi-F16061?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://sociabuzz.com/rifaditya"><img src="https://img.shields.io/badge/SocioBuzz-Support_Creator-00A651?style=for-the-badge" alt="Support on SocioBuzz"></a>
  <a href="https://saweria.co/rifaditya"><img src="https://img.shields.io/badge/Saweria-Support_Local-FFA500?style=for-the-badge" alt="Support on Saweria"></a>
</p>
<blockquote><p><strong>🇮🇩 Indonesian supporters:</strong> Local payment options (<strong>GoPay, OVO, Dana, QRIS, LinkAja</strong>) available via <strong>Saweria</strong> or <strong>SocioBuzz</strong>!</p></blockquote>
<ul>
  <li>💬 <strong>Discord:</strong> <a href="https://discord.gg/EV99bgAFqb">https://discord.gg/EV99bgAFqb</a></li>
</ul>
<hr>
<h2>📜 Metadata &amp; Permissions</h2>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Mod Name</strong></td>
      <td>Max Elytra Fly Speed</td>
    </tr>
    <tr>
      <td><strong>Namespace / Mod ID</strong></td>
      <td><code>max-elytra-fly-speed</code></td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td>GNU General Public License v3.0 (GPLv3)</td>
    </tr>
    <tr>
      <td><strong>Environment</strong></td>
      <td>Server &amp; Client</td>
    </tr>
    <tr>
      <td><strong>Source Code</strong></td>
      <td><a href="https://github.com/Rifaditya/max-elytra-fly-speed">GitHub Repository</a></td>
    </tr>
    <tr>
      <td><strong>Issue Tracker</strong></td>
      <td><a href="https://github.com/Rifaditya/max-elytra-fly-speed/issues">GitHub Issues</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>📦 Modpack Permissions &amp; Distribution:</strong> You are welcome to include this mod in any modpack on any platform. The mod file must be downloaded through official channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading or mirroring the JAR to third-party sites is strictly prohibited. <strong>⚖️ Fork Guidelines:</strong> This project is open-source under <strong>GNU GPLv3</strong>. You may fork it for genuine modifications or ports — provided your project stays open-source under GPLv3 with attribution. Straight 1:1 re-uploads or clone forks with no meaningful changes are forbidden.</p></blockquote>
<hr>
<div align="center">

<strong>Made with ❤️ for the Minecraft community</strong>

*Part of the Instant Gratification Collection*

</div>