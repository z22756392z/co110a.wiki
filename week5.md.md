## Bits

```code
CHIP Bit {
    IN in, load;
    OUT out;

    PARTS:
    // Put your code here:

    	Mux(a=do, b=in, sel=load, out=ans);
		DFF(in=ans, out=do, out=out);
}

```

## Register
```code
CHIP Register {
    IN in[16], load;
    OUT out[16];

    PARTS:
    // Put your code here:
    Bit(in=in[0],load=load,out=out[0]);
    Bit(in=in[1],load=load,out=out[1]);
    Bit(in=in[2],load=load,out=out[2]);
    Bit(in=in[3],load=load,out=out[3]);
    Bit(in=in[4],load=load,out=out[4]);
    Bit(in=in[5],load=load,out=out[5]);
    Bit(in=in[6],load=load,out=out[6]);
    Bit(in=in[7],load=load,out=out[7]);
    Bit(in=in[8],load=load,out=out[8]);
    Bit(in=in[9],load=load,out=out[9]);
    Bit(in=in[10],load=load,out=out[10]);
    Bit(in=in[11],load=load,out=out[11]);
    Bit(in=in[12],load=load,out=out[12]);
    Bit(in=in[13],load=load,out=out[13]);
    Bit(in=in[14],load=load,out=out[14]);
    Bit(in=in[15],load=load,out=out[15]);
}
```

## RAM8
```code
CHIP RAM8 {
    IN in[16], load, address[3];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in = load , sel = address, a = a1, b = b1 , c = c1, d = d1 , e = e1 , f = f1, g = g1, h = h1);

    Register(in = in, load = a1, out = reg1);
    Register(in = in, load = b1, out = reg2);
    Register(in = in, load = c1, out = reg3);
    Register(in = in, load = d1, out = reg4);
    Register(in = in, load = e1, out = reg5);
    Register(in = in, load = f1, out = reg6);
    Register(in = in, load = g1, out = reg7);
    Register(in = in, load = h1, out = reg8);

    Mux8Way16(a = reg1, b = reg2, c = reg3, d = reg4 , e = reg5, f = reg6, g = reg7, h = reg8, sel = address , out = out);
}
```

![image](https://github.com/z22756392z/co110a/blob/master/image/260158703_920935825213672_8309340537209613676_n.jpg)