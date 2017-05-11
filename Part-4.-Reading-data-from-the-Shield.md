Open the IDE with your Tian powered on. Click on Tools and go to Board. Select "Arduino Tian" from the list. Still under Tools, go to Port and select the "/dev/tty.usbmodem****" that reads "Arduino Tian" (if connected to your computer) after it.

> Note: You need to have your board connected to your computer for this step just to use the serial monitor

Now that you have the IDE setup to interact with the Tian, we need to install a library to go with the Lucky shield.

This particular project only requires you to install two libraries, but there are all sorts out there that can make your life easier and your code shorter. They are also very easy to install.

This library is called "Lucky". Go here and download the zip by clicking the button in the bottom of the right column. Then go back to the IDE and select Sketch -> Include Library -> Manage Libraries....

<img width="100%" alt="arduino ide add library" src="https://cloud.githubusercontent.com/assets/10930201/25971655/a82da31e-3662-11e7-8a50-a47f8dded605.png">

A window will appear - type "Lucky" in the search box. You should see this pop up (but it won't say installed):

<img width="100%" alt="screen shot 2017-05-11 at 4 17 13 pm" src="https://cloud.githubusercontent.com/assets/10930201/25972370/5e80edf4-3665-11e7-884e-50af22d96440.png">

Select the library and click install.

Now go to File -> Examples -> Lucky Shield and choose "LuckyTest". **_Your board needs to be connected to your laptop at this part and the port "Arduino Tian" selected_**. Unfortunately, easy serial monitoring over-the-air isn't available yet. Upload the LuckyTest sketch to your Tian (right arrow button), wait a few seconds, then open the serial monitor (magnifying glass icon). Make sure the baud rate is set to 9600!

You should see the following start printing out:
```
LED1: 0 LED2: 1 REL1: 0 REL2: 1
 joy-D: 0 joy-R: 0 joy-L: 0  joy-U: 0  joy-C: 0
x: -0.03  y: 0.00  z: 1.02
Mx: -2374  My: 1793  Mz: -722
Temperature = 32.92 *C
Pressure = 998.87 hPa
Approx. Altitude = 76.73 m
Humidity = 23.59 %
LED1: 0 LED2: 1 REL1: 0 REL2: 1
 joy-D: 0 joy-R: 0 joy-L: 0  joy-U: 0  joy-C: 0
x: -0.02  y: -0.00  z: 1.04
Mx: -2370  My: 1789  Mz: -715
Temperature = 32.92 *C
Pressure = 998.87 hPa
Approx. Altitude = 76.55 m
Humidity = 23.44 %
```

Now we're talking! Let's get that data somewhere useful - like Initial State!

[<< Part 4: Lucky Shield](Part-4.-Lucky-Shield) - [Part 4: Streaming from the Shield >>](Part-4.-Streaming-from-the-Shield)