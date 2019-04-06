**Stepper Motor**

![](https://user-images.githubusercontent.com/25499626/55664586-27e5a700-57e5-11e9-9661-e1910bd7f7ae.png)
To rotate the wind turbine a 5V uni-polar stepper motor and driver board which uses a [ULN2003](http://www.ti.com/lit/ds/symlink/uln2003ai.pdf) transistor array to deliver the required current to the stepper's coils.
In order to increase step precision the stepper motor is driven in half-stepping mode  which requires a sequence of 8 steps:

![](https://user-images.githubusercontent.com/25499626/55664680-e0601a80-57e6-11e9-9599-8ed39c62daec.png)
The minimum time between a step sequence (to allow the coils to de-energize) is 2ms. The speed of the stepper motor can be controlled by increasing the time between steps. When the error between the desired position of of the wind turbine and it's actual position is large the motor will move quickly towards the desired position. As the wind turbine approaches the desired position the error is decreased and the speed of the stepper motor decreases. 

***NOTE** [code](https://github.com/markomarkusi/Wind-Turbine-Controller/blob/c8d3a785ffa37a57c31155ac86c62f78ada303aa/Src/stepper.c#L22) was written to implement a PD controller but due to the relatively slow speed of the stepper motor (even at the fastest speed) overshoot was not an issue and the Kd term was set to 0.