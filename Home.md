Welcome to the TacoAPI wiki!

Please note that while there isn't any code available in the repository at the moment, you can still view the wiki for examples on how the code will be used.

#Features
Some notable features of TacoAPI include (but are not limited to):
* [Command-Handling](Command Handling)
* [https://github.com/KILL3RTACO/TacoAPI/wiki/Command-Handling#tab-completion](Tab Completion) for Command Handling [Bukkit only]
* [https://github.com/KILL3RTACO/TacoAPI/wiki/Command-Handling-with-RabbitMQ])(Some RabbitMQ integration) to run commands cross-server
* [https://github.com/KILL3RTACO/TacoAPI/wiki/InventoryMenus)[Custom Inventory Menus) (like that of the CreateYourOwnMenus plugin) [Bukkit only]
* [https://github.com/KILL3RTACO/TacoAPI/wiki/Databasing-with-MySQL](Abstracted MySQL Database interface)
* Pagination
* PageViewers (uses Pagination)
* Built-in TacoSerialization [Bukkit only]
* Built-in TBukkit

Note that some features, like the database api and command handling core, can be used outside of Bukkit plugins 

If you want to use bits and pieces of TacoAPI in your own project, Bukkit or otherwise, that's fine, but I have a few rules:
* Unless you know for sure there won't be a namespace issue (for instance, if it's not a Bukkit plugin), then make sure the packages are renamed so there won't be any conflict.
* Make sure you now the dependencies of some of the classes. For instance, TacoSerialization uses the `org.json` package for JSON, not `json-simple`.
* Credit me somehow :heart: Even if it's as simple as "This plugin/project uses part of TacoAPI by KILL3RTACO", or something similar.
* And finally, use it responsibly. This collection of utilities was not designed to aid in the creation of malicious software.