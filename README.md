# Ryu Garage — Tuner Chip

Remap the ECU of each car with real trade-offs: what you gain on one side you pay on the other.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7871096)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex and the CFX Portal.

---

<p align="center">
  <img src="images/cover.jpg" alt="Tuner Chip" width="900">
</p>

## What it does

A tuning chip for the car's ECU. Newcomers use the basic mode, tuners open the advanced one. The settings are linked, so there is no free power: more pull costs something somewhere else. You decide the stages and how far each car can go, and the factory values are read from your own handling.meta files.

## Features

### Remap

- **Basic and advanced modes**: easy for newcomers, detailed for tuners
- **Stages and limits**: you decide how far a car can go
- **Trade-offs**: linked settings, there is no free power

### Data

- **Factory values** read automatically from your handling.meta files
- **Presets**: save and reuse your maps
- Saved **per plate**: database or temporary mode

### Staff

- **Admin panel and logs**, with Discord webhook
- **10 languages**: EN, PT-BR, ES, FR, DE, IT, RU, ZH, JA, KO

<p align="center">
  <img src="images/screens.jpg" alt="Tuner Chip screens" width="900">
</p>

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql)
- **OneSync** enabled on the server
- **GTA game build 1604 or newer** (`sv_enforceGameBuild`)
- Your framework, if any

## Frameworks

- vRP (Creative Network, Creative V5 and the other Creatives)
- VRPeX
- QBCore
- ESX
- Standalone

Step by step for every framework: **[INSTALL.md](INSTALL.md)**

## What is open

`config.lua`, the locales, the SQL file, every framework bridge and the whole UI ship
unencrypted and are yours to edit. Only the core logic is escrow protected.

## Support

Need help with the install? Open a ticket on our [Discord](https://discord.gg/WutjUKnpsa).
