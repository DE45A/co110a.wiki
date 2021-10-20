## Bit
```
CHIP Bit {
    IN in, load;
    OUT out;
    PARTS:
    Mux(a=haato,b=in,sel=load,out=miku);
    DFF(in=miku,out=out,out=haato);
}
```
## Register
```
CHIP Register {
    IN in[16], load;
    OUT out[16];
    PARTS:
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
    Bit(in=in[12],load=load,out=out[12]]);
    Bit(in=in[13],load=load,out=out[13]);
    Bit(in=in[14],load=load,out=out[14]);
    Bit(in=in[15],load=load,out=out[15]);
}
```
## RAM8
```
CHIP RAM8 {
    IN in[16], load, address[3];
    OUT out[16];
    PARTS:
    DMux8Way(in=load,sel=address,a=miku,b=haato,c=miko,d=peko,e=TMT,f=fbk,g=nene,h=coco);
    Register(in=in,load=miku,out=out1);
    Register(in=in,load=haato,out=out2);
    Register(in=in,load=miko,out=out3);
    Register(in=in,load=peko,out=out4);
    Register(in=in,load=TMT,out=out5);
    Register(in=in,load=fbk,out=out6);
    Register(in=in,load=nene,out=out7);
    Register(in=in,load=coco,out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address,out=out);
}
```