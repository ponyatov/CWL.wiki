# 08: `metaL`anguage

`metaL` is a special DSL which targets on manipulating frame graphs. Some samples:

```Python
# file: hello.cwl
# line comment

Hello // World << left >> right
```

Unevaluated AST graph:

```
<operator:>>> @7f1cc5792048
    0 : <operator:<<> @7f1cc577ce80
        0 : <operator://> @7f1cc577ccc0
            0 : <symbol:Hello> @7f1cc577cba8
            1 : <symbol:World> @7f1cc577cda0
        1 : <symbol:left> @7f1cc577cf28
    1 : <symbol:right> @7f1cc5792080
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
    r'(//|<<|>>)'
    t.value = Operator(t.value) ; return t

def t_symbol(t):
    r'[^ \t\r\n\#]+'
    t.value = Symbol(t.value) ; return t

def t_ANY_error(t): raise SyntaxError(t)

lexer = lex.lex()
```

### Parser

```Python
precedence = [
    ('left', 'operator'),
]

def p_REPL_none(p):
    ' REPL : '
def p_REPL_ex(p):
    ' REPL : REPL ex '
    print(p[2])
def p_ex_sym(p):
    ' ex : symbol '
    p[0] = p[1]
def p_ex_op(p):
    ' ex : ex operator ex '
    p[0] = p[2] // p[1] // p[3]

def p_error(p): raise SyntaxError(p)

parser = yacc.yacc(write_tables=False,debug=False)
```

### Interpreter

```Python
def INTERP(SRC): parser.parse(SRC)
```

### [[09: System Startup]]

```Python
for infile in sys.argv[1:]:
    with open(infile) as src:
        INTERP(src.read())
```

### [[0A: Graph Evaluation]]
