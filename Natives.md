- [Introduction](#introduction)
- [Loading a Native](#loading-a-native)
- [Existence Check](#existence-check)
- [Native Delegates](#native-delegates)
- [Length Specifiers](length-specifiers)

Introduction
------------
The framework has plenty of options to interact with native functions. Natives can either be called via static delegate fields (which is much the easiest way of doing it) or via a `Native.Load`/`INative.Invoke` call.

**Notice!** Most of the natives provided by SA-MP are available via the classes available within the framework. Some natives (mostly the math related ones) are not implemented because it is much easier to use the comparable methods provided by the .NET framework. If you still come across a not implemented native, [send an issue](https://github.com/ikkentim/SampSharp/issues).

Loading a Native
----------------
You can load a native by calling `Native.Load` and specifying the name and parameter types of the function. If the native exists `Native.Load` returns an instance of type `INative`, otherwise null is returned. A native can be invoked by calling `Native.Invoke`. As parameters you can specify an array of arguments. Because the `args` parameter is marked with the `params` keyword, you can simply input multiple arguments, as shown in the `SendClientMessageToAll` below.

``` c#
// native SendClientMessageToAll(color, const message[]);
var native = Native.Load("SendClientMessageToAll", typeof(int), typeof(string));

native.Invoke(0xffffffff, "An exemplary message.");
```

If an argument if of a output type, you can simply pass null in the arguments array. The value will be set after the `INative.Invoke` is called.

``` c#
// native GetPlayerName(playerid, const name[], len);
var native= Native.Load("GetPlayerName", typeof(int), typeof(string).MakeByRefType(), typeof(int));

var args = new object[] {0, null, 32};
native.Invoke(args);
var name = args[1] as string;

Console.WriteLine("Name: {0}", name);
```

Existence Check
---------------
To check if a native exists, simply call `Native.Exists` with the name of the native. This can for example be used to check if a certain plugin is loaded.

``` c#
if(!Native.exists("Streamer_Update"))
{
    Console.WriteLine("Streamer was not loaded!");
}
```

Native Delegates
----------------
On startup, the framework loops trough every type to check for static fields of a delegate type which have been marked with a `Native` attribute. The framework will attempt to load the native specified in the attribute, generate an invocation method and assign it the field.

By default, the framework only loads native delegates within the game mode assembly and every extension assembly. If you'd like to load native delegates in any other assembly, use the `Native.LoadDelegates` method.

``` c#
delegate int SendClientMessageToAllImpl(int color, string message);
[Native("SendClientMessageForAll")] static readonly SendClientMessageToAllImpl SendClientMessageForAll = null;

delegate int GetPlayerNameImpl(int playerid, out string name, int size);
[Native("GetPlayerName")] static readonly GetPlayerNameImpl GetPlayerName = null;

void SomeMethod(int id)
{
    string name;
    GetPlayerName(id, out name, 32);
    SendClientMessageToAll(0xffffffff, name + " triggered some method!");
}
```

Length Specifiers
-----------------
If a native has an output argument of type `string`, `int[]`, `float[]` or `bool[]` or an input argument of type `int[]`, `float[]` or `bool[]` the framework needs to know at which parameter index the length of the argument is specified. If you don't specify these indices, the framework will assume the size is specified in the next parameter.

``` c#
// native SomeNative(indices[], Float:points[], indicesCount, pointsCount);
Native.Load("SomeNative", new[] {2, 3}, new Type[] typeof(int[]), typeof(float[]), typeof(int));
```

``` c#
// native SomeNative(indices[], Float:points[], indicesCount, pointsCount);
delegate int SomeNativeImpl(int indices[], float points[], int indicesCount, int pointsCount);
[Native("SomeNative", 2, 3)] static readonly SomeNativeImpl SomeNative = null;
```