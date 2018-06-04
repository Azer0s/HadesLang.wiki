## Multiline input in console
Press tab to enter or to exit. Multiline input will execute as script.

## Pipeline operator

```vb
with 'fibrec.hd' as a
$a->fib:[5] |> out:[??] |> doStuff:[??,55]
b as num = in:[] |> raw:[??]
```

_String before `|>` replaces `??` in statement after `|>`_

## Reflection
```vb
getfields:[]
```

_Returns a word array with the names of declared variables, the current scope can access_

## Comments
### Single line
```cs
out:'Hello world \/\/' //This is a comment
```
**Prints:** _Hello world //_


## Concatenate words
**Examples**
```vb
foo as word reachable = 'Hello '

out:$foo + 'world'
out:'How ' + 'are ' + 'you?'
```

## Input
```vb
in:[]
```

_Returns a word_

## Directives
```asm
%import test.hd%

%alias int num%
%alias string 'word closed'%
%alias my int num%

%optimize%
%no-runtime-optimize%
```

_import_ - Pastes file
<br>
_alias_ - Replaces string
<br>
_optimize_ - Preemptively optimizes file
<br>
_no-runtime-optimize_ - Disables optimization during runtime

## Print all aliases
Only available in console mode or if _writeSettings_ is set to _true_ (in `Interpreter.InterpretLine`)

```vb
aliasinfo
```

## Clear console
```vb
clear
```

## Get data type from data

**Examples - Console**
```vb
dtype:[rand:void]
```

## Assign a non word to a word
Usually any data can be assigned to a word, but if you want to do this manually, you could do this like so:
<br>
**Examples**
```vb
foo as word reachable = out:3+7
foo as word reachable = out:[true or false]
```

## Loading other scriptfiles
**Examples**
```vb
with ‘Helloworld‘ //Loads and executes the file as a script.
b as word closed = 'iterate'
with $b
with 'Helloworld.hd‘ as a //Loads the script and puts it into a variable.
$a->print:[]

```

## Exiting a program
**Examples**
```vb
exit:0
```

## Version screen
`dotnet HadesLang.dll -v`
<br>
`dotnet HadesLang.dll --version`