Our Simon says machine parts list:

(1) Piezo buzzer

(3) LEDs

(3) 1k resistors

(1) bread board

(1) Arduino Uno

(3) pushbuttons

Various patch cords

The Simon says machine project was relatively straightforward. Our group met several times to finalize our hardware layout and the code, and there were relatively few issues. The Simon says machine works by flashing a series of lights and waiting for the user to repeat the light sequence correctly. If the user inputs the correct sequence, the lights flash and a longer light sequence flashes and the user is challenged to repeat it again. If the user inputs the wrong sequence, the lights flash twice and the game is restarted. Each light is accompanied by a tone from a piezo electric buzzer, which sounds when the lights flash, weather automatically or when a button is pressed. It also plays a “losing tone” when the user inputs the wrong sequence.

The Arduino can control the LEDs via pins 8, 9 and 10. The 1k resistors are used to protect the LEDs from excessive current that can damage them. Thanks to the interior design of the buttons (see below) the LED is always connected to ground, regardless of if the button is pressed or not. As such, any voltage on pins 8, 9 and 10 will light the corresponding LED. The buttons interact with the Arduino via pins 2, 3 and 4. When the user pushes the button, the buttons are connected to ground, completing the circuit. Since this machine requires very low voltages to run, we simply run it off of USB power provided by the computer used to upload the code. 



