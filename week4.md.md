## ALU

> Implementation: the ALU logic manipulates the x and y inputs
>
>and operates on the resulting values, as follows:
>
>if (zx == 1) set x = 0        // 16-bit constant
>
>if (nx == 1) set x = !x       // bitwise not
>
>if (zy == 1) set y = 0        // 16-bit constant
>
>if (ny == 1) set y = !y       // bitwise not
>
>if (f == 1)  set out = x + y  // integer 2's complement addition
>
>if (f == 0)  set out = x & y  // bitwise and
>
>if (no == 1) set out = !out   // bitwise not
>
>if (out == 0) set zr = 1
>
>if (out < 0) set ng = 1

```code

CHIP ALU {
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:

   Mux16(a = x, b = false, sel = zx, out = Zx);
   Not16(in = Zx, out = notX);
   Mux16(a = Zx, b = notX, sel = nx, out = Notx);

   Mux16(a = y, b = false, sel = zy, out = Zy);
   Not16(in = Zy, out = notY);
   Mux16(a = Zy, b = notY, sel = ny, out = Noty);

   And16(a = Notx, b = Noty, out = XandY);
   Add16(a = Notx, b = Noty , out = XAddY);
   Mux16(a = XandY, b = XAddY, sel = f, out = xFy);
   Not16(in = xFy, out = notOut);
   Mux16(a = xFy , b = notOut ,sel = no, out = out,out[0..7]=out7, out[8..15]=out15, out[15] = ng);

   Or8Way(in = out7 , out = LowNooutOr);
   Or8Way(in = out15 , out = HighNooutOr);
   Or(a = LowNooutOr, b = HighNooutOr , out = NotZr);
   Not(in = NotZr, out = zr);
}
```

![image](https://github.com/z22756392z/co110a/blob/master/image/259198043_948271169118514_2558342136610410777_n.jpg)