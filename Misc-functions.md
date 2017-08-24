## Comments
At the moment only single line comments
```cs
//This is a comment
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