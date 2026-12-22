# Meadow

Kettle's example and test game: a small meadow scene, a few scripts, a prefab and a surface detail
(`shaders/details/Tiles`). It lives beside the engine's repository ([Kettle-Games/engine](https://github.com/Kettle-Games/engine)):

```
C:\Projects\engine          the engine
C:\Projects\engine-meadow   this repository
```

- **Kettle Editor.cmd** (in the engine's repository) opens a copy of this folder in the editor, so this clone stays
  clean. `Get Kettle.cmd` fetches both.
- The engine's checks find Meadow at `../engine-meadow` beside the engine, or at `KETTLE_MEADOW`. The engine's CI
  checks it out at the commit the engine's `engine/checks/meadow.ref` names: after changing Meadow, update that file
  in the engine's repository so CI uses the new commit.
- `checks/` holds the command scripts (`.kcmd`) the engine's checks run on it.

Engine version: the commit of Kettle-Games/engine that names this commit in its `meadow.ref`.
