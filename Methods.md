## Method guards
```vb
func t1[num a] requires $a is 325
  out:'a is 325'
end

func t1[num a] requires $a smaller 10
  out:'a is smaller 10'
end

func t1[num a] requires $a is 11
  out:'a is 11'
end
```

## Override methods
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
