## Calculating
Numbers can also be Pi or the Euler's constant (e)

**Examples**
```r
3+7 
45/9*8 
sqrt(9)
integ(sqrt(1-x^2), x, -1, 1)
cos(45)-0.5
9!
e/pi
```
## Mathematical/word comparison
* is ==
* not !=
* smaller <
* bigger >
* smallerIs <=
* biggerIs >=

**Examples**
```vb
3+7 is 10
3 not 3
'Hello' is 'Hello'
out:[dtype:12] is 'NUM' //1
```
1 - out is needed because the result of dtype is of Datatype NONE
## Random Numbers
**Examples**
```vb
rand:100
```

## Boolean algebra
* and
* or
* inv
* imp (implication)
* nand
* nor
* cimp (converse implication)
* xor
* nimp (material nonimplication)
* cnimp (converse nonimplication)

**Examples**
```vb
true and false
true imp true
inv true
```

## Bitwise operations
* @and
* @or
* @xor
* lshift
* rshift

**Examples**
```vb
1 lshift 4
1 @and 2
16 @or 2
13 @and 10
```