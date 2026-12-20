A mixin changes someone else's code while the game starts: Minecraft's, Forge's or another mod's.

## Example

Future MC sent a packet before the client had a player, and the player was thrown off the server. The mixin skips this packet for the first two seconds:

```java
@Mixin(targets = "thedarkcolour.futuremc.network.NetworkHandler", remap = false)
public abstract class FuturePrevGameModeMixin {
    @Inject(method = "sendSetPrevGameMode", at = @At("HEAD"), cancellable = true)
    private void p2rcompat$notWhileJoining(EntityPlayerMP player, GameType type, CallbackInfo ci) {
        if (player.ticksExisted < 40) {
            ci.cancel();
        }
    }
}
```

- `targets` is the class we change.
- `method` and `at` are the method and the place in it. `HEAD` is the start, `RETURN` the exit.
- `ci.cancel()` skips the rest of the method.
- `remap = false` is in every mixin: our `build.py` replaces the names, not Mixin.
- Write Minecraft's methods and fields in `method`, `target`, `@Shadow` and `@Accessor` by their usual names. If a class has several methods with one name, add the parameters: `getDrops(Lnet/minecraft/…;)V`. The build tells you which ones exist.
- The method's name starts with `p2rcompat$`, so that it doesn't clash with others.

## Where to register it

A mixin that isn't listed in the file doesn't work.

| What you change | Folder | File |
|---|---|---|
| another mod | `mixin/` | `resources/mixins.2p2rcompat.json` |
| Minecraft or Forge classes that load before the mods | `mixin/early/` | `resources/mixins.2p2rcompat.early.json` |

The lists inside the file: `mixins` is everywhere, `client` only the client, `server` only a dedicated server. A mixin into a client class must be in `client`, or the server crashes.

## Which kind to choose

| Annotation | What it does |
|---|---|
| `@Inject` | adds your code at the start, at the end or next to a call. The safest |
| `@ModifyConstant`, `@ModifyArg` | changes one number or argument |
| `@Redirect` | replaces one call. Two mods can't replace the same one |
| `@Accessor`, `@Invoker` | gives access to a private field or method |

We don't use `@Overwrite`: it silently breaks other mods' changes.

## If it didn't work

Search for the mixin's name in `logs/latest.log`. `InvalidInjectionException` means that the method or the place in it wasn't found. The usual reason is a mistake in the method's description or a new version of the other mod.
