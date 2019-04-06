### Boost Converter
![](https://user-images.githubusercontent.com/25499626/55664984-456a3f00-57ec-11e9-8132-5b331b3033ec.png)

In order to achieve a voltage between 10V and 15V the rectified voltage produced from the generator must be boosted up in order to maintain the output voltage in the specified operating range. The controller is used to control the switching MOSFET in the boost converter, by changing the duty cycle of the PWM signal applied to the gate of the MOSFET. Due to the design of the generator the voltage it produces with no load is already 12V and allowing the "boosting" of the boost converter to be minimum thus increasing overall efficiency of the design.

![](https://user-images.githubusercontent.com/25499626/55664976-2c618e00-57ec-11e9-988a-93daaa8c3ff9.png)

### MPPT
When operating the specified voltage range maximum power point tracking (MPPT) is used to try and deliver the maximum power to the load. MPPT was implemented using a "[Perturb and Observe](https://en.wikipedia.org/wiki/Maximum_power_point_tracking)" algorithm where the duty cycle is changed every 2s by 2.5%.
When the controller is below the minimum voltage or above the maximum voltage a P controller is used to bring the voltage back into the operating range.