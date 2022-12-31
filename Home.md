You you can check out the YouTube video to see me demonstrating a handful of examples https://www.youtube.com/watch?v=o0qhmXR5LD0
 
Some of the uses are and not limited to are:
- Have callback call a function at a given time continuously or as a one shot
- Button debouncing
- Button counter
- Timer Callback with a timeout
- Timer Callback with a repetition counter
- Blinking LED's at different rates and adjusting the rate at anytime
- Calling a 2nd callback after the 1st callback is done with it's timeout/repetition.

All these examples are using LEDs for demonstration but you can register any function you want to have the Timer Callback call.
- You can periodically send telemetry data. 
- Send a CAN message periodically as a state of health (SOH)
- You can periodically read a temperature sensor.
- 


I also show you an webview of my oscilloscope displaying what a button looks like when it bounces and issues it causes. Then I show you what it looks like when it is properly debounced.


I am using STM32CubeIDE software for building the project and programming the development board. You can download the STM32CubeIDE project from https://github.com/karlyamashita/TimerCallback_de-bounce

The STM32 development board used in the video  https://amzn.to/3VvRXLf
Mikroe STM32F4 Discovery Shield https://www.mikroe.com/stm32f4-discovery-click-shield
The Siglent Oscilloscope used to show button bouncing/debouncing waveform https://amzn.to/3IjFS93

