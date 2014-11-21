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

//TODO: explanation of features + code