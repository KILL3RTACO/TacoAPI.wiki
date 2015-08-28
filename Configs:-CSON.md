I only realized the power CoffeeScript and CSON after I started using [the Atom editor](//atom.io).

#What is CSON?
CSON stands for CoffeeScript Object Notation. It's a simplified version of JSON inspired by YAML.

#Does TacoAPI have a CSON parser?
Yes. It supports the normal features that CSON boasts:

* Comments (line and block)
* Block strings
* Optional commas (but commas can still be used to define multiple key/value pairs or values on one line.

As well as some other things I decided to add:

* Keylists (keys separated by commas before the value definition, this may be part of CSON normally but I am unsure)
* Variables
* Extending keys if they already exist

# Keylists
A value can be attached to multiple keys. When this happens, each key is assigned that value.

CSON:
```coffee
'i like', 'she likes', 'he likes': 'cookies'
```

JSON:
```json
{
  "i like": "cookies",
  "she likes": "cookies",
  "he likes": "cookies"
}
```

# Variables
Variables are defined in a top level object with the name '$_'. Every key in that object is a variable, and an be accessed when a value is a string that matches a variable name preceded by a '$'.

CSON:
```coffee
'$_':
  'myString': 'this is my awesome string'
  'myObject':
    'likes': ['cookies', 'games']
    'dislikes': ['school', 'reading']
'string': '$myString'
'object': '$myObject'
```

JSON:
```json
"string": "this is my awesome string",
"object": 
  "likes": ["cookies", "games"],
  "dislikes": ["school", "reading"]
```

# Extension
When a key already exists, the parsed will attempted to be added to that key.

CSON:
```coffee
'replace me': true
'replace me': false
'add to me': ['bleep']
'dont extend me', 'extend me':
  'rawr': '<3'
'extend me':
  'dinos': 'have tiny arms'
'add to me': ['bloop']
```

JSON:
```json 
{
  "replace me": false,
  "add to me": ["bleep", "bloop"],
  "dont extend me": {
    "rawr": "<3"
  },
  "extend me": {
    "rawr": "<3",
    "dinos": "have tiny arms"
  }
}
```

#Comments
When the parser comes across a comment, the line(s) are ignored. Line comments are lines that start with '#' while block are started (and ended) with '###'.

CSON:
```coffee
#This is a comment
### This is the start of a block comment
woo
yipee
this is the end of a block comment
###
```

#Block strings
Block strings in CSON allow you to create really long strings. They are started with triple quotes (either ''' or """)

CSON:
```cofeee
'string': '''
This is my awesome string. I don't need to escape any sort of quoting character.

Blank lines are treated as if they weren't there.
Thanks for all the fish
'''
```

JSON:
```json
{
  "string": "This is my awesome string. I don't need to escape any sort of quoting character. Blank lines are treated as if they weren't there. Thanks for all the fish"
}
```