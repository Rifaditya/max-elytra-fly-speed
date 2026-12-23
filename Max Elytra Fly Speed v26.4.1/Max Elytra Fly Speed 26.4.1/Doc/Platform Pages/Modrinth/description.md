<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&_Client-success?style=for-the-badge" alt="Server & Client">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1.2_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1.2 to 26.3">
</p>

# Max Elytra Fly Speed

> **"Tune Elytra drag, maximum flight speed ceiling, and firework rocket boost curves via GameRules."**

Vanilla Minecraft enforces fixed Elytra aerodynamic drag and clamps firework rocket speed regardless of how many rockets are fired.

**Max Elytra Fly Speed** exposes three GameRules (`max_elytra_fly_speed`, `elytra_initial_boost_speed`, and `elytra_high_speed_acceleration`) backed by two Mixins (`LivingEntityMixin` and `FireworkRocketEntityMixin`) so worlds and servers can customize flight ceilings cleanly.

Part of the **Instant Gratification Collection** — mods that respect the player's time.

> [!NOTE]
> **1 Jar 1 Version Policy & Dependencies:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR per Minecraft version** (published on `26.1.2`, `26.2`, and `26.3`; legacy ports are maintained in source). Download the build matching your Minecraft installation.
> - **Required Dependencies:** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)** and **[Dasik Library](https://modrinth.com/mod/dasik-library)** (`>=1.8.38` on `26.2`, `>=1.9.0` on `26.3`, `>=1.11.2` on `26.1.2` source).
> - **Install on Server & Client:** Install on both server and clients so server GameRules and client prediction/drag physics stay consistent.

---

## Features

### Configurable Flight Speed Ceiling & Drag
- **Proportional Drag Scaling (`ElytraDragHelper`):** At the default `max_elytra_fly_speed = 50` blocks/sec, drag behavior stays close to vanilla. Raising the limit relaxes drag proportionally while `LivingEntity#travelFallFlying` enforces the hard ceiling before `move()`.
- **GameRule Ceiling:** `max_elytra_fly_speed` accepts any integer `>= 1` in `/gamerule` (`1–500` in the optional YACL slider GUI).

### Two-Phase Rocket Boost (`RocketBoostHelper`)
Each firework tick (`FireworkRocketEntity#tick`), rocket thrust is calculated across two velocity zones:
1. **Initial Launch Zone (`< elytra_initial_boost_speed`, default `30` BPS):** Applies `50%` launch convergence toward the initial boost threshold.
2. **High-Speed Zone (`>= elytra_initial_boost_speed`):** Applies `max(0.05, elytra_high_speed_acceleration / 100.0)` per firework tick (`15` = `15%` default) pulling velocity smoothly toward `max_elytra_fly_speed`.

### Optional Client Configuration Screen
Install **[ModMenu](https://modrinth.com/mod/modmenu)** and **[YetAnotherConfigLib (YACL v3)](https://modrinth.com/mod/yacl)** for in-game sliders (`max_elytra_fly_speed` `1–500`, `elytra_initial_boost_speed` `1–300`, `elytra_high_speed_acceleration` `1–1000`) synced to active singleplayer GameRules *(sliders apply directly to world GameRules without writing a separate JSON config file)*.

---

## Native GameRules (`max-elytra-fly-speed`)

| GameRule Key | Type | Default | GameRule Bounds (YACL Slider) | Description |
| :--- | :---: | :---: | :--- | :--- |
| `max-elytra-fly-speed:max_elytra_fly_speed` | `Integer` | `50` | `>= 1` (`1–500` YACL) | Maximum Elytra flight speed ceiling in Blocks/Second. |
| `max-elytra-fly-speed:elytra_initial_boost_speed` | `Integer` | `30` | `>= 1` (`1–300` YACL) | Speed threshold (BPS) for initial launch convergence. |
| `max-elytra-fly-speed:elytra_high_speed_acceleration` | `Integer` | `15` | `1–1000` | High-speed acceleration percentage applied per firework tick above threshold (`15` = `15%`). |

---

## Technical Mixin Summary

| Mixin Class | Target Hook | Role |
| :--- | :--- | :--- |
| `LivingEntityMixin` | `LivingEntity#updateFallFlyingMovement` | Redirects drag scaling through `ElytraDragHelper`. |
| `LivingEntityMixin` | `LivingEntity#travelFallFlying` | Hard-clamps velocity to `max_elytra_fly_speed` before `move()`. |
| `FireworkRocketEntityMixin` | `FireworkRocketEntity#tick` | Applies two-phase velocity calculation in `RocketBoostHelper`. |

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Property | Value |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Instant Gratification Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/ig-max-elytra-fly-speed/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Instant Gratification Collection</em><br>
  <em>Last updated: December 9, 2026</em><br>
  <em>Description last updated: December 9, 2026</em>
</p>
