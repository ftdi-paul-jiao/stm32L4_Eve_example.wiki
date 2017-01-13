* On ME813A-WH50C board, check the clock source oscillator of EVE `“Y1”` is soldered on board or not.  
If “Y1” is not present, make sure NOT to send host command `“CLKEXT”` since it will cause a  
system reset when it is issued. On My board, it is not there. So I need remove the code of sending 
“CLKEXT” command  


*  On ME813A-WH50C board,  Check the `R4` is present or not. It will determine if it is powered by 3.3v.   
On My board, it is not present, so only `5v` shall be used from MCU board.   


*  Connect **two** ground lines to EVE board and it may make signal more stable. 


*  Double check LED1 on ME813A-WH50C board to see if the power supply is ready
