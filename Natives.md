Introduction
------------
The framework has plenty of options to interact with native functions. Natives can either be called via static delegate fields (which is much the easiest way of doing it) or via a `Native.Load`/`Native.Invoke` call.

**Notice** Most of the natives provided by SA-MP are available via the classes available within the framework. Some natives (mostly the math related ones) are not implemented because it is much easier to use the comparable methods provided by the .NET framework. If you still come across a not implemented native, [send an issue](https://github.com/ikkentim/SampSharp/issues).

Loading a Native
----------------
You can load a native by calling `Native.Load` and specifying the name and parameter types of the function.
```
Native.Load("GetPlayerName", new[] {/*TODO*/});
```
//TODO 

Existence Check
---------------

Native Delegates
----------------