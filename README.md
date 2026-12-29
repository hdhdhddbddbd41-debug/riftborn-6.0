# Riftborn 1.3.0 — Bound Rift Focus Update

## Minecraft compatibility
- **Server target:** Paper 1.21.11 and newer Paper releases, including the current 26.4 line.
- **Compile/runtime baseline:** Java 21 bytecode, built against Paper API 1.21.11. Paper 26.1+ servers themselves require Java 25 to run; the plugin bytecode remains Java 21 compatible.
- This is a Paper plugin, not a universal Bukkit/Spigot/Fabric/Forge mod. Other server implementations are not guaranteed.
- The project deliberately compiles against the oldest requested API to avoid linking against methods introduced only in newer releases. Newer server releases are expected to preserve these API calls, but each new major server release still needs a live compatibility test.

## Current player flow
- Each player receives an owner-tagged **Riftbound** focus item.
- The focus is restored on join/respawn and is protected from dropping, inventory movement, and death drops.
- Rift abilities only activate while the player's own focus is held in the main hand or off hand.
- The default ability actions remain the Minecraft Off Hand action; crouching selects the second ability.
- Any airborne critical melee hit while holding the focus can trigger the ultimate; crouching is not required. Critical hit damage is multiplied by `ultimate-critical-multiplier`.
- Every weapon has two distinct activations: right-click for Ability I, sneak + right-click for Ability II.
- Mythics have two independent abilities: `/rift mythic 1` and `/rift mythic 2`, each with its own cooldown and available as soon as the Mythic is granted.
- `/riftbind` can bind supported Minecraft actions to commands. Paper cannot listen for arbitrary new keyboard keys without a companion client mod.

## Rift Tear capture
- A tear is a real capture zone with a four-block capture radius.
- One player standing in the zone builds capture progress.
- Multiple players contest it and pause progress; leaving resets progress.
- Players nearby see capture status and a boss-bar progress display.
- Successful capture awards a shard and the shared reroller/upgrader reward drop.
- The server broadcast includes world and X/Y/Z coordinates.

## Build
This is a Maven Paper plugin project. Run `mvn -B package` with JDK 21 or newer. The included GitHub Actions workflow builds against the Paper 1.21.11 API. Upload the generated JAR to the server's `plugins` folder, not the source ZIP.

## Resource pack and visuals
- `Riftborn-Resource-Pack.zip` declares resource-pack format compatibility from 1.21.11 (format 75) through 26.4 (format 104).
- It contains custom 2D weapon/focus artwork and 1.21.4+ item-model definitions referenced by the plugin's `ItemMeta#setItemModel` calls.
- The pack is not a fully animated 3D weapon pack. The format range handles version metadata, but a future Minecraft release can still change assets or model behavior and require an update.
- To host it, put the ZIP at a direct public HTTPS URL and set `resource-pack` in `server.properties`. Calculate `resource-pack-sha1` from the exact ZIP you upload.

## Updated controls
- Rift Focus: right-click = Ability I; sneak + right-click or sneak + swap-hands = Ability II.
- Ultimate: `/rift ult` or land an airborne critical hit while holding the Rift Focus.
- Mythic: `/rift mythic 1` and `/rift mythic 2`.
- Weapons: right-click = Ability I; sneak + right-click = Ability II.
