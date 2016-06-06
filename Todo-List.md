NOTE: This list contains future tasks that came to my mind when writing it. I may have missed something.

- [ ] String
  - [ ] Godot String to System.String marshalling. Already there, but I am not sure I am doing correctly.
  - [ ] Add extension methods to System.String for the Godot String methods that are missing in System.String (or even for the methods that are already in System.String but with different names).
- [ ] Threads.
  - [ ] Attach threads created by Godot using `mono_thread_attach()`.
- [ ] Bindings.
  - [ ] Built-in Types. Should we re-write them entirely in C# and P/Invoke (or InternalCall) only performance relevant methods?
  - [ ] Global Scope.
  - [ ] Language Scope (`@C#`)
  - [ ] CamelCase methods. This will probably require improving Godot's method binding.
  - [ ] Call method directly instead of using Variant call. This will definitely require improving Godot's method binding.
- [ ] Cache where possible.
- [ ] Tool scripts. Use attributes for this.
- [ ] Exported variables. Use attributes for this. Require assembly reloading or manually parsing the script.
- [ ] Signals declaration (if possible).
- [ ] Script validation.
- [ ] Implement `ScriptInstance::set` and `ScriptInstance::get`.
  [ ] `set` is implemented but it was not tested. Need to fix `_set` call, which must be multilevel.
  [ ] `get` is not implemented at all. The problem is that it's a `const` method, so we can't call `_get` from it.
- [ ] Implement `Script::get_property_default_value`.
  - Needed it for the default value of exported variables in the Inspector.
- [ ] References.
  - [ ] Ref count properly. This is already implemented and may even work. I didn't test it though.
  - [ ] Circular references.
- [ ] Debugging.
- [ ] Profiling.
- [ ] Bundle assemblies with PCK.
- [ ] Loading assemblies from memory.
  - We want this in order to load assemblies from PCK. We can use `mono_image_open_from_data` for this. Problem? It won't load dependencies automatically.
- [ ] Assembly reloading.
  - Required for exported variables, tool scripts and live script reloading (maybe for something else too).
- [ ] Editor integration.
  - [ ] Create projects and solutions automatically when creating a project. Protobuild?
  - [ ] Creating a C# script should add the script to the project. Protobuild sync?
  - [ ] Build from the editor. If possible, we should not force the use of an external editor like MonoDevelop. xbuild?
  - [ ] Script editor integration. OmniSharp?

There are some other virtual methods that are not yet implemented. They are marked with a TODO comment in code.

<3