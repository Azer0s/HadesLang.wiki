## Comments
At the moment only single line comments
```cs
//This is a comment
```

## Concatenate words
**Examples**
```vb
foo as word reachable = 'Hello '

out:{foo} + 'world'
out:'How ' + 'are ' + 'you?'
```

## Directives
```asm
%alias int num%
%import test.hades%
```

_import_ - pastes file
<br>
_alias_ - replaces string

## Return a value
```vb
put {varname}
```

## Stop execution of loop
```vb
break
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
**Examples**
```vb
foo as word reachable = out:3+7
foo as word reachable = out:[true or false]
```

## Loading other scriptfiles
**Examples**
```vb
load:‘Helloworld.hades‘ //Loads and executes the file as a script.
load:'Helloworld.hades‘ as a //Loads the script and puts it into a variable.
a->print:void

```

## Exiting a program
exit:{exitcode}
<br>
**Examples**
```vb
exit:0
```