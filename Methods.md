## Method guards

**Examples**
```vb
func t1[num a] requires $a smaller 10
  out:'a is smaller 10'
end

func t1[num a] requires $a is 11
  out:'a is 11'
end
```

| Call        | Output          |
| ------------- |:-------------:|
| `t1:[11]`      | a is 11 |
| `t1:[9]`      | a is smaller 10      |
| `t1:[100]` | No method will be called      |

## Override methods

**Examples**
```vb
func t1[num a]
  out:a
end

func t1[num a, num b]
  out:$a + $b
end
```

## Return a value
```vb
put
```

**Examples**
```vb
put $a
put 'Hello world'
```