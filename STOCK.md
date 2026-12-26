# rgarage_tunerchip — Stock handling & database

This page explains what the chip keeps in your database, where the "stock" of each car comes
from, and what happens when you edit a car's `handling.meta`. Short version: **install, start,
done**. Nothing to import, nothing to reset by hand.

---

## 1. Tables are created for you

On start the resource creates (or upgrades) every table it needs:

| Table | What it holds |
|---|---|
| `rgarage_tunerchip_configs` | The remap saved on each plate |
| `rgarage_tunerchip_personal_presets` | Presets saved by players |
| `rgarage_tunerchip_stock` | The factory handling of each car model |
| `rgarage_tunerchip_files` | What each car's `handling.meta` held on the last start |

`rgarage_tunerchip.sql` is still shipped for people who like to create tables by hand, but you
do not need to run it.

## 2. What "stock" is and where it comes from

Every limit of the chip is a percentage of the car's **original** handling
(`Config.MODIFICATION_LIMIT` / `Config.FieldModificationLimits`). That original is the **stock**.

The stock is captured **in game**, the first time someone opens the chip in a clean car of that
model, and saved under the car's **spawn name** (the name you use to spawn it, unique per car).
Older versions used the display name, which several addon cars can share; rows saved under a
display name are moved to the spawn name automatically on start.

## 3. Editing a car's handling.meta

On every start the chip also reads the `handling.meta` and `vehicles.meta` of your vehicle
resources (the exact files the game loads, found through the `data_file` lines of each
`fxmanifest.lua`, globs included). It remembers what each file held. When a file changed since
the last start, for that car only:

- the saved **stock** is rescaled to the new values;
- every **remap** and **personal preset** of that car is rescaled the same way, so the player's
  tune keeps its percentage on top of the new car.

Example: your R34 had `fInitialDriveForce` **0.250** and a player saved a remap at **+20%**
(0.300). You change the file to **0.270** and restart. The stock becomes 0.270 and the remap
becomes 0.324: still +20%, now on top of the new car. No database reset.

Balance fields (drive, brake and traction bias) are the player's choice and stay as they are.
The server keeps clamping them inside the limits as usual.

You will see one line per edited car in the server console:

```
[Ryu Garage] Tunerchip - skyline: handling.meta changed (fInitialDriveForce 0.25 -> 0.27). Stock updated, 3 remap(s) and 1 preset(s) rescaled.
```

Restarting **only the vehicle pack** (`restart my_cars`) works too: the chip notices the pack
started again and runs the same check a few seconds later. Players already in the server drop
the old stock they had in memory for those cars.

## 4. Settings — `config.lua`

```lua
Config.Stock = {
    ReadHandlingFiles = true,   -- read the handling.meta files on start
    RescaleOnChange   = true,   -- rescale stock/remaps/presets of a car whose handling.meta changed
}
```

- `ReadHandlingFiles = false`: the files are not read at all. Stock is only taken in game, like
  before 3.5.0. If you edit a car's handling you must delete its stock row yourself (admin panel
  `/tunerchipadm`, Stock tab) so it is captured again.
- `RescaleOnChange = false`: changes are only logged, nothing in the database is touched.

## 5. Things worth knowing

- **Cars without their own handling.meta** (addons that reuse a vanilla handling) are not in
  any file the chip can read. Their stock is captured in game as always. If you change their
  handling some other way, delete their stock row in `/tunerchipadm`.
- **Another script that changes handling before the chip sees the car** (tuning, drift kits,
  handling editors) can make the in-game capture record modified values as "original". Open the
  chip for the first time in a clean car, or delete the stock row afterwards so it is taken again.
- **Starting fresh** is always safe: drop the four tables (or just delete the rows) and restart.
  They are created again, stock is captured again in game, and the files are registered again.
- **Linux servers** read the files the same way (`find`). If the Lua `io` library is disabled
  on your server, the chip prints a warning and simply keeps capturing stock in game.

## 6. The `tools/` folder (legacy)

`tools/stock_extractor.py` and the **Import stock** button in `/tunerchipadm` come from older
versions. They write the values exactly as they are in the `.meta` file, but the game converts
some fields when it loads them (top speed, steering lock, brake bias, damping...), and the chip
works with the converted values. **Do not import stock from the tool.** Since 3.5.0 the chip
reads the files itself and the in-game capture gives the correct values.

The **Export stock** button is still useful to back up what was captured in game.
