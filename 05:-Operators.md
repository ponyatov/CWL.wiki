# 05: Operators

```Python
print( Frame('Hello') // Frame('World') << Frame('left') >> Frame('right') )
```

```Python
class Frame:

    ## `A[key]` get slot by name
    def __getitem__(self,key):
        return self.slot[key]
    ## `A[key] = B` set slot by name
    def __setitem__(self,key,that):
        self.slot[key] = that ; return self
    ## `A << B -> A[B.type] = B` set slot name as class name
    def __lshift__(self,that):
        self[that.type] = that ; return self
    ## `A >> B -> A[B.val] = B` set slot name as value
    def __rshift__(self,that):
        self[that.val ] = that ; return self
    ## `A // B -> A.push(B)` append as stack
    def __floordiv__(self,that):
        self.nest.append(that) ; return self
```
