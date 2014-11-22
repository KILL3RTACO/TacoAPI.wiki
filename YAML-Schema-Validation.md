TacoAPI includes a YAML Schema Validator. Schemas are similar to [Kwalify](http://www.kuwata-lab.com/kwalify/ruby/users-guide.01.html#schema).

# Schemas

There are numerous types that the validator can validate:

|    Java Type    | Type ID | Description | 
|-----------------|---------|-------------|
| `java.lang.String` |   `str`   | Represents a string |
| `java.lang.Integer` or `java.lang.Double` | `num` | Represents a number|
| `java.util.List` | list | Represents a generic list of items (without nested nodes) |
| `java.util.List<String>` | `list/str` | Represents a list of Strings |
| `java.util.List<Double>` | `list/num` | Represents a list of numbers/doubles |
| `com.kill3rtaco.api.config.yml.YamlNodeContainer` | `map` | Represents a list of nodes and their values
| `com.kill3rtaco.api.config.yml.YamlCollection` | `collection` | Represents a `YamlCollection` |

## Maps
Maps are essentially a list of nodes. 

| Option | Type | Required? | Description | Default |
|-|-|-|-|-|
| required | boolean | no | Determines whether the value is required or not | false |
| map | map | yes | Determines the nodes that are to be validated (Unknown nodes are ignored) |

### Example
```yml
os
  type: map
  map:
    potatOS:
      type: str
    glados:
      type: str
```

