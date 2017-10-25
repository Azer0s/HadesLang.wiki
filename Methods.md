## Method guards
```vb
func t1[num a] requires $a is 325
  out:'Hello world'
  put 'Hello world'
end

func t1[num a] requires $a smaller 10
  b as num closed = $a * 2
  out:b
  put $b
end

func t1[num a] requires $a is 11
  out:'22'
  put 'Test'
end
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
