# 08: `metaL`anguage

`metaL` is a special DSL which targets on manipulating frame graphs. Some samples:

```Python
# file: hello.cwl
# line comment

Hello // World << left >> right .
```

## It is implemented by using [PLY library](https://www.dabeaz.com/ply/)

```Python
import ply.lex  as lex
import ply.yacc as yacc
```

### Lexer

```Python
tokens = ['symbol','operator']

t_ignore = ' \t\r\n'
t_ignore_COMMENT = '\#.*'

def t_operator(t):
    r'(//|<<|>>|\.)'
    return Operator(t.value)

def t_symbol(t):
    r'[^ \t\r\n\#]+'
    return Symbol(t.value)

def t_ANY_error(t): raise SyntaxError(t)

lexer = lex.lex()
```

### Parser

```Python
```

### Interpreter

```Python
def INTERP(SRC):
    lexer.input(SRC)
    while True:
        token = lexer.token()
        if not token: break
        print(token)
```
```
<symbol:Hello> @7f642c5c1080

<operator://> @7f642c8aa630

<symbol:World> @7f642c8aa668

<operator:<<> @7f642c8aa5c0

<symbol:left> @7f642c8aa550

<operator:>>> @7f642c8aa668

<symbol:right> @7f642c8aa6a0

<operator:.> @7f642c8aa5f8
```

### [[09: System Startup]]

```Python
for infile in sys.argv[1:]:
    with open(infile) as src:
        INTERP(src.read())
```
