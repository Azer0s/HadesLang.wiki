## Conditions

**Examples**
```vb
case[$foo is 18]
    out:'foo is 18!'
endcase

case[($n is 0) or ($n is 1)]
    out:'n is 0 or 1'
endcase
```

## Loops

**Examples**
```vb
a as num closed = 1
asLongAs[$a smaller 10]
    out:'I am a loop'
    $a++
endAsLongAs
```

## Foreach
```vb
iterateFor[num a in range:[0,10]]
    out:a
endIterateFor

iterateFor[word a in {'Hello','World','Test'}]
    out:a
endIterateFor
```