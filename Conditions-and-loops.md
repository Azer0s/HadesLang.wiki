## Conditions - if

**Examples**
```vb
if[$foo is 18]
    out:'foo is 18!'
end

if[($n is 0) or ($n is 1)]
    out:'n is 0 or 1'
end
```

## Conditions - unless

_Inverted if_

**Examples**
```vb
unless[$foo is 18]
    out:'foo is not 18!'
end

unless[$n smaller 0]
    out:'n is not smaller 0'
end
```
## Loops

**Examples**
```vb
a as num closed = 1
while[$a smaller 10]
    out:'I am a loop'
    $a++
end
```

## Foreach

**Examples**
```vb
for[num a in range:[0,10]]
    out:a
end

for[word a in {'Hello','World','Test'}]
    out:a
end
```