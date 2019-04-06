### LCD
![](https://user-images.githubusercontent.com/25499626/55665164-21f4c380-57ef-11e9-9ecb-2ef3d5a314c3.png)

A LCD-TFT was used to display information to the user. The display also included a touch screen layer and an I2C touch controller to map touch inputs. The touch screen could be used to manually rotate the wind turbine CW or CCW, as well as apply a electrical brake to keep the rotors from spinning (safety feature).

Data was written to the display using a BSP (board support package) library provided by STM. If there was more time for the project a RTOS such as FreeRTOS would have been implemented so more advance graphics libraries could have been used instead such as [TouchGFX](https://www.touchgfx.com/) or [Embedded Wizard](https://www.embedded-wizard.de/).