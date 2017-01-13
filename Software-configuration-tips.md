* Disable hardware NSS mode in SPI, use GPIO to control CS#
* Lower the baudrate of SPI to 10MHz by configurating prescaler to 8  
* MSB mode for SPI (Most Significant**Bit** is first shifted out/in)  
* 3 dummy bytes shall be discarded after address phase is complete when doing SPI read.   
* Disable NSS Pulse mode.   
* Clock Polarity = Low, Clock Phase = 1 edge.   
* In SPI Read transaction,  the received first byte is  Least Significant Byte.    
In SPI Write transaction,  the first sent byte is LSB too.  
*  After waking up command “ACTIVE_M” for EVE, need wait 300ms at least for FT81X.   

Here is the code: 

hspi1.Instance = SPI1;   
  
	hspi1.Init.Mode = SPI_MODE_MASTER;     

	hspi1.Init.Direction = SPI_DIRECTION_2LINES; //Full duplex    
	hspi1.Init.DataSize = SPI_DATASIZE_8BIT;`  

	`hspi1.Init.CLKPolarity = SPI_POLARITY_LOW; //SPI mode 0
	hspi1.Init.CLKPhase = SPI_PHASE_1EDGE;//SPI mode 0

	hspi1.Init.NSS = SPI_NSS_SOFT;
	hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_8; //Make the baudrate lower if the jumping wire is too long
	hspi1.Init.FirstBit = SPI_FIRSTBIT_MSB; //Most Significant Bit

	hspi1.Init.TIMode = SPI_TIMODE_DISABLE;
	//hspi1.Init.CRCCalculation = SPI_CRCCALCULATION_DISABLE;
	hspi1.Init.CRCCalculation = SPI_CRCCALCULATION_ENABLE;
	hspi1.Init.CRCPolynomial = 7;
	hspi1.Init.CRCLength = SPI_CRC_LENGTH_DATASIZE;
	hspi1.Init.NSSPMode = SPI_NSS_PULSE_DISABLE; // No pulse generated`
