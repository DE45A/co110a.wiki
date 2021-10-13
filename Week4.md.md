## ALU-nostat
```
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
    Mux16(a=x,b=false,sel=zx,out=miku);
    Not16(in=miku,out=miko);
    Mux16(a=miku,b=miko,sel=nx,out=haato);
    Mux16(a=y,b=false,sel=zy,out=TMT);
    Not16(in=TMT,out=fbk);
    Mux16(a=TMT,b=fbk,sel=ny,out=peko);
    Add16(a=haato,b=peko,out=cc);
    And16(a=haato,b=peko,out=lelouch);
    Mux16(a=lelouch,b=cc,sel=f,out=coco);
    Not16(in=coco,out=nene);
    Mux16(a=coco,b=nene,sel=no,out=out);
}
```
## ALU
```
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
    Mux16(a=x,b=false,sel=zx,out=miku);
    Not16(in=miku,out=miko);
    Mux16(a=miku,b=miko,sel=nx,out=haato);
    Mux16(a=y,b=false,sel=zy,out=TMT);
    Not16(in=TMT,out=fbk);
    Mux16(a=TMT,b=fbk,sel=ny,out=peko);
    Add16(a=haato,b=peko,out=cc);
    And16(a=haato,b=peko,out=lelouch);
    Mux16(a=lelouch,b=cc,sel=f,out=coco);
    Not16(in=coco,out=nene);
    Mux16(a=coco,b=nene,sel=no,out=out,out[15]=ng,out[0]=t0,out[1]=t1,out[2]=t2,out[3]=t3,out[4]=t4,out[5]=t5,out[6]=t6,out[7]=t7,out[8]=t8,out[9]=t9,out[10]=t10,out[11]=t11,out[12]=t12,out[13]=t13,out[14]=t14,out[15]=t15);
    Or(a=t0,b=t1,out=o0);
    Or(a=o0,b=t2,out=o1);
    Or(a=o1,b=t3,out=o2);
    Or(a=o2,b=t4,out=o3);
    Or(a=o3,b=t5,out=o4);
    Or(a=o4,b=t6,out=o5);
    Or(a=o5,b=t7,out=o6);
    Or(a=o6,b=t8,out=o7);
    Or(a=o7,b=t9,out=o8);
    Or(a=o8,b=t10,out=o9);
    Or(a=o9,b=t11,out=o10);
    Or(a=o10,b=t12,out=o11);
    Or(a=o11,b=t13,out=o12);
    Or(a=o12,b=t14,out=o13);
    Or(a=o13,b=t15,out=o14);
    Mux(a=true,b=false,sel=o14,out=zr);
}
```