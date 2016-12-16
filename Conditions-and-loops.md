## Logic
[condition {or|and|is|not|xor} condition1 ….]

**Examples - Console**
```
[true or false]
[(3+7 is 10) and false]
```

***

**Examples - Script**
```
out:[true or false]
out:[(3+7 is 10) and false]
```
## Conditions

case[logic|mathematical comparison]
<br>
//do stuff
<br>
endcase

**Examples**
```
case[{foo} is 18]
out:'foo is 18!'
endcase

case[{bar} smallerIs 18]
out:'bar is smaller or equals 18'
endcase
```

## Loops

runala = Run as long as

runala[logic|mathematical comparison]
<br>
//do stuff
<br>
endrunala

**Examples**
```
runala[3+7 is 10]
out:‘I am a loop‘
endrunala
```