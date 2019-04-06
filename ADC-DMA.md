The **STM32f769NI** features a 12-bit ADC. The ADC peripheral can be modeled as following: ![](https://user-images.githubusercontent.com/25499626/55663988-cff67280-57db-11e9-8348-80bfeb99e9aa.png)

In order to ensure that the data I've sampled is valid, the minimum sampling rate must be calculated which depends on the input impedance(**Rain**) seen by the ADC. The datasheet provides a formula for calculating the minimum sampling rate (k):
![](https://user-images.githubusercontent.com/25499626/55664029-7b9fc280-57dc-11e9-8850-7609878fdc8b.png)
* Using the typical values of Cadc and Radc from the datasheet
* Taking Rain to be approximately 10Ω (All of the ADC signals are feed through an LM358N buffer amplifier)  
I find the minimum value of K to be 7 for the ADC inputs, but 250 for sampling the internal voltage reference, therefor the next available value of k we can use is **480**.
Meeting the minimum sampling rate guarantees an accuracy with maximum error of 1/4 LSB(least significant bit), with a 12-bit ADC and 3.3 analog voltage source:
* 1 bit = (3.3V/12^2bits) = 0.80566mV
* Accuracy = 1/4 LSB = 0.80566mV/4 = 0.201416mV
In order to further improve the accuaray of voltage readings the internal voltage reference(Vrefint) is sampled and used to calculate the analog voltage supply ([VDDA](https://github.com/markomarkusi/Wind-Turbine-Controller/blob/c8d3a785ffa37a57c31155ac86c62f78ada303aa/Src/adc.c#L17)) instead of assuming a nominal voltage of 3.3V

**DMA**

![](https://user-images.githubusercontent.com/25499626/55664392-b2c4a280-57e1-11e9-87f6-e0004b13f949.png)
The ADC is used alongside a DMA (Direct Memory Access) controller to transfer the sampled data without the usage of the CPU. The ADC is triggered every 100ms by a Timer interrupt, the channels are sampled and the data is transferred to a buffer array in RAM by the DMA. Each channel is sampled 16x before the ADC conversion sequence is completed. The samples are then filtered using an [oversampling filter](https://github.com/markomarkusi/Wind-Turbine-Controller/blob/c8d3a785ffa37a57c31155ac86c62f78ada303aa/Src/adc.c#L88) before being used.