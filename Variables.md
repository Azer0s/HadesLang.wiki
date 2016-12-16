## Creating variables

(variable name) as (num|dec|word|binary) (reachable|reachable_all|closed) (=assignment)?

**Examples**
```
foo as num closed = 10+8
bar as binary reachable = [{foo} is 18 or false]
```

## Use variables
{varname}

**Examples**
```
[{foo} + 10]
[{foo} is 28]
```

## Check if variable exists
**Examples**
```
exists:foo
```

## Unload variables
**Examples**
```
uload:foo
```