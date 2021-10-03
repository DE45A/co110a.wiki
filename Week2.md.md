## Not16
```
CHIP Not16 {
    IN in[16];
    OUT out[16];
    PARTS:
    Not(in=in[0],out=out[0]);
    Not(in=in[1],out=out[1]);
    Not(in=in[2],out=out[2]);
    Not(in=in[3],out=out[3]);
    Not(in=in[4],out=out[4]);
    Not(in=in[5],out=out[5]);
    Not(in=in[6],out=out[6]);
    Not(in=in[7],out=out[7]);
    Not(in=in[8],out=out[8]);
    Not(in=in[9],out=out[9]);
    Not(in=in[10],out=out[10]);
    Not(in=in[11],out=out[11]);
    Not(in=in[12],out=out[12]);
    Not(in=in[13],out=out[13]);
    Not(in=in[14],out=out[14]);
    Not(in=in[15],out=out[15]);
}
```
## And16
```
CHIP And16 {
    IN a[16], b[16];
    OUT out[16];
    PARTS:
    And(a=a[0],b=b[0],out=out[0]);
    And(a=a[1],b=b[1],out=out[1]);
    And(a=a[2],b=b[2],out=out[2]);
    And(a=a[3],b=b[3],out=out[3]);
    And(a=a[4],b=b[4],out=out[4]);
    And(a=a[5],b=b[5],out=out[5]);
    And(a=a[6],b=b[6],out=out[6]);
    And(a=a[7],b=b[7],out=out[7]);
    And(a=a[8],b=b[8],out=out[8]);
    And(a=a[9],b=b[9],out=out[9]);
    And(a=a[10],b=b[10],out=out[10]);
    And(a=a[11],b=b[11],out=out[11]);
    And(a=a[12],b=b[12],out=out[12]);
    And(a=a[13],b=b[13],out=out[13]);
    And(a=a[14],b=b[14],out=out[14]);
    And(a=a[15],b=b[15],out=out[15]);
}
```
## Or16
```
CHIP Or16 {
    IN a[16], b[16];
    OUT out[16];
    PARTS:
    Or(a=a[0],b=b[0],out=out[0]);
    Or(a=a[1],b=b[1],out=out[1]);
    Or(a=a[2],b=b[2],out=out[2]);
    Or(a=a[3],b=b[3],out=out[3]);
    Or(a=a[4],b=b[4],out=out[4]);
    Or(a=a[5],b=b[5],out=out[5]);
    Or(a=a[6],b=b[6],out=out[6]);
    Or(a=a[7],b=b[7],out=out[7]);
    Or(a=a[8],b=b[8],out=out[8]);
    Or(a=a[9],b=b[9],out=out[9]);
    Or(a=a[10],b=b[10],out=out[10]);
    Or(a=a[11],b=b[11],out=out[11]);
    Or(a=a[12],b=b[12],out=out[12]);
    Or(a=a[13],b=b[13],out=out[13]);
    Or(a=a[14],b=b[14],out=out[14]);
    Or(a=a[15],b=b[15],out=out[15]);
}
```
## Mux16
```
CHIP Mux16 {
    IN a[16], b[16], sel;
    OUT out[16];
    PARTS:
    Mux(a = a[0], b = b[0], sel = sel, out = out[0]);
    Mux(a = a[1], b = b[1], sel = sel, out = out[1]);
    Mux(a = a[2], b = b[2], sel = sel, out = out[2]);
    Mux(a = a[3], b = b[3], sel = sel, out = out[3]);
    Mux(a = a[4], b = b[4], sel = sel, out = out[4]);
    Mux(a = a[5], b = b[5], sel = sel, out = out[5]);
    Mux(a = a[6], b = b[6], sel = sel, out = out[6]);
    Mux(a = a[7], b = b[7], sel = sel, out = out[7]);
    Mux(a = a[8], b = b[8], sel = sel, out = out[8]);
    Mux(a = a[9], b = b[9], sel = sel, out = out[9]);
    Mux(a = a[10], b = b[10], sel = sel, out = out[10]);
    Mux(a = a[11], b = b[11], sel = sel, out = out[11]);
    Mux(a = a[12], b = b[12], sel = sel, out = out[12]);
    Mux(a = a[13], b = b[13], sel = sel, out = out[13]);
    Mux(a = a[14], b = b[14], sel = sel, out = out[14]);
    Mux(a = a[15], b = b[15], sel = sel, out = out[15]);
}
```
## Or8Way
```
CHIP Or8Way {
    IN in[8];
    OUT out;
    PARTS:
    Or(a=in[0],b=in[1],out=miku);
    Or(a=miku,b=in[2],out=fbk);
    Or(a=fbk,b=in[3],out=TMT);
    Or(a=TMT,b=in[4],out=miko);
    Or(a=miko,b=in[5],out=haato);
    Or(a=haato,b=in[6],out=peko);
    Or(a=peko,b=in[7],out=out);
}
```
## Mux4Way16
```
CHIP Mux4Way16 {
    IN a[16], b[16], c[16], d[16], sel[2];
    OUT out[16];
    PARTS:
    Mux16(a=a,b=b,sel=sel[0],out=miku);
    Mux16(a=c,b=d,sel=sel[0],out=miko);
    Mux16(a=miku,b=miko,sel=sel[1],out=out);
}
```
## Mux8Way16
```
CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];
    PARTS:
    Mux4Way16(a=a,b=b,c=c,d=d,sel[0]=sel[0],sel[1]=sel[1],out=miku);
    Mux4Way16(a=e,b=f,c=g,d=h,sel[0]=sel[0],sel[1]=sel[1],out=miko);
    Mux16(a=miku,b=miko,sel=sel[2],out=out);
}
```
## DMux4Way
```
CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;
    PARTS:
    Not(in=sel[0],out=miku);
    Not(in=sel[1],out=haato);
    And(a=miku,b=haato,out=peko);
    And(a=in,b=peko,out=a);
    And(a=haato,b=sel[0],out=miko);
    And(a=in,b=miko,out=b);
    And(a=sel[1],b=miku,out=fbk);
    And(a=in,b=fbk,out=c);
    And(a=sel[0],b=sel[1],out=TMT);
    And(a=in,b=TMT,out=d);
}
```
## DMux8Way
```
CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;
    PARTS:
    Not(in=sel[0],out=miku);
    Not(in=sel[1],out=haato);
    Not(in=sel[2],out=fbk);
    And(a=fbk,b=haato,out=a0);
    And(a=a0,b=miku,out=a1);
    And(a=a1,b=in,out=a);
    And(a=fbk,b=haato,out=b0);
    And(a=b0,b=sel[0],out=b1);
    And(a=b1,b=in,out=b);
    And(a=fbk,b=sel[1],out=c0);
    And(a=c0,b=miku,out=c1);
    And(a=c1,b=in,out=c);
    And(a=fbk,b=sel[1],out=d0);
    And(a=d0,b=sel[0],out=d1);
    And(a=d1,b=in,out=d);
    And(a=sel[2],b=haato,out=e0);
    And(a=e0,b=miku,out=e1);
    And(a=e1,b=in,out=e);
    And(a=sel[2],b=haato,out=f0);
    And(a=f0,b=sel[0],out=f1);
    And(a=f1,b=in,out=f);
    And(a=sel[2],b=sel[1],out=g0);
    And(a=g0,b=miku,out=g1);
    And(a=g1,b=in,out=g);
    And(a=sel[2],b=sel[1],out=h0);
    And(a=h0,b=sel[0],out=h1);
    And(a=h1,b=in,out=h);
}
```
## 請證明迪摩根定律二式 Not(x Or y) = Not(x) And Not(y)
 X | Y | !(X+Y) | !X*!Y 
---|:-:|:------:|:-----:
 0 | 0 |    1   |   1
 0 | 1 |    0   |   0
 1 | 0 |    0   |   0
 1 | 1 |    0   |   0
## 請用正規方式，從真值表，卡諾圖，布林代數式到電路完成七段顯示器中指定的一根亮棒