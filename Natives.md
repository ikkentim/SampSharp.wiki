Introduction
------------
The framework has plenty of options to interact with native functions. Natives can either be called via static delegate fields (which is much the easiest way of doing it) or via a `Native.Load`/`Native.Invoke` call.

**Notice!** Most of the natives provided by SA-MP are available via the classes available within the framework. Some natives (mostly the math related ones) are not implemented because it is much easier to use the comparable methods provided by the .NET framework. If you still come across a not implemented native, [send an issue](https://github.com/ikkentim/SampSharp/issues).

Loading a Native
----------------
You can load a native by calling `Native.Load` and specifying the name and parameter types of the function.

``` c#
// native GetPlayerName(playerid, const name[], len);
var native= Native.Load("GetPlayerName", new Type[] { typeof(int), typeof(string).MakeByRefType(), typeof(int)});

var args = new object[] {0, null, 32};
native.Invoke(args);
var name = args[1] as string;

Console.WriteLine("Name: {0}", name);
```

``` c#
// native SendClientMessageToAll(color, const message[]);
var native = Native.Load("SendClientMessageToAll", new Type[] { typeof(int), typeof(string)});

native.Invoke(0xffffffff, "An exemplary message.");
```

Existence Check
---------------

Native Delegates
----------------
On startup, the framework loops trough every type to check for static fields of a delegate type which have been marked with a `Native` attribute. The framework will attempt to load the native specified in the attribute, generate an invocation method and assign it the field.

By default, the framework only loads native delegates within the game mode assembly and every extension assembly. If you'd like to load native delegates in any other assembly, use the `Native.LoadDelegates` method.

``` c#
delegate int GetPlayerNameImpl(int playerid, out string name, int size)
[Native("GetPlayerName")] static readonly GetPlayerNameImpl GetPlayerName = null;

void SomeMethod()
{
    string name;
    GetPlayerName(0, out name, 32);
    Console.WriteLine("Name: {0}", name);
}
```

# TODO
- Output
- Length Specifiers
- Existence Check