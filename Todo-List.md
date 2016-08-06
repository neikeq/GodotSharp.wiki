NOTE: This list contains future tasks that came to my mind when writing it. I may forget something.

- [x] Remove glib dependency.
- [ ] Research method thunks for faster managed calls. [#1](https://github.com/neikeq/GodotSharp/issues/1)
- [ ] Write our own bindings generator.
- [x] String
  - [x] String marshalling.
  - [ ] Add extension methods to System.String for the Godot String methods that are missing (or even for the methods that are already there but with different names).
- [ ] Threads.
  - [ ] Attach threads created by Godot using `mono_thread_attach()`. Waiting for Godot to provide a thread local API.
- [ ] Bindings.
  - [ ] Built-in types and global scope. Re-write entirely in C#. If something cannot be done in C#, then use InternalCall. [#6](https://github.com/neikeq/GodotSharp/issues/6)
  - [ ] CamelCase naming of methods. This will probably require improving Godot's binding API.
  - [x] Replace Variant call with a faster alternative. Done (replaced with `ptrcall`).
- [x] Cache where possible.
- [ ] Tool scripts. [#3](https://github.com/neikeq/GodotSharp/issues/3)
- [ ] Exported variables. [#4](https://github.com/neikeq/GodotSharp/issues/4)
- [ ] Signals declaration. [#5](https://github.com/neikeq/GodotSharp/issues/5)
- [ ] Script validation. Pointless?
- [x] Implement ScriptInstance setget
  - [x] `set`
  - [x] `get`
- [x] References.
  - [x] Ref count properly.
  - [x] Circular references. Tie managed to unmanaged reference lifetime while avoiding a circular reference.
- [ ] Debugging.
- [ ] Profiling.
- [ ] Bundle assemblies with PCK.
- [x] Loading assemblies from memory.
- [ ] Assembly reloading. [#2](https://github.com/neikeq/GodotSharp/issues/2)
- [ ] Editor integration. We should not force the usage of external IDEs.
  - [ ] Create projects and solutions automatically when creating a project. Protobuild?
  - [ ] Automatically add scripts to the C# project/solution.
  - [ ] Build from the editor. xbuild?
  - [ ] Script editor integration. OmniSharp?

There are some other virtual methods of the Script API that are not yet implemented. They are marked with a TODO comment in code.

<3