# 0A: Graph Evaluation

Evaluation computes graph value by applying recursive `.eval()` method for every nested element, dependent on the type of node inherited from the base `Frame` class.

```Python
class Frame:
    # generic Frame is unevaluatable
    def eval(self): raise NotImplementedError(self)
```

```Python
class Primitive(Frame):
    # the main property of all primitive types: its value is itself
    def eval(self): return self
```

```Python
class Operator(Active):
    def eval(self):
        if self.val == '//':
            return self.nest[0].eval() // self.nest[1].eval()
        if self.val == '>>':
            return self.nest[0].eval() >> self.nest[1].eval()
        if self.val == '<<':
            return self.nest[0].eval() << self.nest[1].eval()
        raise NotImplementedError(self)
```
