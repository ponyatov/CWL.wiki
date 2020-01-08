# 04: `Frame`

```Python
class Frame:
    def __init__(self,V):
        self.type = self.__class__.__name__.lower()
        self.val  = V
        self.slot = {}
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
<frame:Hello> @7f90c6e09d30
        right = <frame:right> @7f90c6e09e80
        frame = <frame:left> @7f90c6e09e10
        0 : <frame:World> @7f90c6e09da0
```

* [[05: Operators]]
* [[06: Text Dump]]
* [[07: Graphical Plot]]
* [[08: metaLanguage]]
