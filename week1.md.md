## Not
```code
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```

## And
```code
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a,b=b,out=ab);
    Not(in=ab,out=out);
}

```

## Or
```code
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in = a, out = Nota);
    Not(in = b, out = Notb);
    Nand(a = Nota, b = Notb , out = out);
}

```
## Xor
```code
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in = a , out = Nota);
    Not(in = b , out = Notb);
    And(a = Nota, b = b, out = NotaAndb);
    And(a = a, b = Notb, out = aAndNotb);
    Or(a = NotaAndb, b = aAndNotb , out = out);
}
```

## Mux
```code
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    And(a = b, b = sel, out = bAndsel);
    Not(in = sel , out = Notsel);
    And(a = Notsel, b = a, out = NotselAnda);
    Or(a = bAndsel , b = NotselAnda, out = out);
}
```

## DMux
```code
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    And(a = in, b = sel, out = b);
    Not(in = sel , out = Notsel);
    And(a = Notsel, b = in, out = a);
}


```