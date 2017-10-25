## Multiline input in console
Press tab to enter or to exit. Multiline input will execute as script.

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
## Override methods
```vb
func t1[num a]
  out:a
end

func t1[num a, num b]
  out:a
  out:b
  put $a + $b
end
```

## Input
```vb
in:[]
```

_Returns a word_

## Directives
```asm
%import test.hades%

%alias int num%
%alias string 'word closed'%
%alias my int num%
```

_import_ - pastes file
<br>
_alias_ - replaces string

## Print all aliases
Only available in console mode or if _writeSettings_ is set to _true_ (in `Interpreter.InterpretLine`)

```vb
aliasinfo
```

## Return a value
```vb
put {varname}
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
with ‘Helloworld.hades‘ //Loads and executes the file as a script.
b as word closed = 'iterate.hades'
with $b
with 'Helloworld.hades‘ as a //Loads the script and puts it into a variable.
$a->print:[]

```

## Exiting a program
**Examples**
```vb
exit:0
```