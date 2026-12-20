Three examples, from simple to harder.

## 1. Change a number

The balance of the missiles is in `missile/Rules.java`:

```java
/** The station's battery, gJ, and its charging rate, gJ a tick (Galacticraft's own: 16 000 and 112.5). */
public static final float STATION_CAPACITY = 500_000.0F, STATION_INPUT = 50.0F;
```

Change the value, run `python build.py`, check it in the game.

## 2. Change a text

Texts are in `resources/assets/2p2rcompat/lang/`: `uk_ua.lang` and `en_us.lang`. Translations of other mods' texts are there too. You don't need to touch the code, but the mod still has to be built.

## 3. Add behaviour

A good model is `EndGate.java`, a short class that keeps players out of the End until they have been to the farthest planet. The idea:

```java
@SubscribeEvent
public void onTravel(EntityTravelToDimensionEvent event) {
    if (event.getDimension() != THE_END || !(event.getEntity() instanceof EntityPlayer)) {
        return;                       // not our case
    }
    // …the check…
    event.setCanceled(true);          // keep them out
}
```

To make your own:

1. Create a class with a comment at the top: what it does and why.
2. Add a method with `@SubscribeEvent` and the event you need.
3. Switch it on in `P2RCompat.init` (or in `ClientSetup.init` if it is client-only): `MinecraftForge.EVENT_BUS.register(new MyClass());`
4. Build. If you see "cannot find symbol", read [[Names and stubs]].

## Send it

```
git add -A
git commit -m "What changed"
git push -u origin my-change
```

Then click **Compare & pull request** on GitHub. The mod is built automatically. You can download the finished jar from the check's page (**Actions** → your build → **Artifacts**).
