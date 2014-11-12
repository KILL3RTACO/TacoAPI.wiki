RabbitMQ allows messages to be sent from a client to any client listening to the same server. A simple implementation is included in TacoAPI to allow commands to be sent from one plugin to another.

## Why is it Useful?
Cloud Servers. 'nuff said. Cloud servers need a way to communicate to one-another sometimes, RabbitMQ is a way to do that.

## What do I need to make it work?
1. A [RabbitMQ Server](http://www.rabbitmq.com/download.html)
2. The RabbitMQ Client jar, locates in this [.zip archive](). Once downloaded, put the `rabbitmq-client.jar` file in the `<plugins/TacoAPI/lib>` folder (do **not** rename the jar). If the folder doesn't exist, create it.
3. Edit the `rabbitmq.host` key in TacoAPI's config. (default is localhost)

### Example
The minecraft server `mc.imdeity.com` (shameless plug :wink:) is a cloud server. There are many specialized servers, however players can still chat and see messages from players that are not on the same server as them.

## Creating a Command Receiver
RabbitMQ messages sent from TacoAPI can be received and parsed as commands. These commands are not as complex as Bukkit commands, however it still uses the core system for command handling. (See [Command-Handling](Command-Handling) for more info)

```java
@ParentCommand("rabbit")
@Command(name="message", desc="Print a message received from the RabbitMQ server")
```

You can use the `SimpleCommandManager` class to register these simpler commands. Commands are handled just like you would handle a Bukkit command, except you don't have extra methods like getting the sender or a player from an argument.

## Sending a RabbitMQ Message
To send a command to the RabbitMQ server, use the `TRabbit` class:

`TRabbit.sendCommandMessage(String command)`

## Example - Broadcast Message to all Servers
Let's say we want to make a plugin that can broadcast a message to all Bukkit servers connected to the same RabbitMQ server.

### 'Sending' Command
First we need to make the command to send the message:

```java
@Command(name = "broadcast", args="<message>", desc="Broadcast a message to all servers")
@BukkitCommand(console = true)
public void broadcast(BukkitCommandContext context){
    String message = context.getJoinedArgs();
    TRabbit.sendCommandMessage("broadcast-all " + message);
}
```

In order to prevent confusion, I made the name of the 'receiving' command `broadcast-all` instead of `broadcast`, that way the two commands can be differentiated.

### 'Receiving' Command
The 'receiving' command is not a Bukkit command. Rather, it is a mere simpler form.

```java
@Command(name="broadcast-all", desc="")
public void broadcastAll(CommandContext context){
    new TChat("").broadcast(context.getJoinedArgs(), false);
}
```

You then add this command to a `SimpleCommandManager` (or any class implementing `TCommandManager`) and then add that same command manager to the `TRabbit` class:

```java
SimpleCommandManager commands = new SimpleCommandManager();
commands.reg(MyRabbitCommands.class);
TRabbit.registerCommandManager(commands);
```

Let's name this plugin 'Broadcast'

As long as the 'Broadcast' plugin is installed on each server, you can type `"broadcast Taco likes cookies"` in the console and every player on every server connected to the RabbitMQ server will see the message `"Taco likes cookies"`.