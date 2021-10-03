## Not
```
CHIP Not {
    IN in;
    OUT out;
    PARTS:
    Nand(a=in, b=in, out=out);
}
```
## And
```
CHIP And {
    IN a, b;
    OUT out;
    PARTS:
    Nand(a=a,b=b,out=miku);
    Not(in=miku,out=out);
}
```
a*b=!(!(a*b))
## or
```
CHIP Or {
    IN a, b;
    OUT out;
    PARTS:
    Not(in=a,out=miku);
    Not(in=b,out=fbk);
    And(a=miku,b=fbk,out=miko);
    Not(in=miko,out=out);
}
```
a+b=!(!(a+b))<br>!(!(a+b))=!(!a*!b)-->德摩根定律
## Xor
```
CHIP Xor {
    IN a, b;
    OUT out;
    PARTS:
    Or(a=a,b=b,out=miku);
    Nand(a=a,b=b,out=miko);
    And(a=miku,b=miko,out=out);
}
```
a^b=(a+b)*(!(a*b));
## Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;
    PARTS:
    Not(in=sel,out=miku);
    And(a=a,b=miku,out=fbk);
    And(a=b,b=sel,out=TMT);
    Or(a=TMT,b=fbk,out=out);
}
```
## DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;
    PARTS:
    Not(in=sel,out=miku);
    And(a=in,b=miku,out=a);
    And(a=sel,b=in,out=b);
}
```