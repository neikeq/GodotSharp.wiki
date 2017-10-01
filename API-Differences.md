
-----

_**This document is outdated. I will update it as soon as possible**_

-----


# API Differences

## @GDScript

#### Methods

| GDScript | C# |
| ----- | ----- |
| Color8 | Color.Color8 |
| abs | Mathf.abs |
| acos | Mathf.acos |
| asin | Mathf.asin |
| assert | ? TODO |
| atan | Mathf.atan |
| atan2 | Mathf.atan2 |
| bytes2var | Godot.bytes2var |
| ceil | Mathf.ceil |
| clamp | Mathf.clamp |
| convert | Godot.convert |
| cos | Mathf.cos |
| cosh | Mathf.cosh |
| db2linear | Godot.db2linear |
| decimals | Mathf.decimals |
| dectime | Godot.dectime |
| deg2rad | Mathf.deg2rad |
| dict2inst | ? TODO |
| ease | Mathf.ease |
| exp | Mathf.exp |
| floor | Mathf.floor |
| fmod | Mathf.fmod (although the % operator is recommended) |
| fposmod | Mathf.fposmod |
| funcref | Godot.funcref (only recommended when sharing with other languages) |
| hash | Godot.hash |
| inst2dict | ? |
| instance_from_id | Godot.instance_from_id |
| is_inf | float.IsInfinity |
| is_nan | float.IsNaN |
| lerp | Mathf.lerp |
| linear2db | Godot.linear2db |
| load | Godot.load which is the same as ResourceLoader.load |
| log | Mathf.log |
| max | Mathf.max |
| min | Mathf.min | |
| nearest_po2 | Mathf.nearest |
| pow | Mathf.pow |
| preload | ? (not applicable) |
| print | Godot.print |
| print_stack | Godot.print_stack which is the same as Godot.print(Environment.StackTrace) |
| printerr | Godot.printerr |
| printraw | Godot.printraw |
| prints | Godot.prints |
| printt | Godot.printt |
| rad2deg | Mathf.rad2deg |
| rand_range | Random.RandRange |
| rand_seed | Random.RandSeed |
| randf | Random.Randf |
| randi | Random.Randi |
| randomize | Random.Randomize |
| range | Godot.range |
| round | Mathf.round |
| seed | Godot.seed |
| sign | Mathf.sign |
| sin | Mathf.sin |
| sinh | Mathf.sinh |
| sqrt | Mathf.sqrt |
| stepify | Mathf.stepify |
| str | Godot.str (some structs provide ToString) |
| str2var | Godot.str2var |
| tan | Mathf.tan |
| tanh | Mathf.tanh |
| type_exists | Godot.type_exists |
| typeof | Godot.typeof (returns a Godot.TYPE_* constant) |
| var2bytes | Godot.var2bytes |
| var2str | Godot.var2str |
| weakref | Godot.weakref |
| yield | ? |

#### Constants

| GDScript | C# |
| ----- | ----- |
| PI | Mathf.PI |

## @GlobalScope

#### Constants

C# does not have a global scope so all these constants are available in the `GodotEngine.Godot` class, except the **`ERR_*`** constants which were moved to the `GodotEngine.Error` enum.

_**NOTE:** Some other constants may also be moved to its own enum in the future if it makes sense._

## Singletons

Singletons provide static methods rather than using the singleton pattern in C#. This is to make code less verbose and similar to GDScript. Example:

``` C#
Input.is_action_pressed("ui_down")
```

## String

Use `System.String` (`string`). All the Godot String methods are provided by the `StringExtensions` class as extension methods. Example:

``` C#
string upper = "I LIKE SALAD FORKS";
string lower = upper.to_lower();
```

There are a few differences though:

- `erase`: Strings are immutable in C#, so we cannot modify the string passed to the extension method. For this reason `erase` was added as an extension method of `StringBuilder` instead of `string`. Alternatively you can use `string.Remove`.
- `is_subsequence_of`/`is_subsequence_ofi`: An additional method is provided which is an overload of `is_subsequence_of` allowing to explicitly specify case sensitivity:
``` C#
str.is_subsequence_of("ok"); // Case sensitive
str.is_subsequence_of("ok", true); // Case sensitive
str.is_subsequence_ofi("ok"); // Case insensitive
str.is_subsequence_of("ok", false); // Case insensitive
```
- `match`/`matchn`/`expr_match`: An additional method is provided besides `match` and `matchn`, which allows to explicitly specify case sensitivity:
``` C#
str.match("*.txt"); // Case sensitive
str.expr_match("*.txt", true); // Case sensitive
str.matchn("*.txt"); // Case insensitive
str.expr_match("*.txt", false); // Case insensitive
```

## Basis

Structs cannot have parameterless constructors in C#, therefore `new Basis()` initializes all primitive members their default value. **Use `Basis.Identity`** for the equivalent to `Basis()` in GDScript and C++.

The following methods were converted to properties with their respective names changed:

| Before | After |
| ------ | ------ |
| get_scale() | Scale |

## Transform2D

Structs cannot have parameterless constructors in C#, therefore `new Transform2D()` initializes all primitive members their default value. **Please, use `Transform2D.Identity`** for the equivalent to `Transform2D()` in GDScript and C++.

The following methods were converted to properties with their respective names changed:

| Before | After |
| ------ | ------ |
| get_origin() | Origin |
| get_rotation() | Rotation |
| get_scale() | Scale |

## Plane

The following methods were converted to properties with their respective names changed:

| Before | After |
| ------ | ------ |
| center() | Center |

## Rect2

The following fields were converted to properties with their respective names changed:

| Before | After |
| ------ | ------ |
| end | End |

The following methods were converted to properties with their respective names changed:

| Before | After |
| ------ | ------ |
| get_area() | Area |

## Quat

Structs cannot have parameterless constructors in C#, therefore `new Quat()` initializes all primitive members their default value. **Use `Quat.Identity`** for the equivalent to `Quat()` in GDScript and C++.

## Arrays

_This is temporary, Array is ref-counted so it will need its own type that wraps the native side. PoolArrays will also need their own type to be used the way they are meant to._

| GDScript | C# |
| ------ | ------ |
| Array | object[] |
| PoolIntArray | int[] |
| PoolByteArray | byte[] |
| PoolFloatArray | float[] |
| PoolStringArray | String[] |
| PoolColorArray | Color[] |
| PoolVector2Array | Vector2[] |
| PoolVector3Array | Vector3[] |

In some exceptional cases a raw array (`type[]`) may be required instead of a List.

## Dictionary

_This is temporary, Dictionary is ref-counted so it will need its own type that wraps the native side._

Use `Dictionary<object, object>`.

## Static Typing

### Type conversion

C# is a statically types language. Therefore you can't do the following:

``` GDScript
var my_sprite = get_node("MySprite")
my_sprite.set_frame(0)
```

The method `get_node()` returns a `Node` instance. You must explicitly convert it to the desired derived type, `Sprite` in this case:

``` C#
Sprite my_sprite = get_node("MySprite") as Sprite;
my_sprite.set_frame(0);
```

Beware that if the conversion fails, `my_sprite` will be assigned to null.

### Checking inheritance

The equivalent to the `extends` keyword in C# is the `is` keyword:

``` C#
if (collider is Bullet)
{
    // I'm dead :(
}
```

### Variant

`System.Object` (`object`) is used in place of Variant.

### Communicating with other scripting languages

The methods `object Object.call(string method, params object[] args)`, `object Object.get(string field)` and `Object.set(string field, object value)` are provided to communicate with instances of other scripting languages via the Variant API.
