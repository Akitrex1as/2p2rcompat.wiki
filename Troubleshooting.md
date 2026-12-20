## Log

`minecraft/logs/latest.log`. The mod's messages start with `[2P2Rcompat]`. In a crash report (`crash-reports/`) look for the first line with `p2rcompat` after `Caused by`.

| Error | Most common reason |
|---|---|
| `NoSuchMethodError`, `NoSuchFieldError` | a wrong signature in `stubs_extra/`, or another version of the other mod |
| `NoClassDefFoundError: net/minecraft/client/…` on the server | a client class in common code |
| `InvalidInjectionException` | a mixin didn't find its place in the method |
| `ConcurrentModificationException` | a list is changed while being looped over, or from another thread |
| `ClassNotFoundException` right after replacing the jar | the file was replaced while the game was running |

## Lag

The mod's own measurements are off, so that they cost nothing. An operator can turn them on:

```
/p2rprofile on
```

The log then shows long ticks with the place where the server was held up, and reports on explosions and autosaves. Turn it off afterwards: `/p2rprofile off`.

## Useful commands

| Command | What it does |
|---|---|
| `/p2rruin <kind>` | builds a ruin where you stand: `outpost`, `crash`, `bunker`, `ship`, `satellite`, `all` |
| `/p2rgen <x> <z> <radius>` | creates overworld chunks without a player |

Use them in a test world.

## What to check before a pull request

- The game starts and the log has no new errors.
- The world opens a second time (the save isn't damaged).
- Leaving to the menu and entering another world works.
- If the change isn't client-only, check it on a dedicated server, or write that you didn't.
