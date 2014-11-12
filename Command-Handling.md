The command handling system in TacoAPI was inspired by (and very much resembles) that of sk89q's (the creator of WorldEdit) command handling system. An example of commands being registered can be seen [here](https://github.com/sk89q/WorldEdit/blob/master/src/main/java/com/sk89q/worldedit/command/GeneralCommands.java#L51).

# Creating Commands
The command handling system (at its core) is very basic. This is to allow for the system to be used in other programs aside from Bukkit. However, there is a Bukkit implementation to make command handling for Bukkit plugins way easier.

## Commands and Simple Commands
Before we continue, let's discuss the difference between a command and a 'simple' command.

A command follows the pattern of `/<parent> <name> <arg0> <arg1> ... <argn>`, where `name` does not actually count as an argument, its the name of the command. Everything afterwards is passed as an argument. This is a common technique in Bukkit plugins, to use one actual command (the thing with the `/`), which I like to call a subcommand system. However, some programmers prefer to make one command for every feature/action their plugin supports, so there is support for that too, this is called a simple command.

A simple command follows the pattern of `/<name> <arg0> <arg1> ... <argn>`. In this case, everything that Bukkit would consider as an argument to the command are passed as arguments.

### Examples
I tend to use a subcommand system. So as an example of that system system I'll use a few examples from Mineopoly:

`/mineopoly buy 1`

In this example, `mineopoly` is the 'parent' and `buy` is the name of the command. `1` is passed as an argument. However, you don't always need an argument to be passed. For instance:

`/mineopoly roll`

This command doesn't take any arguments. In fact, all arguments are ignored.

For simple commands, let's use a chat plugin as an example.

`/trade anyone have any cake?`

`trade` is the name of the command here. `anyone` is the first argument, at index 0, `have` is the second, and so on.

## Code
If you are familiar with registering events with Bukkit, you're already on the right track. All you need is a method with a few annotations (see below). The method should have a signature like this:

`public void myCommandName(BukkitCommandContext context)`

However the name of the method and the `BukkitCommandContext` variable is, of course, up to you.

Here's a list of required annotations:
* `@Command` - Holds the name, aliases, description, etc. of the command.
* `@BukkitCommand` - Holds which type of command senders can run the command, its permission, and a few other neat tricks

However, these annotations may also be useful:
* `@ParentCommand` - Holds the name of the command's parent
* `@CommandHelp` - Holds a string that will be displayed when the command sender wants help for that command
* `@TabCompletionLists` and/or `@TabCompletionListsLiteral` - used for tab completion (explained later)

### Explanation of Annotations
`@ParentCommand` - This is required for regular commands. It takes a single string, this is the same string when you are adding commands in the plugin.yml (not any of its aliases)
`@Command` - This holds a few different variables:
* name - The name of the command (string) [Required]
* aliases - Aliases for the command. Any string along with the value of `name` will trigger the command. Note that this functionality will not work for simple commands.
* args - The arguments for the command, to be displayed when a help command is run. Required arguments should be enclosed in greater than and less than signs (`<` and `>`), and optional arguments should be enclosed in square brackets (`[` and `]`)
* desc - A description of what the command does [Required]
`@BukkitCommand` - This holds a few different variables:
* player, console, commandBlock, and minecart - Set any of these to true to allow the corresponding types of command senders to run the command. By default, only players can run commands
* async - Set this to true to make the command by run in an asynchronous BukkitRunnable. It is the programmers's job to follow Bukkit's thread-safe guidelines. Default: `false`
* invisible - Set this to true to hide the command from help listing. This is useful if you want a hidden command that can still be run. Note that this may not work for simple commands. Default: `false`
* perm - The permission required to run the command. Default: empty string

### Simple Command - Chat
Let's take that example of a simple command earlier: `/trade anyone have any cake?`

```java
@Command(name="trade", args="<message>", desc="Send a message to the trade channel")
@BukkitCommand
public void tradeChat(BukkitCommandContext context){
    Player sender = context.getPlayer();
    //getJoinedArgs() can be used to get all arguments joined into one string, separated by a space
    String message = context.getJoinedArgs();
    TradeChannel.sendMessage(sender, message);
}
```

### Regular Commands - Examples
Regular commands are a bit more advanced, that is, you can do more with them.

#### A Number as the Name
There are certain situations where a number as the commands name is useful. As an example, I'll take a command from ItemMail:

`/im 1`

`1` isn't actually the name of the command, however any integer given will trigger the command. This can be implemented with the following code:

```java
@ParentCommand("im")
@Command(name="#", desc="View your ItemMailbox")
@BukkitCommand
public void im(BukkitCommandContext context){
    int page = context.getInteger(0);
    //open page #
}
```

With the above code, if a player where to type `/im 1`, the first page of their mailbox would be shown. In this case, where `#` is the name of the command, the first argument is the number that was typed, instead of the normal behavior.

The above can also be used for `doubles`. For this, you would use `#.#` as the name instead:

```java
@Command(name="#.#", desc="Something with doubles")
``` 

#### Async Commands
Commands can also be run asyncronously. To do this, set the `async` flag in the `@BukkitCommand` annotation to `true`.

```java
@ParentCommand("async")
@Command(name="mysql-stuff", desc="Do some MySQL stuff")
@BukkitCommand(async = true)
public void mysqlStuff(BukkitCommandContext context){
    MySQL.doStuff();
}
```

#### Invisible Commands
There may be cases where you don't want a command to be seen in the help listing. This can be achieved by setting the `invisible` flag in the `@BukkitCommand` annotation to `true`.

```java
@ParentCommand("cookies")
@Command(name="none", desc="Tell everything you don't like cookies (how dare you!)")
@BukkitCommand(invisible = true)
public void none(BukkitCommandContext context){
    chat.broadcast("&e" + context.getPlayerName() + " doesn't like cookies!");
}
```

### Tab Completion
TacoAPI includes a dynamic tab-completion system that can be added to commands. This is done by creating lists, registering those lists, then adding those lists to the command method via an annotation.

#### Creating Lists
Creating tab completion lists is similar to creating commands. All you need is a method that takes a single `String` parameter, with a `@TabCompletionList` attached.

```java
@TabCompletionList("MyPlugin.tcl.myList")
public void myList(String str){
    List<String> valid = new ArrayList<String>();
    //cookies is a list of cookie types
    for(String s : cookies){
        if(s.toLowerCase().startsWith(str.toLowerCase())
            valid.add(s);
    }
    return valid;
}
```
`@TabCompletionList` takes a single `String` parameter, the id of the list. Usually, this is in the form of `{PLUGIN_NAME}.tcl.{LIST_NAME}`. The method it is attached to also takes a single `String` parameter, this is the incomplete word that needs to be completed. This is why there is a `.startsWith()` call. `.toLowerCase()` is used to ignore the casing of the words, they can be removed if you so wish.

The following lists are included with TacoAPI, you don't to make them yourself:
* `TacoAPI.TCL_ALL_ITEM_NAMES` - A list of material names as well as `DisplayName`s (from `ItemUtils`) and their aliases, all lowercase.
* `TacoAPI.TCL_DISPLAY_NAMES` - A list of `DisplayName`s and their aliases
* `TacoAPI.TCL_ENCHANTMENT_NAMES` - A list converted from the values of the `ItemUtils.EnchantDisplayName` enum
* `TacoAPI.TCL_ENTITY_TYPES` - A list converted from the values of the `EntityType` enum
* `TacoAPI.TCL_MATERIALS` - A list converted from the values of the `Material` enum
* `TacoAPI.TCL_PLAYER_NAMES` - A list of players currently online
* `TacoAPI.TCL_WORLD_NAMES` - A list of world names

#### Registering Lists
Registering lists is also similar to registering commands:

```java
//commands is an instance of BukkitCommandManager
commands.regTabCompletionLists(MyLists.class);
```

#### Adding Lists to Commands
The `@TabCompletionLists` is used to add the lists to the commands. It takes a `String[]` array, with each element being the id of a list, corresponding the arguments' index. There's no way I can explain that with words, so here's some an example:

```java
//...
@Command(name="player-cookies", args="<player> <cookie-type>", desc="Assign a cookie to a player")
@TabCompletionLists({TacoAPI.TCL_PLAYER_NAMES, MyLists.COOKIES})
//...
```
Because the `<player>` argument is at index 0, the 0th index of the array is the player names list. For this same reason, `MyLists.COOKIES` corresponds to the `<cookie-type>` argument.

##### Using Literal Lists
Sometimes a command argument is limited to what it can be, and is unique to that command. For this, you can use the `@TabCompletionListsLiteral` annotation. It's similar to `@TabCompletionLists`, but instead of giving an array of list ids, you give a list of lists, with each list being an option separated by a comma (`,`):

```java
//...
@Command(name="star-trek-or-wars", args="<star-trek/star-wars>" desc="Do you like Star Wars or Star Trek better?")
@TabCompletionListsLiteral({"star-trek,star-wars"})
//...
```

With this, a list will be added with its contents being `"star-trek"` and `"star-wars"`.

#### What if I Don't want an Argument to be Tab-Completed?
Simple, use an empty string:

```java
@TabCompletionLists({"", TacoAPI.TCL_PLAYER_NAMES})
```

or

```java
@TabCompletionLists({"", "jennifer-lawrence,katniss-everdeen"})
```