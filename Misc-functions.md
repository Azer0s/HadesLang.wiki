## Nested methods
method1:[method2:parameters]

**Examples**
```
foo as num reachable = 12
out:[uload:foo]
```

## Concatenate words
word1 + word2

**Examples**
```
foo as word reachable = 'Hello '

out:{foo} + 'world'
out:'How ' + 'are ' + 'you?'
```

## Return a value
```
put {varname}
```

## Stop execution of a script file
```
stopExec
```

## Stop execution of loop
```
break
```

## Clear console
```
clear
```

## Prevent the Interpreter from deleting variables a script created
```
eraseVars:0
```

## Get data type from data
dtype:data

**Examples - Console**
```
dtype:[rand:void]
```

***

**Examples - Script**
```
out:[dtype:[rand:void]]
```

## Assign a non word to a word
{wordvariable} = out:{nonword}
<br>
**Examples**
```
foo as word reachable = out:3+7
foo as word reachable = out:[true or false]
```

## Calling a method in an object
{objectname}->{methodname}:{parameters}

If there are no input parameters, parameters is void
<br>
**Examples**
```
func print[]
    out:'foo'
endfunc

func printWord[word w,num a]
    a as num closed = 0

    asLongAs[a not b]
        out:{param.w}
        a = {a} + 1
    endAsLongAs
endfunc
```

```
a->print:[void]
a->printWord:['bar',2]
```
## Loading other scriptfiles

load {filename} - Loads and executes the file as a script.
<br>
load {filename} as {varname} - Loads the script and puts it into a variable.

**Examples**
```
load:‘Helloworld.hades‘ 
load:'Helloworld.hades‘ as a
a->print:void

```

## Exiting a program
exit:{exitcode}
<br>
**Examples**
```
exit:0
```