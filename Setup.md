You need:

- [JDK 25](https://adoptium.net): the JDK, not the JRE;
- [Python 3.9+](https://www.python.org): on Windows tick **Add to PATH** during installation;
- [Git](https://git-scm.com);
- an editor: IntelliJ IDEA Community, VS Code or any other.

## First build

Click **Fork** on the repository page, then:

```
git clone https://github.com/YOUR_NAME/2p2rcompat
cd 2p2rcompat
git switch -c my-change
python build.py
```

Near the end there should be a line `jar: …/dist/2P2Rcompat-1.0.0.jar`.

## local.properties (optional)

Create this file next to `build.py` if the JDK wasn't found by itself or if you have the pack installed:

```
jdk=C:/Program Files/Java/jdk-25
minecraft=C:/Users/me/AppData/Roaming/PrismLauncher/instances/2P2R/minecraft
```

With the path to the pack, `build.py` also shows which classes and methods differ from the ones in the game.

## Running it in the game

Copy the 2P2R instance in Prism Launcher, turn off its pre-launch command (edit the instance → **Settings** → **Custom commands**) and replace `minecraft/mods/2P2Rcompat-1.0.0.jar` with your file.

> Don't replace the jar while the game is running: it will crash.

## Highlighting in the editor

Mark the folders `src`, `stubs_extra` and `stubs` as sources and add the files in `lib` as libraries (`lib` appears after the first build). The editor's own build button won't work: build with `build.py`.
