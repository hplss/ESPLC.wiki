Basic Switch/LED Example: When the following logic script is flashed to the board, Switch 1 will control the white LED, Switch 2 will control the red LED, and a logical AND of the Switches 1 and 2 will control the blue LED.

> SW1[INPUT,32]  
> SW2[INPUT,33]  
> WHITE[OUTPUT,16]  
> RED[OUTPUT,21]  
> BLUE[OUTPUT,18]  
> SW1=WHITE  
> SW2=RED  
> SW1*SW2=BLUE  