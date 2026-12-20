## Minecraft names

Minecraft 1.12.2 was released with hidden names, so methods and fields have two:

| Name | Example | Where |
|---|---|---|
| usual (MCP) | `getBlockState`, `posX` | in our code |
| internal (SRG) | `func_180495_p`, `field_70165_t` | in the game, logs and crash reports |

Write the usual ones. `build.py` compiles the code, then `reobf.py` replaces the names in the compiled classes with the internal ones. It looks at the class and the parameters, so a method of another mod with the same name is left alone. Classes, Forge and most mods have one name everywhere.

[Linkie](https://linkie.shedaniel.dev/mappings?namespace=mcp&version=1.12.2) translates an internal name from a crash report.

Internal names stay in the code only where a field is looked up at run time by a string (reflection, as in `ClientGate`): the build doesn't change strings outside annotations.

Put `@Override` on a method that replaces one of Minecraft's. Without it, a typo in the name just creates a new method that nobody calls.

## "cannot find symbol" and "method does not override"

The mod is built without Minecraft. In its place there are **stubs**, empty copies of classes with nothing but names. They hold only what the mod already uses, so a new call needs an addition.

**If you have the 2P2R pack installed.** Add the class and the name to the end of `extra_needs.txt`:

```
net/minecraft/world/World getBlockState
```

Run `python build.py --stubs` (`local.properties` must have the `minecraft=` path). The stubs are made from the game's real files.

**If you don't have the pack.** Create the same file in `stubs_extra/` and write the signature by hand. A file there completely replaces the one in `stubs/`, so copy its contents first.

To see a class's fields and methods:

```
python members.py net/minecraft/world/World
```

The usual name is on the left, the internal one in brackets.

> The build itself reports a mistake in the parameters of a Minecraft method: "… has no …, it has …". There is no such check for methods of Forge and other mods: there the mistake shows up in the game as `NoSuchMethodError`.
