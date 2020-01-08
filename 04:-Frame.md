# 04: `Frame`

```Python
class Frame:
    def __init__(self,V):
        # class/type tag
        self.type = self.__class__.__name__.lower()
        # scalar value: frame name, string/number,..
        self.val  = V
        # slot{}s = attrbites = string-keyed associative array = dictionary
        self.slot = {}
        # nest[]ed = ordered container = vector = stack
        self.nest = []
```

* `type` type/class tag rendered as low-cased class name
* `val` = value scalar: frame name, string/number
* `slot` = `slot{}s` = attributes, string-keyed associative array points to other frames
* `nest` = `nest[]ed` elements, ordered container

Multiple frames, grouped together by references in `slot{}` and `nest[]`, form [object (hyper)graph](https://en.wikipedia.org/wiki/Object_graph) which can be viewed as knowledge database supports both object and (hyper)graph approaches in data management and transformations.

To create and modify frame graphs we can use Python as the implementation language, and also can define some [[DSL|08: metaLanguage]] which will hide unnecessary syntax glitches:

```Python
print( Frame('Hello') // Frame('World') << Frame('left') >> Frame('right') )
```
```
<frame:Hello> @7efc49eb0d68
    frame = <frame:left> @7efc49eb0e48
    right = <frame:right> @7efc49eb0eb8
    0 : <frame:World> @7efc49eb0dd8
```

* [[05: Operators]]
* [[06: Frame Graph Text Dump]]
* [[07: Graphical Plot]]
* [[08: metaLanguage]]
