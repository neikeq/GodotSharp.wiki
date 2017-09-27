I wrote this in a hurry so let me know if you have any doubts or if there is anything missing.

## Dependencies

- [Mono](http://www.mono-project.com/docs/getting-started/install/)
- pkg-config

### Environment Variables

By default, SCons will try to find Mono in the Windows Registry or via `pkg-config` on other platforms. If you want to specify a different installation directory, you can use the following environment variables for the respective `bits` option: `MONO32_PREFIX` and `MONO64_PREFIX`.

## Compiling

GodotSharp is a Godot module. To compile it you must copy the _mono_ directory into the _modules_ folder and follow [Godot's build instructions](http://docs.godotengine.org/en/stable/development/compiling/index.html). The only extra step is to generate the glue sources.

_NOTE: The `target=debug` and `tools=yes` options are the default, but they will be included in this example for clarity._

### Generating The Glue

The glue sources are the wrapper functions that will be called by the managed side. In order to generate them, first, you must build Godot with the options `tools=yes` and `mono_glue=no`:

``` sh
scons p=<platform> target=debug tools=yes mono_glue=no
```

After the build finishes, you need to run the compiled executable with the parameter `--generate-mono-glue` followed by the path to an output directory. This directory must be `modules/mono/glue` in the Godot directory.

``` sh
godot --generate-mono-glue modules/mono/glue
```

This command will tell Godot to generate the file _modules/mono/glue/mono_glue.gen.cpp_. Once this file is generated you can build Godot for all the targets you want without repeating this process.

**Do not** build normal binaries with `mono_glue=no`. This option disables C# scripting and therefore must only be used for the binary that will generate the glue sources.

The glue sources must be regenerated every time the Godot API changes. If the API mismatch with the generated glue, Godot will print a console error at startup.

### Example On Linux

``` sh
git clone https://github.com/godotengine/godot.git

git clone https://github.com/neikeq/GodotSharp.git

cp GodotSharp/mono godot/modules

cd godot

scons p=x11 target=debug tools=yes mono_glue=no

bin/godot.x11.tools.64 --generate-mono-glue modules/mono/glue

# Now you can build Godot normally. Example building the editor:
scons p=x11 target=release_debug tools=yes
```
