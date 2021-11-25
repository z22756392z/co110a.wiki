## Not
```code
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    Nand(a=in, b=in, out=out);
}
```

## And
```code
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a, b=b, out=AnandB);
    Nand(a=AnandB, b=AnandB, out=out);
}
```

## Or
```code
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    Not(in=a, out=nota);
    Not(in=b, out=notb);
    Nand(a=nota, b=notb, out=out);    
}
```
## Xor
```code
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    Nand (a=a, b=b, out= AnandB);
    Or   (a=a, b=b, out= AorB);
    And  (a=AnandB, b=AorB, out=out);
}
```

## Mux
```code
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
		Not(in=sel, out=nsel);
		And(a=a, b=nsel, out=o1);
		And(a=b, b=sel, out=o2);
		Or(a=o1, b=o2, out=out);
}
```

## DMux
```code
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    Not(in=sel, out=nsel);
    And(a=nsel, b=in, out=a);
    And(a=sel,  b=in, out=b);
}

```