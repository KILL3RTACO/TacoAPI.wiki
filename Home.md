Welcome to the TacoAPI wiki!

Please note that while there isn't any code available in the repository at the moment, you can still view the wiki for examples on how the code will be used.

#Features
Some notable features of TacoAPI include (but are not limited to):
* [Command Handling](Command-Handling)
* [Tab Completion](https://github.com/KILL3RTACO/TacoAPI/wiki/Command-Handling#tab-completion) for Command Handling [Bukkit only]
* [Some RabbitMQ integration](https://github.com/KILL3RTACO/TacoAPI/wiki/Command-Handling-with-RabbitMQ) to run commands cross-server
* [Custom Inventory Menus](https://github.com/KILL3RTACO/TacoAPI/wiki/InventoryMenus) (like that of the CreateYourOwnMenus plugin) [Bukkit only]
* [Abstracted MySQL Database interface](https://github.com/KILL3RTACO/TacoAPI/wiki/Databasing-with-MySQL)
* Pagination
* PageViewers (uses Pagination)
* Built-in TacoSerialization [Bukkit only]
* Built-in [TBukkit](TBukkit)

Note that some features, like the database api and command handling core, can be used outside of Bukkit plugins 

If you want to use bits and pieces of TacoAPI in your own project, Bukkit or otherwise, that's fine, but I have a few rules:
* Unless you know for sure there won't be a namespace issue (for instance, if it's not a Bukkit plugin), then make sure the packages are renamed so there won't be any conflict.
* Make sure you now the dependencies of some of the classes. For instance, TacoSerialization uses the `org.json` package for JSON, not `json-simple`.
* Credit me somehow :heart: Even if it's as simple as "This plugin/project uses part of TacoAPI by KILL3RTACO", or something similar.
* And finally, use it responsibly. This collection of utilities was not designed to aid in the creation of malicious software.