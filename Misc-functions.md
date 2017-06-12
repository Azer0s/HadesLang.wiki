## Comments
At the moment only single line comments
```cs
//This is a comment
```

## Nested methods
method1:[method2:parameters]

**Examples**
```vb
foo as num reachable = 12
out:[uload:foo]
```

## Concatenate words
word1 + word2

**Examples**
```vb
foo as word reachable = 'Hello '

out:{foo} + 'world'
out:'How ' + 'are ' + 'you?'
```

## Return a value
```vb
put {varname}
```

## Stop execution of a script file
```vb
stopExec
```

## Stop execution of loop
```vb
break
```

## Clear console
```vb
clear
```

## Prevent the Interpreter from deleting variables a script created
```vb
eraseVars:0
```

## Get data type from data
dtype:data

**Examples - Console**
```vb
dtype:[rand:void]
```

***

**Examples - Script**
```vb
out:[dtype:[rand:void]]
```

## Assign a non word to a word
{wordvariable} = out:{nonword}
<br>
**Examples**
```vb
foo as word reachable = out:3+7
foo as word reachable = out:[true or false]
```

## Calling a method in an object
{objectname}->{methodname}:{parameters}

If there are no input parameters, parameters is void
<br>
**Examples**
```vb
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

```vb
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
```vb
exit:0
```