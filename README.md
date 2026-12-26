<h1 align="center">ASMP Powers Plugin</h1>
<p align="center">
  <img src="assets/banner.svg" alt="ASMP Powers Plugin banner: permission-gated powers, mounts, spells, and armor rules for Artist SMP" width="100%">
</p>
<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-plugin-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Minecraft 1.19" src="https://img.shields.io/badge/Minecraft-1.19-62B47A?style=for-the-badge&logo=minecraft&logoColor=white">
  <img alt="ProtocolLib and GSit" src="https://img.shields.io/badge/dependencies-ProtocolLib%20%2B%20GSit-4C1D95?style=for-the-badge">
  <a href="LICENSE"><img alt="LGPL-2.1 license" src="https://img.shields.io/badge/license-LGPL--2.1-blue?style=for-the-badge"></a>
</p>

A Bukkit plugin for Artist SMP that adds permission-gated player powers, mounts, spells, armor handling, and a small axolotl command. `plugin.yml` targets API 1.19 and depends on ProtocolLib and GSit.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: permission node to game event to plugin action, with cooldowns and configuration enforced through ProtocolLib and GSit." width="100%">
</p>

## ✨ Features

- **Player powers** — permission nodes under `powers.*` apply effects such as night vision, jump boosts, slow falling, invisibility, levitation, speed, and damage resistance.
- **Spells** — handlers under `magic.*` include Aithne's Arrival, Swiftness Grace, Lucky Shroud, and Traveller's Blessing; several use amethyst costs and per-player cooldown maps.
- **Ride permissions** — `allow.ride` plus `allow.ride.spider`, `allow.ride.cave_spider`, and `allow.ride.axolotl` mount the matching entity; ProtocolLib handles vehicle steering input.
- **GSit checks** — `powers.sit` and `powers.sittable` gate player-to-player sitting.
- **Armor guard** — `plugin/src/config.yml` lists blocks that should not equip armor when interacted with; the ArmorListener package handles the event.
- **Axolotl command** — `/axolotl [amount]` (alias `/axo`) spawns the requested number of axolotls at nearby water. The default amount is 1; the scan looks within roughly 10 blocks of the player.

## 🕹️ Command

| Command | Permission | What it does |
| --- | --- | --- |
| `/axolotl [amount]` / `/axo` | none in the command handler | Spawns `amount` axolotls at a water block near the player; reports an invalid number or missing water. |

## 🔧 Setup

This repository has no Maven or Gradle build file; it includes `powers.iml` for IntelliJ IDEA. Build the sources against a Bukkit/Spigot 1.19 API with ProtocolLib and GSit available, then place the resulting jar in the server's `plugins/` directory. Install ProtocolLib and GSit on the server because `plugin.yml` declares them as dependencies.

- [plugin.yml](plugin/src/plugin.yml) — API version, command, and dependencies.
- [config.yml](plugin/src/config.yml) — blocked armor-equip block list.
- [LICENSE](LICENSE) — LGPL-2.1.

## 🔗 Repository

- [Lebyy/asmp-powers-plugin](https://github.com/Lebyy/asmp-powers-plugin)
