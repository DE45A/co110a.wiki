## RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];
    PARTS:
    DMux8Way(in=load,sel=address[0..2],a=miku,b=haato,c=miko,d=peko,e=TMT,f=fbk,g=nene,h=coco);
    RAM8(in=in,load=miku,address=address[3..5],out=out1);
    RAM8(in=in,load=haato,address=address[3..5],out=out2);
    RAM8(in=in,load=miko,address=address[3..5],out=out3);
    RAM8(in=in,load=peko,address=address[3..5],out=out4);
    RAM8(in=in,load=TMT,address=address[3..5],out=out5);
    RAM8(in=in,load=fbk,address=address[3..5],out=out6);
    RAM8(in=in,load=nene,address=address[3..5],out=out7);
    RAM8(in=in,load=coco,address=address[3..5],out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address[0..2],out=out);
}
```
## RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];
    PARTS:
    DMux8Way(in=load,sel=address[0..2],a=miku,b=haato,c=miko,d=peko,e=TMT,f=fbk,g=nene,h=coco);
    RAM64(in=in,load=miku,address=address[3..8],out=out1);
    RAM64(in=in,load=haato,address=address[3..8],out=out2);
    RAM64(in=in,load=miko,address=address[3..8],out=out3);
    RAM64(in=in,load=peko,address=address[3..8],out=out4);
    RAM64(in=in,load=TMT,address=address[3..8],out=out5);
    RAM64(in=in,load=fbk,address=address[3..8],out=out6);
    RAM64(in=in,load=nene,address=address[3..8],out=out7);
    RAM64(in=in,load=coco,address=address[3..8],out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address[0..2],out=out);
}
```
## RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];
    PARTS:
    DMux8Way(in=load,sel=address[0..2],a=miku,b=haato,c=miko,d=peko,e=TMT,f=fbk,g=nene,h=coco);
    RAM512(in=in,load=miku,address=address[3..11],out=out1);
    RAM512(in=in,load=haato,address=address[3..11],out=out2);
    RAM512(in=in,load=miko,address=address[3..11],out=out3);
    RAM512(in=in,load=peko,address=address[3..11],out=out4);
    RAM512(in=in,load=TMT,address=address[3..11],out=out5);
    RAM512(in=in,load=fbk,address=address[3..11],out=out6);
    RAM512(in=in,load=nene,address=address[3..11],out=out7);
    RAM512(in=in,load=coco,address=address[3..11],out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address[0..2],out=out);
}
```
## RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];
    PARTS:
    DMux4Way(in=load,sel=address[0..1],a=miku,b=haato,c=miko,d=peko);
    RAM4K(in=in,load=miku,address=address[2..13],out=out1);
    RAM4K(in=in,load=haato,address=address[2..13],out=out2);
    RAM4K(in=in,load=miko,address=address[2..13],out=out3);
    RAM4K(in=in,load=peko,address=address[2..13],out=out4);
    Mux4Way16(a=out1,b=out2,c=out3,d=out4,sel=address[0..1],out=out);
}
```
## PC
```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];
    PARTS:
    Register(in=miku,load=true,out=out,out=peko);
    Inc16(in=peko,out=cc);
    Mux16(a=haato,b=false,sel=reset,out=miku);
    Mux16(a=TMT,b=in,sel=load,out=haato);
    Mux16(a=peko,b=cc,sel=inc,out=TMT);
}
```