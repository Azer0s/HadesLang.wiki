## Calculating
num1 (+|-|/|*) num2 ...
<br>
(Sqrt|Sin|Cos|Tan|Pow) (num1)

Numbers can also be Pi or the Euler's constant (e)

**Examples - Console**
```r
3+7 
45/9*8 
Sqrt(9) 
cos(45)-0.5 
```

***

**Examples - Script**
```r
out:3+7
out:45/9*8
out:Sqrt(9)
out:cos(45)-0.5
```

## Mathematical comparison
[num1 {is|not|smaller|bigger|smallerIs|biggerIs} num2 ….]

**Examples - Console**
```vb
[3+7 is 10]
[3 not 3]
```

***

**Examples - Script**
```vb
out:[3+7 is 10]
out:[3 not 3]
```

## Random Numbers
rand:(void|maximum)

**Examples**
```vb
out:[rand:void]
out:[rand:100]
```