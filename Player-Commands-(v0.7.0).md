- [Introduction](#introduction)
- [Decorating Methods](#decorating-methods)
- [Custom Command Class](#custom-command-class)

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