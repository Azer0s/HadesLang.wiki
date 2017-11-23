## Creating variables

**Datatypes**
- word
- num
- dec
- bit
- object

**Access modifier**
- closed
- reachable
- reachable_all

**Examples**
```vb
foo as num closed = 10+8
bar as bit reachable = $foo is 18 or false
a as object closed
```

## Use variables
**Examples**
```vb
$foo + 10
$foo is 28
with 'fib.hades' as a
```

## Creating arrays

**_Object arrays are not possible at the time_**

**Examples**
```vb
foo as num[*] closed = {1,2,3,4,5,6,7,8,9}
bar as word[*] reachable = {'Hello world','Hi from hades'}
```

## Use arrays
**Examples**
```vb
$bar[1]
$foo[2] + 2
```

## Simple creation

With both arrays and normal variables, the access modifier can be left out. 
<br>
The access modifier for variables without explicit modifier is `closed`.

**Examples**
```vb
a as num = 22
b as bit = true
c as num[*] = {1,2,3,4,5}
```

## Unspecified datatype
In Hades, it is possible to create variables without a datatype.
<br>
As soon as the variable is assigned, it gets the datatype of the data to assign.

**Examples**
```vb
a as *
a = 22

b as * = 'Hello world'

c as *
```

## Raw

_Gets raw data from word_

**Examples**
```vb
a as bit closed = raw:[in:[]]
b as num closed = raw:['32']
```

## Check if variable exists
**Examples**
```vb
exists:foo
```

## Get datatype of a variable
**Examples**
```vb
foo as num reachable
type:foo
```

## Unload variables
**Examples**
```vb
uload:foo
uload:all //unloads all variables of owner
```

## Dump variables
Only available in console mode or if _writeSettings_ is set to _true_ (in `Interpreter.InterpretLine`)

```vb
dumpVars:{num|dec|word|bit|all}
```