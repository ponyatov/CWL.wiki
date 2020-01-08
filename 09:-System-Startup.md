# 09: System Startup

The most simple variant of the system startup is reading and running all files given from the command line as `metaL` scripts in sequence. This startup sequence is used on the CWL system [[bootstrap written in Python|02: Why Python for CWL bootstrap]].

```Python
for infile in sys.argv[1:]:
    with open(infile) as src:
        INTERP(src.read())
```
