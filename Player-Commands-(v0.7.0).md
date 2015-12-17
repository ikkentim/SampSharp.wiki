- [Introduction](#introduction)
- [Decorating Methods](#decorating-methods)
- [Custom Command Class](#custom-command-class)
- [Parameters](#parameters)

Introduction
------------
SampSharp provides an easy-to-use commands system. A command can be created by registering a class to the `CommandManager` service or by decorating a method with the `Command` attribute.

Decorating Methods
------------------
A method can be decorated with the `Command` attribute to tell the command manager to load it. 

### Eligible Methods
- The method must either be static or a member of a subclass of `BasePlayer`.
- The method may be of any protection level in a class of any accessibility level.
- The method must be marked with the `Command` attribute.
- The method's return type must be either `void` or `bool`.
- If the method is static, the first parameter must be (of a subtype) of type `BasePlayer`.

### Static Methods
A static method marked as a command must accept a `BasePlayer` or subclass of `BasePlayer` as first parameter. Subsequent parameters indicate the parameters of the command itself.

``` c#
class AnyClass
{
    [Command("helloworld")]
    private static void HelloWorldCommand(BasePlayer sender, int times)
    {
        for(var i = 0; i < times; i++)
            sender.SendClientMessage("Hello, world!");
    }
}
```

### Subclass of BasePlayer
All parameters of a method marked as a command within a subtype of the `BasePlayer` type indicate the parameters of the command itself.

``` c#
class MyPlayer : BasePlayer
{
    [Command("helloworld")]
    private void HelloWorldCommand(int times)
    {
        for(var i = 0; i < times; i++)
            sender.SendClientMessage("Hello, world!");
    }
}
```

Custom Command Class
--------------------
A command can manually be defined by creating a class which implements `ICommand`. The commands can be registered to the `CommandManager` using the `CommandManager.Register` method.

``` c#
class CustomCommand : ICommand
{
    #region Implementation of ICommand

    /// <summary>
    ///     Determines whether this instance can be invoked by the specified player.
    /// </summary>
    /// <param name="player">The player.</param>
    /// <param name="commandText">The command text.</param>
    /// <returns>A value indicating whether this instance can be invoked.</returns>
    public CommandCallableResponse CanInvoke(BasePlayer player, string commandText)
    {
        // If the player is an admin and the command text equals "/admin" allow the player to invoke this command.
        return player.IsAdmin && commandText == "/admin"
            ? CommandCallableResponse.True
            : CommandCallableResponse.False;
    }

    /// <summary>
    ///     Invokes this command.
    /// </summary>
    /// <param name="player">The player.</param>
    /// <param name="commandText">The command text.</param>
    /// <returns>true on success; false otherwise.</returns>
    public bool Invoke(BasePlayer player, string commandText)
    {
        // Send a friendly message to the caller.
        player.SendClientMessage("You are an admin!");
        return true;
    }

    #endregion
}

class GameMode : BaseMode
{
    protected override void OnInitialized(EventArgs args)
    {
        // Get the instance of the command manager.
        var commandManager = Services.GetService<ICommandsManager>();

        // Register an instance of CustomCommand to the command manager.
        commandManager.Register(new CustomCommand());
    }
}
```

Parameters
----------
The framework supports a number of parameter types by default: `int`, `float`, `string`, `BasePlayer`, a subclass of `BasePlayer` or any type of enumeration. The command text is automatically parsed for these types.

``` c#
class AnyClass
{
    [Command("hello")]
    private static void SayHelloCommand(BasePlayer sender, BasePlayer player, int money)
    {
        player.SendClientMessage("{0} says hello and has given you ${1}!", player, money)
        player.Money += money;
    }

    [Command("like")]
    private static void LikeCommand(BasePlayer sender, VehicleModelType model)
    {
        BasePlayer.SendClientMessageToAll("{0} would like to have a {1}!", sender, model);
    }
}
```

The behavior of `string` parameters is a special case. If a non-last parameter of type `string` is parsed, only a *single* word (separated by a space) is taken. If a last parameter of type `string` is parsed, the whole remainder of the command text is taken.

``` c#
class AnyClass
{
    [Command("repeat")]
    private void RepeatCommand(string word, int times)
    {
        // `/repeat hello 2` prints `hello` twice.

        for(var i = 0; i < times; i++)
            sender.SendClientMessage(word);
    }

    [Command("like")]
    private static void LikeCommand(BasePlayer sender, string message)
    {
        // `/like big guns` prints `John Doe likes big guns!`.

        BasePlayer.SendClientMessageToAll("{0} likes {1}!", sender, message);
    }
}
```

Custom Parameter Types
----------------------
If you'd like a parameter to be parsed in a non-default way you can explicitly specify the parser.

``` c#
class AnyClass
{
    [Command("repeat")]
    private void RepeatCommand(BasePlaye sender, [ParameterType(typeof(WordCommandParameterType))]string word)
    {
        // `/repeat hello world` still only prints `hello` twice. `world` is discarded.

        for(var i = 0; i < 2; i++)
            sender.SendClientMessage(word);
    }
}
```

It is also possible to write your own parsers.

``` c#
class CustomCommandParameterType : ICommandParameterType
{
    #region Implementation of ICommandParameterType

    /// <summary>
    ///     Gets the value for the occurance of this parameter type at the start of the commandText. The processed text will be
    ///     removed from the commandText.
    /// </summary>
    /// <param name="commandText">The command text.</param>
    /// <param name="output">The output.</param>
    /// <returns>true if parsed successfully; false otherwise.</returns>
    public bool GetValue(ref string commandText, out object output)
    {
        output = null;
                
        // Can't parse without intput.
        if (string.IsNullOrWhiteSpace(commandText))
            return false;

        // Get the first word.
        var word = commandText.TrimStart().Split(' ').First();

        // Set the output (color) based on the input.
        switch (word.ToLower())
        {
            case "red":
                output = Color.Red;
                break;
            case "green":
                output = Color.Green;
                break;
            case "blue":
                output = Color.Blue;
                break;
        }

        // Remove the word from the input and trim the start.
        if (output != null)
        {
            commandText = commandText.Substring(word.Length).TrimStart();
            return true;
        }

        return false;
    }

    #endregion
}

class AnyClass
{
    [Command("repeat")]
    private static void RepeatCommand(BasePlayer sender, [ParameterType(typeof(CustomCommandParameterType))]Color color)
    {
        // `/repeat red` prints `Hello!` in red.

        sender.SendClientMessage(color, "Hello!");
    }
}
```

Return Values
-------------

Permissions
-----------

Grouping Commands
-----------------

Default Values
--------------

Overloading Commands
--------------------

Ignore Case
-----------

Usage Message
-------------

Overriding Default Behavior
----------------------------
