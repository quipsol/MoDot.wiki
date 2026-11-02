Mount the game's `.pck` into `res://` as **read-only**.

Game scenes, resources and scripts can be opened, used and inherited, but not overwritten. (Script files such as `.cs` and `.gd` appear as empty files when opened.)

Multiple packs can be mounted this way. However, any resource path can still only exist once. Your mod resources win by default, so if a mod has a resource with the same path as the game, the mod's resource will be used.

If multiple packs have the same resource path, the first pack mounted wins.

Packs can be mounted in the editor under `Project Settings -> General -> Editor -> Mounted Packs`. Make sure `advanced settings`are shown. You can also directly write the paths into the `override.cfg`file under the `[editor]` section.

```
mounted_packs/paths=PackedStringArray("C:/.../steamapps/common/Slay the Spire 2/SlayTheSpire2.pck", "C:/.../steamapps/workshop/content/2868840/3737335127/BaseLib/BaseLib.pck")
```

MoDot also supports mounting packs via the command line. Use `--mount-pack` followed by the packs you want to mount. For example:

```
MoDot.exe --path "C:/project/path" --editor \
 --mount-pack "C:/.../steamapps/common/Slay the Spire 2/SlayTheSpire2.pck" \
 --mount-pack "C:/.../steamapps/workshop/content/2868840/3737335127/BaseLibBaseLib.pck"
```