# 06: Frame Graph Text Dump

```Python
class Frame:

    def __repr__(self): return self.dump()

    ## full tree-form text dump
    def dump(self,depth=0,prefix=''):
        # header
        tree = self._pad(depth) + self.head(prefix)
        # infinitive recursion block
        if not depth: Frame.dumped = []
        if self in Frame.dumped: return tree + ' _/'
        else: Frame.dumped.append(self)
        # slot{}s
        for i in self.slot:
            tree += self.slot[i].dump(depth+1,prefix='%s = '%i)
        # nest[]ed
        idx = 0
        for j in self.nest:
            tree += j.dump(depth+1,prefix='%s : '%idx) ; idx += 1
        # subtree
        return tree

    ## short form `<T:V>` header dump
    def head(self,prefix=''):
        return '%s<%s:%s> @%x' % (prefix, self.type, self._val(), id(self))

    ## tree padding
    def _pad(self,depth):
        return '\n' + ' '*4 * depth

    ## special `val` representation for dumps
    def _val(self):
        return self.val
```