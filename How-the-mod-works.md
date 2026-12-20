## Startup order

1. **`P2RCompatPlugin`** comes first, before Minecraft loads. It switches on the mixins and checks whether Cleanroom needs an update.
2. **`P2RCompat`** is the main class: `preInit` → `init` → `postInit` → `loadComplete`. Every feature is switched on here.
3. **`ClientSetup`** does the same for the client only: screens, sound, effects, keys.

To understand any feature, find the line that switches it on and open that class. The comment at the top says why it exists.

## Three ways to change something

| Way | When |
|---|---|
| **An event** (`@SubscribeEvent`) | Forge itself tells you that something happened: a player joined, a block was broken, a tick passed |
| **A mixin** | you have to change the code of Minecraft or another mod, and there is no event for it |
| **Resources** | a text, a texture, a model: no code |

Start with an event. Use a mixin only if nothing else works: it breaks when the other mod is updated.

## Client and server

The client draws the game, the server decides what happens in it. In a single-player world both run at once.

- `world.isRemote` is `true` on the client. Only the server changes blocks, items and health.
- The `net.minecraft.client…` classes don't exist on the server. If common code touches them, the server won't start.
- Packets carry data between them: `JetpackNet`, `BlastFxNet`, `MissileNet`. The server always checks what the client sent.
- Packets arrive on another thread. Hand work with the world over to the main one: `addScheduledTask(() -> …)`.

## Performance

The server has 50 ms for one tick, for the whole world and all the mods together.

- Anything that runs every tick or for every block must be cheap. Remember an answer that doesn't change (example: `TORCHES` in `Combustion`).
- Split large work over ticks with a time limit (example: `AutoSaveSpread`).
- Anything kept in `static` that belongs to a world must be cleared when the world closes (example: `unload` in `Threats`).
