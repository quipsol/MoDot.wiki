To install MoDot, begin by hoping you are on windows.

If you are using windows, you can download the latest release from the [Releases](https://github.com/quipsol/godot_4.5.1_sts2_modding/releases) page.

If you are not on windows, you will have to [Build from the source](#building-from-source)

After downloading the zip, unzip MoDot in your desired folder. At this point MoDot is ready to use and I recommend to continue with [[Your First Project|Your-First-Project]]


## Building from Source

MoDot builds like Godot with C# support. Follow Godot's
[Compiling](https://docs.godotengine.org/en/4.5/contributing/development/compiling/index.html) guide for
your platform, including the
[C# (.NET) build steps](https://docs.godotengine.org/en/4.5/contributing/development/compiling/compiling_with_dotnet.html),
using this repository and the `sts2-modding` branch.

Windows, for example:

```
scons platform=windows target=editor arch=x86_64 module_mono_enabled=yes d3d12=yes
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows
```

On Linux and macOS, use `platform=linuxbsd` or `platform=macos` and leave out `d3d12=yes`. *These platforms
are not tested yet.*

After building, copy `modot/mod_packers/` next to the executable (`bin/mod_packers/`).
