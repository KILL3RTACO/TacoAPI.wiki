//TODO: come up with a nifty name

TacoAPI includes a YAML interface that can be used to create your own configuration files. It was created because, while it is nice, the Bukkit YamlConfiguration interface posed some issues.

# What Issues?
Well, in truth there aren't really any, unless you look at it from a bigger scale:
* The classes found in `org.bukkit.configuration` can only be used in a Bukkit plugin. It's a good interface, and there should be something similar for  use outside of Bukkit plugins.
* You cannot save the configuration with comments (you can add a header, but that's about it)
* There isn't support for Map Sequences (well, kinda. You have to get the list and do the casting yourself, which takes time). If you don't know what a sequence (list) of maps (nodes) looks like, here is an example: (it translates to `List<Map<String, Object>>` in Java)


```yml
people: 
  - first: Burnie
    last: Burns
    children:
    - JD
    - Teddy
  - first: Matt
    last: Hollum
```

These kinds of sequences are called Collections.

# Dependencies
Like most packages in TacoAPI, it is meant to be standalone (in the sense that no other part of the API is used). All that is required is SnakeYAML. It is up to you to add it to the classpath in whatever way you wish (for Bukkit plugins, it is already done for you)

# Features
* Abstraction layer over SnakeYAML
* Support for comments attached to nodes (comments can have multiple lines)
* Support for YAML Collections
* Extremely lenient casting and parsing of values
* Ability to load and render YAML data
* Support for [schema validation](YAML-Schema-Validation) simliar to 
[Kwalify](http://www.kuwata-lab.com/kwalify/ruby/users-guide.01.html#schema)

# YAML Documents
A YAML document is a document with YAML syntax. It is represented by the class `YamlDocument`.

## Deviation from SnakeYAML
`YamlDocument`s are the same as `Map`s, essentially. Therefore, values **must** be attached to nodes. This document, for example, would be properly parsed by SnakeYAML but wouldn't be valid for a `YamlDocument`:

```yml
- chocolate chip
- peanut butter
- oatmeal
```

A workaround for this is to simple attach the list to a node:

```yml
cookie_types:
  - chocolate chip
  - peanut butter
  - oatmeal
```

## Loading a YamlDocument
Loading a document is simple, just create a new instance of `YamlDocument`:
* `YamlDocument()` - An empty document
* `YamlDocument(File)` - Load a document from a file. (If the file does not exist, no information will be loaded, but it can still be saved to that location)
* `YamlDocument(InputStream)` - Load from an `InputStream`, Useful for remote files
* `YamlDocument(String)` - Load from raw YAML source
* `YamlDocument(Map<String, Object>)` - Load raw values into the document

### YAML Document Options
There are a few options you can set for a document, each of which defines a certain behavior:

|    Variable    | Description | Default |
|----------------|-------------|---------|
| `saveDefaults` | Whether the document should save defaults from `get*(String path, ... def)` methods | `true` |
|  `saveOnSet`   | Whether the document should be saved every time a value is set | `true` |
| `trueSynonyms` | Strings that are synonyms for true. If the value of a node is a String a matches any of the synonyms, the `getBoolean` or `asBoolean()` method will return true | `{}` |

You can edit these options with either of the two following methods:

Method 1:
```java
YamlDocument doc = new YamlDocument();
doc.options().saveDefaults = false;
```

Method 2:
```java
YamlDocument doc = new YamlDocument();
YamlDocumentOptions options = new YamlDocumentOptions();
options.saveDefaults = false;
doc.setOptions(options);
```

# YAML Nodes
A **node** in YAML, in lamen terms, is the "thing before the colon". For example in the document:

```yml
think:
  with: portals
  geek: Overlords
```

There are three (`3`) nodes, the root node, `think`, and its two child nodes `with` and `geek`.

Nodes can have a variety of different values. On such value that sets this system apart from others is the support for Collections (I'm not saying other system don't, just that it can take a while to do all the required casting). A collection is a list of maps, the equivalent to `List<Map<String, Object>>` in Java.

## Node Paths
Every node has a name; in the example above, those names were `think`, `with`, and `geek`. The path of a node can be determined with the following pseudo-code:

```plain
if(root)
    return name;
else
    return parent.getPath() + "." + name;
```

Where every node name is separated by a period (`.`). Therefore, in the example above, the path to `geek` would be `think.geek`. In Collections, the syntax is similar to the names of `.class` files when there are nested classes (i.e. `MyClass$1.class` or `MyClass$MyNestedClass.class`). Take this collection for example:

```yml
rooster_teeth:
  divisions:
  - name: RT Podcast
    cast:
    - name: Gus Sorola
      roles:
      - Ad Reader
      - Producer
   - name: Burnie Burns
   - name: Gavin Free
     roles:
     - Local British Person
  - name: Achievement Hunter
    cast:
    - name: Geoff Ramsey
      roles:
      - Gent
      - Boss
    - name: Ray Narvaez Jr
      roles:
      - Lad
      - Local Best-Person-At-Video-Games
# etc, etc
```

Because collections aren't just lists, we need some way to determine the location of the nodes within the collection. This done by using a `$` to determine the index in the list. For instance, the value at `rooster_teeth.divisions.$0.name` is `RT Podcast`.

**Note**: *You cannot get the value of node within a collection using the `$` selector via getNode(). You should also refrain from naming a node to have a dollar sign to prevent confusion*

# YamlCollections
A `YamlCollection` is essentially a `List<Map<String, Object>>`. However, to make collections more manageable, they have been simplified into two classes: `YamlCollection` and `YamlCollectionEntry`. A `YamlCollection`, if you haven't already guessed, is a list of `YamlCollectionEntry`s.

Java:
```java
YamlDocument myDocument = new YamlDocument();
YamlCollection myCollection = new YamlCollection();
myDocument.set("gels", myCollection);

YamlCollectionEntry blueGel = myCollection.newEntry();
blueGel.set("color", "blue");
blueGel.set("property", "moreJump");

YamlCollectionEntry orangeGel = myCollection.newEntry();
orangeGel.set("color", "orange");
orangeGel.set("property", "moreSpeed");

YamlCollectionEntry whiteGel = myCollection.newEntry();
whiteGel.set("color", "white");
whiteGel.set("property", "morePortalSpace");
```

When saved, this is the resulting document:

```yml
gels:
  - color: blue
    property: moreJump
  - color: orange
    property: moreSpeed
  - color: white
    property: morePortalSpace
```

# Extreme Leniency
Extreme Leniency is the term I use to describe the behavior of a `YamlDocument` converting object to the appropriate value. For instance, because `int`s can be converted to `double`s and vice-versa, there is no `isInt()` or `isDouble()` method. Rather, there is `isNumber()`. It also possible for numbers to be converted from a hexadecimal string. If the document sees that a string follows the [RegEx](http://en.wikipedia.org/wiki/Regular_expression) `0x[0-9a-fA-F]+` (the same pattern used in Java), then the string can be converted to an integer. For example, if the value of a node is the string `0xFF`, then it can be converted to the int `255`.

There's also no `isString()` or `isBoolean()` methods. This is because these methods would always return true, therefore it is redundant to include them. All values are technically Strings, and all values can be converted to a boolean. The latter may seem odd, so I'll explain. Booleans are essentially a string, a string that doesn't equal `"true"` is false. Because all values are strings, all values can then be converted to a boolean. The `trueSynonyms` variable in `YamlDocumentOptions` can be used to set synonyms for true, if the string value of a node equals (ignoring case) `"true"` or any value in the `trueSynonyms` array, then the result is `true`:

Java:
```java
YamlDocument myDocument = new YamlDocument();
myDocument.options().trueSynonyms = new String[]{"yes", "allow"}

myDocument.set("test1", true)
myDocument.set("test2", "YES");
myDocument.set("test3", "allow");
myDocument.set("test4", "always");

System.out.println(myDocument.getBoolean("test1"));
System.out.println(myDocument.getBoolean("test2"));
System.out.println(myDocument.getBoolean("test3"));
System.out.println(myDocument.getBoolean("test4"));
```

Output:
```plain
true
true
true
false
```

# For Bukkit
TacoAPI for Bukkit includes a class called `BukkitYamlDocument`, which has a few extra methods to get `Location`s, `Color`s, and simple `ItemStack`s. (A simple ItemStack is an ItemStack with no ItemMeta set). 

## Extreme Leniency
*Extreme Leniency* goes even further with a `BukkitYamlDocument`. Objects can be saved in a compact or expanded format. The compact format saves the object in a singular string, while the expanded format uses nodes to save specific values.

Java:
```java
YamlDocument document = new YamlDocument();

document.set("itemstack.compact", new ItemStack(Material.STONE, 1), SaveType.COMPACT);
document.set("itemstack.expanded", new ItemStack(Material.STONE, 1), SaveType.EXPANDED);
document.setComment("itemstack", "ItemStack - Stone");

document.set("color.compact", Color.WHITE, SaveType.COMPACT);
document.set("color.expanded", Color.WHITE, SaveType.EXPANDED);
document.setComment("color", "Color - White");

document.set("location.compact", new Location(null, 33, 0, 6, (float) 0, (float) 90), SaveType.COMPACT);
document.set("location.expanded", new Location(null, 33, 0, 6, (float) 0, (float) 90), SaveType.EXPANDED);
document.set("location", "Location - 33, 0, 6, yaw: 0, pitch: 90");
```

When the document is saved, it will look this:

YAML:
```yml

# ItemStack - Stone
itemstack
  compact: 1:0 1
  expanded:
    id: 1
    damage: 0
    amount: 1

# Color - White
color
  compact: 0xFFFFFF
  expanded:
    r: 255
    g: 255
    b: 255

#Location - 33, 0, 6, yaw: 0, pitch: 90
location
  compact: 33 0 6 0 90
  expanded:
    x: 33
    y: 0
    z: 6
    yaw: 0
    pitch: 90
```

Colors can only be retrieved if they are an `int`, but they can also be retrieved if the value of the node is a string following the format `{RED} {GREEN} {BLUE}` with each parameter being an integer.