A few years ago it was suggested to me that I should add 'menus' to Mineopoly, inventory screens where the items acted as buttons. This was a behavior I never even thought of, never *heard* of. I see now, however, that this behavior is used very often in larger servers with thousands of players (mainly mini-game servers).

The InventoryMenu interface is my way of abstracting that system. 

#What does an InventoryMenu Look Like?
`(//TODO: add a picture)` An InventoryMenu looks just like a regular inventory. However, this custom inventory acts a bit differently:
* *All* clicks within the top inventory are cancelled, to prevent players from moving things in or out of the top inventory
* When an item is clicked, code will be run, and the menu may be closed

# Making Sure InventoryMenus Work Properly
If you are using the TacoAPI Bukkit plugin, you don't need to worry, the plugin creates a Listener to handle it. If you aren't using the plugin (but still have all classes from `com.kill3rtaco.api.bukkit.menu`), then you can create a `new InventoryMenuListener()` and register events that way, e.g.:

```java
@Override
public void onEnable(){ //Your plugin's onEnable in Bukkit
    getServer().getPluginManager().registerEvents(new InventoryMenuListener(), this);
}
```

# Creating an InventoryMenu
You can either `extend` the `InventoryMenu` class, or create a new instance and and buttons to it. For simplicity sake, the following examples will not be extending, but rather new instances of the class.

## Buttons
Buttons are simply named items with lore. However, they are added to an `InventoryMenu` as `InventoryButtons`

##Adding Buttons
You add buttons to an `InventoryMenu` by setting its x and y position in the menu. The following example shows the different types of buttons:

```java
//create a new menu
//note that a menu cannot have a title longer than 32 characters, including color codes
InventoryMenu menu = new InventoryMenu("&eMy &aColorful &2Menu"); 

InventoryButton myButton = new InventoryButton(menu, new ItemStack(Material.COOKIE), "I Love Cookies");
myButton.setDescription("Admit it, you love cookies");

InventoryNumberedButton myNumberedButton = new InventoryNumberedButton(menu, new ItemStack(Material.COOKIE), "Cookie Jar", 5);
myNumberedButton.setDescription("You have %num cookies in your cookie jar");

InventoryToggleButton myToggleButton = new InventoryToggleButton(menu, new ItemStack(Material.COOKIE), new ItemStack(Material.SKULL), "Cookies or Death", true);
myToggleButton("You either love cookies, or you're dead: %state");
```

An `InventoryButton` is the basis of a button. Even if given an `ItemStack` with an amount greater than `1`, the amount will be set to `1`. This is because `InventoryNumberedButtons` are used to hold that value. 

An `InventoryNumberedButton` is used to hold a number value. This value is mutable, and can even be displayed in the title or description of a button with `%num`.

An `InventoryToggleButton` is used to toggle a state. Two `ItemStack`s are passed to the constructor: `on` and `off`. When an `InventoryToggleButton` is clicked, its state toggles, and the `ItemStack` used to represent it switches to `on` or `off`, respectively. Like an `InventoryNumberedButton`, the state can be displayed in the title or description with `%state`

##Showing the Menu to a Player
To show a menu to a player, you use the `showTo(Player)` method. For instance:

```java
InventoryMenu menu = new InventoryMenu("My lovely menu");

//add some buttons

menu.showTo(Bukkit.getPlayer("PinheadLarry"));

```

## Making the Buttons do Stuff
The `onClick(int, InventoryButtonRunnable)` method is used to make the buttons actually do things. The `InventoryButtonRunnable` that is passed is run when the button is clicked. It has two methods: `getPlayer()` to get the player who clicked the button, and `getButton()` to get the button that was clicked.

Here's an example, of a button that, when clicked, will display `"Do you like waffles?"` to the player:

```java
InventoryMenu menu = new Inventory("Pancakes and Waffles");

//yeah I know, the paper and "waffles" doesn't make sense.
InventoryButton waffles = new InventoryButton(menu, new ItemStack(Material.PAPER), "WAFFLES");

waffles.onClick(InventoryButton.LEFT_CLICK, new InventoryButtonRunnable(){

    @Override
    public void run(){
        sendClickerMessage("Do you like waffles?");
    }

});
```

The `int` parameter of `onClick(int, InventoryButtonRunnable)` is one or more bitwise flags from the `InventoryButton` class. `LEFT_CLICK` simply means that when the button is left clicked, the following runnable will be run. You can bitwise OR multiple flags to specify that any of the click types are allowed. For instance if `InventoryButton.LEFT_CLICK | InventoryButton.RIGHT_CLICK` was given, then the runnable will be run when the button is either left clicked or right clicked.

You can call `onClick(int InventoryButtonRunnable)` as many times as you want. This is useful if you want separate actions for each click type.

##Putting it all Together
(//TODO: FINISH)