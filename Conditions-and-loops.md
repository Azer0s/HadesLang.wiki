## Conditions

**Examples**
```vb
if[$foo is 18]
    out:'foo is 18!'
endIf

if[($n is 0) or ($n is 1)]
    out:'n is 0 or 1'
endIf
```

## Loops

**Examples**
```vb
a as num closed = 1
while[$a smaller 10]
    out:'I am a loop'
    $a++
endWhile
```

## Foreach
```vb
for[num a in range:[0,10]]
    out:a
endFor

for[word a in {'Hello','World','Test'}]
    out:a
endFor
```