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
* Support for [YAML-Schema-Validation](schema validation) simliar to 
[Kwalify](http://www.kuwata-lab.com/kwalify/ruby/users-guide.01.html#schema)

//TODO: explanation of features + code