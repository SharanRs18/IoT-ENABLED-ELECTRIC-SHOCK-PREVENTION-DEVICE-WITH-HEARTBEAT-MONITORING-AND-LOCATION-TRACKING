#include <16F877a.h>
#fuses HS,NOLVP,NOWDT,NOPROTECT
#use delay(clock=20000000)
#use rs232(baud=9600, xmit=pin_c6, rcv=pin_c7, bits=8,parity=N, ERRORS)
// disable_interrupts(global);
// disable_interrupts(int_rda);
//
// void main()
{
printf("\ftx ok");
delay_ms(1000);
While(1)
{
if(input(PIN_c0)== 1)
{
printf("\fA");
putc(0x1A);
delay_ms(1000);
}
}
}
