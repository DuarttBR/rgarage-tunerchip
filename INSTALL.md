# rgarage_tunerchip — Installation

Tuner chip system (per-plate performance/handling chip).
Works on **vRP / vRPeX / Creative (network & v5)**, **ESX**, **QBCore** and **standalone**.

---

## 1. Dependencies

- `ox_lib`
- `oxmysql`
- your framework (`vrp` / `es_extended` / `qb-core`) — none for standalone

Start them **before** `rgarage_tunerchip` in `server.cfg`.

The server also needs **OneSync** enabled and **GTA game build 1604 or newer**:

```cfg
set sv_enforceGameBuild 1604
```

A newer build than this one is fine: keep yours.

## 2. Persistence mode — `config.lua`

```lua
Config.SaveMode = "database"   -- "database" (default, persists) | "statebag" (temporary)
```

- **database**: nothing to import. Every table is created (and upgraded) on start.
  `rgarage_tunerchip.sql` is only there if you prefer to create them by hand.
- **statebag**: nothing to import, the chip config is lost when the vehicle despawns.

## 3. Add to server.cfg

```cfg
ensure ox_lib
ensure oxmysql        # only if SaveMode = "database"
ensure rgarage_tunerchip
```

## 4. Choose your framework — `config.lua`

```lua
Config.Framework = "qb"   -- "vrp" | "vrpex" | "esx" | "qb" | "creative_network" | "creative_v5" | "standalone"
```

| Value | Use for |
|---|---|
| `"vrp"` | classic vRP |
| `"vrpex"` | VRPeX |
| `"creative_network"` | Creative Network |
| `"creative_v5"` | Creative V5 |
| `"esx"` | ESX / es_extended |
| `"qb"` | QBCore |
| `"standalone"` | no framework (no permission check) |

### vRP / vRPeX / Creative only — `fxmanifest.lua`

The resource ships ready for ESX / QB / standalone, so the vRP lines are **commented out**.
If you use vRP, vRPeX or Creative, **uncomment both**:

```lua
shared_scripts {
    '@vrp/lib/utils.lua',   -- uncomment this line
    '@ox_lib/init.lua',
    'config.lua',
    'locales.lua'
}

dependencies {
    'ox_lib',
    'oxmysql',
    'vrp'                   -- and this one
}
```

On ESX / QB / standalone there is no `vrp` resource, so leaving those lines active makes the
resource fail to start.

## 5. Language — `config.lua`

```lua
Config.Language = "en"   -- "en" | "pt_br" | "es" | "fr" | "de" | "it" | "ru" | "zh" | "ja" | "ko"
```

Every string lives in `locales.lua` (not encrypted — edit it freely). A key missing from your
language automatically falls back to English, so a partial translation never shows raw keys.

## 6. Commands & permissions — `config.lua`

```lua
Config.Commands = {
    enabled = true,
    name    = "tunerchip",   -- /tunerchip (player panel)
    groups  = {}             -- {} = anyone | restrict by group/job below
}

Config.AdminCommands = {
    panel  = "tunerchipadm", -- /tunerchipadm (database panel: saved remaps + captured stock)
    groups = {}              -- STRICT: {} = only the server console or ACE "admin"
}
```

- **vRP / Creative**: key = group/permission name (exact case from `Groups.lua`).
- **ESX**: key matches the permission group (`getGroup()`) **or** the job name.
- **QBCore**: key matches the **job** name or the **gang** name.

## 7. Notify — `config.lua`

```lua
Config.Notify = {
    enabled = true,
    type    = "ox_lib",   -- "ox_lib" | "ryu" | "custom"
    CustomFunction = nil, -- function(type, message, duration) for any other notify script
}
```

## 8. Creating the item (step by step)

Using the item opens the tuner chip system. The item name is your choice — this
guide uses `tunerchip`. You never touch `client.lua` / `server.lua`.

### A) ox_inventory (works on QB and ESX)

Open `ox_inventory/data/items.lua` and paste:

```lua
['tunerchip'] = {
    label = 'Tuner Chip',
    weight = 500,
    stack = true,
    close = true,
    description = 'Open the tuner chip system in your vehicle',
    server = { export = 'rgarage_tunerchip.useTunerchipItem' }
},
```

Done — using the item opens the system. **Nothing else to do.**

### B) QBCore with qb-inventory (no ox_inventory)

1. Open `qb-core/shared/items.lua` and add:

```lua
tunerchip = { name = 'tunerchip', label = 'Tuner Chip', weight = 500, type = 'item', image = 'tunerchip.png', unique = false, useable = true, shouldClose = true, description = 'Tuner chip' },
```

2. In **any of your own server files**, add:

```lua
local QBCore = exports['qb-core']:GetCoreObject()
QBCore.Functions.CreateUseableItem('tunerchip', function(src)
    TriggerClientEvent('rgarage_tunerchip:openSystem', src)
end)
```

### C) ESX without ox_inventory

1. Add `tunerchip` to your ESX items (DB `items` table).
2. In **any of your own server files**, add:

```lua
ESX = exports['es_extended']:getSharedObject()
ESX.RegisterUsableItem('tunerchip', function(src)
    TriggerClientEvent('rgarage_tunerchip:openSystem', src)
end)
```

### D) vRP / vRPeX

1. Add `tunerchip` to your itemlist.
2. Where your itemlist handles "use item", trigger:

```lua
TriggerClientEvent('rgarage_tunerchip:openSystem', source)
```

---

## 9. Stock handling — nothing to do

The chip's limits are a percentage of each car's **original** handling (the **stock**). Since
3.5.0 there is no setup for it:

- the stock is captured in game, the first time someone opens the chip in a clean car;
- on every start the chip reads your vehicles' `handling.meta` files, and when you edit one,
  the stock and every saved remap/preset of that car are rescaled automatically (a +20% remap
  stays +20% on top of the edited car).

Read **[STOCK.md](STOCK.md)** for how it works, the `Config.Stock` settings, and the few cases
where you may want to delete a stock row. The old `tools/` extractor is legacy: do not import
stock from it.

---

## 10. Basic / Advanced panel — `config.lua`

```lua
Config.PanelMode = {
    Default       = "basic",   -- "basic" | "advanced": what a player sees the first time
    AllowAdvanced = true,      -- false = basic only, the toggle is hidden
}
```

- **Basic**: six plain-language controls (Focus, Gearbox, Suspension, Tyres, Balance, Brakes)
  in steps from -3 to +3, where 0 is the car as it left the factory, plus the Stages. The dyno
  shows only the curve and the four numbers.
- **Advanced**: every slider and the full dyno, as before.

Both modes move the same values inside the same limits (`Config.FieldModificationLimits`), so
a player cannot get more out of a car in one mode than in the other. The player switches with
the BASIC / ADVANCED toggle on the panel and the choice is remembered. Without a
`Config.PanelMode` block (older config) the panel opens in Advanced, as before.

---

## Quick start per framework

**vRP / Creative**: set `Config.Framework`, uncomment `@vrp/lib/utils.lua` + `'vrp'`, `ensure`.
**ESX**: `Config.Framework = "esx"`, leave the vRP lines commented, `ensure`.
**QBCore**: `Config.Framework = "qb"`, leave the vRP lines commented, `ensure`.
**Standalone**: nothing to change, `ensure`.

Tables and stock take care of themselves (step 9).
