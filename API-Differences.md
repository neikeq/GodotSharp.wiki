# API Differences

## @GDScript

#### Methods

Some of the remaining methods may fit well in the `Godot` class.

| GDScript | C# |
| ----- | ----- |
| Color8 | ? (Constructor in Color?) |
| abs | Mathf.Abs |
| acos | Mathf.Acos |
| asin | Mathf.Asin |
| assert | ? (Unnecessary?) |
| atan | Mathf.Atan |
| atan2 | Mathf.Atan2 |
| bytes2var | ? (static Variant.FromBytes?) |
| ceil | Mathf.Ceil |
| clamp | Mathf.Clamp |
| convert | ? |
| cos | Mathf.Cos |
| cosh | Mathf.Cosh |
| deb2linear | ? |
| decimals | Mathf.Decimals |
| dectime | ? |
| deg2rad | Mathf.Deg2Rad |
| dict2inst | ? |
| ease | Mathf.Ease |
| exp | Mathf.Exp |
| floor | Mathf.Floor |
| fmod | % operator |
| fposmod | Mathf.PosMod |
| funcref | ? |
| hash | ? |
| inst2dict | ? |
| instance_from_id | ? |
| is_inf | float.IsInfinity |
| is_nan | float.IsNaN |
| lerp | Mathf.Lerp |
| linear2db | ? |
| load | ? (Ignore and use ResourceLoader.load?) |
| log | ? |
| max | Mathf.Max |
| min | Mathf.Min |
| nearest_po2 | Mathf.NearestPo2 |
| pow | Mathf.Pow |
| preload | ? (Is this even possible?) |
| print | ? |
| print_stack | ? |
| printerr | ? |
| printraw | ? |
| prints | ? |
| printt | ? |
| rad2deg | Mathf.Rad2Deg |
| rand_range | Random.RandRange |
| rand_seed | Random.RandSeed |
| randf | Random.Randf |
| randi | Random.Randi |
| randomize | Random.Randomize |
| range | ? |
| round | Mathf.Round |
| seed | ? |
| sign | Mathf.Sign |
| sin | Mathf.Sin |
| sinh | Mathf.Sinh |
| sqrt | Mathf.Sqrt |
| stepify | Mathf.Stepify |
| str | ? (instance Override ToString?) |
| str2var | ? (static Variant.Str2Var?) |
| tan | Mathf.Tan |
| tanh | Mathf.Tanh |
| type_exists | ? |
| typeof | ? (static Variant.typeof?) |
| var2bytes | ? (static or instance Variant.ToBytes?) |
| var2str | ? (static Variant.VarToStr?) |
| weakref | ? |
| yield | ? (Unnecessary) |

#### Constants

| GDScript | C# |
| ----- | ----- |
| PI | Mathf.PI |

## @GlobalScope

#### Members

Should we use static methods forbidding initialization instead of singletons?

| GDScript | C# |
| ----- | ----- |
| Performance | Performance.Instance |
| Globals | Globals.Instance |
| IP | IP.Instance |
| Geometry | Geometry.Instance |
| ResourceLoader | ResourceLoader.Instance |
| ResourceSaver | ResourceSaver.Instance |
| PathRemap | PathRemap.Instance |
| OS | OS.Instance |
| Marshalls | Marshalls.Instance |
| TranslationServer | TranslationServer.Instance |
| TS | ? (ignore?) |
| Input | Input.Instance |
| InputMap | InputMap.Instance |
| VisualServer | VisualServer.Instance |
| VS | ? (ignore?) |
| AudioServer | AudioServer.Instance |
| AS | ? (ignore?) |
| PhysicsServer | PhysicsServer.Instance |
| PS | ? (ignore?) |
| Physics2DServer | Physics2DServer.Instance |
| PS2D | ? (ignore?) |
| SpatialSoundServer | SpatialSoundServer.Instance |
| SS | ? (ignore?) |
| SpatialSound2DServer | SpatialSound2DServer.Instance |
| SS2D | ? (ignore?) |

#### Constants

The easy way would be adding all these constants to the `Godot` class.

| GDScript | C# |
| ----- | ----- |
|  - | -  |

## Matrix32

| GDScript | C# |
| ----- | ----- |
| basis_xform | BasisTransform |
| basis_xform_inv | BasisTransformInv |
| xform | Transform |
| xform | TransformInv |
|  |  |

## Quat

| GDScript | C# |
| ----- | ----- |
| xform | Transform |
