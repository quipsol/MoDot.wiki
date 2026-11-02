MoDot supports loading addons from packs. This way you can use MegaCrits addons such as `MegaTextLabels` or the `FMod` plugin without having to copy the files into your project.

Two lists are important for this:

1. `Project Settings -> General -> Editor -> Mounted Packs -> Addons`

This describes which pack addons are used. Their GDExtensions load and their plugins show up in the plugins list.

You can also directly write the paths into the `project.godot` file under the `[editor]` section.

```
mounted_packs/addons=PackedStringArray("res://addons/spine", "res://addons/fmod", "res://addons/mega_text", "res://addons/dev_tools", "res://addons/megacontentcreator")
```
*Reminder that `res://` is no longer just your project. As soon as any packs are mounted, their resources are accessable through `res://` path too.*


2. `Project Settings -> Plugins`

Normal Godot plugins list. Here you can enable or disable the loaded addons.

As with normal Godot, they are saved in the `project.godot` file under the `[editor_plugins]` section.

```
enabled=PackedStringArray("res://addons/dev_tools/plugin.cfg", "res://addons/fmod/plugin.cfg", "res://addons/mega_text/plugin.cfg", "res://addons/megacontentcreator/plugin.cfg")
```

*You can still add your own addons to the project as usual.*

## Editor DLLs

The game does not ship with the editor DLLs. Both FMOD and Spine have those. They will work fine when running the game through the editor-player, but if you want to make use of any of their editor specific features, you will need to explicitly add them.

Since one of the goals of MoDot is to minimize additional files in your project, you can add these DLLs into a folder next to the MoDot installation called `gdextension_libraries`. A `README.md` file with further info/instructions exists in this folder.