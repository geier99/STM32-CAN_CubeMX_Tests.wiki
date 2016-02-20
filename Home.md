Welcome to the STM32-CAN_CubeMX_Tests wiki!

![STM32-CAN - CAN-Bus Interface for HS and FT CAN ](http://www.elektronik-keller.de/images/st_projekte/stm32_can/stm32-CAN_V12.jpg)

The hardware which is used by this software:
http://www.elektronik-keller.de/index.php/stm32-projekte1

This is only for demonstration and and shows my effort to start with  the use of STM32CubeMx.

Important note: 
*  **Do not flash this software to my interface , because my interfaces are delivered with an bootloader**

My first attemtps for this project are:
* controll the led from the board
* send a CAN-Testmessage  Standard and a cylic extended Frame message
* receive CAN-Message and toggle the blue LED on each received message
* USB handling for receiving and sending messages over USB

Please open the "stm32_test.ioc" file from the "STM32-Test" folder to see my current configuration which I have used for CubeMx


