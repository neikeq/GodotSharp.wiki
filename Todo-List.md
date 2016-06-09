NOTE: This list contains future tasks that came to my mind when writing it. I may forget something.

- [ ] String
  - [ ] Marshalling is already there, but I am not sure it's done correctly.
  - [ ] Add extension methods to System.String for the Godot String methods that are missing (or even for the methods that are already there but with different names).
- [ ] Threads.
  - [ ] Attach threads created by Godot using `mono_thread_attach()`.
- [ ] Bindings.
  - [ ] Built-in Types. Re-write them entirely in C#. If something cannot be done in C#, then use InternalCall (which have better performance over P/Invoke).
  - [ ] @GlobalScope and @C#.
    - Math functions should probably go in a Mathf class.
  - [ ] CamelCase naming of methods. This will probably require improving Godot's binding API.
  - [ ] Call methods directly instead of using Variant call. This will definitely require improving Godot's binding API.
- [ ] Cache where possible.
- [ ] Tool scripts. Use attributes for this. Requires assembly reloading if we want to support live script reloading.
- [ ] Exported variables. Use attributes for this. Requires assembly reloading or parsing the script somehow.
- [ ] Signals declaration (if possible, because `add_user_signal` is very complex and verbose).
- [ ] Script validation.
- [ ] Implement `ScriptInstance::set` and `ScriptInstance::get`.
  [ ] `set` is implemented but it was not tested. Need to fix `_set` call, which must be multilevel.
  [ ] `get` is not implemented at all. The problem is that it's a `const` method, so we can't call `_get` from it.
- [ ] Implement `Script::get_property_default_value`.
  - Needed it for the default value of exported variables in the Inspector.
- [ ] References.
  - [ ] Ref count properly.
  - [ ] Circular references.
- [ ] Debugging.
- [ ] Profiling.
- [ ] Bundle assemblies with PCK.
- [ ] Loading assemblies from memory.
  - We want this in order to load assemblies from PCK. We can use `mono_image_open_from_data` for this. Problem? It won't load dependencies automatically.
- [ ] Assembly reloading.
  - Required for exported variables, tool scripts and live script reloading.
- [ ] Editor integration. We should not force using an external IDE.
  - [ ] Create projects and solutions automatically when creating a project. Protobuild?
  - [ ] Automatically add scripts to the C# project/solution.
  - [ ] Build from the editor. xbuild?
  - [ ] Script editor integration. OmniSharp?

There are some other virtual methods of the Script API that are not yet implemented. They are marked with a TODO comment in code.

<3