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

## Dump variables
```
dumpVars:{num|dec|word|binary|all}
```

## Get datatype of a variable
type:{varname}
<br>
**Examples - Console**
```
foo as num reachable

type:foo
```

***

**Examples - Script**
```
foo as num reachable
bar as word reachable

out:[type:bar]
```

## Unload variables
**Examples**
```
uload:foo
```